# DGI-PKG package manifest

Image repos print an inventory of what is installed to the **build log** so
security checks (security_skill_jobs, parser `scripts/inventory/dgipkg.py`) can
read versions without a registry scan. The step is build-time only: it adds no
files to the image (homarus/hypercube/houdini also `tee` it to
`/etc/dgi-pkg-manifest`, root-only mode 600).

This page is the reference for the line format and the canonical snippets.
Repos copy a snippet; they adopt it when next touched, not all at once.

## Line format

```
DGI-PKG <arch> <type> <fields...>
```

`<arch>` is `uname -m` (`x86_64` / `aarch64`). Fields are space-separated and
**positional per type**. Extra fields are only ever appended, so a reader that
knows the old shape keeps working.

| type | fields | source |
|---|---|---|
| `deb` | `<name> <version> <source-name> <source-version>` | `dpkg-query -W -f='${Package} ${Version} ${source:Package} ${source:Version}\n'` |
| `apk` | `<name> <version> <origin>` | `P:` / `V:` / `o:` in `/lib/apk/db/installed` |
| `jar` | `<path> [<version>]` | filename has no `-<digit>` version: `Implementation-Version`, else `Bundle-Version` (first word) |
| `jdk` | `<java-home> <version> <implementor>` | `$JAVA_HOME/release` |
| `composer` | `<name> <version> <project>` | `composer show` |
| `pip` | `<name> <version>` | `pip list --format=freeze` |
| `src` | `<name> <version>` | built from source, e.g. `pgbouncer --version`, scyllaridae |
| `gostd` | `<go-toolchain-version>` | `go version -m <binary>`, first line |
| `gomod` | `<module-path> <module-version>` | `go version -m <binary>`, `dep` lines (a `=>` replacement prints the replacement; a local-directory replacement prints nothing) |
| `gomodcount` | `<N>` | number of `dep` lines minus local-directory replacements; a reader trusts `gomod` only if it has exactly N lines for that arch |

Why source/origin: OSV indexes Debian, Ubuntu and Alpine by **source** package.
A binary name that is not also a source name (`libssl3t64`, `bsdutils`) returns
nothing from OSV, which looks the same as "no CVEs". The source version matters
for binNMUs (`libmd0 1.1.0-2+b1` is source `libmd 1.1.0-2`).

Known quirks (document, don't fix in the format):
- `jar` path is followed by an optional version; a path containing spaces is
  ambiguous. None exist in current images.
- `gostd` and `gomodcount` have no name field.
- An apk entry with no `o:` line prints an empty trailing field.

## Rules for the step

- Last step of the final stage (Go: builder stage, right after `go build`, since
  the final stage is distroless).
- Prints to stdout only; always ends in `true` so a missing tool cannot fail
  the build. (homarus/hypercube/houdini use `set -e` and keep a `test -s` guard
  on the manifest file on purpose.)
- No new packages installed for it. If a tool is missing, its lines are simply
  absent.
- The main multi-arch build in `build-image.yml` sets no layer cache, so the
  lines print on every build. Only the optional smoke build (and the local
  smoke build in homarus/hypercube/houdini) may reuse a GHA cache on PRs, so
  its log can omit them.

## Snippets

Header comment to keep above the step, trimmed to the types the image prints:

```dockerfile
# Package manifest: prints every installed package to the build log as
#   DGI-PKG <arch> <type> <fields...>
# See docker-image-reusable-workflows/docs/dgi-pkg-manifest.md for the format.
# Keep this as the last step of the final stage.
```

deb:

```sh
dpkg-query -W -f='${Package} ${Version} ${source:Package} ${source:Version}\n' | sed "s/^/DGI-PKG $a deb /";
```

apk:

```sh
awk -v a="$a" '/^P:/{p=substr($0,3)} /^V:/{v=substr($0,3)} /^o:/{o=substr($0,3)} /^$/{if (p != "") print "DGI-PKG", a, "apk", p, v, o; p = v = o = ""} END{if (p != "") print "DGI-PKG", a, "apk", p, v, o}' /lib/apk/db/installed;
```

jar (versions from the manifest when the filename has none). Fallback chain:
`unzip`, then `python3`, then `jar xf` (JDK images). Alpine's busybox
typically provides `unzip` (not verified per image). Only add the busybox
bind-mount (`RUN --mount=type=bind,from=busybox:<pinned>@sha256:...,source=/bin/busybox,target=/tmp/dgi-bb/busybox`
and a `/tmp/dgi-bb/busybox unzip -p ...` step before `python3`) for an image
without `unzip`, as solr-image and alpaca-image do; do not reference the path
without mounting it.

```sh
find / -xdev -name '*.jar' 2>/dev/null | while read -r f; do \
  v=; case "${f##*/}" in *-[0-9]*.jar) ;; *) v=$( ( \
    unzip -p "$f" META-INF/MANIFEST.MF || \
    python3 -c 'import sys, zipfile; sys.stdout.write(zipfile.ZipFile(sys.argv[1]).read("META-INF/MANIFEST.MF").decode("latin-1"))' "$f" || \
    (d=$(mktemp -d) && cd "$d" && jar xf "$f" META-INF/MANIFEST.MF && cat META-INF/MANIFEST.MF; rm -rf "$d") \
    ) 2>/dev/null | tr -d '\r' | awk -F': *' '$1 == "Implementation-Version" && i == "" {i = $2} $1 == "Bundle-Version" && b == "" {b = $2} END {v = (i != "" ? i : b); split(v, t, " "); print t[1]}' );; esac; \
  echo "DGI-PKG $a jar $f${v:+ $v}"; \
done;
```

Go (builder stage, after `go build -o manager ...`):

```sh
go version -m manager 2>/dev/null | awk -v a="$a" -F'\t' ' \
  function flush() { if (d != "") print "DGI-PKG", a, "gomod", d; d = "" } \
  NR == 1 { v = $0; sub(/^[^:]*:[ \t]*/, "", v); sub(/^go/, "", v); split(v, t, " "); if (t[1] != "") print "DGI-PKG", a, "gostd", t[1]; next } \
  $2 == "dep" { flush(); if ($4 != "") d = $3 " " $4; next } \
  $2 == "=>" { d = ($4 != "" ? $3 " " $4 : ""); next } \
  { flush() } \
  END { flush() }'; \
go version -m manager 2>/dev/null | awk -v a="$a" -F'\t' ' \
  $2 == "dep" { n++ } \
  $2 == "=>" && $4 == "" { n-- } \
  END { print "DGI-PKG", a, "gomodcount", n + 0 }';
```

Wrap the pieces for an image as `RUN a=$(uname -m); <pieces> true`.
