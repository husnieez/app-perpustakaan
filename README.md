# Sistem Perpustakaan Digital Kampus

Aplikasi web manajemen perpustakaan modern berbasis **Laravel 12** yang dilengkapi dengan autentikasi multi-role (Admin & Petugas), katalog buku, keanggotaan mahasiswa, manajemen peminjaman buku multi-item, antarmuka laporan, serta arsitektur **REST API** lengkap yang dikonsumsi secara internal menggunakan **Laravel HTTP Client**.

---

## Fitur Utama

1. **Autentikasi & Autorisasi Multi-Role**:
   - Role **Admin**: Memiliki hak penuh atas seluruh data (Buku, Anggota, Peminjaman, dan Master Kategori).
   - Role **Petugas**: Mengelola transaksi peminjaman, pengembalian, dan katalog buku/anggota.
   - Proteksi sesi via middleware `auth` dan middleware kustom `CheckAdminRole`.
2. **Dashboard Statistik**:
   - Menampilkan kartu ringkasan *Total Buku*, *Total Anggota*, dan *Peminjaman Aktif*.
   - Data dikonsumsi secara dinamis dari endpoint `GET /api/stats` dengan mekanisme *fault tolerance* (`try/catch ConnectionException`).
3. **Katalog Buku & Kategori**:
   - Pencarian buku berdasarkan judul dan filter kategori.
   - Paginasi kustom yang rapi dan konsisten tanpa ketergantungan framework CSS eksternal.
4. **Data Anggota Mahasiswa**:
   - Data realistis bergaya lokal Indonesia, lengkap dengan NIM dan email domain kampus `@pens.ac.id`.
5. **Transaksi Peminjaman Multi-Buku**:
   - Satu transaksi peminjaman dapat meminjam lebih dari satu buku sekaligus (relasi `loans` dan `loan_items`).
   - Pencatatan otomatis nama petugas penanggung jawab berdasarkan sesi login.
   - Fitur pengembalian buku sekali klik dengan pencatatan tanggal otomatis.
6. **Laporan Konsumsi API**:
   - Halaman `/loans/report` mengonsumsi data dari endpoint `GET /api/loans` dan memetakan metadata pagination API ke tampilan Blade.
7. **REST API Lengkap (11 Endpoint)**:
   - Dedicated API Controller (`app/Http/Controllers/Api/`) dan API Resource (`BookResource`, `MemberResource`, `LoanResource`) dengan format respons JSON standar industri.
   - Dokumentasi lengkap tersedia di [`API.md`](./API.md).

---

## Prasyarat Sistem

- **PHP** >= 8.2 (ekstensi `pdo_mysql`, `mbstring`, `openssl`, `curl`, `fileinfo`, `zip`)
- **Composer** >= 2.x
- **MySQL** / **MariaDB** (melalui Laragon, XAMPP, atau instalasi mandiri)
- Web Browser modern & **Postman** (untuk pengujian API)

---

## Panduan Instalasi & Menjalankan Project

### 1. Clone Repository
```bash
git clone https://github.com/husnieez/app-perpustakaan.git
cd app-perpustakaan
```

### 2. Install Dependensi PHP
```bash
composer install
```

### 3. Konfigurasi Environment (`.env`)
Salin file `.env.example` menjadi `.env`:
```bash
cp .env.example .env
```
*(Di Windows PowerShell: `copy .env.example .env`)*

Buka file `.env`, sesuaikan pengaturan koneksi database dan pastikan variabel `INTERNAL_API_URL` sudah terdefinisi:
```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

# Wajib: Port instance kedua server untuk konsumsi API internal
INTERNAL_API_URL=http://127.0.0.1:8011

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=id_ID

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_perpustakaan
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Generate Application Key
```bash
php artisan key:generate
```

### 5. Buat Database & Jalankan Migrasi + Seeder
Buat database baru bernama `db_perpustakaan` di phpMyAdmin / MySQL, kemudian jalankan migrasi beserta seluruh seeder:
```bash
php artisan migrate:fresh --seed
```
Perintah ini akan membuat seluruh tabel dan mengisi data dummy realistis:
- 3 akun pengguna (1 Admin, 2 Petugas)
- 5 kategori buku baku
- 20 buku dengan judul kurasi Indonesia
- 15 data anggota mahasiswa
- 10 transaksi peminjaman beserta rincian item buku

---

## Menjalankan Dual-Instance Server (Wajib)

Built-in web server PHP (`php artisan serve`) bersifat *single-threaded* (hanya memproses satu request pada satu waktu). Karena halaman **Dashboard** (`/`) dan **Laporan** (`/loans/report`) memanggil endpoint API aplikasi ini sendiri via HTTP (`Http::get()`), pemanggilan balik ke port yang sama akan menyebabkan **deadlock** (server saling menunggu hingga timeout).

Oleh karena itu, buka **dua terminal terpisah**:

### Terminal 1 - Web Server Utama (Akses Browser)
```bash
php artisan serve --port=8000
```
Akses aplikasi melalui browser: [http://127.0.0.1:8000](http://127.0.0.1:8000)

### Terminal 2 - Server API Internal (Melayani Panggilan `Http::get()`)
```bash
php artisan serve --port=8011
```
Server ini khusus menerima panggilan request dari `DashboardController` dan `LoanController@report`.

---

## Akun Login Default Demo

| Nama Pengguna | Email | Password | Role | Hak Akses |
|---|---|---|---|---|
| Bambang Sutrisno | `admin@pens.ac.id` | `password` | `admin` | Akses penuh (termasuk kelola Kategori) |
| Siti Rahmawati | `petugas1@pens.ac.id` | `password` | `petugas` | Transaksi Buku, Anggota, & Peminjaman |
| Ahmad Fauzi | `petugas2@pens.ac.id` | `password` | `petugas` | Transaksi Buku, Anggota, & Peminjaman |

---

## Dokumentasi & Panduan Lainnya

- **[API.md](./API.md)**: Dokumentasi lengkap 11 endpoint REST API, parameter query, contoh request body, dan respons JSON aktual.
- **[DEMO.md](./DEMO.md)**: Skenario demo terstruktur untuk persiapan presentasi / evaluasi UAS.
