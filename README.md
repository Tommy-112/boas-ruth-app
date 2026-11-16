# BOAS & RUTH Management System

Sistem Manajemen Terpadu untuk Pelayanan Konseling (Yayasan BOAS Peduli Generasi) dan Pengasuhan Bayi (Yayasan RUTH).

---

## Tech Stack
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons, Motion
- **Backend**: Node.js, Express (dibundel dengan `esbuild` menjadi standalone CJS)
- **Keamanan**: scrypt password hashing, token HMAC-SHA256, enkripsi AES-256-GCM, audit trail PHI
- **Database**: PostgreSQL (DDL skema otomatis via `src/schema/dbdiagram.ts`)

---

## Konfigurasi Lingkungan (Environment Variables)

Salin `.env.example` menjadi `.env` dan sesuaikan nilainya:

```env
# Port aplikasi (default: 3000)
PORT=3000

# Mode lingkungan ('production' atau 'development')
NODE_ENV=production

# Kunci keamanan otentikasi (wajib diisi minimal 32 karakter pada production)
JWT_SECRET=your-secure-jwt-secret-at-least-32-characters
SYSTEM_SALT=your-secure-system-salt-at-least-32-characters
BACKUP_PASSPHRASE=your-secure-backup-passphrase

# Database PostgreSQL
DATABASE_URL=postgresql://username:password@localhost:5432/boas_ruth_db

# Frontend API URL (opsional, gunakan jika backend di-host terpisah)
# VITE_API_URL=
```

---

## Database Schema (PostgreSQL)

Skema database lengkap dapat dilihat dan digenerate dari:
- File skema: [`src/schema/dbdiagram.ts`](src/schema/dbdiagram.ts) melalui fungsi `generateSqlDdlSchema()`
- Endpoint API: `GET /api/security/database-schema` (saat server berjalan)

Tabel utama meliputi:
- `account`: Pengguna, peran (Head Admin, Admin BOAS, Admin RUTH, Konselor, Pengasuh), dan status otorisasi
- `penjadwalan_klien` & `formulir_klien`: Manajemen jadwal dan form intake konseling BOAS
- `laporan_sesi_konseling` & `folders_klien`: Catatan konseling dan arsip dokumen klien
- `data_bayi` & `data_pengasuh` & `jadwal_pengasuh`: Operasional shelter pengasuhan RUTH
- `audit_log` & `encrypted_backups`: Pencatatan log aktivitas dan enkripsi cadangan data

---

## Petunjuk Menjalankan Aplikasi

### 1. Instalasi Dependensi
```bash
npm install
```

### 2. Mode Pengembangan (Development)
Menjalankan frontend Vite dan backend Express API secara bersamaan dengan auto-reload:
```bash
npm run dev
```
Akses di browser pada: `http://localhost:3000`

### 3. Kompilasi & Build Produksi
Kompilasi asset frontend Vite dan bundle backend Node.js:
```bash
npm run build
```
Output build akan tersimpan di direktori `dist/` (frontend SPA + `dist/server.cjs`).

### 4. Menjalankan Server Produksi
```bash
npm start
```
Server Express akan menyajikan API backend beserta file statis frontend hasil build dari folder `dist/`.

---

## Script yang Tersedia

| Script | Perintah | Deskripsi |
|---|---|---|
| `npm run dev` | `tsx server.ts` | Menjalankan server development dengan reload otomatis |
| `npm run build` | `vite build && esbuild ...` | Membangun frontend dan mem-bundle backend |
| `npm start` | `node dist/server.cjs` | Menjalankan build produksi |
| `npm run preview` | `vite preview` | Pratinjau lokal hasil build Vite |
| `npm run lint` | `tsc --noEmit` | Pemeriksaan tipe TypeScript |
| `npm run clean` | `rm -rf dist server.js` | Membersihkan folder build |
