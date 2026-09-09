# Supported variables

Bosun manages compiler and toolchain variables commonly configured through
Portage's `make.conf` or per-package environment files. It omits fields that are
never configured, and emits an empty named-atom assignment when an atom removes
a value supplied by the catch-all configuration.

## Variable reference

| Portage variable | Bosun field | Rendered value |
| --- | --- | --- |
| `CC` | `toolchain.cc` | C compiler executable |
| `CXX` | `toolchain.cxx` | C++ compiler executable |
| `CPP` | `toolchain.cpp` | C preprocessor executable |
| `AR` | `toolchain.ar` | Archive tool executable |
| `NM` | `toolchain.nm` | Symbol-listing tool executable |
| `RANLIB` | `toolchain.ranlib` | Archive index tool executable |
| `CFLAGS` | `optlevel`, `common_flags`, then `cflags` | C compiler flags |
| `CXXFLAGS` | `optlevel`, `common_flags`, then `cxxflags` | C++ compiler flags |
| `FFLAGS` | `optlevel` and `common_flags` | Fortran compiler flags |
| `FCFLAGS` | `optlevel` and `common_flags` | Modern Fortran compiler flags |
| `LDFLAGS` | `ldflags` and `toolchain.linker` | Linker flags |

Bosun can also manage the Go `CGO_` equivalents and `RUSTFLAGS` too.

`optlevel` accepts strings such as `o2`, `O2`, `-O2`, or `2` and renders them
as `-O2`.

## Toolchain variables

Toolchain fields map directly to environment variables:

```yaml
layers:
  llvm-toolchain:
    toolchain:
      cc: clang
      cxx: clang++
      cpp: clang-cpp
      ar: llvm-ar
      nm: llvm-nm
      ranlib: llvm-ranlib
```

This renders:

```bash
CC="clang"
CXX="clang++"
CPP="clang-cpp"
AR="llvm-ar"
NM="llvm-nm"
RANLIB="llvm-ranlib"
```

When several resolved layers define the same toolchain field, the last layer
supplies the value.

## Ordered compiler and linker edits

The four editable compiler-option fields are `common_flags`, `cflags`,
`cxxflags`, and `ldflags`. Each accepts an `add`/`remove` mapping:

```yaml
layers:
  base:
    compiler_options:
      optlevel: o2
      common_flags:
        add: [-march=native, -pipe]

  tuned:
    inherits: base
    compiler_options:
      common_flags:
        remove: [-pipe]
        add: [-flto=thin]
      cflags:
        add: [-Wno-error=implicit-function-declaration]
      cxxflags:
        remove: [-flto=thin]
        add: [-stdlib=libc++]
      ldflags:
        add: [-flto=thin]
```

Bosun resolves layers as a sequential stream. For each field in each resolved
layer, it removes exact matching entries first and then appends additions.
The resulting list is deduplicated while preserving the first occurrence.
Removing `-g` therefore does not remove `-g3`; removing an absent value has no
effect. Remove and re-add a flag to move it to the end.

Within one layer, `common_flags` edits `CFLAGS`, `CXXFLAGS`, `FFLAGS`, and
`FCFLAGS` before `cflags` and `cxxflags` make language-specific edits.
`FFLAGS` and `FCFLAGS` have no separate YAML field. In the example, the result
is:

```bash
CFLAGS="-O2 -march=native -flto=thin -Wno-error=implicit-function-declaration"
CXXFLAGS="-O2 -march=native -stdlib=libc++"
FFLAGS="-O2 -march=native -flto=thin"
FCFLAGS="-O2 -march=native -flto=thin"
LDFLAGS="-flto=thin"
```

A legacy list remains shorthand for `add`, so `common_flags: [-pipe]` means
the same as `common_flags: {add: [-pipe]}`.

`toolchain.linker` appends `-fuse-ld=<linker>` after resolved `ldflags`:

```yaml
layers:
  mold:
    toolchain:
      linker: mold
    compiler_options:
      ldflags:
        add: ["-Wl,--as-needed"]
```

This renders `LDFLAGS="-Wl,--as-needed -fuse-ld=mold"`.

## Variables outside Bosun's scope

Bosun does not manage general Portage policy, build scheduling, platform
identity, or language-specific settings outside the fields above. Continue
configuring variables such as these through `make.conf` or the appropriate
Portage configuration:

- `USE`
- `FEATURES`
- `MAKEOPTS`
- `ACCEPT_KEYWORDS`
- `ACCEPT_LICENSE`
- `CHOST`
- `CBUILD`
- `CMAKE_MAKEFILE_GENERATOR`
- `EMERGE_DEFAULT_OPTS`
- `GENTOO_MIRRORS`

This list gives common examples rather than every variable Portage supports.
If a variable is absent from this page, Bosun does not currently render it. 
For layer inheritance, catch-all configuration, and atom
selection, see the [configuration reference](https://github.com/H4RL33/bosun/blob/master/USAGE.md).
