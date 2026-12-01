\# RANCANGAN APLIKASI KATALOG BUKU LABORATORIUM

\## Praktikum Pemrograman Web – Modul 13



\### 1. Deskripsi Aplikasi



Aplikasi Katalog Buku Laboratorium merupakan aplikasi berbasis web menggunakan Laravel yang digunakan untuk mengelola dan mencari informasi buku di laboratorium.



Aplikasi memiliki dua jenis pengguna, yaitu Admin dan Pembaca.



\### 2. Analisis Kebutuhan Pengguna



\*\*A. Admin (Petugas Laboratorium)\*\*



\- Login dan logout.

\- Melihat daftar buku.

\- Mencari buku berdasarkan judul.

\- Memfilter buku berdasarkan kategori.

\- Menambahkan buku.

\- Mengubah data buku.

\- Menghapus data buku.



\*\*B. Pembaca (Mahasiswa)\*\*



\- Login dan logout.

\- Melihat daftar buku.

\- Mencari buku berdasarkan judul.

\- Memfilter buku berdasarkan kategori.

\- Tidak dapat menambah, mengubah, atau menghapus buku.



\### 3. Matriks Hak Akses



| Fitur | Admin | Pembaca |

|---|---|---|

| Login | Ya | Ya |

| Logout | Ya | Ya |

| Melihat buku | Ya | Ya |

| Cari judul | Ya | Ya |

| Filter kategori | Ya | Ya |

| Tambah buku | Ya | Tidak |

| Ubah buku | Ya | Tidak |

| Hapus buku | Ya | Tidak |



\### 4. Rancangan Database



\*\*Tabel users\*\*

\- id

\- name

\- email

\- password

\- role



\*\*Tabel kategoris\*\*

\- id

\- nama



\*\*Tabel bukus\*\*

\- id

\- kode

\- judul

\- kategori\_id



Aturan database:

\- Email pengguna harus unik.

\- Role terdiri dari admin dan pembaca.

\- Kode buku harus unik.

\- kategori\_id merupakan foreign key ke tabel kategoris.

\- Satu kategori dapat memiliki banyak buku.



\### 5. Rancangan Alur MVC



1\. Pengguna login ke aplikasi.

2\. Pengguna membuka halaman daftar buku.

3\. BukuController menerima permintaan pencarian atau filter.

4\. Model Buku mengambil data dari database beserta relasi Kategori.

5\. Controller mengirimkan data ke halaman Blade.

6\. Halaman menampilkan daftar buku sesuai pencarian dan kategori.

7\. Admin dapat melakukan CRUD, sedangkan pembaca hanya dapat melihat data.



\### 6. Backlog Modul 14



1\. Menambahkan fitur pencarian berdasarkan judul buku.

2\. Menambahkan filter berdasarkan kategori.

3\. Melakukan validasi input pencarian maksimal 100 karakter.

4\. Memastikan pembaca tidak dapat mengakses fungsi CRUD.

5\. Melakukan pengujian dan dokumentasi hasil aplikasi.



\### 7. Kriteria Penerimaan



1\. Ketika admin login, admin dapat melihat dan mengelola buku.

2\. Ketika pembaca login, pembaca hanya dapat melihat daftar buku.

3\. Ketika pembaca mencari Laravel, sistem menampilkan buku BK002.

4\. Ketika kategori Pemrograman dipilih, sistem menampilkan BK001 dan BK002.

5\. Ketika pembaca mengakses /buku/create, sistem memberikan respons 403.



\### 8. Batasan Aplikasi



\- Menggunakan Laravel.

\- Menggunakan database MySQL.

\- Menggunakan HTML tanpa CSS.

\- Tidak menambahkan fitur peminjaman buku.

\- Melanjutkan project dari Modul 12.

