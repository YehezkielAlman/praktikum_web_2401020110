\# CATATAN KONSULTASI DAN REVISI RANCANGAN



\## 1. Hasil Konsultasi



Topik:

Perancangan Aplikasi Katalog Buku Laboratorium.



Pembahasan:

\- Admin bertugas mengelola data buku.

\- Pembaca hanya dapat melihat dan mencari buku.

\- Kedua pengguna dapat melakukan pencarian dan filter kategori.

\- Pembaca tidak diperbolehkan menambah, mengubah, dan menghapus buku.



\## 2. Revisi Rancangan



Sebelum revisi:

Halaman daftar buku hanya menampilkan data buku tanpa fasilitas pencarian dan filter kategori.



Sesudah revisi:

\- Menambahkan rancangan input pencarian berdasarkan judul.

\- Menambahkan pilihan filter kategori.

\- Admin tetap memiliki tombol Tambah, Ubah, dan Hapus.

\- Pembaca hanya memiliki akses melihat daftar buku.

\- Pembaca yang mencoba mengakses URL CRUD mendapatkan status 403.



\## 3. Alasan Revisi



Revisi dilakukan agar pengguna lebih mudah menemukan buku dan hak akses setiap pengguna tetap terjaga.



\## 4. Rencana Implementasi Modul 14



\- Validasi parameter cari maksimal 100 karakter.

\- Validasi kategori\_id harus tersedia.

\- Filter data menggunakan Eloquent.

\- Menampilkan kontrol pencarian dan kategori pada Blade.

\- Mempertahankan perbedaan hak akses Admin dan Pembaca.



\## 5. Status



Rancangan disiapkan sebagai acuan implementasi Modul 14.



