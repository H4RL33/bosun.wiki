# Safe migration from existing Portage configuration

This guide introduces Bosun without deleting or rewriting your existing Portage configuration. You can evaluate one package first, stop using Bosun at any point, and return immediately to the configuration you had before.

Bosun writes only these Portage paths:

- `/etc/portage/env/bosun/` — generated environment files.
- `/etc/portage/package.env/90-bosun.conf` — mappings from package atoms to those files.

Your source configuration lives in `/etc/bosun/layers.yaml` and `/etc/bosun/atoms.yaml`. Bosun does not edit `make.conf`, existing files under `package.env`, or environment files outside its own directory.

## 1. Inventory and back up the current configuration

Become root and take a permission-preserving archive before changing anything:

```bash
install -d -m 0700 /root/bosun-migration
tar --acls --xattrs --numeric-owner \
  -C / -cpf /root/bosun-migration/etc-portage-before-bosun.tar \
  etc/portage
```

Record the compiler settings that are currently defined globally or through per-package environment files:

```bash
grep -RHE '^(CC|CXX|CPP|AR|NM|RANLIB|CFLAGS|CXXFLAGS|FFLAGS|FCFLAGS|LDFLAGS)=' \
  /etc/portage/make.conf /etc/portage/env 2>/dev/null \
  | tee /root/bosun-migration/compiler-settings.txt

find /etc/portage/package.env -maxdepth 1 -type f -print -exec sed -n '1,200p' {} \; \
  > /root/bosun-migration/package-env-mappings.txt 2>/dev/null
```

Keep the archive until you have completed several normal upgrades with Bosun. Do not remove compiler settings from `make.conf` or alter existing `package.env` files during the first migration pass.

## 2. Start with one low-risk package

Install Bosun, then create `/etc/bosun/layers.yaml` and `/etc/bosun/atoms.yaml`. Translate only settings you already use; migration is a poor time to introduce a new compiler, linker, optimization level, or LTO policy.

Bosun's installed conservative baseline is GCC with `-O2 -march=native -pipe`:

```yaml
layers:
  gcc-defaults:
    toolchain:
      cc: gcc
      cxx: g++
      cpp: cpp
      ar: gcc-ar
      nm: gcc-nm
      ranlib: gcc-ranlib
    compiler_options:
      optlevel: o2
      common_flags:
        add: [-march=native, -pipe]
```

Begin without a `"*/*"` catch-all. This limits Bosun to the atoms explicitly listed in `atoms.yaml`:

```yaml
atoms:
  app-misc/hello:
    layers:
      add: [gcc-defaults]
```

Choose an installed, non-critical package for the first atom. Once the generated settings have been verified, add packages in small groups. Add a `"*/*"` catch-all only after you are comfortable applying a baseline to every package.

See the [configuration reference](https://github.com/H4RL33/bosun/blob/master/USAGE.md) for the full layer schema.

## 3. Preview every generated file

Run a verbose dry run first. A dry run does not create or change files:

```bash
bosun dispatch --dry-run --verbose \
  | tee /root/bosun-migration/bosun-dry-run.txt
```

Compare the output with the inventory from step 1. Check every configured compiler executable and every flag. Treat tag-conflict warnings as review prompts; do not dispatch until each overlap is intentional.

Also inspect existing `package.env` mappings for the pilot atom. Multiple mappings can apply to the same package, and their effective order matters when they set the same variable. Keep the first pilot simple enough that you can explain which file supplies each value.

## 4. Activate Bosun without removing the old configuration

When the dry-run output is correct, write Bosun's isolated files:

```bash
bosun dispatch --verbose
```

Review exactly what was created:

```bash
find /etc/portage/env/bosun -maxdepth 1 -type f -print -exec sed -n '1,200p' {} \;
sed -n '1,200p' /etc/portage/package.env/90-bosun.conf
```

Confirm the package manager's effective settings before rebuilding the pilot package:

```bash
emerge --info app-misc/hello
emerge --pretend --verbose app-misc/hello
```

Replace `app-misc/hello` with your pilot atom. Review the reported compiler and flag values. Rebuild only that package first, inspect its build log, and confirm it behaves normally before expanding the atom list.

The original configuration remains in place throughout this process. Bosun's generated per-package environment takes authority for the variables it sets; unrelated Portage settings remain under their existing management.

## 5. Make changes incrementally

For each change to `layers.yaml` or `atoms.yaml`:

1. Run `bosun dispatch --dry-run --verbose`.
2. Review changed layer order, warnings, toolchain values, and flags.
3. Run `bosun dispatch --verbose` only after the preview is correct.
4. Verify affected packages with `emerge --info` and a pretend operation before rebuilding.

Removing an atom from `atoms.yaml` removes it from `90-bosun.conf` on the next dispatch, so Portage stops referencing that generated file. Bosun currently does not delete the old file under `/etc/portage/env/bosun/`; remove known-stale files manually only after confirming they are absent from `90-bosun.conf`.

### Exempting one atom from a catch-all layer

After adopting a catch-all, a package can remove a failing baseline root before
Bosun expands inheritance. For example, this keeps `gcc-defaults` for the
catch-all but removes it for `app-misc/hello`:

```yaml
atoms:
  "*/*":
    layers:
      add: [gcc-defaults]

  app-misc/hello:
    layers:
      remove: [gcc-defaults]
```

Add a replacement root in the same mapping when the package needs one. Bosun
always performs `remove` before `add`; it matches names exactly and
deduplicates the result. Removing a root does not block it from returning
through a replacement root's `inherits` chain, so review that chain before
rebuilding the atom.

## 6. Disable or remove Bosun safely

Disable Bosun by removing only the index that points Portage at its generated files:

```bash
rm -f /etc/portage/package.env/90-bosun.conf
```

At this point the files under `/etc/portage/env/bosun/` are no longer referenced by Bosun's index. Confirm your previous settings are effective again:

```bash
emerge --info app-misc/hello
emerge --pretend --verbose app-misc/hello
```

After verification, remove Bosun's generated files and uninstall the package:

```bash
rm -rf --one-file-system /etc/portage/env/bosun
emerge --unmerge app-portage/bosun
```

You may retain `/etc/bosun/` for later use or move it into the protected backup directory:

```bash
mv /etc/bosun /root/bosun-migration/bosun-config
```

These steps do not touch the pre-existing `make.conf`, `package.env`, or environment files. If those original files were left in place as recommended, disabling Bosun restores their authority without restoring the archive.

## Emergency rollback

If a configuration problem appears, remove `/etc/portage/package.env/90-bosun.conf` first. That single action disconnects Bosun's generated files from Portage. Verify the effective settings before attempting another build.

The archive from step 1 is a last-resort copy of the original tree. Inspect it before restoring individual files; do not extract the entire archive over a live `/etc/portage` tree unless you have separately reviewed every change made since the backup.
