# Dokumentasi REST API - Perpustakaan Digital Kampus

Dokumentasi endpoint REST API untuk aplikasi Perpustakaan Digital Kampus. Semua endpoint menghasilkan respons dalam format **JSON** melalui **API Resource** Laravel.

- **Base URL API**: `http://127.0.0.1:8000/api` (atau `http://127.0.0.1:8011/api`)
- **Header Standar**:
  ```http
  Accept: application/json
  Content-Type: application/json
  ```

---

# Dokumentasi REST API - App Perpustakaan

Base URL: `http://127.0.0.1:8000/api`  
Header Wajib: `Accept: application/json`

| No | Method | URL | Body (JSON) | Status Code | Contoh Response (Postman) |
|---|---|---|---|---|---|
| 1 | `GET` | `/api/books` | `-` | `200 OK` | `{"data": [...], "links": {...}, "meta": {...}}` |
| 2 | `GET` | `/api/books/{id}` | `-` | `200 OK` / `404 Not Found` | **200:** `{"data": {...}}` <br> **404:** `{"message": "No query results for model [App\\Models\\Book] 999"}` |
| 3 | `POST` | `/api/books` | `{"category_id": 1, "judul": "...", "penulis": "...", "penerbit": "...", "tahun_terbit": 2024, "isbn": "...", "stok": 5}` | `201 Created` / `422 Unprocessable Content` | **201:** `{"data": {...}}` <br> **422:** `{"message": "...", "errors": {...}}` |
| 4 | `PUT` | `/api/books/{id}` | `{"judul": "...", "stok": 10}` | `200 OK` / `404 Not Found` / `422 Unprocessable Content` | **200:** `{"data": {...}}` |
| 5 | `DELETE` | `/api/books/{id}` | `-` | `200 OK` / `404 Not Found` | **200:** `{"message": "Buku berhasil dihapus."}` |
| 6 | `GET` | `/api/members` | `-` | `200 OK` | `{"data": [...], "links": {...}, "meta": {...}}` |
| 7 | `GET` | `/api/members/{id}` | `-` | `200 OK` / `404 Not Found` | **200:** `{"data": {...}}` |
| 8 | `GET` | `/api/loans` | `-` | `200 OK` | `{"data": [...], "links": {...}, "meta": {...}}` |
| 9 | `POST` | `/api/loans` | `{"member_id": 1, "user_id": 1, "tanggal_pinjam": "2026-12-09", "tanggal_kembali": "2026-12-16", "book_ids": [1, 2]}` | `201 Created` / `422 Unprocessable Content` | **201:** `{"data": {...}}` <br> **422:** `{"message": "...", "errors": {...}}` |
| 10 | `PUT` | `/api/loans/{id}/kembalikan` | `-` | `200 OK` / `404 Not Found` | **200:** `{"data": {..., "status": "dikembalikan", ...}}` |
| 11 | `GET` | `/api/stats` | `-` | `200 OK` | `{"total_buku": 10, "total_anggota": 5, "peminjaman_aktif": 2}` |

---

## 1. Endpoint Books

### 1.1 `GET /api/books`
Mengambil daftar buku dengan eager load relasi `category` dan metadata pagination (10 item per halaman).

- **Query Parameters (Opsional)**:
  - `judul`: Filter pencarian sebagian judul buku (contoh: `?judul=laskar`).
  - `category_id`: Filter ID kategori (contoh: `?category_id=1`).
  - `page`: Nomor halaman pagination (contoh: `?page=2`).

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": [
    {
      "id": 1,
      "judul": "Jaringan Komputer Modern",
      "penulis": "Zizi Jelita Zulaika S.I.Kom",
      "penerbit": "Kompas Media Nusantara",
      "tahun_terbit": 1996,
      "isbn": "9799934241658",
      "stok": 5,
      "sampul": null,
      "category": {
        "id": 4,
        "nama_kategori": "Teknologi"
      },
      "created_at": "2026-11-06T03:38:47.000000Z",
      "updated_at": "2026-11-06T03:38:47.000000Z"
    }
  ],
  "links": {
    "first": "http://localhost/api/books?page=1",
    "last": "http://localhost/api/books?page=2",
    "prev": null,
    "next": "http://localhost/api/books?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 2,
    "per_page": 10,
    "to": 10,
    "total": 20
  }
}
```

---

### 1.2 `GET /api/books/{id}`
Mengambil detail satu buku berdasarkan ID.

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": {
    "id": 1,
    "judul": "Jaringan Komputer Modern",
    "penulis": "Zizi Jelita Zulaika S.I.Kom",
    "penerbit": "Kompas Media Nusantara",
    "tahun_terbit": 1996,
    "isbn": "9799934241658",
    "stok": 5,
    "sampul": null,
    "category": {
      "id": 4,
      "nama_kategori": "Teknologi"
    },
    "created_at": "2026-11-06T03:38:47.000000Z",
    "updated_at": "2026-11-06T03:38:47.000000Z"
  }
}
```

**Contoh Response Gagal (`404 Not Found` - jika ID tidak ditemukan):**
```json
{
  "message": "No query results for model [App\\Models\\Book] 999"
}
```

---

### 1.3 `POST /api/books`
Menambahkan data buku baru menggunakan validasi `StoreBookRequest`.

**Request Body (JSON):**
```json
{
  "judul": "Clean Code: A Handbook of Agile Software Craftsmanship",
  "penulis": "Robert C. Martin",
  "penerbit": "Informatika Bandung",
  "tahun_terbit": 2021,
  "isbn": "978-602-6232-12-0",
  "stok": 5,
  "category_id": 4
}
```

**Contoh Response Sukses (`201 Created`):**
```json
{
  "data": {
    "id": 21,
    "judul": "Clean Code: A Handbook of Agile Software Craftsmanship",
    "penulis": "Robert C. Martin",
    "penerbit": "Informatika Bandung",
    "tahun_terbit": 2021,
    "isbn": "978-602-6232-12-0",
    "stok": 5,
    "sampul": null,
    "category": {
      "id": 4,
      "nama_kategori": "Teknologi"
    },
    "created_at": "2026-11-06T03:38:48.000000Z",
    "updated_at": "2026-11-06T03:38:48.000000Z"
  }
}
```

**Contoh Response Gagal Validasi (`422 Unprocessable Entity`):**
```json
{
  "message": "Judul buku wajib diisi. (and 5 more errors)",
  "errors": {
    "judul": ["Judul buku wajib diisi."],
    "penulis": ["Nama penulis wajib diisi."],
    "penerbit": ["Nama penerbit wajib diisi."],
    "tahun_terbit": ["Tahun terbit wajib diisi."],
    "stok": ["Stok wajib diisi."],
    "category_id": ["Kategori wajib dipilih."]
  }
}
```

---

### 1.4 `PUT /api/books/{id}`
Memperbarui data buku yang sudah ada.

**Request Body (JSON):**
```json
{
  "judul": "Laskar Pelangi Edisi Koleksi",
  "penulis": "Andrea Hirata",
  "penerbit": "Bentang Pustaka",
  "tahun_terbit": 2012,
  "isbn": "978-979-1227-89-5",
  "stok": 15,
  "category_id": 1
}
```

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": {
    "id": 1,
    "judul": "Laskar Pelangi Edisi Koleksi",
    "penulis": "Andrea Hirata",
    "penerbit": "Bentang Pustaka",
    "tahun_terbit": 2012,
    "isbn": "978-979-1227-89-5",
    "stok": 15,
    "sampul": null,
    "category": {
      "id": 1,
      "nama_kategori": "Novel"
    },
    "created_at": "2026-11-06T03:38:47.000000Z",
    "updated_at": "2026-11-06T03:38:48.000000Z"
  }
}
```

---

### 1.5 `DELETE /api/books/{id}`
Menghapus data buku berdasarkan ID.

**Contoh Response Sukses (`200 OK`):**
```json
{
  "message": "Buku berhasil dihapus."
}
```

---

## 2. Endpoint Members

### 2.1 `GET /api/members`
Mengambil daftar anggota dengan pagination (10 item per halaman).

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": [
    {
      "id": 1,
      "nama": "Maryanto Gunawan",
      "nim": "3847291054",
      "email": "maryanto.gunawan.102@pens.ac.id",
      "nomor_telepon": "081298471920",
      "alamat": "Kpg. Sukajadi No. 415, Tangerang",
      "status": "aktif",
      "created_at": "2026-11-06T03:38:47.000000Z",
      "updated_at": "2026-11-06T03:38:47.000000Z"
    }
  ],
  "links": {
    "first": "http://localhost/api/members?page=1",
    "last": "http://localhost/api/members?page=2",
    "prev": null,
    "next": "http://localhost/api/members?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 2,
    "per_page": 10,
    "to": 10,
    "total": 15
  }
}
```

---

### 2.2 `GET /api/members/{id}`
Mengambil data detail satu anggota perpustakaan.

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": {
    "id": 1,
    "nama": "Maryanto Gunawan",
    "nim": "3847291054",
    "email": "maryanto.gunawan.102@pens.ac.id",
    "nomor_telepon": "081298471920",
    "alamat": "Kpg. Sukajadi No. 415, Tangerang",
    "status": "aktif",
    "created_at": "2026-11-06T03:38:47.000000Z",
    "updated_at": "2026-11-06T03:38:47.000000Z"
  }
}
```

---

## 3. Endpoint Loans

### 3.1 `GET /api/loans`
Mengambil seluruh data peminjaman beserta relasi `member`, `petugas` (`user`), dan daftar `books` (`loanItems.book`).

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": [
    {
      "id": 1,
      "member": {
        "id": 3,
        "nama": "Zelaya Siregar"
      },
      "petugas": {
        "id": 3,
        "name": "Ahmad Fauzi"
      },
      "tanggal_pinjam": "2026-10-28",
      "tanggal_kembali": "2026-11-04",
      "tanggal_dikembalikan": null,
      "status": "dipinjam",
      "books": [
        {
          "id": 16,
          "judul": "Genetika Modern"
        }
      ]
    }
  ],
  "links": {
    "first": "http://localhost/api/loans?page=1",
    "last": "http://localhost/api/loans?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 10,
    "to": 10,
    "total": 10
  }
}
```

---

### 3.2 `POST /api/loans`
Mencatat transaksi peminjaman baru untuk satu atau beberapa buku sekaligus.

**Request Body (JSON):**
```json
{
  "member_id": 1,
  "user_id": 2,
  "tanggal_pinjam": "2026-11-06",
  "tanggal_kembali": "2026-11-13",
  "book_ids": [2, 3]
}
```

**Contoh Response Sukses (`201 Created`):**
```json
{
  "data": {
    "id": 11,
    "member": {
      "id": 1,
      "nama": "Maryanto Gunawan"
    },
    "petugas": {
      "id": 2,
      "name": "Siti Rahmawati"
    },
    "tanggal_pinjam": "2026-11-06",
    "tanggal_kembali": "2026-11-13",
    "tanggal_dikembalikan": null,
    "status": "dipinjam",
    "books": [
      {
        "id": 2,
        "judul": "Dasar-Dasar Termodinamika"
      },
      {
        "id": 3,
        "judul": "Wonder Wayang"
      }
    ]
  }
}
```

**Contoh Response Gagal Validasi (`422 Unprocessable Entity`):**
```json
{
  "message": "Anggota wajib dipilih. (and 4 more errors)",
  "errors": {
    "member_id": ["Anggota wajib dipilih."],
    "user_id": ["Petugas (user_id) wajib diisi."],
    "tanggal_pinjam": ["Tanggal pinjam wajib diisi."],
    "tanggal_kembali": ["Tanggal kembali wajib diisi."],
    "book_ids": ["Pilih minimal satu buku."]
  }
}
```

---

### 3.3 `PUT /api/loans/{id}/kembalikan`
Mengubah status transaksi peminjaman menjadi `"dikembalikan"` dan mencatat tanggal pengembalian otomatis hari ini.

**Contoh Response Sukses (`200 OK`):**
```json
{
  "data": {
    "id": 1,
    "member": {
      "id": 3,
      "nama": "Zelaya Siregar"
    },
    "petugas": {
      "id": 3,
      "name": "Ahmad Fauzi"
    },
    "tanggal_pinjam": "2026-10-28",
    "tanggal_kembali": "2026-11-04",
    "tanggal_dikembalikan": "2026-11-06",
    "status": "dikembalikan",
    "books": [
      {
        "id": 16,
        "judul": "Genetika Modern"
      }
    ]
  }
}
```

---

## 4. Endpoint Stats

### 4.1 `GET /api/stats`
Mengembalikan rekap statistik perpustakaan untuk dikonsumsi kartu dashboard.

**Contoh Response Sukses (`200 OK`):**
```json
{
  "total_buku": 20,
  "total_anggota": 15,
  "peminjaman_aktif": 3
}
```

