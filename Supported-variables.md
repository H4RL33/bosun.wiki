# Supported variables

Bosun manages 11 compiler and toolchain variables commonly configured through Portage's `make.conf` or per-package environment files. Bosun renders only fields that resolve to a value; an unset field does not produce an empty assignment.

## Variable reference

| Portage variable | Bosun field | Rendered value |
| --- | --- | --- |
| `CC` | `toolchain.cc` | C compiler executable |
| `CXX` | `toolchain.cxx` | C++ compiler executable |
| `CPP` | `toolchain.cpp` | C preprocessor executable |
| `AR` | `toolchain.ar` | Archive tool executable |
| `NM` | `toolchain.nm` | Symbol-listing tool executable |
| `RANLIB` | `toolchain.ranlib` | Archive index tool executable |
| `CFLAGS` | `compiler_options.optlevel`, `common_flags`, and `cflags` | C compiler flags |
| `CXXFLAGS` | `compiler_options.optlevel`, `common_flags`, and `cxxflags` | C++ compiler flags |
| `FFLAGS` | `compiler_options.optlevel` and `common_flags` | Fortran compiler flags |
| `FCFLAGS` | `compiler_options.optlevel` and `common_flags` | Modern Fortran compiler flags |
| `LDFLAGS` | `compiler_options.ldflags` and `toolchain.linker` | Linker flags |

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

When several selected layers define the same toolchain field, the last layer in the resolved order supplies the value.

## Compiler flags

Bosun assembles each compiler flag variable in a fixed order:

- `CFLAGS` = `optlevel` + `common_flags` + `cflags`
- `CXXFLAGS` = `optlevel` + `common_flags` + `cxxflags`
- `FFLAGS` = `optlevel` + `common_flags`
- `FCFLAGS` = `optlevel` + `common_flags`

`optlevel` accepts values such as `o2`, `O2`, `-O2`, or `3` and renders them in normalized `-O<value>` form. For example, each of `o2`, `O2`, `-O2`, and `2` renders as `-O2`.

`common_flags` applies to all four compiler flag variables. Use `cflags` and `cxxflags` for language-specific additions. Bosun currently has no separate `fflags` or `fcflags` YAML fields.

Flag lists accumulate in resolved layer order. Exact duplicate entries are removed while the first occurrence retains its position.

## Linker flags

Entries in `compiler_options.ldflags` are written to `LDFLAGS`. When `toolchain.linker` is set, Bosun appends `-fuse-ld=<linker>` after those entries:

```yaml
layers:
  mold-lto:
    toolchain:
      linker: mold
    compiler_options:
      ldflags:
        - -flto=thin
```

This renders:

```bash
LDFLAGS="-flto=thin -fuse-ld=mold"
```

As with the other toolchain fields, the last selected layer that defines `linker` supplies the linker value. `ldflags` entries accumulate across layers and exact duplicates are removed.

## Complete example

```yaml
layers:
  optimized-clang:
    toolchain:
      cc: clang
      cxx: clang++
      cpp: clang-cpp
      ar: llvm-ar
      nm: llvm-nm
      ranlib: llvm-ranlib
      linker: mold
    compiler_options:
      optlevel: o2
      common_flags:
        - -march=native
        - -pipe
      cflags:
        - -Wno-error=implicit-function-declaration
      cxxflags:
        - -stdlib=libc++
      ldflags:
        - -Wl,--as-needed
```

Bosun renders the layer as:

```bash
CC="clang"
CXX="clang++"
CPP="clang-cpp"
AR="llvm-ar"
NM="llvm-nm"
RANLIB="llvm-ranlib"
CFLAGS="-O2 -march=native -pipe -Wno-error=implicit-function-declaration"
CXXFLAGS="-O2 -march=native -pipe -stdlib=libc++"
FFLAGS="-O2 -march=native -pipe"
FCFLAGS="-O2 -march=native -pipe"
LDFLAGS="-Wl,--as-needed -fuse-ld=mold"
```

## Variables outside Bosun's scope

Bosun does not manage general Portage policy, build scheduling, platform identity, or language-specific settings outside the fields above. Continue configuring variables such as these through `make.conf` or the appropriate Portage configuration:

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
- `RUSTFLAGS`

This list gives common examples rather than every variable Portage supports. If a variable is absent from the 11-variable reference table, Bosun does not currently render it.

For layer inheritance, catch-all configuration, and atom selection, see the [configuration reference](https://github.com/H4RL33/bosun/blob/master/USAGE.md).
