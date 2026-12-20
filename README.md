# PROJEK-ALPRO-KEL-12-2025

Program **CLI Antrian Makanan Cepat Saji** dalam bahasa **C**, dibuat untuk tugas kelompok 12 mata kuliah Algoritma & Pemrograman (2025).

## Features

- Tambah reservasi/antrian pelanggan (`addReservation`) dengan `struct Reservation` (maksimal `MAX_RESERVATIONS = 100`).
- Penomoran antrian otomatis (`next_antrian_number`).
- Pilihan menu makanan:
  1. Mie Ayam
  2. Mie Yamin
  3. Mie Baso
  4. Baso Urat
- Tampilkan daftar antrian & pesanan saat ini (`viewReservations`).

## Tech Stack

- Bahasa **C** (`<stdio.h>`, `<string.h>`)
- Compiler: GCC / Clang / MinGW

## How to Compile & Run

Kode sumber C saat ini tersimpan di dalam file `CAhya kel 12 alpro 2025.txt`. Untuk mengompilasinya:

1. Salin kode ke file berekstensi `.c` (misalnya `antrian.c`):
   ```bash
   # Windows PowerShell
   Copy-Item "CAhya kel 12 alpro 2025.txt" antrian.c

   # Linux / macOS / Git Bash
   cp "CAhya kel 12 alpro 2025.txt" antrian.c
   ```
2. Compile dengan GCC:
   ```bash
   gcc antrian.c -o antrian
   ```
3. Jalankan program:
   ```bash
   # Windows
   .\antrian.exe

   # Linux / macOS
   ./antrian
   ```

## Project Structure

```text
PROJEK-ALPRO-KEL-12-2025/
├── CAhya kel 12 alpro 2025.txt   # Kode sumber C program antrian
└── README.md
```

## Screenshots / Sample Output

<!-- TODO: tambahkan screenshot atau contoh output terminal saat program dijalankan -->
_TODO: screenshot/contoh output belum ditambahkan._

## Status & Notes

- Status: arsip tugas kelompok Algoritma & Pemrograman 2025.
- **Catatan kode yang ditemukan:** di `viewReservations()`, `case 4:` (Baso Urat) belum memiliki `break;` sehingga ikut mengeksekusi cabang `default:`.
- File kode asli `CAhya kel 12 alpro 2025.txt` dipertahankan agar tidak mengubah riwayat tugas kelompok.
