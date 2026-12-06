# Mesa Turnip for Adreno 710 / 720 / 722 / 810

🇮🇩 **[Baca dalam Bahasa Indonesia (panduan lengkap) ↓](#-bahasa-indonesia)**

Custom Turnip (Mesa Freedreno Vulkan driver) builds for Android, tuned for the
Adreno GPUs that upstream Mesa does not list as supported, while keeping
broad compatibility with Adreno 6xx, 7xx and 8xx. Made for emulators and
driver-swap launchers (Eden and other Switch emulators, Winlator, Vita3K).

| Adreno GPU | Snapdragon chipsets |
|---|---|
| **710** | 7s Gen 2, 6 Gen 1, 6 Gen 3, 6s Gen 4 |
| **720** | 7 Gen 3 |
| **722** | 7 Gen 4 |
| **810** | 7s Gen 3, 6 Gen 4, 7s Gen 4 |

The driver targets the GPU, not a phone, so it works on every chipset above.
CPU speed, and therefore real framerate, still differs per device.

<p align="center">
  <img src="eden-emulator.jpg" width="48%" />
  <img src="winlator-ludashi.png" width="48%" />
</p>

## Which zip do I download?

Every release has the same set of zips. Pick the one for your emulator.
Names are `turnip-v<Mesa version>-v<build number>[-<variant>]`; the release
title and tag are the same name without the variant (for example
`turnip-v27.0.0-devel-v1`):

| File | Use it for |
|---|---|
| `turnip-v27.0.0-devel-v1.zip` | Standard build: upstream Mesa plus one gralloc fix. Safe fallback. |
| `turnip-v27.0.0-devel-v1-win.zip` | Winlator and other x86 emulation (DXVK, VKD3D-Proton) |
| `turnip-v27.0.0-devel-v1-sw.zip` | Nintendo Switch emulators (Eden etc.) |
| `turnip-v27.0.0-devel-v1-sw-legacy.zip` | Older Switch patch set, if `sw` misbehaves in a game |
| `turnip-v27.0.0-devel-v1-vita.zip` | Vita3K |
| `turnip-v27.0.0-devel-v1-unified.zip` | Everything in one build, if you use several emulators |
| `*-glibc.tzst` | Experimental, Winlator glibc rootfs (only on request, see below) |

[Releases](https://github.com/Vauzi-17/710/releases). The release notes have a
table showing which patch is in which zip.

## Using it

- Use **sysmem** mode for stability: set `TU_DEBUG=sysmem` in the emulator.
  GMEM mode is more prone to artifacts on these GPUs.
- Optional settings can be changed without rebuilding: copy
  [`patches/default_env.example.conf`](patches/default_env.example.conf) to
  `/sdcard/Android/data/<package_name>/files/default_env.conf`, uncomment a
  line and edit it. The driver writes what it loaded to `turnip_env.log` in the
  same folder.
- Read the release notes before reporting a bug. Do not report issues to Mesa
  upstream: these are experimental builds.

## How this repository works

There is **one branch (`main`)**. Everything is in `patches/`:

```
patches/*.py|*.patch      the patch pool (each patch exists once)
patches/variants/<name>/  one folder per zip: which patches it uses, which defaults
patches/glibc/            extra patches for the Winlator glibc build
patches/disabled/         parked experiments, never built
```

A variant is two tiny files. For example `patches/variants/win/variant.conf`:

```
DESCRIPTION=Winlator / DXVK / VKD3D-Proton tuned build
SKIP=31 33 36 37 52 53 54 70 72
```

To add a variant, copy a folder in `patches/variants/`. To add a patch, drop it
in `patches/`. Details: [patches/README.md](patches/README.md).

## Building

Builds use upstream Mesa `main` ([gitlab.freedesktop.org/mesa/mesa](https://gitlab.freedesktop.org/mesa/mesa))
plus `patches/`.

- **GitHub Actions**: run *Build "turnip"*.
  - `version` is the build number (1, 2, 3 …). Leave it empty for automatic:
    `v1` for a new Mesa version, otherwise the next free number. The Mesa
    version part is read from Mesa itself.
  - `variants`: `all` (default) builds every zip; or give a list such as `base win`.
  - `glibc` also builds the glibc `.tzst` from the variant in `glibc_variant`
    (default `win`). Download the `turnip-glibc` artifact and extract it into
    the Winlator rootfs. Status: [patches/glibc/STATUS.md](patches/glibc/STATUS.md).
  - `zink` also builds Zink (OpenGL on Vulkan) for MojoLauncher, as an artifact.
  - `release` off = build and keep the files as workflow artifacts only.
- **Weekly build**: the same workflow runs every Sunday at 00:00 UTC and
  releases all Android zips. It is skipped when neither Mesa `main` nor this
  repo changed since the previous release.
- **Patch check**: every push that touches `patches/` runs *Check patches*,
  which applies all variants to current Mesa `main` without compiling.
- **Locally**:

  ```bash
  bash turnip_builder.sh                                          # all variants, build number 1
  BUILD_REVISION=2 BUILD_VARIANTS="win" bash turnip_builder.sh    # one variant, build number 2
  BUILD_TARGET=glibc BUILD_VARIANTS=win bash turnip_builder.sh    # arm64 Linux only
  PATCH_ONLY=1 bash turnip_builder.sh                             # apply patches only
  ```

  Output goes to `out/`.

For a longer "Changes" section in a release, put the text in
`release_notes/<release name>.md` (for example
`release_notes/turnip-v27.0.0-devel-v1.md`) before running the workflow.

## AI assistance and experimental notice

Parts of the patches and scripts in this repository were written or refactored
with the help of Large Language Models. They were checked with hardware tests
and driver traces, but they stay experimental and can cause errors or
instability in games that were not tested.

## Support

Questions or issues: **[t.me/vauzi_17](https://t.me/vauzi_17)**

## Credits

Thanks to **whitebelyash**, **Leb-Sun**, **Max Jividen**, **Alex Sanz**,
**Dhruv Mark Collins**, **Hugo223**, **StevenMX** and **BrunoSX** for their
patches, research and contributions.

- [whitebelyash](https://github.com/whitebelyash/mesa-tu8): original A8XX Mesa patchset (gen8 branch) this work builds on
- [Mesa Project](https://gitlab.freedesktop.org/mesa/mesa): upstream Turnip / Freedreno Vulkan driver

---

# 🇮🇩 Bahasa Indonesia

## Apa ini?

Driver grafis **Turnip** (driver Vulkan Mesa untuk GPU Adreno) versi modifikasi
untuk Android. Dipakai di emulator seperti **Eden** (Switch), **Winlator** (game
PC) dan **Vita3K**, supaya game lebih lancar dan sedikit glitch di GPU:

| GPU Adreno | Chipset Snapdragon |
|---|---|
| **710** | 7s Gen 2, 6 Gen 1, 6 Gen 3, 6s Gen 4 |
| **720** | 7 Gen 3 |
| **722** | 7 Gen 4 |
| **810** | 7s Gen 3, 6 Gen 4, 7s Gen 4 |

Driver ini dibuat untuk GPU-nya, bukan untuk HP tertentu. Kecepatan akhir tetap
tergantung kekuatan HP kamu.

## 1. Pilih file zip yang sesuai

Download dari halaman [Releases](https://github.com/Vauzi-17/710/releases).
Ada beberapa file, pilih **satu** sesuai emulator yang kamu pakai:

| File | Pakai untuk |
|---|---|
| `turnip-v27.0.0-devel-v1.zip` | **Standar.** Paling aman, cocok kalau ragu atau varian lain bermasalah |
| `turnip-v27.0.0-devel-v1-win.zip` | **Winlator** dan emulasi PC lain (DXVK, VKD3D-Proton) |
| `turnip-v27.0.0-devel-v1-sw.zip` | **Emulator Switch** (Eden dan sejenisnya) |
| `turnip-v27.0.0-devel-v1-sw-legacy.zip` | Switch, paket patch yang lebih lama. Coba ini kalau `sw` bermasalah di suatu game |
| `turnip-v27.0.0-devel-v1-vita.zip` | **Vita3K** |
| `turnip-v27.0.0-devel-v1-unified.zip` | Semua patch dalam satu zip, kalau kamu memakai beberapa emulator |
| `*-glibc.tzst` | Eksperimental, khusus rootfs glibc Winlator (hanya ada kalau dibuild khusus) |

Arti namanya: `turnip-v27.0.0-devel-v1` = versi Mesa `27.0.0-devel`, build ke-`v1`.
Setiap Mesa baru mulai lagi dari `v1`, lalu naik `v2`, `v3` dan seterusnya.
Judul rilis dan tag-nya memakai nama yang sama (tanpa akhiran varian).
Ambil rilis terbaru.

Tidak yakin? Mulai dari file **standar**, lalu coba varian yang cocok dengan emulatormu.

## 2. Cara memasang

Jangan di-extract. Zip dipakai apa adanya.

1. Download zip ke HP.
2. Buka emulator, masuk ke pengaturan **driver GPU / Graphics driver**
   (nama menunya berbeda tiap emulator, biasanya di *Settings → Graphics* atau
   *Container → Graphics Driver*).
3. Pilih **Install / Import driver** lalu pilih file zip tadi.
4. Pilih driver yang baru dipasang, lalu **restart emulator** dan jalankan game.

Syarat: emulatornya harus mendukung driver kustom (format AdrenoTools), dan GPU
HP kamu Adreno 6xx, 7xx atau 8xx.

Untuk file `*-glibc.tzst` (eksperimental): extract ke rootfs Winlator sesuai
petunjuk di [patches/glibc/STATUS.md](patches/glibc/STATUS.md).

## 3. Tips agar stabil

- Pakai mode **sysmem**: di pengaturan emulator isi variabel lingkungan
  `TU_DEBUG=sysmem`. Mode GMEM lebih sering membuat gambar rusak di GPU ini.
- Kalau game bermasalah (gambar rusak, hitam, crash), coba **ganti varian**:
  `sw` → `sw-legacy`, atau pakai versi **standar**.
- Jangan lapor bug ke Mesa resmi. Ini build eksperimental, lapor ke
  [t.me/vauzi_17](https://t.me/vauzi_17) dan sertakan nama emulator, game,
  tipe HP, varian zip dan versinya.

## 4. Mengubah pengaturan (opsional)

Ada pengaturan yang bisa diubah **tanpa build ulang**:

1. Salin [`patches/default_env.example.conf`](patches/default_env.example.conf)
   (juga ada di setiap rilis sebagai `default_env.conf`).
2. Taruh di `/sdcard/Android/data/<nama_paket_emulator>/files/default_env.conf`
   atau `/sdcard/default_env.conf`.
3. Hapus tanda `#` di depan baris yang mau dipakai, lalu ubah nilainya, contoh:

   ```
   TU_SYSMEM_RELAX_WFI=false
   ```

4. Jalankan game. Driver menulis apa yang dibacanya ke `turnip_env.log` di
   folder yang sama, jadi kamu bisa mengecek apakah pengaturannya terpakai.

Tidak perlu membuat file ini kalau game sudah jalan baik.

## 5. Untuk yang mau build sendiri

Repo ini hanya punya **satu branch (`main`)**. Isinya:

```
patches/*.py, *.patch      semua patch, masing-masing satu kali
patches/variants/<nama>/   satu folder = satu zip (varian)
patches/glibc/             patch khusus build glibc
patches/disabled/          percobaan yang dimatikan, tidak ikut build
```

Satu varian = dua file kecil. Contoh `patches/variants/win/variant.conf`:

```
DESCRIPTION=Winlator / DXVK / VKD3D-Proton tuned build
SKIP=31 33 36 37 52 53 54 70 72
```

- `SKIP=` : nomor patch yang **tidak** dipakai varian ini.
- `ONLY=` : kebalikannya, hanya patch ini yang dipakai (varian `base` memakai `ONLY=01`).
- `default_env.conf` di folder yang sama: nilai bawaan yang ditanam ke zip.

**Build lewat GitHub Actions** (paling mudah):

1. Buka tab **Actions** → **Build "turnip"** → **Run workflow**.
2. `version` isi nomor build (1, 2, 3 …), atau kosongkan agar otomatis:
   `v1` untuk versi Mesa baru, selain itu nomor berikutnya.
3. `variants`: `all` untuk semua zip, atau tulis sebagian saja, misalnya `base win`.
4. Centang `glibc` kalau perlu `.tzst` (varian diatur di `glibc_variant`, bawaannya `win`).
5. Centang `release` supaya hasilnya langsung dirilis. Kalau tidak, hasil hanya
   jadi artifact.

Build otomatis juga jalan tiap **Minggu 00:00 UTC**, dan dilewati kalau Mesa
maupun repo ini tidak berubah sejak rilis terakhir.

**Build di komputer sendiri:**

```bash
bash turnip_builder.sh                                         # semua varian, build v1
BUILD_REVISION=2 BUILD_VARIANTS="win" bash turnip_builder.sh   # satu varian, build v2
PATCH_ONLY=1 bash turnip_builder.sh                            # hanya cek patch
```

Hasil ada di folder `out/`.

**Menambah patch:** taruh file `.patch` atau `.py` di `patches/` dengan awalan
nomor (urutan penerapan mengikuti nama). Varian yang tidak mau memakainya tinggal
menulis nomornya di `SKIP`.

**Menambah varian:** salin satu folder di `patches/variants/`, ganti namanya,
lalu edit `variant.conf`. Zip-nya otomatis ikut dibuild dengan nama
`turnip-v…-v1-<nama>.zip`.

Penjelasan lengkap: [patches/README.md](patches/README.md).

## Catatan

Sebagian patch dan skrip ditulis atau dirapikan dengan bantuan AI (LLM). Sudah
dicek dengan tes di perangkat dan trace driver, tetapi tetap **eksperimental**
dan bisa menimbulkan error atau ketidakstabilan di game yang belum diuji.
