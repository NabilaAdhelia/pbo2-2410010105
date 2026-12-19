# p14-transaksi-laporan

Proyek Pertemuan 14 mata kuliah Pemrograman Berbasis Objek 2 (SiPerpus): transaksi peminjaman, laporan, ekspor CSV, dan cetak.

- Nama: Nabila Adhelia
- NPM: 2410010105

## 1. Jawaban Eksperimen Praktikum 6

**Eksperimen 1: `IS NULL` diganti `= NULL` pada `LaporanDaoJdbc.peminjamanAktif`**

Hasil: tabel "Buku yang belum dikembalikan" di halaman Peminjaman menjadi kosong, padahal sebelumnya ada 4 baris.
Penjelasan: di SQL, membandingkan nilai dengan NULL memakai `=` tidak pernah bernilai benar. Hasilnya "tidak diketahui", sehingga klausa WHERE menolak semua baris. Untuk memeriksa NULL harus memakai `IS NULL`. Kode sudah dikembalikan ke `IS NULL`.

**Eksperimen 2: meminjamkan buku ke anggota yang sama sampai empat kali**

Hasil: pada percobaan keempat muncul peringatan "Siti Rahmah sudah meminjam 3 buku. Kembalikan salah satu buku terlebih dahulu."
Kelas penghasil pesan: `PeminjamanService`, karena aturan batas pinjaman berada di service. Service melempar `AturanPeminjamanException`, lalu `PeminjamanController` menangkapnya dan meminta view menampilkannya lewat `tampilkanPeringatan`.

**Eksperimen 3: mengembalikan buku setelah jatuh tempo, lalu membuka tab Buku**

Hasil: pengembalian "Core Java Fundamentals" menghasilkan denda Rp97.000. Stok PBO-001 di tab Buku naik dari 2 menjadi 3.
Penjelasan: stok berubah tanpa menekan tombol apa pun di tab Buku karena `JendelaUtama` memasang event `stateChanged` pada `halamanTab`. Setiap kali tab berpindah, method `halamanTabStateChanged` menjalankan aksi tab itu dari daftar `aksiSaatDibuka`. Untuk tab Buku aksinya `bukuController::muatData`, yang membaca ulang data dari database sehingga stok terbaru langsung tampil.

## 2. Jawaban Eksperimen Tugas 2

**Eksperimen 1: laporan 01/09/2026 sampai 30/09/2026 dengan status Terlambat**

Hasil: muncul 3 transaksi (no. 4, 6, dan 8) dengan total denda Rp0.
Mengapa bisa berbeda di hari lain: status Terlambat tidak disimpan di database, tetapi dihitung saat laporan dibuka dengan kondisi `tanggal_kembali IS NULL AND jatuh_tempo < acuan`. Nilai `acuan` adalah tanggal hari ini (`LocalDate.now()`). Karena tanggal acuan berubah setiap hari, daftar yang terlambat juga bisa berubah.

**Eksperimen 2: Ekspor CSV lalu dibuka di Excel**

Hasil: kolom Denda dapat dijumlahkan dengan rumus `=SUM(I2:I9)` dan menghasilkan 103000.
Penjelasan: `EksporCsv` menulis denda sebagai angka murni (misalnya `3000`), bukan teks `Rp3.000`, sehingga Excel membacanya sebagai angka. Pemisah titik koma dan penanda UTF-8 membuat kolom terpisah rapi di Excel berbahasa Indonesia. Format rupiah hanya dibuat saat ditampilkan di layar oleh `RupiahRenderer`.

**Eksperimen 3: Cetak dengan Microsoft Print to PDF**

Hasil: PDF memuat judul "SiPerpus, Daftar Peminjaman 01/09/2026 sampai 30/09/2026" di bagian atas dan nomor "Halaman 1" di bagian bawah. Kolom Denda tercetak dalam format rupiah dan semua kolom muat dalam satu lebar halaman.
Penjelasan: `JTable.print` dipanggil dengan mode `FIT_WIDTH`, header berupa judul laporan, dan footer `Halaman {0}`.

## 3. Test Results

Semua test lulus: 39 test, 0 gagal, 0 error (`PeminjamanServiceTest` 12, `EksporCsvTest` 3, `FormatTest` 7, `ValidatorTest` 17).

![Test Results 39 test lulus](test-results-39-lulus.png)

## 4. Deklarasi Penggunaan AI

Saya menggunakan Claude (Anthropic) untuk mengerjakan tugas ini. Keperluannya:

- Memandu langkah-langkah pengerjaan di NetBeans secara bertahap 
- Menuliskan kode kelas yang tidak tersedia di modul
- Membantu mencari penyebab error (misalnya test yang salah folder, nama method controller, dan combo yang tidak terpilih)
- Semua eksperimen saya jalankan sendiri pada aplikasi, dan hasilnya saya tulis berdasarkan yang saya amati.