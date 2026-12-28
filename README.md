# pg_external-bottles

Prebuilt [pgx](https://github.com/matroidbe/pgbrew) bottles of **third-party**
PostgreSQL extensions, for platforms where no package exists. matroidbe's own
extensions are bottled in
[pg_extensions-releases](https://github.com/matroidbe/pg_extensions-releases).

**These are not our extensions.** Each bottle is a build of the upstream source
at a pinned tag (`bottles.tsv`), unmodified except for `age` (see "Patches"),
redistributed under the upstream license. Report bugs in an extension upstream; report a broken bottle
here.

## Upstream projects and licenses

| Bottle | Upstream project | Built from | Copyright | License |
|---|---|---|---|---|
| `vector` 1.0.0 | [pgvector/pgvector](https://github.com/pgvector/pgvector) | tag `v1.0.0` | PostgreSQL Global Development Group, The Regents of the University of California | [PostgreSQL License](licenses/vector/LICENSE) |
| `http` 1.7 | [pramsey/pgsql-http](https://github.com/pramsey/pgsql-http) | tag `v1.7.2` | Paul Ramsey | [MIT](licenses/http/LICENSE) |
| `pg_cron` 1.6 | [citusdata/pg_cron](https://github.com/citusdata/pg_cron) | tag `v1.6.8` | Citus Data | [PostgreSQL License](licenses/pg_cron/LICENSE) |
| `age` 1.8.0 | [apache/age](https://github.com/apache/age) | tag `PG18/v1.8.0-rc0` + [patches](patches/age) | The Apache Software Foundation | [Apache-2.0](licenses/age/LICENSE), [NOTICE](licenses/age/NOTICE) |
| `postgis` 3.6.5 | [postgis.net](https://postgis.net) ([postgis/postgis](https://github.com/postgis/postgis)) | release tarball `postgis-3.6.5.tar.gz` (sha256 pinned) | The PostGIS Project Steering Committee and contributors | [GPL-2.0-or-later](licenses/postgis/COPYING), [component licenses](licenses/postgis/LICENSE) |
| `plpython3u` 1.0 | [PostgreSQL](https://www.postgresql.org) (`src/pl/plpython`) | release tarball `postgresql-18.6.tar.bz2` (sha256 pinned), built as a PGXS module (`overlays/plpython3u/`) | The PostgreSQL Global Development Group | [PostgreSQL License](licenses/plpython3u/LICENSE) |
| `timescaledb` 2.32.3 | [timescale/timescaledb](https://github.com/timescale/timescaledb) | tag `2.32.3` | Timescale, Inc. | [Apache-2.0](licenses/timescaledb/LICENSE-APACHE) and the [Timescale License](licenses/timescaledb/LICENSE-TIMESCALE), [NOTICE](licenses/timescaledb/NOTICE) |

Every release attaches these license and NOTICE files beside the bottles, as
`<extension>-LICENSE…` / `<extension>-NOTICE`. See also [NOTICE](NOTICE).

**PostGIS** is GPL-2.0-or-later. Every release carrying its bottle also
attaches the exact source tarball it was built from (`postgis-3.6.5.tar.gz`,
also listed in SHA256SUMS), as the GPL asks of a binary distribution. It links
Homebrew's GEOS (LGPL), PROJ, json-c and protobuf-c (MIT/BSD) dynamically; the
bottle records them, and `pgx install` refuses until they are installed
(`brew install geos proj json-c protobuf-c`, or `pgx install --install-deps`).

**TimescaleDB** is built in full, including the `tsl/` features (compression,
continuous aggregates) that eidos's `timeseries` uses. Those are under the
Timescale License, which permits redistributing the binaries "solely in
unmodified standalone form" (§2.1(c)) and keeps its restrictions on use, for
example offering TimescaleDB as a hosted database service (§2.2). Using this
bottle means accepting that license. The `timescaledb-tsl-*` library is the
TSL part; everything else is Apache-2.0.

## Patches

`patches/<name>/*.patch` are fixes upstream has merged but not yet released for
PostgreSQL 18, taken unchanged from upstream's history. Only `age` has any:

| Patch | Upstream | Why |
|---|---|---|
| `0001` | [apache/age#2581](https://github.com/apache/age/pull/2581) | With `age` preloaded, the `ROLLBACK` of a failed transaction could read the catalog and crash the backend, or leave locks behind that make the server refuse new connections |
| `0002` | [apache/age#2602](https://github.com/apache/age/pull/2602) | On 32-bit builds `MERGE` stored edges with wrong vertex ids. No effect on these 64-bit bottles; the hexon WASIX carrier builds from the same patches |

The bottle keeps upstream's version, 1.8.0: its SQL is unchanged. Drop a patch
when a release for PostgreSQL 18 carries it.

## Install

```bash
REL=https://github.com/matroidbe/pg_external-bottles/releases/download/v0.5.0
TARGET=darwin-arm64   # or linux-amd64
for b in vector-1.0.0 http-1.7 pg_cron-1.6 age-1.8.0 timescaledb-2.32.3 postgis-3.6.5 plpython3u-1.0; do
  pgx install --configure --bottle "$REL/$b-pg18-$TARGET.tar.gz"
done
```

`pg_cron`, `age` and `timescaledb` carry a pgbrew manifest (`manifests/`), so
`--configure` preloads them and writes their settings. Point pg_cron at your
database with `--set cron.database_name=<db>`. AGE's preloaded hooks run in every
database: create the extension in each one, `template1` included.

## Platform notes

**Since v0.4.0 these bottles link the pinned kegs of the `matroidbe/eidos`
Homebrew tap** (`eidos-postgresql@18`, `eidos-gettext@1.0`, `eidos-geos@3.15`,
`eidos-proj@9.9`, `eidos-json-c@0.19`, `eidos-protobuf-c@1.5`,
`eidos-python@3.11`), never homebrew/core's, so a `brew upgrade` cannot break
them. Build and install them against `eidos-postgresql@18`; `eidos setup`
installs the tap and these bottles together. v0.3.0 and earlier link
homebrew/core.

**plpython3u** is PostgreSQL's own PL/Python, built from the 18.6 source tree
against the installed server headers with a PGXS Makefile (the in-tree one
needs the whole tree configured). It embeds `eidos-python@3.11`, which carries
numpy for it.

darwin-arm64 bottles are built against Homebrew's `postgresql@18` with
`MACOSX_DEPLOYMENT_TARGET=14.0`, and also load into a PostgreSQL 18 built from
source. `vector`, `http`, `age` and `timescaledb` link only system libraries
(`http` uses macOS's `/usr/lib/libcurl`). `pg_cron` also links Homebrew's
`gettext` and `postgresql@18`'s `libpq` by absolute path, so it needs
`brew install postgresql@18` present even when another PostgreSQL runs it.

linux-amd64 bottles (added to v0.4.0 on 2026-10-21) are for **Linuxbrew**: they are built in
Homebrew's own container (`ghcr.io/homebrew/brew:main`, glibc 2.39) against
the tap's `eidos-postgresql@18` under `/home/linuxbrew/.linuxbrew`, and run in
that PostgreSQL, not a distribution's. Linux bottles name sonames, not paths,
and the tap's kegs are keg-only, so a bottle that links one carries an rpath
to its `opt/<keg>/lib`: `http` (Homebrew's curl), `postgis` (the GEOS, PROJ,
json-c, protobuf-c and libxml2 kegs) and `plpython3u` (`eidos-python@3.11`).
`pg_cron` finds `libpq` in the server's own library directory. pgx records no
library requirements on Linux, so install the tap's `Brewfile` first.
`vector` is built with `OPTFLAGS=` on every platform: pgvector otherwise
compiles x86 code with `-march=native`, which would tie the bottle to the
build machine's CPU.

A bottle's version is the extension version from its control file, not the
upstream tag (pgsql-http v1.7.2 installs extension `http` 1.7).

## Build

Needs pgx >= v0.4.0 (`--build-var`, the CMake and autotools builders, recorded
library requirements), the tap's kegs (`brew bundle --file="$(brew --repository
matroidbe/eidos)/Brewfile"`), and `brew install bison cmake flex pkgconf
protobuf-c` (flex at the path `eidos-postgresql@18`'s PGXS recorded, for AGE;
protobuf-c for its `protoc-c`, which PostGIS runs at build time only: the tap's
stops working whenever homebrew/core moves `protobuf`). On Linux,
build in `ghcr.io/homebrew/brew:main`, as its `linuxbrew` user. On an ARM Mac
Homebrew hangs in that image under emulation; the hexon image
(`ghcr.io/matroidbe/hexon`) has the same kegs on the same base, and takes the
build tools from apt (with `PKG_CONFIG_PATH` at the Homebrew `libxml2`, never
apt's, for PostGIS).

```bash
PG_CONFIG="$(brew --prefix)/opt/eidos-postgresql@18/bin/pg_config" scripts/build.sh dist
```

`bottles.tsv` pins each upstream git tag (or a release tarball's sha256) and the
build variables it needs, with `@BREW@` for the Homebrew prefix and a `darwin:`
or `linux:` prefix on a variable only one platform takes;
`manifests/<name>.pgbrew.toml` is copied into the source before bottling. Bump the
release when a pin changes, and never replace an asset of a published release.
