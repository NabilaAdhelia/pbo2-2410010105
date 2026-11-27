# p10-mvc-siperpus

Praktikum 10 PBO 2: Class Diagram dan Struktur Proyek MVC.
Aplikasi SiPerpus (data buku) dengan pola MVC, DAO di memori, dan GUI Builder.

## Tampilan Aplikasi

![Data buku](01-data-buku.png)

![Form ubah buku](02-form-ubah-buku.png)

![Kode tidak sesuai format](03-kode-tidak-sesuai.png)

## Struktur Proyek

![Struktur proyek](07-struktur-proyek.png)

## Jawaban Eksperimen Praktikum 6

**1.** Tabel kosong dan status "Menampilkan 0 buku", karena `new BukuDaoMemori()` tidak berisi data contoh. Hanya `AplikasiBuku` yang perlu diubah. `BukuController` dan `PanelBuku` tidak berubah karena controller hanya mengenal interface `BukuDao`.

![Eksperimen 1](04-eksperimen1-kosong.png)

**2.** Muncul pesan "Kode PBO-001 sudah dipakai buku lain." Setelah OK, dialog dibuka kembali dengan isian sebelumnya masih terisi, sehingga pengguna tidak perlu mengetik ulang.

![Eksperimen 2](05-eksperimen2-kode-ganda.png)

**3.** `PanelBuku` harus mengimpor `BukuDao` (dan memerlukan objek DAO). Ini melanggar pola MVC karena view jadi memanggil model secara langsung. Seharusnya view hanya menyusun dan menampilkan komponen, sedangkan controller yang memanggil DAO.

**4.** `BukuDaoMemori` gagal dikompilasi karena `implements BukuDao` tetapi belum mengimplementasikan method baru `stokHabis()`. Setiap method interface wajib diimplementasikan oleh kelas yang merealisasikannya. `BukuController`, `PanelBuku`, dan `AplikasiBuku` tidak terpengaruh karena hanya memakai interface.

Method `stokHabis()` ditambahkan di `BukuDao`:

![Eksperimen 4a](06a-eksperimen4-tambah-method.png)

Hasilnya `BukuDaoMemori` error:

![Eksperimen 4b](06b-eksperimen4-error.png)

**5.** Kelas yang diubah adalah `BukuController`: listener tombol Cetak dipasang di konstruktornya (lewat getter di `PanelBuku`), dan logika cetak ditulis di controller. Bukan `PanelBuku`, karena view hanya menyusun komponen dan menampilkan data, sedangkan aksi pengguna ditanggapi oleh controller.

## Deklarasi Penggunaan AI

Alat yang dipakai: Claude (Anthropic). Digunakan untuk memandu langkah pengerjaan praktikum, memberikan kode dari modul untuk disalin, dan membantu membaca error. Seluruh kode dijalankan dan diuji sendiri.