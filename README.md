# KY-Mod Catalog Data

Repositori metadata resmi dan aset cover art untuk aplikasi desktop **KY-Mod Catalog** (Milkyponi).

## Struktur
- `catalog.json` — Indeks master 11 mod lokalisasi Bahasa Indonesia resmi lengkap dengan URL GitHub Releases, ukuran byte, dan hash SHA-256 terverifikasi.
- `covers/*.webp` — Cover art terstandarisasi `460×215` WebP untuk setiap entri katalog.

## Aturan Integritas
- Setiap entri wajib memiliki `archiveSha256` (64 karakter hex) yang cocok dengan paket `.zip` di GitHub Releases resmi `Milkyponi/*`.
- Validasi lokal sebelum push menggunakan `ky-catalog-cli validate-catalog catalog.json` dan `ky-catalog-cli verify-urls catalog.json`.
