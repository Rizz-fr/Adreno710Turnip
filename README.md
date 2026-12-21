# Turnip 710 / 720 / 722 (Vauzi base, modified)

Mesa Turnip (Freedreno Vulkan) driver for **Adreno 710, 720, and 722** Android GPUs, based on the **710 720 & 722** driver by **Vauzi-17** (fork of [Vauzi-17/710](https://github.com/Vauzi-17/710)), modified by **Propeler2204** with **Claude AI**.

> **Ringkasan (Bahasa Indonesia):** Driver ini dibuat dari driver Vauzi-17 dan dimodifikasi oleh Propeler2204 bersama Claude AI. Yang sudah diuji hanya di Poco X6 5G (Adreno 710) dengan Peanuts Native (Stray, Luigi's Mansion) dan GTA 5 port Xhyn. Belum diuji di GameHub, Winlator, atau GPU lain.

## Release yang diuji: `safe` (branch `sw-safe`)

| | |
|---|---|
| Mesa | commit `2cb8e8d37358242a068e7449ced9058890141538` (Mesa 27.0.0-devel) |
| Vulkan | 1.4.370 |
| Target GPU | Adreno 710 (diuji). 720 dan 722 dibangun, tetapi belum diuji |
| Diuji di | Xiaomi/POCO X6 5G (garnet), Snapdragon 7s Gen 2 |
| Diuji dengan | Stray dan Luigi's Mansion (Peanuts Native), GTA 5 port Xhyn |
| Belum diuji | GameHub, Winlator, emulator lain, perangkat lain |

**Peringatan**

- Varian ini memaksa GPU ke clock tinggi. Patch 17 memakai mode `p2` (governor KGSL dimatikan, turbo dipaksa). Konsumsi daya dan suhu bisa naik. Pantau suhu saat pertama kali memakai driver ini.
- Belum ada penyebab tunggal yang terbukti untuk semua gejala. Driver ini dinilai dari hasil pengujian di perangkat di atas, bukan dari analisis kode saja.
- Jika sebuah game crash, catat nama game, menit saat crash, dan isi log Peanuts Native.

## Isi patch (`sw-safe`)

- **Aktif:** UBWC/gralloc (01, 14–16), perf variant `p2` (17), default env (20), Z/LRZ/BGRA (30–33, 37), sysmem-only rendering (36), tuning per GPU (40, 50, 56), shader cache otomatis dimatikan (65).
- **Nonaktif:** optimasi sinkronisasi dan state (60–63), patch khusus A8XX (06–09, 11–12, 18–19, 48, 51–54). Patch A8XX tidak dipakai di Adreno 710. Patch sinkronisasi dimatikan karena menjadi tersangka utama crash, tetapi tidak dibuktikan secara terpisah.

Setiap patch memiliki header yang menyebut sumbernya. Patch `From: Vauzi-17` berasal dari driver dasar.

## Pasang

1. Unduh zip dari halaman **Releases**.
2. Ekstrak ke folder driver emulator. Untuk Peanuts Native, letakkan di `files/gpu_drivers/<nama_folder>` lalu pilih di launcher.
3. Opsional: buat `default_env.conf` di `/sdcard/Android/data/<package>/files/` untuk mengubah variabel `TU_*`. Berkas contoh ikut dalam release.

## Build

```bash
MESA_REF=2cb8e8d37358242a068e7449ced9058890141538 BUILD_VERSION=4.9 bash turnip_builder.sh
```

Di GitHub Actions, jalankan workflow *Build & Release (All Branches)* dengan `mesa_ref` yang sama dan `extra_branches` diisi `sw-safe:safe`.

## Cabang

| Cabang | Isi | Status |
|---|---|---|
| `main` | builder dengan patch 01 saja | universal, belum diuji |
| `sw-2` | patch sw dari Vauzi, dengan patch A8XX dimatikan | crash saat diuji |
| `sw-safe` | `sw-2` dengan patch sinkronisasi dimatikan | **release yang diuji** |

## Kredit

- **Vauzi-17**: driver dasar 710 720 & 722 ([Vauzi-17/710](https://github.com/Vauzi-17/710)) dan patch yang ditandai `From: Vauzi-17`.
- **Propeler2204 + Claude AI**: modifikasi, pengaturan Mesa, workflow, dan README.
- **MaxsTechReview (Max Jividen)**: patch A8XX 06 dan 09 (saat ini nonaktif untuk Adreno 710).
- **whitebelyash**, **Leb-Sun**, **Alex Sanz**, **Dhruv Mark Collins**, **Hugo223**, **StevenMX**: patch, riset, dan kontribusi dari driver dasar.
- **Mesa project**: sumber Turnip (lisensi MIT).

## Laporan dan diskusi
Laporan bug dan diskusi lewat Telegram: https://t.me/AdrenoTurnipDriver_Rizz_FR (DM dipersilakan).
Sertakan nama game, perangkat, menit saat crash, dan log Peanuts Native jika ada.

## Lisensi

Repositori ini memakai GPL-3.0. Mesa tetap di bawah lisensi MIT dari proyek Mesa.

## Catatan AI

Sebagian patch dan skrip di repositori ini dibuat atau direvisi dengan bantuan model bahasa (LLM). Hasilnya diuji di perangkat, tetapi tetap eksperimental dan dapat menyebabkan error atau ketidakstabilan di game yang belum diuji.
