# FlipPlay — Platform Katalog Media & Creator Studio

FlipPlay adalah aplikasi web katalog media digital yang memisahkan arsitektur backend REST API dan frontend client-side. Pengguna umum dapat menjelajahi katalog media, melakukan pencarian, membuat akun, dan mengelola daftar koleksi pribadi, sedangkan pengguna dengan role `creator` memiliki akses ke **Creator Studio** untuk mengelola data media lengkap dengan unggahan gambar thumbnail.

## Teknologi yang Digunakan

- **Backend**: Laravel 12 (PHP 8.2+)
- **Database**: MySQL (`flipplay_api`)
- **Autentikasi**: JSON Web Token / JWT (`php-open-source-saver/jwt-auth`)
- **Frontend**: HTML5, CSS3, dan Vanilla JavaScript (Fetch API, LocalStorage, IntersectionObserver)

---

## Panduan Instalasi & Menjalankan Proyek

### 1. Menjalankan Backend (`demo modul 4`)

Pastikan PHP 8.2+, Composer, dan MySQL sudah berjalan di perangkat Anda, lalu buat database kosong bernama `flipplay_api`.

```bash
cd "demo modul 4"

# Install dependensi PHP
composer install

# Salin file konfigurasi lingkungan (lewati jika .env sudah tersedia)
cp .env.example .env

# Generate application key dan JWT secret
php artisan key:generate
php artisan jwt:secret

# Jalankan migrasi dan seeder (akun demo & katalog media awal)
php artisan migrate --seed

# Buat symlink public storage agar thumbnail_url dapat diakses browser
php artisan storage:link

# Bersihkan cache konfigurasi
php artisan config:clear

# Jalankan server backend pada http://127.0.0.1:8000
php artisan serve
```

Backend API akan aktif di `http://127.0.0.1:8000/api`.

### 2. Menjalankan Frontend (`frontend-flipplay`)

1. Buka folder `frontend-flipplay` di Visual Studio Code.
2. Pastikan konfigurasi `API_BASE_URL` di `js/config.js` mengarah ke `http://127.0.0.1:8000/api`.
3. Jalankan `index.html` menggunakan ekstensi **Live Server** (klik kanan `index.html` -> **Open with Live Server**).
4. Akses aplikasi melalui browser pada `http://127.0.0.1:5500` atau `http://localhost:5500`.

---

## Akun Demo (Seeder)

Akun berikut otomatis dibuat melalui `DatabaseSeeder` dan `CreatorSeeder`:

| Nama | Email | Password | Role | Akses Utama |
| :--- | :--- | :--- | :--- | :--- |
| Althof | `althof@flipplay.test` | `password123` | `user` | Katalog media publik & manajemen koleksi pribadi |
| Creator FlipPlay | `creator@flipplay.test` | `password123` | `creator` | Katalog media, koleksi pribadi & Creator Studio (CRUD media) |

---

## Dokumentasi Endpoint API

Base URL: `http://127.0.0.1:8000`

| Method | Endpoint | Auth | Role | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Tidak | Publik | Mendaftarkan akun pengguna baru (role default `user`). |
| `POST` | `/api/auth/login` | Tidak | Publik | Autentikasi email & password untuk mendapatkan JWT `access_token` dan data user. |
| `GET` | `/api/auth/me` | Ya (Bearer JWT) | `user`, `creator` | Mengambil profil pengguna yang sedang login. |
| `POST` | `/api/auth/logout` | Ya (Bearer JWT) | `user`, `creator` | Mengakhiri sesi dan memasukkan token JWT aktif ke blacklist. |
| `GET` | `/api/media` | Tidak | Publik | Mengambil daftar katalog media publik dengan pagination (`?page=`) dan pencarian judul (`?search=`). |
| `GET` | `/api/media/{media}` | Tidak | Publik | Mengambil detail satu media beserta relasi pengguna yang mengoleksinya. |
| `GET` | `/api/users/{user}/collection` | Ya (Bearer JWT) | `user`, `creator` | Mengambil data pengguna beserta daftar media dalam koleksinya. |
| `POST` | `/api/users/{user}/collection` | Ya (Bearer JWT) | `user`, `creator` | Menambahkan media ke koleksi pengguna (payload JSON: `media_id`). |
| `DELETE` | `/api/users/{user}/collection/{media}` | Ya (Bearer JWT) | `user`, `creator` | Menghapus media tertentu dari koleksi pengguna. |
| `GET` | `/api/creator-studio/media` | Ya (Bearer JWT) | `creator` | Mengambil daftar media untuk halaman Creator Studio (terpaginasi, mendukung `?page=` dan `?search=`). |
| `POST` | `/api/creator-studio/media` | Ya (Bearer JWT) | `creator` | Menambahkan media baru dengan dukungan `multipart/form-data` untuk upload `thumbnail`. |
| `GET` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Mengambil detail satu media di Creator Studio. |
| `PUT` / `PATCH` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Memperbarui data dan/atau thumbnail media (untuk `FormData`, kirim via `POST` dengan field `_method=PATCH`). |
| `DELETE` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Menghapus media beserta file thumbnail terkait dari storage publik. |
