# mzpkg — Mozhi demo registry

A tiny demo **package registry** for the Mozhi registry manager
(`mz i rg`). Add it:

```sh
mz i rg add mozhi-cb/mzpkg
mz i rg list
mz i rg search Random
mz i rg update
mz install Random
mz uninstall Random
mz i rg remove mzpkg
```

## Packages

| package | distribution | notes |
| --- | --- | --- |
| `Random` | release tag `v1.0.0` of this repo (`Random.mz.pkg.zip` + `checksums-sha256.txt`) | pinned with `tag: v1.0.0` in the manifest |
| `hello` | **relative package**: `pkgs/hello/mod.mz` inside this registry repo | fetched registry-relative, no release needed |

## Layout

```
mozhi-registry.json            registry manifest (v1 format)
pkgs/Random/                   package directory (mozhi.toml + src/mod.mz)
pkgs/hello/mod.mz              relative single-file package
demo/hello.mz                  target for: mz run https://raw.githubusercontent.com/mozhi-cb/mzpkg/main/demo/hello.mz
.github/workflows/registry.yml manifest validation + auto-packaging of pkgs/ on tag push
```

## Automation

On every push to `main` the workflow validates the manifest and every
relative package source, then runs a registry-manager self-test
(`rg add` this repo, `mz install hello`, `mz uninstall hello`).
On a `v*` tag push it packages every `pkgs/<name>/` directory into
`<name>.mz.pkg.zip` with `checksums-sha256.txt` and publishes a release —
so relative packages become installable release assets automatically.
