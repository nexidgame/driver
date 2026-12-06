# patches

Everything that changes upstream Mesa lives here. `turnip_builder.sh` applies it
and builds one zip per **variant**.

## The idea in 30 seconds

1. **One pool.** Every patch sits once in this folder. No copies per variant.
2. **One folder per zip** in `variants/`. It says which patches of the pool the
   zip uses and which default settings are built in.
3. Nothing else to maintain. A new patch goes in the pool; a variant that does
   not want it lists it in `SKIP`.

```
patches/
  01-u_gralloc-....patch         the pool: applied in name order
  20-default-env.py              (.patch .diff .py .sh)
  30-tu-z-mutable.py
  ...
  variants/
    base/      variant.conf                      -> turnip-v27.0.0-devel-v1.zip
    win/       variant.conf  default_env.conf    -> ...-win.zip
    sw/        variant.conf  default_env.conf    -> ...-sw.zip
    sw-legacy/ variant.conf  default_env.conf    -> ...-sw-legacy.zip (+ 2 own patch files)
    vita/      variant.conf  default_env.conf    -> ...-vita.zip
    unified/   variant.conf  default_env.conf    -> ...-unified.zip
  glibc/       patches for the Winlator glibc build only
  zink/        patches for the Zink build only (none yet)
  disabled/    experiments kept for reference, never built
  aimapper/    helper files used by 15-wn-add-aimapper-gralloc.py
  default_env.example.conf   template for users, not read by the build
```

## The variants

| Variant | For | Patches |
|---|---|---|
| `base` | everything, plain | only `01` (gralloc UBWC fix) |
| `win` | Winlator, DXVK, VKD3D-Proton | pool minus Switch / Vita3K patches |
| `sw` | Nintendo Switch emulators (Eden etc.) | pool minus DXVK / Vita3K patches |
| `sw-legacy` | Switch, older patch set | like `sw`, with the earlier `08` and `37` and no `65` |
| `vita` | Vita3K | pool minus DXVK patches |
| `unified` | one zip for all of the above | the whole pool |

Which patch is in which zip is also printed as a table in every release.

## variant.conf

```
DESCRIPTION=Winlator / DXVK / VKD3D-Proton tuned build   # shown in the release notes
SKIP=31 33 36 37 52 53 54 70 72                          # pool patches this variant leaves out
```

- No `SKIP` and no `ONLY` means the variant uses the whole pool.
- `ONLY=01` is the opposite: use only these patches (that is how `base` stays plain).
- A patch is named by its number: `31` matches `31-tu-z-lrz-rescue.py`.
- A patch file in the variant folder with the **same name** as a pool patch
  replaces it, at the same place in the order (`sw-legacy` does this for `08` and `37`).
- A patch file with a new name (`variants/win/99-extra.py`) is applied after the pool.

## default_env.conf (per variant)

Lines `NAME=VALUE` that `20-default-env.py` builds into that zip. They are
applied when the driver loads, only if the app has not set the variable
itself, and the user's own `default_env.conf` on the phone still wins. Use it
for a different default of a flag, instead of copying the patch:

```
# variants/sw/default_env.conf
TU_SYSMEM_RELAX_WFI=false
```

The flags and their defaults (the default is written inside each patch):

| Flag | Patch | Default |
|---|---|---|
| `TU_Z_MUTABLE`, `TU_Z_TEXFAST`, `TU_Z_LODBIAS` | 30, 32 | 2, true, 45 |
| `TU_Z_LRZ_RESCUE` | 31 | true |
| `TU_Z_BGRA_SWAP`, `TU_Z_BGRA_MODE` | 33, 37 | true, 0 |
| `TU_Z_SYSMEM_ONLY`, `TU_Z_SAFE_AMBLE` | 36 | true |
| `TU_SYSMEM_RELAX_WFI` | 60 | true |
| `TU_LRZ_PRESERVE_FS_SIDEEFFECTS` | 61 | true |
| `TU_DRAW_STATE_SKIP_IDENTICAL` | 62 | false |
| `TU_IR3_SCHED_LOWER_LIVE` | 63 | true |
| `TU_SHADER_CACHE_AUTO` | 65 | false |
| `TU_SKIP_RAST_ORDER_BARRIERS`, `TU_RAST_ORDER_PRIM_MODE` | 70, 72 | true, 0 |
| `TU_LRZ_NO_STICKY_STENCIL_DISABLE` | 71 | true |
| `TU_VB_DEDUP` | 73 | true |
| `TU_OVERRIDE_UNCACHED_AS_CACHE_COHERENT` | 74 | drirc setting (automatic for DXVK / vkd3d) |
| `TU_SAMPLE_SHADING_GATE` | 75 | true |

## How a patch is applied

| Extension | How |
|---|---|
| `.patch`, `.diff` | `git apply`, falling back to `patch -p1` with fuzz |
| `.py` | `python3 <file>`, run from the Mesa source root |
| `.sh` | `bash <file>`, run from the Mesa source root |

Anything else is ignored, and so are sub folders other than `variants/`,
`glibc/` and `zink/`. To turn a patch off for everyone, move it to `disabled/`.

The build stops if a `.patch` does not apply or a script exits non-zero. If a
patch runs but changes nothing (already merged upstream, or its anchor text no
longer matches), the build goes on with a warning and the patch is shown as
not applied in the release notes.

Use a number prefix when order matters. The `.py` scripts get
`BUILD_VARIANT=<name>` in their environment. Scripts written for other
builders, such as
[WinNative-Emu/Drivers](https://github.com/WinNative-Emu/Drivers/tree/main/patches),
work if they expect to run from the Mesa root; copy helper files they load
(like `aimapper/`) next to them.

## glibc-only patches

Files in `glibc/` are applied only to the glibc (Winlator) build, after the
pool and the variant. Use it for things that make no sense on Android, such as
X11 presentation (WSI). See [glibc/STATUS.md](glibc/STATUS.md).

## Checking patches without a full build

```
PATCH_ONLY=1 bash turnip_builder.sh                        # all variants
PATCH_ONLY=1 BUILD_VARIANTS="win sw" bash turnip_builder.sh # some variants
PATCH_ONLY=1 BUILD_TARGET=glibc bash turnip_builder.sh     # includes glibc/
```

This clones Mesa and applies everything, then stops before downloading the NDK
or compiling. The *Check patches* workflow does the same on every push.
