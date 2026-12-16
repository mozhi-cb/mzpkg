# mzpkg — Mozhi demo registry

A small **package registry** for the Mozhi registry manager (`mz i rg`).

```sh
mz i rg add mozhi-cb/mzpkg
mz i rg list
mz i rg search datetime
mz i rg update
mz install datetime
```

## Packages

| package | version | distribution | notes |
| --- | --- | --- | --- |
| `Random` | 1.0.0 | release tag `v1.0.0` | checksum-verified release archive |
| `hello` | 1.0.0 | `pkgs/hello/mod.mz` | registry-relative single-file package |
| `datetime` | 1.0.0 | `pkgs/datetime/src/mod.mz` | registry-relative package with `mozhi.toml` |

## datetime

```sh
mz install datetime
```

Example API:

```mz
import datetime

print(datetime.is_leap_year(2024))
print(datetime.days_in_month(2024, 2))
print(datetime.is_valid_date(2024, 2, 29))
print(datetime.format_date(2026, 12, 16))
print(datetime.format_time(8, 45, 0))
print(datetime.format_datetime(2026, 12, 16, 8, 45, 0))
print(datetime.is_valid_time(23, 59, 59))
```

The package is deterministic and does not read the host clock. It provides
calendar validation and formatting for explicitly supplied components. Host
clock access and Unix timestamp conversion should be provided by a dedicated
runtime API rather than guessed or emulated in a portable package.

## Layout

```
mozhi-registry.json
pkgs/
  Random/
  hello/mod.mz
  datetime/
    mozhi.toml
    src/mod.mz
demo/hello.mz
.github/workflows/registry.yml
```

## Automation

On pushes to `main`, the workflow validates the registry manifest and
relative package sources, then runs the registry-manager self-test.
On a `v*` tag push, it packages registry-relative package directories
containing `mozhi.toml` into `.mz.pkg.zip` archives and publishes
SHA-256 checksums with the release.
