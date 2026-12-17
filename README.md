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
| `Random` | 1.0.0 | precompiled `.mzx` only | `Mozhi.toml` points to `dist/Random.mzx`; release archive excludes source |
| `hello` | 1.0.0 | `pkgs/hello/mod.mz` | registry-relative single-file package |
| `datetime` | 1.0.1 | `pkgs/datetime/src/mod.mz` | registry-relative source package with `mozhi.toml` |

## Random (MZX-only)

`Random` is distributed as a precompiled Mozhi MZX module. Its package manifest is
`pkgs/Random/Mozhi.toml` and its runtime entry is
`pkgs/Random/dist/Random.mzx`.

The release workflow packages only `Mozhi.toml` and the declared `.mzx` entry
for this package. Development source files are not included in the install archive.
A tagged release is rejected if the declared MZX artifact is missing.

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
    Mozhi.toml
    dist/Random.mzx
    src/mod.mz              # development source; not shipped
  hello/mod.mz
  datetime/
    mozhi.toml
    src/mod.mz
demo/hello.mz
.github/workflows/registry.yml
```

## Automation

On pushes to `main`, the workflow validates the registry manifest and package
metadata, then runs the registry-manager self-test.

On a `v*` tag push, the workflow creates checksum-verified package archives.
For MZX-only packages it includes only the manifest and the declared MZX file;
source files are never copied into the package archive.
