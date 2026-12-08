# P12 - Integrasi GUI dan Database dengan DAO

- Nama: Nabila Adhelia
- NPM: 2410010105

## Jawaban Eksperimen Praktikum 6

1. **Tambah buku, tutup aplikasi, jalankan lagi.** Buku yang ditambahkan masih ada di tabel. Data disimpan di MySQL melalui `BukuDaoJdbc`, bukan di memori program. Pada aplikasi Pertemuan 10 yang memakai `BukuDaoMemori`, data hanya ada di `List` selama program berjalan, sehingga hilang saat aplikasi ditutup dan kembali ke data contoh.

   ![Eksperimen 1](gambar/eksperimen-1.png)

2. **Hapus buku PBO-001.** Penghapusan ditolak karena buku itu masih dipakai di tabel `peminjaman` lewat kolom `buku_id`, dan constraint FOREIGN KEY `fk_peminjaman_buku` mencegah baris induk dihapus selama masih ada baris anak yang merujuknya. MySQL melempar `SQLIntegrityConstraintViolationException`. Exception itu ditangkap di `BukuDaoJdbc.hapus()` lalu dibungkus menjadi `DataAksesException` dengan pesan "Buku tidak dapat dihapus karena sudah memiliki riwayat peminjaman." Pesan tersebut ditampilkan oleh `BukuController.jalankan()` lewat `view.tampilkanKesalahan()`, disertai detail asli dari MySQL.

   ![Eksperimen 2](gambar/eksperimen-2.png)

3. **MySQL dimatikan, tombol Cari diklik.** Muncul kotak pesan "Data buku gagal dibaca." dengan detail "Communications link failure". `SQLException` dari JDBC ditangkap di `BukuDaoJdbc.query()` lalu dibungkus menjadi `DataAksesException`. Exception itu ditangkap oleh `BukuController.jalankan()` dan ditampilkan lewat `view.tampilkanKesalahan()`, sehingga aplikasi tetap berjalan dan tidak berhenti.

   ![Eksperimen 3](gambar/eksperimen-3.png)

4. **UPDATE judul GIT-001 lewat phpMyAdmin, lalu klik Cari.** Tabel langsung berubah karena aplikasi tidak menyimpan salinan data. Setiap klik Cari memanggil `muatData()`, lalu `BukuDaoJdbc` menjalankan SELECT baru ke MySQL, sehingga data yang tampil selalu hasil terbaru dari database, termasuk perubahan yang dilakukan dari luar aplikasi.

5. **`new BukuDaoJdbc()` diganti `BukuDaoMemori.denganContoh()`.** Aplikasi tetap berjalan normal walaupun MySQL mati, karena `BukuDaoMemori` menyimpan data di `List` dalam memori dan tidak memakai koneksi database. Perpindahan antara memori dan MySQL cukup dengan mengganti satu baris pembuatan DAO di `AplikasiBuku`. View dan controller tidak berubah karena keduanya hanya mengenal interface `BukuDao`.

## Deklarasi Penggunaan AI

Saya menggunakan Claude (Anthropic) sebagai pemandu langkah demi langkah dalam mengerjakan praktikum, termasuk menyiapkan proyek, menulis kode DAO dan controller dari modul, serta membaca hasil eksperimen. Eksperimen saya jalankan dan amati sendiri di komputer saya.