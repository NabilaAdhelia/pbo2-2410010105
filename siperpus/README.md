# SiPerpus

**Nama:** Nabila Adhelia  
**NPM:** 2410010105

SiPerpus (Sistem Informasi Perpustakaan) adalah aplikasi desktop untuk mencatat data buku, anggota, peminjaman, dan laporan perpustakaan. Proyek latihan mata kuliah Pemrograman Berbasis Objek 2, UNISKA Banjarmasin.

## Fitur

- Login petugas dengan kata sandi yang disimpan sebagai hash, dibatasi 3 kali percobaan.
- Tambah, ubah, hapus, dan cari data buku serta anggota.
- Peminjaman dengan pemeriksaan stok dan batas 3 buku per anggota, jatuh tempo 7 hari.
- Pengembalian dengan denda Rp1.000 per hari keterlambatan.
- Laporan peminjaman per rentang tanggal dan status, rekap per buku, ekspor CSV, dan cetak.

## Prasyarat

| Perangkat | Versi |
|---|---|
| JDK | 21 atau lebih baru |
| Apache NetBeans dengan Maven | Versi terbaru |
| MySQL | MySQL 8 (Laragon) |

## Instalasi

1. Clone repository ini, lalu buka folder `siperpus` di Apache NetBeans.
2. Jalankan MySQL, lalu jalankan skrip `database/pbo2_perpustakaan.sql` melalui HeidiSQL.
3. Salin `config.example.properties` menjadi `config.properties`, lalu isi alamat, user, dan kata sandi MySQL Anda.
4. Jalankan proyek dengan Run Project (F6), lalu masuk dengan salah satu akun contoh.

| Username | Kata sandi |
|---|---|
| admin | admin123 |
| petugas | petugas123 |

Akun contoh hanya untuk latihan.

## Membuat File JAR

1. Klik kanan proyek lalu pilih Clean and Build.
2. File `target/siperpus.jar` berisi aplikasi beserta FlatLaf dan MySQL Connector/J.
3. Letakkan `siperpus.jar` dan `config.properties` di folder yang sama, lalu jalankan:

```bash
java -jar siperpus.jar
```

## Struktur Paket

| Paket | Tanggung jawab |
|---|---|
| `model` | Data: Buku, Anggota, Peminjaman, Pengguna, dan data laporan |
| `dao`, `dao.jdbc`, `dao.memori` | Interface akses data, implementasi MySQL, dan memori untuk test |
| `service` | Aturan bisnis peminjaman dan autentikasi |
| `controller` | Menghubungkan view dengan service atau DAO |
| `view` | Tampilan Swing (file `.java` dan `.form`) |
| `util` | Validasi, format tanggal dan rupiah, ekspor CSV |
| `config` | Koneksi database |

## Pengujian

Klik kanan proyek lalu pilih Test. Seluruh 43 test tidak memerlukan database.

## Alur Kerja Git

1. Buat branch untuk setiap fitur.
2. Commit kecil dengan pesan yang jelas; file `.form` di-commit bersama `.java`.
3. Push branch, buat pull request ke `main`, dan isi template.
4. Minimal satu anggota lain mereview sebelum merge.
5. Jangan commit `config.properties` atau folder `target`.

## Hasil Eksperimen Praktikum 4

1. **Kata sandi salah 3 kali:** muncul pesan "Login gagal 3 kali. Aplikasi ditutup." lalu aplikasi tertutup.
2. **Username dengan spasi:** login tetap berhasil, ditangani oleh `username.trim()` di `AutentikasiService`.
3. **Tanpa config.properties:** muncul pesan "Database tidak dapat dihubungi. Pastikan MySQL aktif." dengan detail file tidak ditemukan.
4. **SHA2 di HeidiSQL:** hasil `SHA2('admin123', 256)` sama dengan `password_hash` admin.

## Deklarasi AI

Claude membantu langkah pengerjaan serta kode login, test autentikasi, pengaturan JAR, dan README. Hasil diperiksa dengan menjalankan 43 test dan mencoba file JAR.