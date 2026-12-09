# Skenario Demo Aplikasi Perpustakaan Digital Kampus (UAS)

Dokumen ini memuat panduan langkah-demi-langkah demonstrasi sistem untuk evaluasi UAS, mencakup seluruh alur fungsional aplikasi web Blade, otorisasi multi-role, konsumsi REST API internal, dan pengujian API via Postman.

---

## Prasyarat Sebelum Demo Dimulai

1. Pastikan database MySQL aktif dan telah di-reset ke kondisi awal demo:
   ```bash
   php artisan migrate:fresh --seed
   ```
2. Pastikan **dua terminal server** berjalan bersamaan:
   - **Terminal 1 (Web Server Utama - Port 8000):**
     ```bash
     php artisan serve --port=8000
     ```
   - **Terminal 2 (Internal API Server - Port 8011):**
     ```bash
     php artisan serve --port=8011
     ```
3. Buka browser pada alamat: `http://127.0.0.1:8000/login`

---

## Urutan Skenario Demonstrasi

### Tahap 1: Login ke Sistem & Hak Akses
1. Akses halaman `http://127.0.0.1:8000/`. Sistem otomatis mengalihkan ke `/login` karena seluruh rute operasional dilindungi middleware `auth`.
2. Masukkan akun **Admin**:
   - **Email**: `admin@pens.ac.id`
   - **Password**: `password`
3. Klik tombol **Login**.
4. **Hasil yang diharapkan:**
   - Muncul notifikasi flash message sukses: *"Login berhasil, selamat datang Bambang Sutrisno."*
   - Pengguna diarahkan langsung ke halaman **Dashboard** (`/`).
   - Di bilah navigasi (Navbar), tampil identitas: **Bambang Sutrisno (Admin)** beserta menu Kategori yang hanya dapat dilihat oleh admin.

---

### Tahap 2: Tampilkan Dashboard (Konsumsi `GET /api/stats`)
1. Perhatikan 3 kartu statistik yang muncul di Dashboard:
   - **Total Buku**: 20
   - **Total Anggota**: 15
   - **Peminjaman Aktif**: 3-5 (sesuai data seeder)
2. **Poin Penjelasan untuk Dosen / Penguji:**
   - Data angka di kartu ini tidak diambil melalui query Eloquent langsung di Blade, melainkan dikonsumsi oleh `DashboardController` dari endpoint internal `GET /api/stats` (port 8011) menggunakan Laravel `Http` Client.
   - Jika server port 8011 dimatikan, halaman tidak mengalami error 500 melainkan menangkap `ConnectionException` dan menampilkan angka 0 secara aman (*graceful fallback*).

---

### Tahap 3: Manajemen Kategori (Fitur Khusus Admin)
1. Klik menu **Kategori** (`/categories`).
2. Klik tombol **Tambah Kategori**.
3. Masukkan data:
   - **Nama Kategori**: `Filsafat`
   - **Deskripsi**: `Buku kajian pemikiran kritis, logika, dan filsafat ilmu.`
4. Klik **Simpan**.
5. **Hasil yang diharapkan:** Kategori `Filsafat` berhasil ditambahkan ke daftar kategori dengan pesan sukses.

---

### Tahap 4: Tambah Buku Baru
1. Klik menu **Buku** (`/books`).
2. Perhatikan pagination bersih di bagian bawah tabel buku (`« Sebelumnya`, nomor halaman, `Berikutnya »`) yang rapi tanpa ikon SVG raksasa.
3. Klik tombol **Tambah Buku**.
4. Isi form buku:
   - **Judul**: `Dunia Sophie: Novel Filsafat`
   - **Penulis**: `Jostein Gaarder`
   - **Penerbit**: `Mizan`
   - **Tahun Terbit**: `2018`
   - **ISBN**: `978-979-433-517-8`
   - **Stok**: `8`
   - **Kategori**: Pilih `Filsafat`
5. Klik **Simpan**.
6. **Hasil yang diharapkan:** Buku baru tersimpan dan muncul di katalog buku, total stok dan relasi kategori terikat dengan benar.

---

### Tahap 5: Tambah Anggota Baru
1. Klik menu **Anggota** (`/members`).
2. Perhatikan format data anggota yang bergaya Indonesia (nama lokal, NIM 10 digit, dan email resmi mahasiswa berdomain `@pens.ac.id`).
3. Klik tombol **Tambah Anggota**.
4. Isi form anggota baru:
   - **Nama**: `Rian Pratama Putra`
   - **NIM**: `3122600045`
   - **Email**: `rian.pratama@pens.ac.id`
   - **Nomor Telepon**: `081234567890`
   - **Alamat**: `Jl. Raya ITS Kampus PENS, Sukolilo, Surabaya`
   - **Status**: `Aktif`
5. Klik **Simpan**.
6. **Hasil yang diharapkan:** Data anggota baru tersimpan di sistem.

---

### Tahap 6: Buat Transaksi Peminjaman Baru (Multi-Buku)
1. Klik menu **Peminjaman** (`/loans`).
2. Klik tombol **Buat Peminjaman**.
3. Masukkan data transaksi:
   - **Peminjam (Anggota)**: Pilih `Rian Pratama Putra`
   - **Tanggal Pinjam**: Tanggal hari ini
   - **Tanggal Kembali**: 7 hari dari hari ini
   - **Buku yang Dipinjam**: Centang 2 judul buku (misal: `Dunia Sophie: Novel Filsafat` dan satu buku lainnya)
4. Klik **Simpan Peminjaman**.
5. **Hasil yang diharapkan:**
   - Transaksi peminjaman tersimpan dengan status default **dipinjam**.
   - Nama petugas pencatat otomatis terisi dari akun user yang sedang aktif (`Bambang Sutrisno`).
   - Rincian buku terhubung melalui tabel pivot `loan_items`.

---

### Tahap 7: Lihat Daftar Peminjaman Aktif
1. Di halaman **Daftar Peminjaman** (`/loans`), perhatikan filter status.
2. Transaksi yang baru dibuat akan muncul paling atas dengan label status badge kuning **Dipinjam**.
3. Verifikasi bahwa nama anggota, petugas, tanggal pinjam, dan daftar buku tercantum secara akurat.

---

### Tahap 8: Proses Pengembalian Buku
1. Temukan baris transaksi peminjaman atas nama `Rian Pratama Putra`.
2. Klik tombol aksi **Kembalikan**.
3. Sistem akan mengirim request `PUT /loans/{id}/kembalikan`.
4. **Hasil yang diharapkan:**
   - Status peminjaman berubah menjadi badge hijau **Dikembalikan**.
   - Tanggal dikembalikan terisi otomatis dengan tanggal hari ini.
   - Tombol pengembalian dinonaktifkan atau disembunyikan untuk transaksi yang telah selesai.

---

### Tahap 9: Tampilkan Halaman Laporan (Konsumsi `GET /api/loans`)
1. Klik menu **Laporan** (`/loans/report`).
2. Perhatikan tabel laporan yang menampilkan seluruh rekap transaksi peminjaman (nama anggota, petugas, daftar buku terpinjam, rentang tanggal, dan status).
3. Coba navigasi pagination di bawah tabel laporan (`Halaman 1 dari 2`, tombol `Selanjutnya »`).
4. **Poin Penjelasan:**
   - Halaman laporan ini mengonsumsi endpoint internal `GET /api/loans` (port 8011) melalui `LoanController@report`.
   - Data diparsing dari objek JSON dan pagination dibangun dinamis dari atribut `meta` respons API.

---

### Tahap 10: Pengujian REST API di Postman
Buka aplikasi **Postman**, gunakan collection `app-perpustakaan`:

1. **`GET /api/books?judul=Laskar`**:
   - Status: `200 OK`.
   - Body menampilkan hanya buku yang mengandung kata "Laskar" beserta objek nested kategorinya.
2. **`POST /api/books` (Simulasi Error Validasi)**:
   - Kirim body kosong `{}`.
   - Status: `422 Unprocessable Entity`.
   - Body menampilkan detail pesan validasi bahasa Indonesia untuk setiap field wajib.
3. **`POST /api/loans` (Peminjaman via API)**:
   - Body:
     ```json
     {
       "member_id": 1,
       "user_id": 2,
       "tanggal_pinjam": "2026-11-06",
       "tanggal_kembali": "2026-11-13",
       "book_ids": [2, 3]
     }
     ```
   - Status: `201 Created`.
   - Response menampilkan struktur `LoanResource` lengkap dengan `status: "dipinjam"`.
4. **`PUT /api/loans/3/kembalikan`**:
   - Status: `200 OK`.
   - Response menampilkan `status: "dikembalikan"` dan `tanggal_dikembalikan` terisi tanggal hari ini.
5. **`GET /api/stats`**:
   - Status: `200 OK`.
   - Response JSON: `{"total_buku": ..., "total_anggota": ..., "peminjaman_aktif": ...}`.

