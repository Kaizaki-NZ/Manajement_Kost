# Kost Finance

Aplikasi web untuk mencatat keuangan kost: pemasukan, pengeluaran, kategori transaksi, dan ringkasan bulanan dalam bentuk dasbor dan grafik.

## Fitur

- Daftar dan masuk akun (Better Auth)
- Dasbor ringkasan saldo dan grafik transaksi
- Tambah, ubah, dan hapus transaksi
- Riwayat transaksi
- Kategori transaksi, dengan kategori bawaan untuk pengguna baru

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express 5, TypeScript |
| Database | MySQL dengan Drizzle ORM |
| Autentikasi | Better Auth |

## Struktur Folder

```
.
├── index.html        # Dasbor
├── login.html        # Halaman masuk / daftar
├── riwayat.html      # Riwayat transaksi
├── tambah.html       # Form tambah transaksi
├── css/              # Gaya tampilan
├── js/               # Logika frontend dan pemanggil API
└── server/           # Backend Express + Drizzle
    └── src/
        ├── db/           # Skema dan seed database
        ├── lib/          # Koneksi database dan konfigurasi auth
        ├── middleware/   # Middleware autentikasi
        ├── routes/       # Endpoint API
        └── services/     # Logika bisnis
```

## Menjalankan Secara Lokal

### 1. Siapkan database

Buat database MySQL bernama `kost_finance` (misalnya lewat XAMPP / phpMyAdmin).

### 2. Jalankan backend

```bash
cd server
npm install
cp .env.example .env   # lalu sesuaikan isinya
npm run db:push        # membuat tabel dari skema
npm run dev
```

Server berjalan di `http://localhost:3000`. Cek dengan membuka `http://localhost:3000/api/status`.

### 3. Jalankan frontend

Letakkan folder proyek di `htdocs` XAMPP, lalu buka `http://localhost/<nama-folder>/login.html`.

## Endpoint API

Semua endpoint selain `/api/auth/*` dan `/api/status` membutuhkan login.

| Method | Endpoint | Keterangan |
|---|---|---|
| `*` | `/api/auth/*` | Autentikasi (Better Auth) |
| `GET` | `/api/status` | Cek server berjalan |
| `GET, POST` | `/api/kategori` | Daftar dan tambah kategori |
| `PUT, DELETE` | `/api/kategori/:id` | Ubah dan hapus kategori |
| `GET, POST` | `/api/transaksi` | Daftar dan tambah transaksi |
| `GET, PUT, DELETE` | `/api/transaksi/:id` | Detail, ubah, dan hapus transaksi |
| `GET` | `/api/dasbor/ringkasan` | Ringkasan saldo |
| `GET` | `/api/dasbor/grafik` | Data grafik |
| `POST` | `/api/isi-kategori-bawaan` | Isi kategori bawaan untuk pengguna baru |

## Pembuat

Khalil Amin Adillah ([@Kaizaki-NZ](https://github.com/Kaizaki-NZ))
