<div align="center">

# Auto-CreateCapCut

**Tool Termux buat auto create akun CapCut — build rilis terproteksi (native .so)**

![Platform](https://img.shields.io/badge/Platform-Termux-green)
![Arch](https://img.shields.io/badge/Arch-aarch64-blue)
![Python](https://img.shields.io/badge/Python-3.14-yellow)
![Build](https://img.shields.io/badge/Build-Protected-red)

</div>

## Fungsi

Tool ini buat **membuat akun CapCut secara otomatis dari Termux**, tanpa perlu buka aplikasinya satu-satu.

Repo ini berisi **build rilis yang sudah diproteksi** — bukan source code. Program utamanya sudah dikompilasi jadi file native `.so` dan isinya terenkripsi di dalam file itu, jadi yang dibagikan di sini memang versi siap pakai, bukan versi yang bisa diedit.

## Cara Pemakaian

**Syarat:**

- Android dengan **Termux**
- **Python 3.14** di Termux (cek pakai `python --version`)

**Langkah:**

1. Download kedua file dari repo ini (`RunCapcut.so` dan `RunCapcut.py`), atau clone repo ini.
2. Taruh **kedua file di home Termux** (`~/`):

```
mv RunCapcut.so RunCapcut.py ~
cd ~
```

3. Jalankan launcher-nya:

```
python RunCapcut.py
```

4. Program jalan dari situ — ikuti aja tampilan/petunjuk yang muncul di terminal.

> [!IMPORTANT]
> **Jangan jalankan dari `/sdcard`.** File `.so` tidak bisa dimuat dari shared storage — bakal error `dlopen failed: library ... is not accessible for the namespace`. Selalu taruh dan jalankan dari folder internal Termux (`~/`).

## Struktur

```
Auto-CreateCapCut/
├── RunCapcut.py   → launcher, file yang dijalankan
└── RunCapcut.so   → program utama (loader native + payload terenkripsi)
```

Alur jalannya:

1. `python RunCapcut.py` — launcher manggil modul native `RunCapcut`.
2. File `.so` itu modul ekstensi Python (entry point `PyInit_RunCapcut`) yang isinya loader native.
3. Loader mendekripsi payload di memori, lalu fungsi utama program jalan.

Kedua file adalah **satu paket**: harus selalu satu folder, jangan di-rename, jangan diedit. Kalau salah satu hilang atau berubah nama, program tidak jalan.

## Modul & Library

**Di level launcher (yang kelihatan):**

- `sys` — modul bawaan Python, dipakai launcher.
- `RunCapcut` — modul native dari `RunCapcut.so`. Launcher tidak butuh install pip apa pun.

**Library native yang dipakai file `.so`:**

- `libpython3.14.so` — runtime Python 3.14.
- `libandroid-support.so` dan `libc.so` — runtime bawaan Termux/Android.

Program utama di dalam `.so` sudah terkompilasi penuh; daftar modul internalnya tidak dibuka di build rilis.

> [!WARNING]
> File `.so` terkunci ke arsitektur dan versi Python persis saat dibuat: **aarch64 + Python 3.14**. Tidak bisa jalan di Python versi lain atau perangkat x86_64 — harus build ulang dari sumbernya.

## Catatan

- Build ini diproteksi pakai **source2-obfuscator** mode `.so --bungkus-so`.
- Kalau muncul error soal versi Python / arsitektur, berarti Python di Termux kamu beda dari 3.14 — samakan dulu versinya.

## Author

**RyotaXD**

- GitHub: [github.com/RyotaXD](https://github.com/RyotaXD)
- WhatsApp: [wa.me/6283862743192](https://wa.me/6283862743192)
- Facebook: Page **Dunia Cyber Security**
