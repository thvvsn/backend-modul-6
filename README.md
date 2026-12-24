<div align="center">

# ▶ FlipPlay Backend REST API

### Layanan Backend Katalog Media Digital, Koleksi Pribadi & Creator Studio berbasis Laravel + JWT

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=flat-square&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net)
[![Auth](https://img.shields.io/badge/Auth-JWT%20Bearer%20Token-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://github.com/PHP-Open-Source-Saver/jwt-auth)
[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com)
[![API](https://img.shields.io/badge/API-RESTful%20JSON-0EA5E9?style=flat-square)](#dokumentasi-endpoint-api-lengkap)
[![CORS](https://img.shields.io/badge/CORS-Enabled-10B981?style=flat-square)](#keamanan--troubleshooting-umum)
[![Testing](https://img.shields.io/badge/Testing-Postman%20v2.1-FF6C37?style=flat-square&logo=postman&logoColor=white)](#panduan-pengujian-api-dengan-postman)

<br />

**Achmad Althof Avisena** (`202410370110306`)  
Praktikum Pemrograman Web — Laboratorium Informatika, Universitas Muhammadiyah Malang

<br />

[Arsitektur](#-gambaran-umum--arsitektur-sistem) •
[Roadmap](#-alur-pengerjaan--evolusi-pengembangan) •
[Fitur](#-daftar-fitur-utama--cara-penggunaan) •
[Codebase](#-dokumentasi-rinci-fungsi-class--method) •
[ERD](#-skema-database--entity-relationship-diagram-erd) •
[API Docs](#-dokumentasi-endpoint-api-lengkap) •
[Instalasi](#-panduan-instalasi-konfigurasi--cara-menjalankan) •
[Postman](#-panduan-pengujian-api-dengan-postman)

<br />

**Repository Backend:** [`https://github.com/thvvsn/backend-modul-6.git`](https://github.com/thvvsn/backend-modul-6.git)  
**Repository Frontend:** [`https://github.com/thvvsn/frontend-modul-6.git`](https://github.com/thvvsn/frontend-modul-6.git)

</div>

---

## Daftar Isi

1. [Gambaran Umum & Arsitektur Sistem](#-gambaran-umum--arsitektur-sistem)
2. [Alur Pengerjaan & Evolusi Pengembangan](#-alur-pengerjaan--evolusi-pengembangan)
3. [Daftar Fitur Utama & Cara Penggunaan](#-daftar-fitur-utama--cara-penggunaan)
4. [Struktur Direktori Proyek Lengkap](#-struktur-direktori-proyek-lengkap)
5. [Dokumentasi Rinci Fungsi, Class & Method](#-dokumentasi-rinci-fungsi-class--method)
6. [Skema Database & Entity Relationship Diagram (ERD)](#-skema-database--entity-relationship-diagram-erd)
7. [Dokumentasi Endpoint API Lengkap](#-dokumentasi-endpoint-api-lengkap)
8. [Panduan Instalasi, Konfigurasi & Cara Menjalankan](#-panduan-instalasi-konfigurasi--cara-menjalankan)
9. [Akun Demo](#-akun-demo)
10. [Panduan Pengujian API dengan Postman](#-panduan-pengujian-api-dengan-postman)
11. [Keamanan & Troubleshooting Umum](#-keamanan--troubleshooting-umum)
12. [Catatan Pengembangan UAP](#-catatan-pengembangan-uap)

---

## 🌐 Gambaran Umum & Arsitektur Sistem

**FlipPlay Backend REST API** adalah layanan backend berbasis **Laravel 12** yang menyediakan seluruh logika bisnis, persistensi data, autentikasi *stateless*, otorisasi berbasis peran (*RBAC*), dan manajemen penyimpanan berkas untuk ekosistem **FlipPlay**.

Backend ini dirancang terpisah (*decoupled*) dari antarmuka pengguna (**FlipPlay Web Frontend** berbasis HTML5, CSS3, dan Vanilla JavaScript). Komunikasi antar keduanya dilakukan melalui **RESTful JSON API** dengan dukungan **CORS** dan **JWT Bearer Token**:

- **Pengunjung Publik** dapat mengakses katalog media, melakukan pencarian berdasarkan judul, serta melihat detail media tanpa login.
- **Pengguna Terautentikasi (`user`)** dapat melihat profil sendiri, mengelola daftar koleksi pribadi (relasi *many-to-many* antara `users` dan `media`), dan melakukan logout dengan invalidasi token (*blacklist*).
- **Kontributor (`creator`)** memiliki akses penuh ke **Creator Studio** (`/api/creator-studio/media`) untuk membuat, memperbarui, dan menghapus media lengkap dengan unggahan gambar thumbnail yang disajikan melalui *public storage symlink*.

### Diagram Arsitektur Sistem

```mermaid
flowchart LR
    A["Browser / Frontend\n(Live Server :5500)"] -->|HTTP JSON / FormData| B["CORS & API Routes\n(Laravel :8000/api)"]
    B --> C["JWT Auth & Role Middleware\n(auth:api & CheckRole)"]
    C --> D["FormRequest Validation\n(422 JSON Errors)"]
    D --> E["Controllers & API Resources\n(Auth, Media, User)"]
    E --> F["Eloquent Models\n(User <-> Media)"]
    F --> G[("MySQL Database\n(flipplay_api)")]
    E --> H[("Public Storage\n(storage/app/public/thumbnails)")]
    H -.->|Symlink public/storage| A
```

### Tech Stack & Dependensi Utama

Berdasarkan [`composer.json`](./composer.json):

| Komponen | Paket / Teknologi | Versi | Peran |
| :--- | :--- | :--- | :--- |
| **Runtime** | PHP | `^8.2` | Bahasa pemrograman server-side |
| **Framework** | `laravel/framework` | `^12.0` | Core framework REST API, routing, Eloquent ORM, storage |
| **Autentikasi JWT** | `php-open-source-saver/jwt-auth` | `^2.8` | Penerbitan, verifikasi, dan blacklisting JWT (HS256) |
| **Database** | MySQL | `8.x` / MariaDB | Basis data relasional (`flipplay_api`) |
| **API Token (Bawaan)** | `laravel/sanctum` | `^4.0` | Dependensi bawaan instalasi API Laravel 12 |
| **REPL / Debug** | `laravel/tinker` | `^2.10.1` | Interaksi CLI terhadap model & query Eloquent |
| **Code Style & Testing** | `laravel/pint`, `phpunit/phpunit` | `^1.24`, `^11.5.50` | Formatter kode PHP & framework pengujian |

---

## 🗺️ Alur Pengerjaan & Evolusi Pengembangan

Pengembangan FlipPlay Backend dilakukan secara bertahap mengikuti kurikulum praktikum hingga siap menghadapi Development Challenge UAP:

1. **Tahap 1 — Fondasi Backend & Database (Modul 4)**
   - Merancang skema relasional tabel `media` dan pivot table `media_user` (*Many-to-Many* dengan `cascadeOnDelete()`).
   - Mengimplementasikan Model Eloquent (`Media` & `User`), `DatabaseSeeder`, `StoreMediaRequest`, `MediaResource`, `UserResource`, `MediaController`, dan `UserController`.
   - Membangun endpoint CRUD media, pencarian `?search=`, pagination (`paginate(10)`), dan manajemen koleksi pribadi (`attach` / `detach`).
2. **Tahap 2 — Autentikasi JWT, RBAC & Upload File (Modul 5)**
   - Menginstal dan mengonfigurasi `php-open-source-saver/jwt-auth` dengan guard `api` (`driver: jwt`) dan `JWTSubject` pada model `User`.
   - Menambahkan kolom `role` pada tabel `users` (default `'user'`, dikecualikan dari `$fillable` untuk mencegah *mass assignment*), membuat `CreatorSeeder`, dan membangun middleware variadic `CheckRole`.
   - Mengelompokkan route menjadi **Public**, **Protected (`auth:api`)**, dan **Creator Studio (`auth:api` → `role:creator`)**.
   - Menambahkan kolom `thumbnail_path`, validasi file gambar (`jpg`, `jpeg`, `png`, `webp`, maks 2MB), pengelolaan lifecycle file di disk `public`, `storage:link`, serta menyusun 21 skenario pengujian di Postman Collection.
3. **Tahap 3 — Integrasi Full-Stack & Hardening (Modul 6)**
   - Mempublikasikan `config/cors.php` agar frontend di port terpisah (`:5500`) dapat mengakses API secara aman.
   - Menyelaraskan `APP_URL=http://127.0.0.1:8000` agar `thumbnail_url` valid diakses langsung oleh browser.
   - Menambahkan `redirectGuestsTo` dan `shouldRenderJsonWhen` pada `bootstrap/app.php` agar error `401`, `403`, `404`, dan `422` selalu konsisten berformat JSON tanpa error `Route [login] not defined`.
   - Melengkapi `.env.example`, merapikan Postman Collection, dan menyusun dokumentasi teknis.
4. **Tahap 4 — Kesiapan Pra-UAP**
   - Pemisahan tanggung jawab (*separation of concerns*) antara Controller, FormRequest, Middleware, Model, dan API Resource memudahkan penambahan fitur baru tanpa merusak endpoint existing saat UAP.

### Diagram Alur Kerja Aplikasi End-to-End

```mermaid
sequenceDiagram
    autonumber
    participant Client as Frontend / Postman
    participant API as Laravel API & Middleware
    participant DB as MySQL & Public Storage

    Note over Client,DB: 1. Login JWT & Akses Protected Route
    Client->>API: POST /api/auth/login (email, password)
    API->>DB: Verifikasi kredensial user
    DB-->>API: Data user valid
    API-->>Client: 200 OK { access_token, token_type, expires_in, user }
    Client->>API: GET /api/auth/me (Authorization: Bearer token)
    API-->>Client: 200 OK { data: { id, name, email, role } }

    Note over Client,DB: 2. Role Guard (RBAC)
    Client->>API: POST /api/creator-studio/media (Bearer token role=user)
    API-->>Client: 403 Forbidden (Akses ditolak)
    Client->>API: POST /api/creator-studio/media (Bearer token role=creator)
    API-->>Client: Diizinkan masuk ke MediaController

    Note over Client,DB: 3. Upload / Update Media & Thumbnail
    Client->>API: POST /api/creator-studio/media/{id} (FormData: _method=PATCH, thumbnail)
    API->>DB: Hapus thumbnail lama, simpan file baru di storage/app/public/thumbnails & update record
    DB-->>API: Record media terbaru
    API-->>Client: 200 OK { data: { ..., thumbnail_path, thumbnail_url } }

    Note over Client,DB: 4. Logout & Invalidasi Token
    Client->>API: POST /api/auth/logout (Authorization: Bearer token)
    API-->>Client: 200 OK { message: "Logout berhasil" } (Token masuk blacklist)
    Client->>API: GET /api/auth/me (Bearer token lama)
    API-->>Client: 401 Unauthorized
```

---

## ✨ Daftar Fitur Utama & Cara Penggunaan

1. **Katalog Media Publik**
   - **Cara penggunaan:** Kirim `GET /api/media` untuk melihat daftar media (10 data per halaman). Tambahkan `?search=kata_kunci` untuk memfilter judul atau `?page=2` untuk berpindah halaman. Kirim `GET /api/media/{id}` untuk melihat detail media beserta daftar user yang mengoleksinya.
2. **Autentikasi Berbasis JWT**
   - **Cara penggunaan:** Daftar akun baru lewat `POST /api/auth/register` (role otomatis `'user'`), lalu login via `POST /api/auth/login` untuk memperoleh `access_token`. Sertakan header `Authorization: Bearer <access_token>` pada setiap endpoint terproteksi. Gunakan `GET /api/auth/me` untuk cek profil aktif dan `POST /api/auth/logout` untuk mem-blacklist token.
3. **Role-Based Access Control (RBAC)**
   - **Cara penggunaan:** Sistem membedakan dua peran: `user` (default saat registrasi) dan `creator` (dibuat melalui `CreatorSeeder`). Endpoint di bawah `/api/creator-studio/*` dilindungi secara berantai oleh `auth:api` kemudian `role:creator`.
4. **Manajemen Koleksi Pribadi (`User Collection`)**
   - **Cara penggunaan:** Setelah login, kirim `GET /api/users/{user}/collection` untuk melihat koleksi, `POST /api/users/{user}/collection` dengan body `{"media_id": 1}` untuk menyimpan media (mengembalikan `409 Conflict` jika sudah tersimpan), dan `DELETE /api/users/{user}/collection/{media}` untuk menghapusnya (`404` jika tidak ada di koleksi).
5. **Creator Studio CRUD**
   - **Cara penggunaan:** Login menggunakan akun `creator`, lalu kelola media melalui `/api/creator-studio/media` (`GET`, `POST`, `GET/{media}`, `PUT/PATCH/{media}`, `DELETE/{media}`).
6. **Manajemen Upload Thumbnail**
   - **Cara penggunaan:** Kirim request `multipart/form-data` dengan field `thumbnail` bertipe gambar (`jpg`, `jpeg`, `png`, `webp`) maksimal `2MB`. File otomatis disimpan di `storage/app/public/thumbnails/` dan dapat diakses lewat field `thumbnail_url` di JSON respons. Saat thumbnail diperbarui (`POST` dengan `_method=PATCH`) atau media dihapus (`DELETE`), file lama otomatis dihapus dari disk `public`.
7. **Standarisasi Respons Error & Keamanan**
   - Seluruh error API (`401`, `403`, `404`, `422`) dikembalikan dalam format JSON. Pesan validasi `422` menggunakan bahasa Indonesia yang konsisten per field. Kredensial sensitif disimpan di `.env` (diabaikan oleh `.gitignore`).

---

## 📁 Struktur Direktori Proyek Lengkap

```text
demo modul 4/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AuthController.php          # Register, Login JWT, Me, Logout (blacklist)
│   │   │   ├── Controller.php              # Base controller abstrak Laravel
│   │   │   ├── MediaController.php         # CRUD media, pencarian, pagination, upload/hapus thumbnail
│   │   │   └── UserController.php          # Lihat, tambah (attach), dan hapus (detach) koleksi user
│   │   ├── Middleware/
│   │   │   └── CheckRole.php               # Middleware RBAC variadic (...$roles) -> 401 / 403 JSON
│   │   ├── Requests/
│   │   │   ├── LoginRequest.php            # Validasi input login (email, password)
│   │   │   ├── RegisterRequest.php         # Validasi input registrasi (name, email unique, password min:8)
│   │   │   └── StoreMediaRequest.php       # Validasi POST/PUT/PATCH media + file thumbnail
│   │   └── Resources/
│   │       ├── MediaResource.php           # Transformasi JSON media (termasuk thumbnail_url & whenLoaded users)
│   │       └── UserResource.php            # Transformasi JSON user (termasuk role & whenLoaded collection)
│   ├── Models/
│   │   ├── Media.php                       # Model Eloquent tabel media + relasi belongsToMany(User)
│   │   └── User.php                        # Model Authenticatable + JWTSubject + relasi belongsToMany(Media)
│   └── Providers/
│       └── AppServiceProvider.php          # Service provider utama aplikasi
├── bootstrap/
│   └── app.php                             # Routing API, alias middleware 'role', redirectGuestsTo, shouldRenderJsonWhen
├── config/
│   ├── auth.php                            # Konfigurasi guard 'api' dengan driver 'jwt'
│   ├── cors.php                            # Konfigurasi CORS (paths api/*, allowed_origins ['*'])
│   ├── filesystems.php                     # Konfigurasi disk 'public' & symlink public/storage
│   └── jwt.php                             # Konfigurasi package php-open-source-saver/jwt-auth
├── database/
│   ├── migrations/
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   ├── 0001_01_01_000002_create_jobs_table.php
│   │   ├── 2026_11_22_153657_create_personal_access_tokens_table.php
│   │   ├── 2026_11_22_154945_create_media_table.php
│   │   ├── 2026_11_22_155018_create_media_user_table.php
│   │   ├── 2026_12_03_141500_add_role_to_users_table.php
│   │   └── 2026_12_03_141501_add_thumbnail_path_to_media_table.php
│   └── seeders/
│       ├── CreatorSeeder.php               # Seeder akun creator (idempoten via firstOrNew)
│       └── DatabaseSeeder.php              # Seeder user demo, 3 media awal & pemanggilan CreatorSeeder
├── public/
│   ├── index.php                           # Entry point HTTP Laravel
│   └── storage -> ../storage/app/public    # Symlink akses publik file thumbnail
├── routes/
│   ├── api.php                             # Definisi seluruh 14 endpoint REST API
│   └── web.php                             # Route web default
├── storage/
│   └── app/public/thumbnails/              # Direktori penyimpanan fisik file gambar thumbnail
├── .env.example                            # Template variabel lingkungan (MySQL, APP_URL, JWT)
├── .gitignore                              # Mengabaikan .env, /vendor, /node_modules, .DS_Store, dll.
├── composer.json                           # Metadata proyek & dependensi PHP
├── FlipPlay Modul 5.postman_collection.json # Koleksi Postman v2.1 (21 skenario uji)
└── README.md                               # Dokumentasi proyek ini
```

---

## 🔍 Dokumentasi Rinci Fungsi, Class & Method

### 1. Controllers (`app/Http/Controllers/`)

#### `AuthController`
| Method | Parameter | Alur Logika Singkat | Respons |
| :--- | :--- | :--- | :--- |
| `guard()` *(private)* | — | Mengambil instance `auth('api')` dan memastikan bertipe `JWTGuard`. | `JWTGuard` |
| `register()` | `RegisterRequest $request` | Membuat user baru hanya dari `name`, `email`, dan `Hash::make(password)` (mengabaikan field `role`), lalu memanggil `$user->refresh()` agar default `role = 'user'` termuat. | `201 Created` (`message`, `user`) |
| `login()` | `LoginRequest $request` | Memverifikasi kredensial melalui `$this->guard()->attempt(...)`. Jika gagal kembalikan `401`. Jika valid kembalikan token JWT beserta TTL dan `UserResource`. | `200 OK` / `401 Unauthorized` |
| `me()` | — | Mengambil profil pengguna yang sedang terautentikasi dari `$this->guard()->user()`. | `200 OK` (`UserResource`) |
| `logout()` | — | Memanggil `$this->guard()->logout()` agar token JWT aktif masuk ke daftar *blacklist*. | `200 OK` (`message`) |

#### `MediaController`
| Method | Parameter | Alur Logika Singkat | Respons |
| :--- | :--- | :--- | :--- |
| `index()` | `Request $request` | Query `Media`, menerapkan filter `where('title', 'LIKE', ...)` jika query `?search=` terisi, lalu `paginate(10)`. | `200 OK` (`MediaResource::collection`) |
| `store()` | `StoreMediaRequest $request` | Mengambil data tervalidasi kecuali `thumbnail`. Jika ada file `thumbnail`, simpan ke `thumbnails` di disk `public` lalu buat record `Media`. | `201 Created` (`MediaResource`) |
| `show()` | `Media $media` | Route Model Binding + eager loading `$media->load('users')`. | `200 OK` (`MediaResource`) / `404` |
| `update()` | `StoreMediaRequest $request`, `Media $media` | Jika ada file `thumbnail` baru, hapus file lama di disk `public` (bila ada), simpan file baru, lalu update record `Media`. | `200 OK` (`MediaResource`) |
| `destroy()` | `Media $media` | Menghapus file `thumbnail_path` di disk `public` (bila ada), lalu menghapus record `Media` dari database. | `200 OK` (`message`) |

#### `UserController`
| Method | Parameter | Alur Logika Singkat | Respons |
| :--- | :--- | :--- | :--- |
| `showCollection()` | `User $user` | Eager load `$user->load('media')` lalu format via `UserResource`. | `200 OK` (`UserResource`) |
| `addToCollection()` | `Request $request`, `User $user` | Validasi `media_id` (`required`, `exists:media,id`). Jika media sudah ada di pivot user kembalikan `409`; jika belum jalankan `$user->media()->attach(...)`. | `200 OK` / `409 Conflict` / `422` |
| `removeFromCollection()` | `User $user`, `Media $media` | Cek keberadaan media di koleksi user. Jika tidak ada kembalikan `404`; jika ada jalankan `$user->media()->detach($media->id)`. | `200 OK` / `404 Not Found` |

### 2. Middleware (`app/Http/Middleware/`)

- **`CheckRole::handle(Request $request, Closure $next, string ...$roles): Response`**
  - Didaftarkan sebagai alias `'role'` di [`bootstrap/app.php`](./bootstrap/app.php).
  - Memeriksa `$user = auth('api')->user()`. Jika bukan instance `App\Models\User`, langsung mengembalikan JSON `401 Unauthenticated`.
  - Memeriksa `in_array($user->role, $roles, true)`. Jika peran user tidak termasuk dalam parameter `$roles`, langsung mengembalikan JSON `403 Forbidden` dengan pesan `"Akses ditolak. Anda tidak memiliki izin untuk mengakses resource ini."`.
  - Jika lolos, meneruskan request ke `$next($request)`.

### 3. Models & Relasi Eloquent (`app/Models/`)

| Model | `$fillable` | `$hidden` / `$casts` | Relasi & Kontrak |
| :--- | :--- | :--- | :--- |
| **`User`** | `['name', 'email', 'password']` *(kolom `role` sengaja dikecualikan)* | `$hidden`: `['password', 'remember_token']` <br> `casts()`: `email_verified_at` (`datetime`), `password` (`hashed`) | Implements `JWTSubject` (`getJWTIdentifier()`, `getJWTCustomClaims()`). <br> `media()`: `belongsToMany(Media::class)->withTimestamps()`. |
| **`Media`** | `['title', 'type', 'genre', 'duration_minutes', 'thumbnail_path']` | `$casts`: `['duration_minutes' => 'integer']` | `users()`: `belongsToMany(User::class)->withTimestamps()`. |

### 4. Form Requests & Aturan Validasi (`app/Http/Requests/`)

| Request Class | Aturan Validasi (`rules()`) | Catatan Khusus |
| :--- | :--- | :--- |
| **`RegisterRequest`** | `name`: `required\|string\|max:255` <br> `email`: `required\|string\|email\|max:255\|unique:users,email` <br> `password`: `required\|string\|min:8` | Pesan error berbahasa Indonesia (`422`). |
| **`LoginRequest`** | `email`: `required\|string\|email` <br> `password`: `required\|string` | Pesan error berbahasa Indonesia (`422`). |
| **`StoreMediaRequest`** | `title`: `required/sometimes\|string\|max:255\|unique` <br> `type`: `required/sometimes\|string\|max:50` <br> `genre`: `required/sometimes\|string\|max:100` <br> `duration_minutes`: `nullable\|integer\|min:1` <br> `thumbnail`: `nullable\|image\|mimes:jpg,jpeg,png,webp\|max:2048` | Menggunakan `sometimes` saat `PATCH` dan `Rule::unique('media', 'title')->ignore($this->route('media'))` saat `PUT`/`PATCH`. |

### 5. API Resources (`app/Http/Resources/`)

- **`MediaResource`**: Mengembalikan `id`, `title`, `type`, `genre`, `duration_minutes`, `thumbnail_path`, `thumbnail_url` (`$this->thumbnail_path ? asset('storage/' . $this->thumbnail_path) : null`), dan `users` (`UserResource::collection($this->whenLoaded('users'))`).
- **`UserResource`**: Mengembalikan `id`, `name`, `email`, `role`, dan `collection` (`MediaResource::collection($this->whenLoaded('media'))`). Penggunaan `whenLoaded()` mencegah *N+1 query* dan *infinite recursion* antara `User` dan `Media`.

### 6. Database Seeders (`database/seeders/`)

- **`DatabaseSeeder`**: Membuat user biasa `Althof` (`althof@flipplay.test`) dengan `firstOrCreate`, mengisi 3 film awal (`Inception`, `The Batman`, `Interstellar`), lalu memanggil `CreatorSeeder::class`.
- **`CreatorSeeder`**: Membuat atau memperbarui akun `Creator FlipPlay` (`creator@flipplay.test`) dengan `firstOrNew` dan meng-assign `$creator->role = 'creator'` secara langsung agar aman dijalankan berulang.

---

## 🗄️ Skema Database & Entity Relationship Diagram (ERD)

### Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
        timestamp email_verified_at
        string password
        string role
        string remember_token
        timestamp created_at
        timestamp updated_at
    }

    MEDIA {
        bigint id PK
        string title UK
        string type
        string genre
        int duration_minutes
        string thumbnail_path
        timestamp created_at
        timestamp updated_at
    }

    MEDIA_USER {
        bigint id PK
        bigint media_id FK
        bigint user_id FK
        timestamp created_at
        timestamp updated_at
    }

    USERS ||--o{ MEDIA_USER : "memiliki koleksi"
    MEDIA ||--o{ MEDIA_USER : "dikoleksi oleh"
```

### Ringkasan Tabel Utama

| Tabel | Kolom | Tipe Data | Constraint / Default | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| **`users`** | `id`, `name`, `email`, `email_verified_at`, `password`, `role`, `remember_token`, `timestamps` | `bigint`, `varchar`, `timestamp` | `id` PK, `email` UNIQUE, `role` DEFAULT `'user'` | Menyimpan data pengguna & peran RBAC |
| **`media`** | `id`, `title`, `type`, `genre`, `duration_minutes`, `thumbnail_path`, `timestamps` | `bigint`, `varchar`, `int`, `timestamp` | `id` PK, `title` UNIQUE, `type` DEFAULT `'movie'`, `duration_minutes` & `thumbnail_path` NULLABLE | Menyimpan katalog media & path thumbnail |
| **`media_user`** | `id`, `media_id`, `user_id`, `timestamps` | `bigint`, `timestamp` | `id` PK, `media_id` FK → `media.id` (`CASCADE`), `user_id` FK → `users.id` (`CASCADE`) | Pivot table relasi *Many-to-Many* koleksi user |

*(Selain 3 tabel domain di atas, terdapat tabel sistem bawaan Laravel: `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, dan `personal_access_tokens`.)*

---

## 📡 Dokumentasi Endpoint API Lengkap

Base URL lokal: `http://127.0.0.1:8000`  
Header yang disarankan pada semua request: `Accept: application/json`

### Tabel Ringkasan Seluruh Endpoint (`routes/api.php`)

| Method | Endpoint | Auth | Role | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Tidak | Publik | Mendaftarkan akun pengguna baru (role otomatis `user`). |
| `POST` | `/api/auth/login` | Tidak | Publik | Login email & password untuk mendapatkan JWT `access_token`. |
| `GET` | `/api/media` | Tidak | Publik | Daftar katalog media terpaginasi (`?page=`, `?search=`). |
| `GET` | `/api/media/{media}` | Tidak | Publik | Detail satu media beserta daftar user yang mengoleksinya. |
| `GET` | `/api/auth/me` | Ya (Bearer JWT) | `user`, `creator` | Mengambil data profil user yang sedang terautentikasi. |
| `POST` | `/api/auth/logout` | Ya (Bearer JWT) | `user`, `creator` | Mengakhiri sesi dan memasukkan token aktif ke blacklist. |
| `GET` | `/api/users/{user}/collection` | Ya (Bearer JWT) | `user`, `creator` | Melihat daftar media dalam koleksi milik user tertentu. |
| `POST` | `/api/users/{user}/collection` | Ya (Bearer JWT) | `user`, `creator` | Menambahkan media ke koleksi user (`409` jika duplikat). |
| `DELETE` | `/api/users/{user}/collection/{media}` | Ya (Bearer JWT) | `user`, `creator` | Menghapus media dari koleksi user (`404` jika tidak ada). |
| `GET` | `/api/creator-studio/media` | Ya (Bearer JWT) | `creator` | Daftar media di Creator Studio (`?page=`, `?search=`). |
| `POST` | `/api/creator-studio/media` | Ya (Bearer JWT) | `creator` | Menambah media baru (mendukung `multipart/form-data` thumbnail). |
| `GET` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Detail satu media di Creator Studio. |
| `PUT` / `PATCH` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Memperbarui data & thumbnail media (`POST` + `_method=PATCH` untuk file). |
| `DELETE` | `/api/creator-studio/media/{media}` | Ya (Bearer JWT) | `creator` | Menghapus media dan file thumbnail terkait dari storage publik. |

---

### Detail & Contoh Payload per Kelompok Endpoint

<details>
<summary><strong>1. Public Endpoints (Katalog Media Publik)</strong></summary>

- **Header:** `Accept: application/json`
- **Contoh Request:** `GET /api/media?search=Inception&page=1`
- **Contoh Response Sukses (`200 OK`):**
```json
{
  "data": [
    {
      "id": 1,
      "title": "Inception",
      "type": "movie",
      "genre": "Sci-Fi",
      "duration_minutes": 148,
      "thumbnail_path": null,
      "thumbnail_url": null
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/media?page=1",
    "last": "http://127.0.0.1:8000/api/media?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 10,
    "total": 1
  }
}
```
</details>

<details>
<summary><strong>2. Auth Endpoints (Register, Login, Me, Logout)</strong></summary>

- **Header:** `Accept: application/json`, `Content-Type: application/json` (+ `Authorization: Bearer <token>` untuk `/auth/me` dan `/auth/logout`)
- **Contoh Request `POST /api/auth/login`:**
```json
{
  "email": "althof@flipplay.test",
  "password": "password123"
}
```
- **Contoh Response Sukses (`200 OK`):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "token_type": "bearer",
  "expires_in": 3600,
  "user": {
    "id": 1,
    "name": "Althof",
    "email": "althof@flipplay.test",
    "role": "user"
  }
}
```
- **Contoh Response Error Login Gagal (`401 Unauthorized`):**
```json
{
  "message": "Email atau password salah."
}
```
- **Contoh Response Error Validasi Register (`422 Unprocessable Entity`):**
```json
{
  "message": "Email sudah terdaftar. (and 1 more error)",
  "errors": {
    "email": ["Email sudah terdaftar."],
    "password": ["Password minimal 8 karakter."]
  }
}
```
</details>

<details>
<summary><strong>3. User Collection Endpoints (Protected <code>auth:api</code>)</strong></summary>

- **Header:** `Accept: application/json`, `Authorization: Bearer <token>`
- **Contoh Request `POST /api/users/1/collection`:**
```json
{
  "media_id": 1
}
```
- **Contoh Response Sukses (`200 OK`):**
```json
{
  "message": "Media berhasil ditambahkan ke koleksi"
}
```
- **Contoh Response Error Tanpa Token (`401 Unauthorized`):**
```json
{
  "message": "Unauthenticated."
}
```
- **Contoh Response Duplikat (`409 Conflict`):**
```json
{
  "message": "Media sudah ada di koleksi"
}
```
</details>

<details>
<summary><strong>4. Creator Studio Endpoints (Protected <code>auth:api</code> + <code>role:creator</code>)</strong></summary>

- **Header:** `Accept: application/json`, `Authorization: Bearer <creator_token>`
- **Contoh Request `POST /api/creator-studio/media` (`multipart/form-data`):**
  - `title`: `Dune Part Two`
  - `type`: `movie`
  - `genre`: `Sci-Fi`
  - `duration_minutes`: `166`
  - `thumbnail`: *(file gambar `.jpg`/`.jpeg`/`.png`/`.webp`, maks 2MB)*
- **Catatan Update dengan File (`PATCH`):** PHP tidak mem-parsing body `multipart/form-data` pada HTTP `PATCH`. Untuk memperbarui data disertai unggahan file, kirim **`POST /api/creator-studio/media/{media}`** menggunakan `FormData` dengan tambahan field teks `_method = PATCH`.
- **Contoh Response Sukses (`201 Created`):**
```json
{
  "data": {
    "id": 4,
    "title": "Dune Part Two",
    "type": "movie",
    "genre": "Sci-Fi",
    "duration_minutes": 166,
    "thumbnail_path": "thumbnails/AbCdEf123456.jpg",
    "thumbnail_url": "http://127.0.0.1:8000/storage/thumbnails/AbCdEf123456.jpg"
  }
}
```
- **Contoh Response Akses Ditolak Role `user` (`403 Forbidden`):**
```json
{
  "message": "Akses ditolak. Anda tidak memiliki izin untuk mengakses resource ini."
}
```
- **Contoh Response File Upload Tidak Valid (`422 Unprocessable Entity`):**
```json
{
  "message": "File thumbnail harus berupa gambar. (and 1 more error)",
  "errors": {
    "thumbnail": [
      "File thumbnail harus berupa gambar.",
      "Format thumbnail harus jpg, jpeg, png, atau webp."
    ]
  }
}
```
</details>

---

## ⚙️ Panduan Instalasi, Konfigurasi & Cara Menjalankan

### Prasyarat Lingkungan
- **PHP** `>= 8.2`
- **Composer** `2.x`
- **MySQL** (atau **XAMPP**) yang sedang aktif
- **Git** & **Postman Desktop**

### Langkah Instalasi Backend

1. **Clone repository backend**
   ```bash
   git clone https://github.com/thvvsn/backend-modul-6.git
   cd backend-modul-6
   ```
2. **Install dependensi PHP**
   ```bash
   composer install
   ```
   *(Catatan: Jika menggunakan PHP XAMPP tanpa `ext-sodium`, tambahkan flag `--ignore-platform-req=ext-sodium`; algoritma JWT default `HS256` berjalan penuh tanpa `ext-sodium`.)*
3. **Salin dan sesuaikan file `.env`**
   ```bash
   cp .env.example .env
   ```
   Pastikan database kosong bernama `flipplay_api` sudah dibuat di MySQL, lalu verifikasi nilai berikut di `.env`:
   ```env
   APP_URL=http://127.0.0.1:8000
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=flipplay_api
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. **Generate Application Key dan JWT Secret**
   ```bash
   php artisan key:generate
   php artisan jwt:secret
   ```
5. **Jalankan migrasi dan seeder**
   ```bash
   php artisan migrate --seed
   ```
6. **Buat symlink public storage**
   ```bash
   php artisan storage:link
   ```
7. **Jalankan server backend**
   ```bash
   php artisan serve
   ```
   Backend API siap diakses di `http://127.0.0.1:8000/api`.

### Menjalankan Frontend Secara Bersamaan (Full-Stack Modul 6)

8. **Clone dan jalankan FlipPlay Frontend**
   ```bash
   git clone https://github.com/thvvsn/frontend-modul-6.git
   ```
   - Buka folder `frontend-modul-6` di VS Code.
   - Pastikan `API_BASE_URL` di `js/config.js` mengarah ke `http://127.0.0.1:8000/api`.
   - Klik kanan `index.html` → **Open with Live Server** (aktif di `http://127.0.0.1:5500` atau `http://localhost:5500`) sementara `php artisan serve` tetap berjalan di terminal backend.

---

## 👤 Akun Demo

Akun berikut otomatis dibuat melalui [`DatabaseSeeder.php`](./database/seeders/DatabaseSeeder.php) dan [`CreatorSeeder.php`](./database/seeders/CreatorSeeder.php):

| Nama | Email | Password | Role | Hak Akses |
| :--- | :--- | :--- | :--- | :--- |
| **Althof** | `althof@flipplay.test` | `password123` | `user` | Katalog publik, profil (`me`), logout, dan manajemen koleksi pribadi |
| **Creator FlipPlay** | `creator@flipplay.test` | `password123` | `creator` | Seluruh akses `user` + akses penuh **Creator Studio** (CRUD media & upload thumbnail) |

---

## 🧪 Panduan Pengujian API dengan Postman

Koleksi pengujian resmi tersedia di file [`FlipPlay Modul 5.postman_collection.json`](./FlipPlay%20Modul%205.postman_collection.json) (format **Postman Collection v2.1**).

### Cara Import & Menjalankan
1. Buka **Postman Desktop** (jangan gunakan *Postman Web / Cloud Agent* karena Cloud Agent tidak dapat menjangkau server lokal `http://127.0.0.1:8000`).
2. Klik **Import** → pilih file `FlipPlay Modul 5.postman_collection.json`.
3. Pastikan `php artisan serve` dan MySQL sedang berjalan.
4. Jalankan request `Login User` atau `Login Creator` terlebih dahulu, salin nilai `access_token`, lalu masukkan ke tab **Authorization → Bearer Token** (atau simpan di variabel koleksi) untuk request yang terproteksi.
5. Khusus request upload (`Create Media`, `Upload File Invalid`, `Update Media`), pilih file gambar/dokumen dari komputer lokal pada field `thumbnail` di tab **Body → form-data**.

### Ringkasan 4 Folder & 21 Skenario Pengujian

| Folder | Jumlah | Skenario Positif & Negatif yang Diuji |
| :--- | :---: | :--- |
| **Public** | 2 | `List Media` (`200`), `Detail Media` (`200`) |
| **Auth** | 8 | `Register` dengan injeksi `role: creator` tetap jadi `user` (`201`), `Login User` (`200`), `Login Creator` (`200`), `Register Gagal` validasi (`422`), `Login Gagal` salah password (`401`), `Me Tanpa Token` (`401`), `Me dengan token` (`200`), `Logout` blacklist token (`200`) |
| **User** | 5 | `Collection Tanpa Token` (`401`), `Lihat Collection` (`200`), `Tambah ke Collection` (`200`/`409`), `Hapus Collection` (`200`/`404`), `Akses Creator Studio` pakai token user (`403`) |
| **Creator Studio** | 6 | `Lihat Media Creator` (`200`), `Detail Media Creator` (`200`), `Create Media` + upload thumbnail valid (`201`), `Upload File Invalid` non-gambar (`422`), `Update Media` via `POST` + `_method=PATCH` (`200`), `Delete Media` (`200`) |

---

## 🔐 Keamanan & Troubleshooting Umum

### Praktik Keamanan yang Diterapkan
- **Isolasi Rahasia:** File `.env` yang menyimpan `APP_KEY`, `JWT_SECRET`, dan kredensial MySQL tidak di-commit ke Git (terdaftar di `.gitignore`).
- **Password Hashing:** Seluruh password di-hash menggunakan Bcrypt (`Hash::make` & cast `'password' => 'hashed'`).
- **Stateless JWT & Blacklist:** Token diverifikasi setiap request dan langsung di-blacklist saat `POST /api/auth/logout`.
- **Proteksi Mass Assignment RBAC:** Kolom `role` tidak masuk `$fillable` pada model `User` sehingga tidak bisa dimanipulasi lewat payload registrasi.
- **Validasi Upload Ketat:** Hanya menerima tipe gambar (`jpg`, `jpeg`, `png`, `webp`) dengan batas ukuran maksimal `2MB`, serta membersihkan file lama saat update/delete.

### Troubleshooting Cepat

| Kendala | Penyebab Umum | Solusi |
| :--- | :--- | :--- |
| **CORS Error di Browser** | Konfigurasi CORS belum terbaca atau cache config lama | Pastikan `config/cors.php` berisi `'paths' => ['api/*', 'sanctum/csrf-cookie']` & `'allowed_origins' => ['*']`, lalu jalankan `php artisan config:clear`. |
| **Gambar Thumbnail 404** | Symlink belum dibuat atau `APP_URL` tidak menyertakan port `:8000` | Jalankan `php artisan storage:link` dan pastikan `APP_URL=http://127.0.0.1:8000` di `.env`, lalu `php artisan config:clear`. |
| **401 Unauthorized** | Header `Authorization` kosong, token expired, atau token sudah logout | Lakukan `POST /api/auth/login` ulang dan kirim header `Authorization: Bearer <access_token>` terbaru. |
| **422 saat Upload File** | Format file bukan `jpg/jpeg/png/webp` atau ukuran > `2MB` | Gunakan file gambar sesuai format dengan ukuran maksimal 2MB. |
| **SQLSTATE[HY000] [2002] Connection refused** | Layanan MySQL di XAMPP belum dijalankan | Nyalakan modul **MySQL** di XAMPP Control Panel dan pastikan database `flipplay_api` sudah tersedia. |

---

## 📝 Catatan Pengembangan UAP

> *Bagian ini disediakan untuk mendokumentasikan fitur tambahan hasil Development Challenge Pasca-UAP.*

- **Status:** Siap untuk tahap Development Challenge UAP.
- **Catatan Tambahan:** *(Akan diisi setelah implementasi fitur baru pada UAP)*
