# Dokumen Spesifikasi Teknis (Technical Specification Document - TSD)

**Nama Proyek:** Sistem Manajemen Terpadu BOAS dan RUTH  
**Acuan Dokumen:** Dokumen Kebutuhan Bisnis (BRD) Versi 2.1.0  
**Penyusun:** Tim Pengembang Aplikasi (TBA)  
**Tanggal:** 15 Desember 2026  
**Versi Dokumen:** 2.1.0  
**Status:** Draft (Menunggu Persetujuan dan Sign-Off)  
**Klasifikasi:** Rahasia (Tim Rekayasa Perangkat Lunak dan Operasional)  

---

## Kontrol Dokumen (Document Control)

### Riwayat Revisi

| Versi | Tanggal | Penyusun | Ringkasan Perubahan | Status |
|---|---|---|---|---|
| 1.0.0 | 16 November 2026 | Tim Pengembang | Penyusunan awal TSD arsitektur, keamanan, dan API. | Digantikan |
| 2.0.0 | 23 November 2026 | Tim Pengembang | Penambahan spesifikasi PBKDF2-SHA256 dan penghapusan blok kode. | Digantikan |
| 2.1.0 | 15 Desember 2026 | Tim Pengembang | Sinkronisasi penuh dengan source code aktual (tabel DDL, endpoint API, peran aktual, environment variable), penambahan bab arsitektur aplikasi, pengujian, operasional, monitoring, risiko teknis, matriks keterlacakan, serta penyematan diagram alir sistem. | Draft |

### Distribusi Dokumen

| Pihak Penerima | Peran | Keterangan |
|---|---|---|
| Tim Pengembang dan QA | Rekayasa dan Pengujian | Acuan implementasi, perbaikan keamanan, dan pengujian |
| Tim Infrastruktur dan Operasi | Deployment dan Pemeliharaan | Acuan konfigurasi server, basis data, backup, dan monitoring |
| Penanggung Jawab Teknis Proyek | Review Teknis | Verifikasi arsitektur dan persetujuan dokumen |

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen
Dokumen Spesifikasi Teknis (TSD) ini menjabarkan rancangan teknis, struktur basis data, kontrak antarmuka API, mekanisme keamanan kriptografi, proses build, serta prosedur operasional untuk **Sistem Manajemen Terpadu BOAS dan RUTH** berdasarkan kebutuhan pada BRD versi 2.1.0 dan implementasi kode sumber aktual.

### 1.2 Ruang Lingkup Teknis
Lingkup teknis mencakup aplikasi web *Single-Page Application* (SPA) sisi klien, server REST API berbasis Node.js/Express, lapisan persistensi PostgreSQL, serta integrasi sisi klien dengan Google Identity Services (Google Calendar), Google Sheets CSV, dan WhatsApp URI scheme.

### 1.3 Target Pembaca dan Daftar Istilah
Dokumen ini ditujukan bagi pengembang perangkat lunak, insinyur QA, administrator basis data, dan tim infrastruktur operasional.
- **PHI/PII:** *Protected Health Information / Personally Identifiable Information* (data medis konseling, data bayi, dan identitas pribadi).
- **DDL:** *Data Definition Language* (skema SQL pembuatan tabel dan indeks).
- **HMAC:** *Hash-based Message Authentication Code* untuk integritas token dan deteksi perubahan rekaman.
- **TBA:** *To Be Announced / Confirmed* (butir yang menunggu konfirmasi pemilik proyek atau tim infrastruktur).

---

## 2. Ringkasan Arsitektur (Architecture Overview)

### 2.1 Gambaran Sistem
Aplikasi dibangun dengan pola arsitektur full-stack monolitik terpadu di mana satu proses server Node.js/Express melayani seluruh endpoint REST API di bawah prefix `/api` sekaligus menyajikan berkas statis frontend hasil kompilasi Vite (SPA) pada mode produksi.

### 2.2 Daftar Komponen Lapisan Sistem

| Lapisan | Komponen Utama | Teknologi / Protokol | Tanggung Jawab Teknis |
|---|---|---|---|
| **Presentasi (Frontend)** | React SPA dengan *lazy loading* per modul | React 19, TypeScript, Vite, Tailwind CSS v4 | Antarmuka operasional BOAS, RUTH, Dashboard, Arsip, Audit, dan Backup; ekspor PDF di sisi klien. |
| **Integrasi Eksternal** | Google Calendar, Google Sheets CSV, WhatsApp | OAuth2 (GIS), HTTPS Fetch, URI `wa.me` | Sinkronisasi agenda kalender, impor CSV formulir, dan pembukaan draf pesan WhatsApp. |
| **Keamanan HTTP** | Helmet, CORS, Express Rate Limit | Middleware Express | Pengaturan header keamanan HTTP, validasi origin CORS, dan pembatasan laju permintaan login. |
| **Aplikasi dan API** | REST Controllers dan RBAC (`server.ts`) | Node.js, Express | Otentikasi token, manajemen sesi, otorisasi peran, logika bisnis, dan pencatatan audit. |
| **Kriptografi** | Modul Keamanan (`server/crypto.ts`) | Node.js `crypto` (scrypt, HMAC-SHA256, AES-256-GCM, PBKDF2-SHA256) | Hashing kata sandi, tanda tangan token sesi, `data_hash` integritas rekaman, dan enkripsi snapshot backup. |
| **Persistensi Data** | PostgreSQL Pool dan Store (`server/db.ts`) | `pg` Pool (maksimal 10 koneksi), SQL DDL | Penyimpanan relasional 15 tabel, inisialisasi skema otomatis, dan pembersihan jadwal RUTH berkala. |

### 2.3 Diagram Arsitektur Teknis dan Alur Logika Sistem
Diagram arsitektur teknis berikut menggambarkan alur komunikasi antara peramban klien (React 19 SPA), server aplikasi Node.js/Express (`dist/server.cjs`), basis data PostgreSQL 14+, serta layanan eksternal:

![Arsitektur Teknis Sistem Monolitik Full-Stack](assets/06_arsitektur_sistem_tsd.png)

Untuk alur logika bisnis dan pemrosesan data terperinci per domain (autentikasi gagal/berhasil, validasi integritas `data_hash`, ekspor PDF/WA, dan retensi data), merujuk pada diagram alir operasional berikut:

![Flowchart To-Be Domain BOAS dan Keamanan](assets/04_flowchart_to_be_boas.png)

![Flowchart To-Be Domain RUTH](assets/05_flowchart_to_be_ruth.png)

---

## 3. Teknologi dan Lingkungan

### 3.1 Tumpukan Teknologi (*Technology Stack* Aktual)
Daftar versi berikut diambil langsung dari berkas manifes paket (`package.json`):

| Komponen | Paket / Teknologi | Versi di `package.json` | Keterangan |
|---|---|---|---|
| **Runtime Server** | Node.js | Belum ditetapkan di `engines` (TBA) | Disarankan menggunakan versi LTS yang masih dalam masa dukungan aktif (perlu verifikasi di endoflife.date). |
| **Framework Backend** | `express` | `^4.21.2` | Server HTTP dan routing REST API. |
| **Driver Basis Data** | `pg`, `@types/pg` | `^8.23.1` | Koneksi pool ke PostgreSQL 14+. |
| **Keamanan Middleware** | `helmet`, `express-rate-limit`, `cors` | `^8.3.0`, `^8.7.3`, `^2.8.6` | Hardening HTTP, rate limiting, dan kontrol CORS. |
| **Framework Frontend** | `react`, `react-dom` | `^19.0.1` | Pustaka antarmuka SPA. |
| **Bahasa dan Kompiler** | `typescript`, `tsx`, `esbuild` | `^7.0.2`, `^4.21.0`, `^0.25.0` | Pemeriksaan tipe (`tsc --noEmit`) dan bundling produksi server. |
| **Bundler dan Gaya** | `vite`, `@vitejs/plugin-react`, `@tailwindcss/vite` | `^8.3.0`, `^6.1.1`, `^4.3.3` | Pembangunan aset frontend SPA dan utilitas CSS. |
| **Utilitas UI dan PDF** | `lucide-react`, `motion`, `jspdf`, `html2canvas`, `dotenv` | `^0.546.0`, `^12.23.24`, `^4.2.1`, `^1.4.1`, `^17.2.3` | Ikon, animasi transisi, ekspor PDF sisi klien, dan pemuatan variabel lingkungan. |

### 3.2 Lingkungan Eksekusi (Development, Staging, Production)

| Lingkungan | Cara Eksekusi | Penyajian Frontend | Basis Data | Catatan Konfigurasi |
|---|---|---|---|---|
| **Development** | `npm run dev` (`tsx server.ts`) | Vite Dev Server middleware (HMR) | PostgreSQL lokal/dev (`DATABASE_URL`) | Menggunakan fallback secret lokal bila env belum diisi (wajib dihindari di produksi). |
| **Staging** | TBA | Build statis `dist/` | PostgreSQL Staging (tanpa data PHI asli) | Menunggu penyediaan infrastruktur staging. |
| **Production** | `NODE_ENV=production node dist/server.cjs` | Express static serving dari `dist/` | PostgreSQL terkelola dengan SSL | Wajib menetapkan `NODE_ENV=production`, `DATABASE_URL`, `JWT_SECRET`, `SYSTEM_SALT`, dan `BACKUP_PASSPHRASE`. |

---

## 4. Arsitektur Aplikasi

### 4.1 Struktur Direktori Repositori
- `server.ts`: Entrypoint server Express, konfigurasi middleware, manajemen sesi, otorisasi RBAC, dan seluruh definisi endpoint API.
- `server/crypto.ts`: Fungsi kriptografi untuk hashing sandi, tanda tangan token sesi, `computeRecordHash`, serta enkripsi/dekripsi snapshot backup.
- `server/db.ts`: Inisialisasi `pg.Pool`, pembuatan skema DDL awal, penyemaian akun awal, operasi CRUD tabel, backup/restore, dan pembersihan jadwal RUTH.
- `src/App.tsx`: Pengelola state autentikasi utama, navigasi tab, pemanggilan API, dan *lazy loading* modul tampilan.
- `src/components/boas/`: Komponen antarmuka domain BOAS (`CalonKonselorView`, `CreateLinkedAccountModal`, `DaftarKonselorView`, `FormulirKlienView`, `GoogleFormIntegrationModal`, `KonselorAccountInfoModal`, `LaporanSesiKonselingView`, `PenjadwalanKlienView`).
- `src/components/ruth/`: Komponen antarmuka domain RUTH (`DataBayiView`, `DataPengasuhView`, `JadwalPengasuhView`, `KirimJadwalWAModal`).
- `src/components/dashboard/`, `archive/`, `security/`, `common/`: Modul kalender terpadu, arsip, audit log, backup/restore, notifikasi, dan komponen filter/konfirmasi bersama.
- `src/schema/dbdiagram.ts`: Sumber skema SQL DDL PostgreSQL produksi (`generateSqlDdlSchema()`).
- `src/services/` dan `src/utils/`: Layanan Google Calendar (`googleCalendarService.ts`), utilitas parser CSV (`konselingCsvParser.ts`), cakupan shift (`shiftCoverage.ts`), ekspor PDF, riwayat pencarian (`searchHistory.ts`), dan `authFetch.ts`.

### 4.2 Pemetaan Modul ke Kebutuhan Bisnis (BRD)
- **Otentikasi dan Keamanan (`server.ts`, `crypto.ts`, `SecurityBackupView`, `AuditLogsView`):** Memenuhi `FR-001`, `FR-002`, `FR-017` s.d. `FR-020`.
- **Modul BOAS (`src/components/boas/*`):** Memenuhi `FR-005` s.d. `FR-010` dan `FR-016`.
- **Modul RUTH (`src/components/ruth/*`, `shiftCoverage.ts`):** Memenuhi `FR-011` s.d. `FR-016`.
- **Dashboard dan Utilitas Bersama (`DashboardCalendarView`, `SearchFilterBar`, `ArchiveView`):** Memenuhi `FR-003`, `FR-004`, `FR-016`.

---

## 5. Desain Data (Skema Basis Data Aktual)

Sumber definisi tabel dan indeks aktual berada pada fungsi `generateSqlDdlSchema()` di `src/schema/dbdiagram.ts`. Seluruh tabel menggunakan tipe kunci utama `TEXT` (UUID/string ID) dan tipe `TIMESTAMP` / `VARCHAR` / `JSONB`.

### 5.1 Daftar Tabel Aktual (15 Tabel PostgreSQL)

| No | Nama Tabel | Kunci Utama (PK) | Relasi Utama (FK) dan Kolom Penting | Fungsi Penyimpanan |
|---|---|---|---|---|
| 1 | `account` | `id` (TEXT) | `username` (UNIQUE), `name`, `email`, `password` (hash scrypt), `role`, `account_type`, `mode`, `permissions` (JSONB), `token_version` (INT) | Akun login sistem, hak akses, dan versi token pencabutan sesi. |
| 2 | `client_external` | `id` (TEXT) | `record_kind` (`formulir` atau `penjadwalan`), `formulir_klien_id`, `nama`, `nama_lengkap`, `pj_konselor`, `status_triase`, `status_sesi`, `raw_data` (JSONB), `data_hash` | Menampung data formulir intake klien dan data penjadwalan konseling BOAS. |
| 3 | `folders_klien` | `id` (TEXT) | `klien_id`, `nama_klien`, `nama_folder`, `pj_konselor`, `allowed_counselors` (JSONB) | Pengelompokan berkas laporan sesi klien dan daftar konselor yang berbagi akses. |
| 4 | `client_ruth` | `id` (TEXT) | `nama`, `status_mengandung`, `usia`, `agama`, `raw_data` (JSONB), `data_hash` | Data klien internal/maternal yang terhubung dengan layanan RUTH. |
| 5 | `calon_counselor` | `id` (TEXT) | `nama`, `email`, `no_wa`, `posisi`, `file_cv_komitmen_bulan`, `status_seleksi`, `raw_data` (JSONB), `data_hash` | Data pelamar konselor BOAS dan status tahapan seleksinya. |
| 6 | `counselor` | `id` (TEXT) | `account_id` (FK ke `account`), `asal_calon_id` (FK ke `calon_counselor`), `nama`, `posisi`, `keahlian_spesialisasi`, `status_aktif`, `raw_data` (JSONB) | Direktori resmi konselor BOAS yang tertaut dengan akun login. |
| 7 | `client_external_status` | `id` (TEXT) | `client_id` (FK ke `client_external`), `status_triase`, `status_sesi`, `updated_at` | Pelacakan status triase dan progres sesi klien eksternal. |
| 8 | `client_external_counseling_history` | `id` (TEXT) | `jadwal_id`, `folder_id` (FK ke `folders_klien`), `klien_id`, `tanggal`, `nama_konselor`, `keluhan_awal`, `hasil_konseling`, `intervensi`, `sesi_lanjutan`, `alasan_keterangan`, `catatan`, `sesi_ke` | Catatan laporan perkembangan klinis per sesi konseling. |
| 9 | `ruth_baby` | `id` (TEXT) | `nama`, `tempat_tanggal_lahir`, `tanggal_masuk`, `tanggal_keluar`, `berat_badan_kg`, `tinggi_badan_cm`, `panjang_badan_cm`, `status`, `catatan_medis`, `data_hash` | Registri bayi asuhan RUTH beserta status tinggal atau keluar/diadopsi. |
| 10 | `ruth_babysitter` | `id` (TEXT) | `nama`, `tipe` (Tetap/Volunteer/Shift), `status`, `email`, `no_wa`, `data_hash` | Direktori staf pengasuh bayi di shelter RUTH. |
| 11 | `ruth_jadwal` | `id` (TEXT) | `nama_pengasuh`, `tanggal`, `shift_jam_manual`, `durasi_jam`, `status`, `bayi_1_id`, `bayi_2_id`, `bayi_3_id` (FK ke `ruth_baby`), `catatan`, `data_hash` | Jadwal shift kerja pengasuh harian dengan relasi hingga 3 bayi per shift. |
| 12 | `audit_logs` | `id` (TEXT) | `actor_id`, `actor_username`, `actor_role`, `action_type`, `entity_type`, `record_id`, `details`, `ip_address`, `integrity_hash`, `timestamp` | Log aktivitas keamanan sistem (LOGIN, LOGOUT, EXPORT, BACKUP_CREATE, BACKUP_RESTORE, DELETE, GFORM_SYNC). |
| 13 | `password_reset_requests` | `id` (TEXT) | `username`, `nama`, `email`, `mode`, `status`, `catatan`, `created_at` | Antrean permintaan reset kata sandi dari pengguna yang diselesaikan Head Admin. |
| 14 | `database_backups` | `id` (TEXT) | `filename`, `scope`, `encryption_algorithm`, `sha256_checksum`, `records_count`, `package_data` (JSONB), `created_by` | Riwayat paket snapshot backup terenkripsi yang disimpan di basis data. |
| 15 | `arsip_records` | `id` (TEXT) | `domain` (`BOAS` / `RUTH`), `entity_type`, `original_id`, `title`, `archived_by`, `reason`, `payload` (JSONB), `archived_at` | Repositori rekaman yang diarsipkan sebelum penghapusan permanen atau pemulihan. |

### 5.2 Kebijakan Migrasi, Seed, dan Retensi Data
- **Inisialisasi Skema:** `DatabaseStore._doInit()` di `server/db.ts` memeriksa keberadaan kolom penanda pada `information_schema.columns` sebelum menjalankan `generateSqlDdlSchema()`. Catatan teknis: sistem belum memiliki tabel versi migrasi terpisah sehingga perubahan skema lanjutan perlu dikelola dengan alat migrasi berversi (TBA).
- **Seed Awal:** Bila tabel `account` kosong saat inisialisasi, sistem menyemai 4 akun preset awal. Untuk lingkungan produksi, akun preset bawaan wajib segera diganti kata sandinya atau dinonaktifkan dan diganti dengan proses provisioning aman.
- **Retensi Jadwal RUTH:** `RUTH_SCHEDULE_RETENTION_MONTHS = 1` menjalankan pembersihan otomatis jadwal `ruth_jadwal` yang berumur 1 bulan atau lebih saat server mulai berjalan dan setiap 6 jam sekali (`server.ts` dan `server/db.ts`).

---

## 6. Spesifikasi Integrasi dan Antarmuka API

Seluruh endpoint REST berada di bawah `/api`. Rute terotentikasi mewajibkan header `Authorization: Bearer <token>`.

### 6.1 Daftar Endpoint API Aktual (`server.ts`)

| Domain | Metode | Jalur Endpoint (dan Alias) | Hak Akses Peran | Deskripsi |
|---|---|---|---|---|
| **Auth** | `POST` | `/api/auth/login` | Publik (Rate-limited) | Validasi kredensial; mengembalikan profil pengguna dan token Bearer. |
| **Auth** | `POST` | `/api/auth/ping` | Terotentikasi | Memperbarui penanda aktivitas sesi agar tidak terkena batas idle 15 menit. |
| **Auth** | `POST` | `/api/auth/logout` | Terotentikasi | Mencabut token sesi aktif pada daftar sesi memori server. |
| **Auth** | `GET` | `/api/auth/me` | Terotentikasi | Mengembalikan identitas pengguna yang sedang login beserta hak aksesnya. |
| **Auth** | `GET`, `POST`, `PUT`, `DELETE` | `/api/auth/users`, `/api/auth/users/:id`, `/api/auth/users/:id/password` | `admin` (atau izin manajemen akun) | CRUD akun pengguna sistem serta reset kata sandi dan peningkatan `token_version`. |
| **Auth** | `POST`, `GET` | `/api/auth/forgot-password`, `/api/auth/password-reset-requests`, `/api/auth/password-reset-requests/:id/resolve` | Publik (`forgot-password`), `admin` (kelola) | Pengajuan dan penyelesaian permintaan reset kata sandi. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/penjadwalan-klien` (alias `/api/boas/klien`) | `admin`, `counselor_boas`, `boas_counselor`, `counselor` (terbatas penugasan) | Pengelolaan jadwal sesi klien konseling BOAS. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/formulir-klien` (alias `/api/boas/daftar-klien`) | `admin`, `counselor_boas`, `boas_intake` | Pengelolaan data intake lengkap klien BOAS dan RUTH. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/calon-konselor` | `admin`, `counselor_boas` | Pengelolaan data pelamar konselor dan status seleksinya. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/daftar-konselor` | `admin`, `counselor_boas`, `boas_counselor` (baca/edit profil sendiri) | Direktori konselor resmi BOAS dan penautan akun. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/folders-klien` | `admin`, `counselor_boas`, `boas_counselor`, `counselor` | Manajemen folder berkas klien dan berbagi akses antar konselor. |
| **BOAS** | `GET`, `POST`, `PUT`, `DELETE` | `/api/boas/laporan-sesi-konseling` (alias `/api/boas/riwayat-konselor`) | `admin`, `counselor_boas`, `boas_counselor`, `counselor` | Pencatatan laporan klinis sesi konseling per folder. |
| **BOAS** | `POST` | `/api/boas/sync-gform` (dan alias `formulir-klien/sync-gform`, `daftar-klien/sync-gform`, `gform-sync`) | `admin`, `counselor_boas` | Pencatatan log sinkronisasi Google Form (lihat Catatan Integrasi 6.3). |
| **RUTH** | `GET`, `POST`, `PUT`, `DELETE` | `/api/ruth/pengasuh`, `/api/ruth/bayi`, `/api/ruth/jadwal` | `admin`, `counselor_ruth`, `ruth_coordinator` | Pengelolaan direktori pengasuh, registri bayi asuhan, dan jadwal shift 24 jam. |
| **Arsip** | `GET`, `POST`, `DELETE` | `/api/boas/arsip`, `/api/ruth/arsip` (beserta `/:id/restore`, `/bulk-restore`, `/bulk-delete`) | Admin domain masing-masing dan `admin` | Pemindahan ke arsip, pemulihan satuan/massal, dan hapus permanen. |
| **Keamanan** | `GET`, `POST` | `/api/security/audit-logs`, `/api/security/audit-logs/bulk-delete`, `/api/security/audit-export` | `admin`, `security_auditor` (baca), terotentikasi (`audit-export`) | Pembacaan log audit, pencatatan ekspor PDF, dan penghapusan log audit. |
| **Keamanan** | `GET`, `POST` | `/api/security/backups`, `/api/security/backup`, `/api/security/restore`, `/api/security/backups/:id/restore`, `/api/security/verify-integrity` | `admin`, `counselor_boas`, `counselor_ruth` (sesuai implementasi saat ini) | Pembuatan snapshot terenkripsi, pemulihan data, dan verifikasi `data_hash`. |
| **Skema** | `GET` | `/api/schema/dbdiagram` | `admin` | Mengunduh struktur tabel dan skema SQL DDL PostgreSQL. |

### 6.2 Format Request/Response, Error Code, dan Retry
- **Format:** Seluruh payload menggunakan `Content-Type: application/json` (batas ukuran body saat ini 25 MB pada konfigurasi Express).
- **Kode Error Standar:** `400 Bad Request` (input tidak valid/gagal dekripsi), `401 Unauthorized` (token hilang, kedaluwarsa, atau dicabut), `403 Forbidden` (peran tidak memiliki izin), `404 Not Found` (rekaman tidak ditemukan), `429 Too Many Requests` (rate limit login terlampaui), `500 Internal Server Error` (kesalahan server/basis data).
- **Pagination dan Idempotency:** Saat ini daftar data dimuat penuh tanpa pagination sisi server dan belum menerapkan kunci *idempotency* khusus (ditandai sebagai target peningkatan performa pada Bagian 9).

### 6.3 Spesifikasi Integrasi Eksternal
- **Google Calendar (`src/services/googleCalendarService.ts`):** Autentikasi dilakukan di sisi browser menggunakan Google Identity Services (`https://accounts.google.com/gsi/client`) dengan scope `calendar.events email profile openid`. Access token disimpan sementara di `sessionStorage` (`gcal_token`).
- **Google Form / Google Sheets (`GoogleFormIntegrationModal.tsx`):** Impor data dilakukan di browser melalui unggah file CSV lokal atau pengambilan HTTP `fetch` terhadap URL CSV Google Sheets yang dipublikasikan. Endpoint `/api/boas/sync-gform` di server saat ini berfungsi sebagai pencatat audit dan pengembali array kosong. Rencana perbaikan keamanan mengarah pada pembacaan via Google Sheets API sisi server menggunakan Service Account (TBA).
- **WhatsApp (`KirimJadwalWAModal.tsx`):** Menyusun draf jadwal mingguan pengasuh di browser, menormalisasi nomor `08...` menjadi `628...`, dan membuka URL `https://wa.me/<nomor>?text=<pesan>`.

---

## 7. Keamanan (Security Architecture)

### 7.1 Standar Acuan
Perancangan kontrol keamanan mengacu pada praktik terbaik **OWASP** dan **NIST SP 800-63B** (sebagaimana dirujuk pada komentar implementasi `server/crypto.ts`) serta prinsip perlindungan data pribadi **UU PDP** (kepatuhan hukum final dikonfirmasi oleh pemilik proyek: TBA).

### 7.2 Autentikasi, Manajemen Sesi, dan RBAC
- **Hashing Kata Sandi (`server/crypto.ts`):** Menggunakan `crypto.scryptSync` dengan salt acak 32-byte dan kunci keluaran 64-byte, diverifikasi dengan `crypto.timingSafeEqual`. Catatan pemeliharaan: jalur verifikasi kompatibilitas lama masih ada di kode dan perlu dihentikan bertahap (*rehash on login*).
- **Token Sesi:** Token HMAC-SHA256 ditandatangani dengan `JWT_SECRET`, berlaku maksimal 7 hari dengan batas waktu tidak aktif (*idle timeout*) 15 menit. Pencabutan token menggunakan `token_version` di tabel `account` serta `Map` sesi aktif di memori server (catatan: sesi di memori akan reset saat server restart).
- **Otorisasi RBAC:** Pembatasan akses konselor per kasus ditegakkan di backend melalui `getCounselorAccessContext()` (`server.ts`) sehingga konselor hanya dapat mengakses jadwal dan folder klien yang ditugaskan kepadanya atau tercantum pada `allowed_counselors`.

### 7.3 Perlindungan Data, HTTP Hardening, dan Audit Log
- **Integritas Rekaman (`data_hash`):** Setiap rekaman BOAS dan RUTH diberi nilai `data_hash` menggunakan HMAC-SHA256 (`computeRecordHash`) untuk mendeteksi modifikasi di luar aplikasi. **Catatan Penting:** Kolom PHI di PostgreSQL saat ini belum dienkripsi per kolom (*column-level encryption*), sehingga perlindungan *at-rest* bergantung pada enkripsi disk/volume penyedia basis data (TBA).
- **Enkripsi Backup:** Snapshot backup dienkripsi menggunakan `AES-256-GCM` dengan penurunan kunci `PBKDF2-SHA256` (100.000 iterasi, salt acak 16-byte, IV 12-byte, dan tag autentikasi 16-byte).
- **Middleware Keamanan HTTP (`server.ts`):** Menggunakan `helmet`, CORS berbasis `ALLOWED_ORIGIN` dan `APP_URL`, serta pembatas login 25 percobaan per 15 menit. Catatan konfigurasi: saat ini `contentSecurityPolicy` dan `frameguard` dinonaktifkan pada `helmet` untuk kompatibilitas iframe dan disarankan untuk diaktifkan kembali pada lingkungan produksi mandiri.
- **Audit Log:** Mencatat peristiwa `LOGIN`, `LOGOUT`, `EXPORT`, `BACKUP_CREATE`, `BACKUP_RESTORE`, `DELETE`, dan `GFORM_SYNC`. Catatan kepatuhan: endpoint `POST /api/security/audit-logs/bulk-delete` tersedia di kode saat ini dan perlu dinonaktifkan atau dicabut hak `DELETE` pada basis data apabila kebijakan *append-only* penuh diberlakukan.

---

## 8. Infrastruktur dan Deployment

### 8.1 Pipeline Build dan Eksekusi
1. **Build Terpadu (`npm run build`):** Menjalankan `vite build` untuk mengompilasi aset SPA ke `dist/`, dilanjutkan `esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs`.
2. **Eksekusi Produksi (`npm start`):** Menjalankan `node dist/server.cjs`. Pada lingkungan produksi, wajib menetapkan `NODE_ENV=production` agar server tidak menjalankan mode development Vite atau memakai secret bawaan lokal.
3. **Proxy dan TLS Termination:** Server menetapkan `app.set('trust proxy', 1)` untuk membaca header proxy di belakang reverse proxy hosting (Nginx/Load Balancer/Cloud Proxy) yang menangani terminasi HTTPS/TLS 1.3. Rancangan hosting, domain final, dan pipeline CI/CD menunggu ketetapan tim infrastruktur (TBA).

### 8.2 Spesifikasi Variabel Lingkungan (Sesuai Kode Aktual)

| Variabel | Status di Produksi | Deskripsi |
|---|---|---|
| `DATABASE_URL` | **Wajib** | Connection string PostgreSQL. Server menolak berjalan jika variabel ini kosong pada kode upstream terbaru (`server/db.ts`). |
| `NODE_ENV` | **Wajib** | Harus bernilai `production` di lingkungan produksi. |
| `JWT_SECRET` (atau `AUTH_SECRET`) | **Wajib** | Kunci rahasia HMAC-SHA256 (minimal 32 karakter acak). |
| `SYSTEM_SALT` (atau `SECURITY_SALT`) | **Wajib** | Salt rahasia sistem untuk HMAC `data_hash` dan kunci turunan. |
| `BACKUP_PASSPHRASE` | **Wajib** | Frasa sandi bawaan untuk enkripsi snapshot backup. |
| `PORT` | Opsional | Port listening HTTP server (bawaan: `3000`). |
| `ALLOWED_ORIGIN` | Direkomendasikan | Daftar origin domain produksi yang diizinkan oleh kebijakan CORS. |
| `APP_URL` | Opsional | URL publik aplikasi untuk rujukan origin CORS. |

*(Catatan: `GEMINI_API_KEY` tidak digunakan oleh aplikasi dan telah dibersihkan dari konfigurasi produksi).*

---

## 9. Performa dan Kapasitas

- **Target Teknis:** Waktu respon endpoint CRUD di bawah 300 ms dan ketersediaan 99,9% (TBA, perlu benchmark dengan data produksi).
- **Kendala Arsitektur Saat Ini:** Beberapa query pembacaan di `server/db.ts` masih menggunakan `SELECT *` tanpa pagination, endpoint daftar klien melakukan pencocokan status di memori, pool PostgreSQL dibatasi `max: 10`, dan state sesi aktif masih disimpan di `Map` memori proses tunggal (membatasi skalabilitas multi-instans).
- **Strategi Peningkatan:** Menambahkan indeks dan pagination SQL pada tabel bertumbuh (`client_external`, `audit_logs`), serta memindahkan penyimpanan sesi ke PostgreSQL atau Redis sebelum menjalankan lebih dari satu instans server (TBA).

---

## 10. Monitoring, Logging, dan Error Handling

- **Health Check:** Menggunakan `GET /` atau `POST /api/auth/ping` (untuk sesi aktif). Endpoint health check khusus tanpa autentikasi (`/api/health`) disarankan untuk ditambahkan bagi load balancer (TBA).
- **Logging:** Aplikasi mencatat log informasi dan kesalahan ke `stdout`/`stderr` menggunakan `console.log` dan `console.error`. Pengumpulan log terstruktur (JSON logger) dan sistem alerting untuk kegagalan login berulang atau error 5xx disiapkan oleh tim infrastruktur (TBA).
- **Error Handling dan Graceful Shutdown:** Rute API dibungkus dengan `asyncHandler` menuju middleware error handler global Express, serta server menangani sinyal sistem untuk menutup pool koneksi secara aman.

---

## 11. Backup dan Disaster Recovery

### 11.1 Mekanisme Saat Ini dan Batasan
- **Penyimpanan Backup:** `POST /api/security/backup` membuat paket terenkripsi AES-256-GCM + PBKDF2-SHA256 dengan cakupan `ALL`, `BOAS`, atau `RUTH`, menyimpannya ke tabel `database_backups` pada basis data yang sama, dan mengembalikan JSON terenkripsi untuk diunduh.
- **Catatan Cakupan Snapshot:** Fungsi ekspor snapshot saat ini memakai `getSafeUsers` (tanpa menyertakan hash kata sandi akun) serta tidak menyertakan tabel `audit_logs` dan `password_reset_requests`. Saat proses restore ke basis data kosong, akun yang belum ada dibuatkan sandi acak sehingga memerlukan proses reset sandi oleh admin.

### 11.2 Strategi Pemulihan (RPO / RTO)
- **RPO dan RTO Target:** Ditetapkan bersama pemilik proyek dan tim infrastruktur (TBA).
- **Prosedur Pemulihan Dasar:** Siapkan instans PostgreSQL baru dengan `DATABASE_URL` yang valid, jalankan aplikasi agar skema DDL terbentuk, lalu unggah file cadangan terenkripsi beserta frasa sandinya melalui `POST /api/security/restore` (atau lengkapi dengan backup terkelola/pg_dump otomatis ke penyimpanan terpisah di luar basis data utama).

---

## 12. Pengujian (Testing)

- **Status Saat Ini:** Repositori saat ini menjalankan pemeriksaan tipe statis melalui `npm run lint` (`tsc --noEmit`) dan belum memiliki suite unit/integration test otomatis.
- **Rencana Jenis Pengujian:**
  1. **Unit dan Integration Test:** Pengujian kriptografi (`scrypt`, `AES-256-GCM`), endpoint RBAC, cakupan shift 24 jam (`shiftCoverage.ts`), dan validasi input.
  2. **Security dan Penetrasi Dasar:** Verifikasi pembatasan akses lintas domain (`UAC-01`), rate limiting login, dan proteksi token.
  3. **User Acceptance Testing (UAT):** Pengujian skenario `UAC-01` s.d. `UAC-06` pada lingkungan staging menggunakan **data uji sintetis tanpa data PHI asli**.

---

## 13. Operasional dan Maintenance

- **Runbook Deploy dan Rollback:** Build artefak (`npm run build`), verifikasi seluruh variabel lingkungan wajib, jalankan `node dist/server.cjs`, dan pantau log startup koneksi PostgreSQL. Apabila terjadi kegagalan rilis, kembalikan ke commit stabil sebelumnya dan pulihkan snapshot basis data bila terdapat perubahan skema.
- **Tugas Terjadwal Latar Belakang:** Proses pembersihan jadwal `ruth_jadwal` berumur 1 bulan ke atas berjalan otomatis saat startup dan setiap 6 jam.
- **Pengelolaan Akses dan Serah Terima:** Pergantian personel pengelola dilakukan dengan mencabut akses repositori, merotasi `JWT_SECRET`, `SYSTEM_SALT`, `BACKUP_PASSPHRASE`, serta menonaktifkan akun personel lama di tabel `account`.

---

## 14. Asumsi, Batasan, dan Risiko Teknis

- **Asumsi:** Infrastruktur hosting menyediakan runtime Node.js yang didukung, PostgreSQL 14+, serta terminasi HTTPS/TLS di depan aplikasi.
- **Risiko Teknis Teridentifikasi:** Kredensial awal bawaan di `server/db.ts` bila tidak segera diganti, fallback secret non-produksi bila `NODE_ENV` lupa disetel ke `production`, penyimpanan backup hanya di dalam basis data yang sama, serta pengambilan Google Sheets CSV dari URL publik di sisi browser. Seluruh butir konfigurasi yang belum final ditandai sebagai **TBA**.

---

## 15. Lampiran

### 15.1 Matriks Keterlacakan (Traceability Matrix)

| Kode FR | Modul Aplikasi | Endpoint API Terkait | Tabel Basis Data | Kode UAC |
|---|---|---|---|---|
| **FR-001, FR-002** | Autentikasi dan Manajemen Akun | `/api/auth/login`, `/api/auth/users`, `/api/auth/password-reset-requests` | `account`, `password_reset_requests` | `UAC-01` |
| **FR-005, FR-006** | Intake Klien dan Impor CSV | `/api/boas/formulir-klien`, `/api/boas/sync-gform` | `client_external`, `client_ruth` | `UAC-01` |
| **FR-007, FR-008** | Calon Konselor dan Daftar Konselor | `/api/boas/calon-konselor`, `/api/boas/daftar-konselor`, `/api/auth/users` | `calon_counselor`, `counselor`, `account` | `UAC-03`, `UAC-06` |
| **FR-009, FR-010** | Penjadwalan dan Laporan Sesi | `/api/boas/penjadwalan-klien`, `/api/boas/folders-klien`, `/api/boas/laporan-sesi-konseling` | `client_external`, `folders_klien`, `client_external_counseling_history` | `UAC-01`, `UAC-03`, `UAC-05` |
| **FR-011, FR-012** | Data Bayi dan Pengasuh RUTH | `/api/ruth/bayi`, `/api/ruth/pengasuh` | `ruth_baby`, `ruth_babysitter` | `UAC-01` |
| **FR-013, FR-014, FR-015** | Jadwal Shift 24 Jam dan WhatsApp | `/api/ruth/jadwal` | `ruth_jadwal`, `ruth_baby` | `UAC-02`, `UAC-05` |
| **FR-016** | Arsip Digital BOAS dan RUTH | `/api/boas/arsip`, `/api/ruth/arsip` | `arsip_records` | `UAC-05` |
| **FR-017 s.d. FR-020** | Audit Log, Backup, Restore, Integritas | `/api/security/audit-logs`, `/api/security/backup`, `/api/security/restore`, `/api/security/verify-integrity` | `audit_logs`, `database_backups` | `UAC-04`, `UAC-05` |

### 15.2 Daftar Variabel Konfigurasi (Tanpa Nilai Rahasia)
Variabel wajib lingkungan produksi: `NODE_ENV`, `DATABASE_URL`, `JWT_SECRET`, `SYSTEM_SALT`, `BACKUP_PASSPHRASE`.  
Variabel opsional/pendukung: `PORT`, `ALLOWED_ORIGIN`, `APP_URL`.

---

## 16. Persetujuan dan Sign-Off (Approval)

| Peran | Nama Lengkap | Tanda Tangan | Tanggal |
|---|---|---|---|
| Disusun oleh (Lead Developer) | TBA | ______________________ | ____ / ____ / 2026 |
| Disetujui oleh (Penanggung Jawab Teknis) | TBA | ______________________ | ____ / ____ / 2026 |
