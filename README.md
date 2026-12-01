# Turnip NEX (Adreno 710) — build main / sw / win

Repo ini membuild driver Vulkan **Turnip** (Mesa) untuk Adreno 710 dalam **tiga varian** sekaligus
dari satu branch. Patch dan skrip build berasal dari
[Vauzi-17/710](https://github.com/Vauzi-17/710) (GPL-3.0), digabung dari branch `main`, `sw`, dan `win`.

| Varian | File hasil | Isi patch | Untuk |
|---|---|---|---|
| **main** (base) | `turnip_nex_v1.zip` | `patches/` (hanya patch 01) | Umum |
| **sw** | `turnip_nex_v1_sw.zip` | base + `patches/variants/sw/` | Emulator Switch (Yuzu/Eden) |
| **win** | `turnip_nex_v1_win.zip` | base + `patches/variants/win/` | Winlator |

Urutan penerapan sama dengan branch aslinya: patch 01 dulu, lalu patch varian berurutan nomor.

## Cara build

1. Upload seluruh isi repo ini ke GitHub (repo Public).
2. **Settings → Actions → General → Workflow permissions → Read and write**.
3. **Actions → Build "turnip" → Run workflow**:
   - `version`: boleh kosong (rilis pertama otomatis `1.0`)
   - `mesa_ref`: `main` (atau tag/commit Mesa)
   - `variants`: `all` (main + sw + win), atau `sw`, `win`, `base`, `sw win`
   - `glibc` dan `zink`: biarkan tidak dicentang
   - `release`: dicentang
4. Ambil zip dari tab **Releases** (atau **Artifacts**). Jangan diekstrak; pasang lewat menu
   GPU Driver di emulator.
   Nama file: `turnip_nex_v1.zip`, `turnip_nex_v1_sw.zip`, `turnip_nex_v1_win.zip`,
   dan `..._glibc.tzst` untuk Winlator glibc (versi 1.0 jadi `v1`, 1.1 jadi `v1_1`).

## Patch yang tidak cocok

Patch yang tidak cocok dengan Mesa yang dipilih **dilewati** dan kodenya dikembalikan seperti
sebelum patch itu, jadi build tidak berhenti. Daftar yang dilewati ada di log langkah build
(`does not apply ... skipped`) dan di `out/patches-skipped.txt`. Untuk perilaku lama (berhenti di
patch pertama yang gagal), set `STRICT_PATCHES=1`.

Catatan: driver tetap butuh Mesa yang sudah mendukung Adreno 7xx (Mesa 23.2.1 tidak).
`40-fd710-blob.py` hanya menyetel entri A710 yang sudah ada di Mesa.

## default_env.conf

Pengaturan opsional tanpa build ulang. Taruh di
`/sdcard/Android/data/<package_emulator>/files/default_env.conf`
(contoh isi dan variabelnya ada di `patches/variants/sw/default_env.conf`).
Untuk Switch, `TU_DEBUG=sysmem` disarankan.

## Menambah / mengubah varian

Setiap folder di `patches/variants/<nama>/` adalah satu varian. Patch `.py`/`.patch` di dalamnya
diterapkan setelah patch di `patches/`. Beri akhiran `.off` pada sebuah patch untuk menonaktifkannya.
Skrip `15-` dan `20-` membaca `aimapper/` dan `default_env.conf` di folder yang sama dengannya.

Build ini eksperimental dan tidak didukung oleh Mesa upstream.
