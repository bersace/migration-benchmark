# migbench

Benchmark comparing Oracle to PostgreSQL migration tools:
[ora2pg](https://ora2pg.darold.net/),
[credativ-pg-migrator](https://github.com/credativ/credativ-pg-migrator) and
PostgreSQL Migrator (pgm).

Each tool migrates the same Oracle dataset (`BENCH.BIG*`) to PostgreSQL; we
measure time, resource usage, errors and fidelity of the result.


## Requirements

- [uv](https://docs.astral.sh/uv/)
- Docker with Compose


## Getting started

``` console
$ uv sync
$ uv run migbench --version
$ mkdir -p secrets
$ echo "p$(openssl rand -hex 15)" > secrets/oracle-password
$ docker compose up -d --wait
```

Oracle Free listens on `127.0.0.1:1521`, service `FREEPDB1`; tool containers
reach it as `oracle` on the `bench` network. `SYSTEM` password is read from
`secrets/oracle-password`, ignored by git. Oracle data lives in the
`oracle-data` volume and survives restarts: the dataset is generated once.

PostgreSQL listens on `127.0.0.1:5432` and trusts every connection; tool
containers reach it as `postgres` on the `bench` network. Its settings are fixed in `compose.yaml`, identical for every tool.


## Development

`bin/lint` checks Python (ruff) and bash (shfmt, shellcheck);
`bin/lint --fix` applies automatic fixes. The tools are development
dependencies installed by `uv sync`. Code style is defined in
`.editorconfig`.

`uv run pytest` runs the unit tests. GitHub Actions CI runs lint and tests on
every push.


## Layout

```
compose.yaml                 Oracle Free, PostgreSQL 18, bench network
src/migbench/                orchestration, verification, reporting
dataset/                     DDL, generator, expected checksums
images/<tool>/               image and step script for each tool
configs/<tool>/<config>/     default and tuned configurations
results/                     campaign outputs (ignored by git)
tests/                       Python and bats tests
```
