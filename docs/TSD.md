# Dokumen Spesifikasi Teknis (Technical Specification Document - TSD)

**Nama Proyek:** Sistem Manajemen Terpadu BOAS & RUTH  
**Versi Dokumen:** 2.0.0  
**Status:** Disetujui untuk Implementasi  
**Klasifikasi:** Rahasia — Tim Rekayasa Perangkat Lunak & Operasional  
**Target Rilis:** Rilis Produksi  

---

## 1. Arsitektur Sistem (System Architecture)

Sistem dirancang sebagai **aplikasi web full-stack monolitik mandiri (*standalone single-tier architecture*)** yang mengintegrasikan frontend dan backend ke dalam satu layanan terpadu yang efisien:

### 1.1 Lapisan Komponen Arsitektur

| Lapisan (*Layer*) | Komponen Utama | Protokol / Format | Tanggung Jawab Teknis |
|---|---|---|---|
| **Presentasi (Frontend)** | React 19, TypeScript, Tailwind CSS v4, Vite | HTTPS / SPA | Menyajikan antarmuka pengguna responsif, memisahkan modul melalui *lazy loading*, serta menangani interaksi pengguna. |
| **Integrasi Eksternal** | Google Identity Services (GIS), WhatsApp Protocol | OAuth2, URI Scheme | Sinkronisasi jadwal sesi konseling ke Google Calendar dan disposisi template jadwal jaga ke WhatsApp. |
| **Keamanan Jaringan** | Helmet, Express Rate Limit, CORS Middleware | HTTP Headers | Proteksi terhadap *brute-force*, *clickjacking*, *cross-site scripting*, dan pembatasan laju permintaan per IP. |
| **Logika Bisnis & API** | Node.js, Express REST Controllers (esbuild CJS) | JSON / REST API | Mengelola otentikasi berbasis token, validasi bisnis konseling BOAS & shelter RUTH, serta pencatatan audit log. |
| **Kriptografi & Keamanan** | Node.js Native Crypto (scrypt, HMAC-SHA256, AES-256-GCM + PBKDF2) | Binary Buffer / Hex | Penurunan kunci sandi, penandatanganan token sesi, dan enkripsi pencadangan basis data anti-manipulasi. |
| **Persistensi Data** | Modul Penyimpanan Data Relasional (PostgreSQL 14+ Ready) | SQL / DDL Schema | Penyimpanan data terstruktur dengan relasi foreign key dan integritas transaksional (dirancang modular & adaptif). |

---

### 1.2 Diagram Alir Logika Sistem & Pemrosesan Data (System Logic Flowchart)

Alur logika autentikasi pengguna, pemisahan antarmuka domain operasional BOAS dan RUTH, validasi masukan data, hingga proses hashing dan penyimpanan basis data dimodelkan secara visual pada diagram berikut:

![Diagram Alir Logika Sistem & Pemrosesan Data](assets/flowchart_sistem.png)

---

## 2. Spesifikasi Tumpukan Teknologi (Technology Stack)

| Komponen Sistem | Teknologi | Versi Target | Peran & Justifikasi Pemilihan |
|---|---|---|---|
| **Runtime Lingkungan** | Node.js | `>= 20.x LTS` | Lingkungan runtime asynchronous server dengan performa I/O tinggi. |
| **Framework Frontend** | React | `^19.0.0` | UI reaktif berbasis komponen dengan dukungan native `React.lazy` dan `Suspense`. |
| **Bahasa Pemrograman** | TypeScript | `^5.7.0` | Pengetikan statis ketat (*strict mode*) untuk mencegah *runtime error*. |
| **Bundler Frontend** | Vite | `^6.1.0` | Kompilasi aset statis optimal dengan *Hot Module Replacement* (HMR). |
| **Bundler Backend** | esbuild | `^0.25.0` | Mengompilasi seluruh kode server menjadi satu binary CJS mandiri (`dist/server.cjs`). |
| **Styling & Tata Letak** | Tailwind CSS | `^4.0.0` | Utilitas CSS modern tanpa *runtime overhead* untuk tampilan responsif. |
| **Ikonografi & Gerakan** | `lucide-react`, `motion` | Versi Terbaru | Set ikon SVG aksesibel dan transisi halaman yang mulus. |
| **Pustaka Dokumen PDF** | `jspdf`, `html2canvas` | Versi Terbaru | Ekspor rekam medis, audit log, dan jadwal jaga shelter ke format PDF resmi. |
| **Proteksi HTTP** | `helmet`, `express-rate-limit` | `^8.3.0`, `^8.7.0` | Hardening header keamanan HTTP dan pencegahan serangan *Denial-of-Service*. |
| **Basis Data Relasional** | PostgreSQL | `>= 14.0` | Mesin basis data relasional enterprise ACID-compliant (skema via `src/schema/dbdiagram.ts`). |

---

## 3. Skema Basis Data & Model Relasi Entitas (ERD)

Struktur tabel mengacu pada spesifikasi skema relasional yang didefinisikan pada `src/schema/dbdiagram.ts`.

> **Catatan Arsitektur Basis Data:** Lapisan persistensi data pada aplikasi dirancang secara modular dan transisional (*transitional & modular layer*). Sistem menyediakan generator skema DDL PostgreSQL mandiri, sehingga memudahkan tim pengelola infrastruktur untuk menyesuaikan atau mengarahkan koneksi ke instans basis data PostgreSQL pilihan mereka tanpa mengubah logika bisnis aplikasi.

### 3.1 Daftar Entitas & Tabel Utama

#### 1. Tabel `account` (Akun Pengguna & Hak Akses)
- **Primary Key:** `id` (UUID)
- **Kolom Utama:** `username` (VARCHAR, Unique), `role` (VARCHAR: `head_admin`, `admin_boas`, `admin_ruth`, `counselor`, `caregiver`), `display_name` (VARCHAR), `password_hash` (TEXT), `password_salt` (TEXT), `is_active` (BOOLEAN), `last_login_at` (TIMESTAMP), `created_at` (TIMESTAMP).
- **Relasi:** Induk dari log aktivitas `audit_log`, konselor pada `penjadwalan_klien`, dan penulis pada `laporan_sesi_konseling`.

#### 2. Tabel `formulir_klien` (Intake Data Klien BOAS)
- **Primary Key:** `id` (UUID)
- **Kolom Utama:** `client_code` (VARCHAR, Unique), `full_name` (VARCHAR), `phone` (VARCHAR), `email` (VARCHAR), `urgency_level` (VARCHAR: `Tinggi`, `Sedang`, `Rendah`), `complaint_summary` (TEXT), `medical_history` (TEXT), `status` (VARCHAR), `submitted_at` (TIMESTAMP).
- **Relasi:** Terhubung satu-ke-banyak dengan `penjadwalan_klien` dan berkas arsip `folders_klien`.

#### 3. Tabel `penjadwalan_klien` (Agenda Sesi Konseling BOAS)
- **Primary Key:** `id` (UUID)
- **Foreign Key:** `client_id` (FK ke `formulir_klien.id`), `counselor_id` (FK ke `account.id`)
- **Kolom Utama:** `scheduled_time` (TIMESTAMP), `duration_minutes` (INTEGER), `session_type` (VARCHAR: `Tatap Muka`, `Online`), `status` (VARCHAR: `Terjadwal`, `Selesai`, `Dibatalkan`), `google_calendar_event_id` (VARCHAR), `created_at` (TIMESTAMP).
- **Relasi:** Menghasilkan catatan klinis pada `laporan_sesi_konseling`.

#### 4. Tabel `laporan_sesi_konseling` (Catatan Perkembangan Klinis Konseling)
- **Primary Key:** `id` (UUID)
- **Foreign Key:** `appointment_id` (FK ke `penjadwalan_klien.id`), `counselor_id` (FK ke `account.id`)
- **Kolom Utama:** `progress_notes` (TEXT), `clinical_observations` (TEXT), `action_plan` (TEXT), `risk_assessment` (VARCHAR), `completed_at` (TIMESTAMP).

#### 5. Tabel `data_bayi` (Registri Bayi Shelter RUTH)
- **Primary Key:** `id` (UUID)
- **Kolom Utama:** `registration_code` (VARCHAR, Unique), `full_name` (VARCHAR), `date_of_birth` (DATE), `gender` (VARCHAR: `Laki-laki`, `Perempuan`), `current_weight_kg` (DECIMAL), `current_length_cm` (DECIMAL), `health_conditions` (TEXT), `dietary_instructions` (TEXT), `status` (VARCHAR), `admitted_at` (TIMESTAMP).

#### 6. Tabel `data_pengasuh` (Direktori Staf Pengasuh RUTH)
- **Primary Key:** `id` (UUID)
- **Kolom Utama:** `staff_code` (VARCHAR, Unique), `full_name` (VARCHAR), `phone` (VARCHAR), `shift_preference` (VARCHAR), `is_active` (BOOLEAN), `joined_at` (TIMESTAMP).
- **Relasi:** Terhubung satu-ke-banyak dengan penugasan `jadwal_pengasuh`.

#### 7. Tabel `jadwal_pengasuh` (Matriks Rotasi Shift 24/7 RUTH)
- **Primary Key:** `id` (UUID)
- **Foreign Key:** `caregiver_id` (FK ke `data_pengasuh.id`)
- **Kolom Utama:** `shift_date` (DATE), `shift_type` (VARCHAR: `Pagi`, `Siang`, `Malam`), `allocated_babies` (TEXT/JSON), `status` (VARCHAR), `created_at` (TIMESTAMP).

#### 8. Tabel `audit_log` (Jejak Rekam Keamanan Sistem)
- **Primary Key:** `id` (UUID)
- **Foreign Key:** `actor_id` (FK ke `account.id`)
- **Kolom Utama:** `actor_role` (VARCHAR), `action_type` (VARCHAR: `CREATE`, `UPDATE`, `DELETE`, `BACKUP`, `RESTORE`, `LOGIN`), `target_entity` (VARCHAR), `target_id` (UUID), `metadata` (JSONB), `ip_address` (VARCHAR), `timestamp` (TIMESTAMP).

---

## 4. Arsitektur Kriptografi & Keamanan Data

### 4.1 Hashing Kata Sandi Pengguna (`scrypt`)
- **Fungsi Penurunan Kunci:** Node.js native `crypto.scryptSync`.
- **Panjang Kunci Keluaran:** 64 byte.
- **Pemberian Salt:** Buffer acak kriptografis 32-byte (`crypto.randomBytes(32)`), digabungkan dengan salt sistem rahasia (`SYSTEM_SALT`).
- **Verifikasi Kredensial:** Menggunakan `crypto.timingSafeEqual` untuk mencegah serangan analisis waktu (*timing attack*).

### 4.2 Manajemen Token Sesi (HMAC-SHA256)
- **Algoritma:** HMAC dengan fungsi hash SHA-256 (`crypto.createHmac('sha256', JWT_SECRET)`).
- **Payload Token:** Menyimpan identitas subjek (`sub`), username, peran pengguna (`role`), waktu terbit (`iat`), dan waktu kedaluwarsa (`exp`).
- **Transmisi:** Melewati header HTTP standar `Authorization: Bearer <token>`.

### 4.3 Enkripsi Cadangan Basis Data (AES-256-GCM + PBKDF2-SHA256)
- **Cipher Enkripsi:** `AES-256-GCM` (*Galois/Counter Mode*), memberikan kerahasiaan (*confidentiality*) dan keabsahan data (*authenticity*) secara bersamaan.
- **Penurunan Kunci:** PBKDF2-SHA256 dengan 100.000 iterasi dan salt unik 16-byte (dengan kompatibilitas mundur terhadap arsip lama).
- **Initialization Vector (IV):** 12-byte acak per operasi backup.
- **Tag Integritas:** 16-byte GCM Authentication Tag untuk mendeteksi setiap modifikasi ilegal pada berkas arsip.
- **Lingkup Pencadangan (*Scope*):** Mendukung pencadangan data modular (`ALL`, `BOAS`, atau `RUTH`).

---

## 5. Spesifikasi Kontrak Antarmuka API (REST Endpoints)

Seluruh rute API disajikan di bawah prefix `/api`. Rute terlindungi mewajibkan header `Authorization: Bearer <token>`.

### 5.1 Layanan Otentikasi & Akun
- `POST /api/auth/login` — Autentikasi username & sandi; menghasilkan profil akun dan token Bearer (Akses: Publik).
- `GET /api/auth/verify` — Validasi status keaktifan token sesi pengguna (Akses: Terotentikasi).
- `POST /api/auth/logout` — Mengakhiri sesi aktif pengguna (Akses: Terotentikasi).
- `POST /api/auth/create-linked-account` — Pembuatan akun login otomatis untuk calon konselor yang telah diterima (Akses: `head_admin`, `admin_boas`).

### 5.2 Layanan Konseling BOAS
- `GET /api/boas/klien` — Pengambilan daftar klien intake dengan filter triase dan pencarian (Akses: `head_admin`, `admin_boas`, `counselor`).
- `POST /api/boas/klien` — Pendaftaran data klien intake baru (Akses: `head_admin`, `admin_boas`).
- `GET /api/boas/penjadwalan` — Pengambilan daftar sesi konseling terjadwal (Akses: `head_admin`, `admin_boas`, `counselor`).
- `POST /api/boas/penjadwalan` — Pembuatan jadwal konsultasi konseling baru (Akses: `head_admin`, `admin_boas`).
- `POST /api/boas/laporan-sesi` — Pengiriman laporan perkembangan klinis pasca-sesi (Akses: `head_admin`, `admin_boas`, `counselor`).
- `GET /api/boas/konselor` — Direktori data konselor aktif (Akses: `head_admin`, `admin_boas`).
- `POST /api/boas/sync-gform` — Penarikan dan sinkronisasi respons pendaftaran dari Google Form eksternal (Akses: `head_admin`, `admin_boas`).

### 5.3 Layanan Operasional Shelter RUTH
- `GET /api/ruth/bayi` — Registri data bayi asuhan aktif di shelter (Akses: `head_admin`, `admin_ruth`, `caregiver`).
- `POST /api/ruth/bayi` — Pendaftaran bayi baru masuk shelter (Akses: `head_admin`, `admin_ruth`).
- `GET /api/ruth/pengasuh` — Direktori seluruh staf pengasuh shelter (Akses: `head_admin`, `admin_ruth`).
- `GET /api/ruth/jadwal` — Matriks kalender jadwal shift kerja 24/7 (Akses: Semua peran terotentikasi).
- `POST /api/ruth/jadwal` — Penetapan alokasi shift harian dan penugasan bayi asuhan (Akses: `head_admin`, `admin_ruth`).

### 5.4 Layanan Keamanan, Audit & Pencadangan Data
- `GET /api/security/audit-logs` — Menampilkan jejak audit aktivitas dengan filter entitas dan tanggal (Akses: `head_admin`).
- `GET /api/security/backup` — Unduh arsip database terenkripsi AES-256-GCM berfrasa sandi (Akses: `head_admin`).
- `POST /api/security/restore` — Unggah dan verifikasi berkas backup untuk pemulihan transaksional (Akses: `head_admin`).
- `GET /api/security/database-schema` — Mengambil naskah skema DDL PostgreSQL lengkap untuk inisialisasi basis data (Akses: `head_admin`).

---

## 6. Pipeline Build & Eksekusi Produksi

Alur kompilasi dan distribusi kode dirancang sederhana dan deterministik:

1. **Tahap Kompilasi Frontend:** Eksekusi `npm run build` memicu compiler Vite untuk memproses seluruh komponen React, mengompilasi Tailwind CSS v4, dan menghasilkan berkas statis berversi hash di direktori `dist/`.
2. **Tahap Kompilasi Backend:** Bundler `esbuild` memaketkan server Express (`server.ts`) dan seluruh pengendali API menjadi berkas CommonJS tunggal di `dist/server.cjs`.
3. **Tahap Eksekusi Produksi:** Menjalankan `npm start` (atau `node dist/server.cjs`). Server Node.js akan mendengarkan port yang dikonfigurasi, melayani permintaan API pada rute `/api`, dan menyajikan frontend SPA dari direktori `dist/`.

---

## 7. Kebutuhan Lingkungan & Infrastruktur

### 7.1 Spesifikasi Server Minimum
- **CPU:** 1 vCPU (2 vCPU direkomendasikan untuk beban kerja produksi).
- **RAM:** 1 GB minimum (2 GB direkomendasikan).
- **Penyimpanan:** 10 GB SSD untuk penyimpanan log, aset, dan arsip data.

### 7.2 Spesifikasi Variabel Lingkungan (*Environment Variables*)

| Variabel | Tipe Data | Status | Deskripsi & Nilai Rekomendasi |
|---|---|---|---|
| `PORT` | Integer | Opsional | Port listening HTTP server (Bawaan: `3000`). |
| `NODE_ENV` | String | Wajib | Mode lingkungan eksekusi (`production` atau `development`). |
| `JWT_SECRET` | String | Wajib | Kunci acak minimal 32 karakter untuk tanda tangan token sesi HMAC-SHA256. |
| `SYSTEM_SALT` | String | Wajib | Salt acak minimal 32 karakter untuk proses hashing kata sandi scrypt. |
| `BACKUP_PASSPHRASE` | String | Wajib | Frasa sandi rahasia untuk derivasi kunci enkripsi backup AES-256-GCM. |
| `DATABASE_URL` | String | Opsional | Connection string PostgreSQL (`postgresql://user:pass@host:5432/db`). |
| `VITE_API_URL` | String | Opsional | URL dasar API eksternal (hanya diisi jika frontend di-host terpisah dari backend). |

### 7.3 Pemeriksaan Kesehatan (*Health Check*)
- **Endpoint Pemantauan:** `GET /api/auth/verify` atau `GET /`
- **Status Respon:** HTTP `200 OK`
- **Graceful Shutdown:** Aplikasi menangani sinyal sistem `SIGINT` dan `SIGTERM` untuk menutup koneksi jaringan dan transaksi basis data secara aman sebelum proses dihentikan.
