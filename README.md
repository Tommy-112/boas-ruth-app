# BOAS & RUTH Shelter & Counseling System

Sistem Manajemen Terpadu untuk Pelayanan Konseling (Yayasan BOAS Peduli Generasi) dan Pengasuhan Bayi (Yayasan RUTH).

---

## Tech Stack
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons, Motion
- **Backend**: Node.js + Express (dibundel dengan `esbuild` menjadi standalone CJS)
- **Keamanan**: scrypt/Argon2 password hashing, token HMAC-SHA256, enkripsi backup AES-256-GCM, audit trail PHI
- **Database Ready**: PostgreSQL / Layerbase / Supabase / Neon / Cloud SQL

---

## Panduan Integrasi: Layerbase & Cloudflare Workers

### 1. Menghubungkan Layerbase (PostgreSQL)

[Layerbase](https://layerbase.com) menyediakan PostgreSQL serverless dengan performa tinggi untuk edge & cloud hosting.

#### Langkah A: Dapatkan Connection String Layerbase
Di dashboard Layerbase:
1. Buka project database Anda.
2. Salin **Connection String** (Pooling URL direkomendasikan):
   ```text
   postgres://<username>:<password>@<host>.layerbase.com:5432/<dbname>?sslmode=require
   ```

#### Langkah B: Eksekusi Skema Database (DDL)
Aplikasi ini sudah dilengkapi generator skema SQL PostgreSQL lengkap dan terindeks di [`src/schema/dbdiagram.ts`](src/schema/dbdiagram.ts):
1. Buka SQL Editor di console Layerbase.
2. Salin seluruh isi skema dari fungsi `generateSqlDdlSchema()` di `src/schema/dbdiagram.ts` (atau panggil endpoint `/api/security/database-schema` saat server berjalan).
3. Jalankan script SQL tersebut. Skema akan otomatis membuat tabel-tabel utama:
   - `account` (Akun pengguna & otorisasi role)
   - `penjadwalan_klien` & `formulir_klien` (BOAS Counseling)
   - `laporan_sesi_konseling` & `folders_klien` (Arsip Rekam Medis Konseling)
   - `data_pengasuh` & `data_bayi` & `jadwal_pengasuh` (RUTH Shelter Operations)
   - `audit_log` & `encrypted_backups` (Keamanan & Kepatuhan HIPAA/PHI)

#### Langkah C: Set Environment Variable
Tambahkan variabel environment pada host Anda (Railway/Render/Workers/Vercel):
```env
DATABASE_URL="postgres://<username>:<password>@<host>.layerbase.com:5432/<dbname>?sslmode=require"
```

---

### 2. Menghubungkan dengan Cloudflare Workers

Cloudflare Workers dapat digunakan sebagai **Edge API Gateway** atau backend serverless dengan latensi sub-milidetik secara global.

#### Menggunakan Cloudflare Hyperdrive (Koneksi Cepat ke Layerbase)
Cloudflare Hyperdrive mengoptimalkan koneksi ke database Postgres eksternal seperti Layerbase dengan connection pooling di 300+ edge locations:

1. Buat binding Hyperdrive via Wrangler CLI di terminal:
   ```bash
   npx wrangler hyperdrive create boas-layerbase-db --connection-string="postgres://<username>:<password>@<host>.layerbase.com:5432/<dbname>?sslmode=require"
   ```
2. Buat file `wrangler.toml` di root project:
   ```toml
   name = "boas-ruth-api"
   main = "server.ts"
   compatibility_date = "2024-09-23"
   compatibility_flags = ["nodejs_compat"]

   [[hyperdrive]]
   binding = "HYPERDRIVE"
   id = "<ID_DARI_LANGKAH_1>"

   [vars]
   NODE_ENV = "production"
   ```
3. Tambahkan secret environment variables melalui terminal:
   ```bash
   npx wrangler secret put JWT_SECRET
   npx wrangler secret put SYSTEM_SALT
   ```
4. Di dalam kode Worker/Server, gunakan `env.HYPERDRIVE.connectionString` untuk query database Layerbase dengan latensi nol.

---

## Opsi Hosting Lainnya

### A. Railway / Render (Full-Stack Monolith — Paling Mudah)
Aplikasi ini sudah dilengkapi [`Procfile`](Procfile), [`railway.json`](railway.json), dan [`render.yaml`](render.yaml).

1. Hubungkan repository GitHub ini (`boas-ruth-app`) ke Railway atau Render.
2. Build Command:
   ```bash
   npm run build
   ```
3. Start Command:
   ```bash
   npm start
   ```
4. Environment Variables wajib diisi di Dashboard:
   - `NODE_ENV`: `production`
   - `JWT_SECRET`: (string acak minimal 32 karakter untuk verifikasi token)
   - `SYSTEM_SALT`: (string acak minimal 32 karakter untuk salt hashing)
   - `PORT`: (ditetapkan otomatis oleh host)
   - `DATABASE_URL`: (connection string Layerbase Anda)

### B. Vercel (Frontend Static SPA)
Aplikasi sudah memiliki [`vercel.json`](vercel.json) untuk rewrite SPA otomatis.
1. Import repository `boas-ruth-app` di dashboard Vercel.
2. Framework Preset: **Vite**
3. Build Command: `npm run build`
4. Output Directory: `dist`
5. Jika backend Express di-host terpisah (misal di Railway/Render), tambahkan env var di Vercel:
   ```env
   VITE_API_URL=https://nama-backend-anda.railway.app
   ```

---

## Menjalankan di Komputer Lokal (Local Dev)
```bash
# 1. Install dependencies
npm install

# 2. Jalankan mode development (frontend Vite + backend Express API otomatis reload)
npm run dev

# 3. Buka browser pada alamat
http://localhost:3000
```
Untuk login pertama kali dapat menggunakan akun preset:
- **KakLael** (Head Admin) / Password: `Lael123`
- **KakGrace** (Admin BOAS) / Password: `Grace123`
- **KakConny** (Admin RUTH) / Password: `Conny123`
- **KakEriska** (Konselor BOAS) / Password: `Eriska123`
