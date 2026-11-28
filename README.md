<div align="center">

# Auto-CreateCapCut

**Tool Termux buat auto create akun CapCut — build rilis siap pakai**

![Platform](https://img.shields.io/badge/Platform-Termux-green)
![Arch](https://img.shields.io/badge/Arch-aarch64-blue)
![Python](https://img.shields.io/badge/Python-3.14-yellow)

</div>

## Fungsi

Tool ini buat **membuat akun CapCut secara otomatis dari Termux**, tanpa perlu buka aplikasinya satu-satu.

> [!NOTE]
> Akun yang dibuat adalah **akun CapCut biasa (gratis)**, bukan akun CapCut Premium. Tool ini hanya membuat akun — tidak menyediakan, membuka, atau mengaktifkan fitur Premium dalam bentuk apa pun.

Repo ini berisi **build rilis siap pakai** — bukan source code. Yang dibagikan di sini memang versi final yang tinggal dijalankan.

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

3. Install modul yang dibutuhkan (cukup sekali aja):

```
pip install requests rich faker J4UserAgent
```

4. Jalankan file-nya:

```
python RunCapcut.py
```

5. Program jalan dari situ — ikuti aja tampilan/petunjuk yang muncul di terminal.

> [!IMPORTANT]
> **Jangan jalankan dari `/sdcard`.** File `.so` tidak bisa dimuat dari shared storage — bakal error `dlopen failed: library ... is not accessible for the namespace`. Selalu taruh dan jalankan dari folder internal Termux (`~/`).

## Struktur

```
Auto-CreateCapCut/
├── RunCapcut.py   → file yang dijalankan
└── RunCapcut.so   → file program utama
```

Kedua file adalah **satu paket**: harus selalu satu folder, jangan di-rename, jangan diedit. Kalau salah satu hilang atau berubah nama, program tidak jalan.

> [!WARNING]
> File `.so` terkunci ke arsitektur dan versi Python persis saat dibuat: **aarch64 + Python 3.14**. Tidak bisa jalan di Python versi lain atau di perangkat x86_64.

## Modul yang Dipakai

Script ini jalan pakai modul-modul ini:

| Modul | Fungsi |
| --- | --- |
| `requests` | Kirim request HTTP |
| `rich` | Tampilan terminal (panel, warna, progress) |
| `socket` | Koneksi jaringan (bawaan Python) |
| `J4UserAgent` | Generate User-Agent acak |
| `faker` | Generate data acak buat bahan akun |

Selain `socket` yang udah bawaan Python, sisanya diinstall lewat pip — perintahnya ada di Cara Pemakaian.

## Catatan

- Kalau muncul error soal versi Python / arsitektur, berarti Python di Termux kamu beda dari 3.14 — samakan dulu versinya.

## Author

**RyotaXD**

- GitHub: [github.com/RyotaXD](https://github.com/RyotaXD)
- WhatsApp: [wa.me/62895428421402](https://wa.me/62895428421402)
- Facebook: Page **Dunia Cyber Security**
