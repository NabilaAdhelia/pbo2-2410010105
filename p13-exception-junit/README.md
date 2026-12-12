\# P13 - Exception Handling dan Unit Test



Nama: Nabila Adhelia

NPM: 2410010105



\## Hasil Test (33 test lulus)



!\[Test Results](test-results.png)



\## Catatan Eksperimen Praktikum 6



\### 1. DENDA\_PER\_HARI diubah menjadi 2000

Hasil: 29 test, 3 gagal.

\- hitungDendaSesuaiHariTerlambat: expected 1000 but was 2000

\- hitungDendaSesuaiHariTerlambat: expected 5000 but was 10000

\- kembaliTerlambatDikenaiDenda: expected 3000 but was 6000



Penyebab: denda menjadi dua kali lipat dari aturan Rp1.000 per hari.



\### 2. Math.max dihapus dari hitungDenda

Hasil: 29 test, 1 gagal.

\- hitungDendaSesuaiHariTerlambat: expected 0 but was -2000



Penyebab: pengembalian sebelum jatuh tempo menghasilkan denda minus.



\### 3. Pemeriksaan sudahKembali() dijadikan komentar

Hasil: 29 test, 1 gagal.

\- kembalikanDuaKaliDitolak: exception diharapkan, tetapi tidak dilempar



Penyebab: buku yang sudah dikembalikan bisa dikembalikan lagi.



\### 4. Anotasi @BeforeEach dihapus

Hasil: 29 test, 1 failure dan 7 error.

\- Muncul NullPointerException karena anggota, buku, atau bukuDao bernilai null

\- pinjamDitolakJikaAnggotaTidakAda: diharapkan AturanPeminjamanException, tetapi yang muncul NullPointerException



Penyebab: method siapkanData() tidak dijalankan, sehingga data test tidak disiapkan.



\## Deklarasi Penggunaan AI



Saya memakai Claude (Anthropic) untuk:

\- panduan langkah demi langkah di NetBeans dan Git

\- menyalin kode dari modul ke dalam chat

\- menulis kode method perpanjang beserta penjelasannya

\- menyusun catatan eksperimen dan README ini



Proyek dan test saya jalankan sendiri di komputer saya.

