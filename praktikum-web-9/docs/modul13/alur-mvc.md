\# ALUR MVC APLIKASI KATALOG BUKU



\## 1. Alur Login



1\. Pengguna membuka halaman login.

2\. Pengguna memasukkan email dan password.

3\. LoginController memeriksa data pengguna.

4\. Jika benar, pengguna diarahkan ke halaman daftar buku.

5\. Jika salah, sistem menampilkan pesan kesalahan.



\## 2. Alur Menampilkan Buku



1\. Pengguna membuka halaman /buku.

2\. Route mengarahkan permintaan ke BukuController@index.

3\. BukuController mengambil data melalui Model Buku.

4\. Model Buku mengambil data dari database.

5\. Data buku dan kategori dikirim ke Blade.

6\. Blade menampilkan daftar buku.



\## 3. Alur Pencarian Buku



1\. Pengguna memasukkan judul buku.

2\. Browser mengirim permintaan GET.

3\. BukuController menerima kata kunci.

4\. Model Buku mencari data sesuai judul.

5\. Hasil pencarian ditampilkan pada halaman daftar buku.



\## 4. Alur Filter Kategori



1\. Pengguna memilih kategori.

2\. Browser mengirim kategori\_id melalui GET.

3\. Controller memproses kategori yang dipilih.

4\. Model Buku mengambil buku sesuai kategori.

5\. Hasil filter ditampilkan.



\## 5. Alur Hak Akses



Admin:

\- Dapat melihat buku.

\- Dapat menambah buku.

\- Dapat mengubah buku.

\- Dapat menghapus buku.



Pembaca:

\- Dapat melihat buku.

\- Dapat mencari buku.

\- Dapat memfilter buku.

\- Tidak dapat mengakses fungsi CRUD.



\## 6. Komponen MVC



Model:

\- Buku.php

\- Kategori.php

\- User.php



View:

\- resources/views/buku/index.blade.php

\- resources/views/buku/form.blade.php

\- resources/views/login.blade.php



Controller:

\- BukuController.php

\- Auth/LoginController.php



