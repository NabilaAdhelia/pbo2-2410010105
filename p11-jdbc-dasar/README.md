# P11 - Akses Database dengan JDBC

- Nama: Nabila Adhelia
- NPM: 2410010105

## Keluaran CrudAnggotaKonsol

![Keluaran CrudAnggotaKonsol](gambar/keluaran-crud-anggota.png)

## Jawaban Eksperimen Praktikum 6

1. **MySQL dimatikan, UjiKoneksi dijalankan.** Muncul pesan "Koneksi gagal: Communications link failure". Driver JDBC tidak menerima balasan dari server karena MySQL mati. `SQLException` ditangkap oleh `catch` di `UjiKoneksi`, lalu pesannya dicetak.

2. **config.properties diganti nama.** Terjadi `IllegalStateException` ("File config.properties tidak ditemukan") yang dilempar dari method `bacaKonfigurasi()` di kelas `KoneksiDatabase`, dipanggil oleh `buka()` dan `main` di `UjiKoneksi`. Program berhenti karena `UjiKoneksi` hanya menangkap `SQLException`.

3. **Kode PBO-101 diubah menjadi PBO-001.** INSERT ditolak karena kode PBO-001 sudah dipakai buku lain, sedangkan kolom `kode` memiliki constraint UNIQUE. MySQL melempar `SQLIntegrityConstraintViolationException: Duplicate entry 'PBO-001' for key 'buku.kode'`.

   ![Eksperimen 3](gambar/eksperimen-3.png)

4. **Baris ps.setString(1, ...) di cariJudul dihapus.** Muncul `SQLException: No value specified for parameter 1`. Query `judul LIKE ?` memiliki satu parameter yang tidak pernah diisi, sehingga `executeQuery()` gagal.

## Menghapus Anggota 2410010001

MySQL menolak (error #1451) karena anggota ini masih dipakai di tabel `peminjaman` lewat kolom `anggota_id`. Constraint FOREIGN KEY `fk_peminjaman_anggota` mencegah baris induk dihapus selama masih ada baris anak yang merujuknya.

![Hapus anggota 2410010001](gambar/hapus-anggota-fk.png)

## Deklarasi Penggunaan AI

Saya menggunakan Claude (Anthropic) sebagai pemandu langkah demi langkah dalam mengerjakan praktikum, termasuk menyiapkan database, proyek Maven, kode CRUD, dan membaca hasil eksperimen. Jawaban eksperimen saya jalankan dan amati sendiri di komputer saya.
