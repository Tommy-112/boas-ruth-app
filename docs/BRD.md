# Dokumen Kebutuhan Bisnis (Business Requirements Document - BRD)

**Nama Proyek:** Sistem Manajemen Terpadu BOAS & RUTH  
**Versi Dokumen:** 2.0.0  
**Status:** Disetujui untuk Implementasi  
**Klasifikasi:** Rahasia — Internal & Pemangku Kepentingan Berwenang  
**Target Rilis:** Rilis Produksi  

---

## Ringkasan Eksekutif (Executive Summary)

**Sistem Manajemen Terpadu BOAS & RUTH** adalah platform web operasional komprehensif yang dirancang untuk mendukung operasional harian dua yayasan kemanusiaan yang saling terintegrasi:
1. **Yayasan BOAS Peduli Generasi:** Berfokus pada pelayanan konseling krisis kehamilan, asesmen psikologis, dan pendampingan kesehatan mental.
2. **Yayasan RUTH:** Berfokus pada perlindungan dan pengasuhan bayi, penyelamatan ibu hamil dalam situasi krisis, serta operasional shelter bayi 24/7.

Sebelum adanya sistem ini, pencatatan data klien konseling, rekam medis bayi, dan rotasi jadwal pengasuh dilakukan secara terpisah melalui spreadsheet, berkas fisik, dan percakapan pesan instan. Sistem ini menyatukan seluruh alur kerja operasional ke dalam satu platform yang aman, terstandarisasi, dan dilengkapi pembagian peran (*Role-Based Access Control*) untuk melindungi Data Medis dan Data Pribadi Sensitif (PHI/PII), sekaligus mengotomatisasi administrasi harian.

---

## 1. Tujuan Proyek & Kriteria Keberhasilan

### 1.1 Tujuan Bisnis (Business Objectives)
- **Sentralisasi Data Kasus & Shelter:** Menghilangkan fragmentasi data dengan menyediakan satu portal terpadu untuk berkas konseling klien dan operasional shelter bayi.
- **Kepatuhan & Kerahasiaan Data Medis:** Menjamin perlindungan data pribadi dan rekam konseling sesuai standar perlindungan data medis dan privasi anak.
- **Otomatisasi Penjadwalan & Rotasi Kerja:** Menyediakan sistem pengaturan shift kerja pengasuh 24/7 (3 shift harian) dengan validasi tumpang tindih (*overlap check*) serta pengiriman jadwal otomatis via WhatsApp.
- **Sinkronisasi Kalender Konseling:** Mengintegrasikan jadwal sesi konseling langsung dengan Google Calendar konselor melalui protokol Google Identity Services (OAuth2).
- **Mencegah Kehilangan Data:** Menyediakan pencadangan data (*backup*) terenkripsi berbasis sandi (AES-256-GCM + PBKDF2-SHA256) serta pencatatan jejak audit (*audit trail*) yang tidak dapat dimanipulasi.
- **Modularitas & Kemudahan Integrasi:** Menjaga antarmuka persistensi data yang modular dan fleksibel, memudahkan penyesuaian infrastruktur basis data oleh tim pengelola sistem tanpa merombak logika aplikasi.

### 1.2 Metrik Keberhasilan (Key Performance Indicators)
| Metrik | Kondisi Awal (Baseline) | Target Sistem Baru |
|---|---|---|
| Waktu Penerimaan Klien hingga Penugasan Konselor | 2–3 hari | < 4 jam |
| Tingkat Konflik / Tumpang Tindih Shift Pengasuh | ~12% kesalahan per bulan | 0% (divalidasi otomatis oleh sistem) |
| Cakupan Jejak Audit (*Audit Trail*) | Manual / Parsial | 100% mutasi data tercatat |
| Waktu Pemulihan Data (*RTO*) saat Insiden | Tidak terstandarisasi | < 15 menit melalui backup terenkripsi |
| Pembuatan Akun Konselor Baru | Manual (1–2 hari kerja) | Instan via modal akun tertaut (*Linked Account*) |

---

## 2. Struktur Organisasi & Matriks Peran Pengguna

Sistem menerapkan hierarki pembagian peran yang ketat untuk menjamin prinsip *least privilege*:

> **Tingkat 1:** **Head Administrator** (Pengawas Sistem Global & Tata Kelola Keamanan)  
> └── **Tingkat 2 (BOAS):** **Admin BOAS** ──> **Tingkat 3:** **Konselor** (Kasus Klinis Terbimbing)  
> └── **Tingkat 2 (RUTH):** **Admin RUTH** ──> **Tingkat 3:** **Pengasuh** (Operasional Shelter 24/7)  

### 2.1 Definisi Peran & Tanggung Jawab Operasional

| Peran (*Role*) | Lingkup Domain | Tanggung Jawab Utama | Tingkat Akses |
|---|---|---|---|
| **Head Admin** (`head_admin`) | Global (Sistem) | Pengawasan tata kelola sistem, manajemen siklus akun pengguna, peninjauan log audit menyeluruh, serta pencadangan & pemulihan data sistem. | Akses Penuh Baca/Tulis & Admin Keamanan |
| **Admin BOAS** (`admin_boas`) | BOAS (Konseling) | Pengelolaan calon konselor, pembuatan akun konselor tertaut, penarikan formulir intake klien (Google Form), penjadwalan sesi konseling, dan pengarsipan rekam medis. | Baca/Tulis Penuh Domain BOAS |
| **Admin RUTH** (`admin_ruth`) | RUTH (Shelter) | Registrasi identitas & rekam kesehatan bayi, direktori staf pengasuh, penyusunan jadwal shift 24/7, ekspor PDF jadwal resmi, dan pengiriman jadwal WhatsApp. | Baca/Tulis Penuh Domain RUTH |
| **Konselor** (`counselor`) | BOAS (Konseling) | Mengakses profil klien yang ditugaskan, sinkronisasi agenda ke Google Calendar pribadi, serta pengisian laporan klinis perkembangan sesi. | Terbatas pada Kasus yang Ditugaskan |
| **Pengasuh** (`caregiver`) | RUTH (Shelter) | Meninjau kalender shift kerja harian, instruksi perawatan bayi, dan panduan operasional shelter. | Terbatas Baca Jadwal Operasional |

---

## 3. Diagram Alir Sistem Operasional Terpadu (System Flowchart)

Berikut adalah diagram alir resmi operasional sistem yang memetakan percabangan autentikasi pengguna, modul operasional BOAS, modul operasional RUTH, hingga proses enkripsi dan persistensi data:

![Diagram Alir Sistem Operasional BOAS & RUTH](assets/flowchart_sistem.png)

---

## 4. Penjelasan Rinci Alur Proses Operasional

### 4.1 Tahap Autentikasi & Gerbang Masuk Pengguna
1. **Layar Masuk (*Login Screen*):** Pengguna memasukkan username dan kata sandi pada gerbang otentikasi tunggal.
2. **Pemeriksaan Akun & Domain:** Sistem memverifikasi kredensial dan menentukan apakah akun terafiliasi dengan domain **BOAS**, domain **RUTH**, atau **Head Admin**.
3. **Penyaluran Antarmuka (*Interface Routing*):**
   - Jika akun terdaftar sebagai personel BOAS, sistem memunculkan antarmuka operasional BOAS.
   - Jika akun terdaftar sebagai personel RUTH, sistem memunculkan antarmuka operasional shelter RUTH.
   - Jika akun atau kata sandi tidak valid, sistem menolak akses dan mengembalikan pengguna ke layar login dengan pesan informatif.

---

### 4.2 Alur Operasional Domain BOAS (Layanan Konseling)

Seluruh data formulir pada domain BOAS dirancang dapat ditarik secara otomatis dari integrasi Google Form eksternal melalui tombol sinkronisasi instan (*GForm Sync Button*).

> **Tahapan Alur BOAS:** **Intake / GForm** ➔ **Triase & Seleksi** ➔ **Penjadwalan & Google Calendar** ➔ **Dokumentasi Sesi** ➔ **Hashing & Enkripsi Basis Data**

#### A. Input & Pembaruan Data Klien Konseling
- **Trigger:** Klien baru terdaftar atau terdapat pembaruan status klien aktif.
- **Atribut Data:** Nama lengkap, tanggal masuk/pendaftaran, alamat tempat tinggal, alamat email, jenis kelamin, status triase urgensi (Tinggi, Sedang, Rendah), dan status sesi konseling.
- **Aksi Sistem:** Data divalidasi, dilakukan hashing/enkripsi, dan dicatat ke basis data BOAS dengan jejak audit otomatis.

#### B. Pengelolaan Calon Konselor & Akun Tertaut (*Linked Counselor Account*)
- **Trigger:** Pendaftaran konselor relawan baru atau proses seleksi berkas calon konselor.
- **Atribut Data:** Nama lengkap, jenis kelamin, tempat & tanggal lahir, nomor WhatsApp, email, alamat domisili, posisi/spesialisasi yang dilamar, riwayat pengalaman konseling, berkas CV/resume, komitmen durasi (bulan), dan status seleksi (Menunggu Review, Wawancara, Diterima, Ditolak).
- **Penyediaan Akun Instan:** Calon konselor yang telah diterima dapat langsung dibuatkan akun login sistem tertaut (*Linked Account*) oleh Admin BOAS dengan kredensial aman.

#### C. Dokumentasi Riwayat Sesi Konseling (*Clinical Progress Notes*)
- **Trigger:** Selesainya sesi konseling antara konselor dan klien.
- **Atribut Data:** Waktu mulai, waktu selesai, inisial kode klien, tanggal pelaksanaan, nama konselor pendamping, keluhan awal klien, hasil dan dinamika konseling, bentuk intervensi psikologis yang diberikan, rekomendasi sesi lanjutan (Ya/Tidak), alasan/keterangan tindak lanjut, dan catatan rahasia konselor.
- **Keamanan Rekam Medis:** Dokumen sesi diproteksi ketat dan hanya dapat diakses oleh konselor bersangkutan dan administrator berwenang.

#### D. Pengisian Formulir Pendaftaran Klien Lengkap (*Comprehensive Intake Dossier*)
- **Trigger:** Intake komprehensif untuk klien yang membutuhkan pendampingan mendalam atau rujukan medis.
- **Atribut Data:** Waktu pengisian (*timestamp*), persetujuan tindakan medis (*informed consent*), nama lengkap, nama panggilan, nomor WhatsApp, alamat email, jenis kelamin, tempat & tanggal lahir, usia, status perkawinan, status kehamilan/kandungan, alamat lengkap, urutan anak dalam keluarga, status orang tua, domisili tinggal bersama siapa, agama, suku bangsa, pendidikan terakhir, pekerjaan saat ini, nama instansi/sekolah, semester/kelas, pihak pemohon konseling, permasalahan utama yang dihadapi, riwayat konsultasi psikolog/psikiater sebelumnya, daftar tanda/gejala masalah, serta berkas bukti pembayaran/administrasi.

---

### 4.3 Alur Operasional Domain RUTH (Shelter & Pengasuhan Bayi)

Operasional shelter RUTH dirancang untuk memastikan kesinambungan perawatan bayi tanpa jeda selama 24 jam sehari, 7 hari seminggu.

> **Tahapan Alur RUTH:** **Registrasi Bayi & Staf** ➔ **Penyusunan 3-Shift 24/7** ➔ **Validasi Konflik Roster** ➔ **Ekspor PDF & Disposisi WhatsApp** ➔ **Hashing & Basis Data**

#### A. Registrasi & Manajemen Data Pengasuh
- **Trigger:** Penambahan atau pembaruan profil staf pengasuh bayi di shelter.
- **Atribut Data:** Nama lengkap, tipe/kategori pengasuh (Tetap, Magang, Relawan), status keaktifan kerja, alamat email, nomor kontak WhatsApp, dan keahlian khusus pengasuhan.

#### B. Registrasi & Rekam Kesehatan Bayi
- **Trigger:** Penerimaan bayi baru di shelter atau pembaruan status bayi asuhan.
- **Atribut Data:** Nama bayi/kode registrasi, status perawatan, tanggal masuk shelter, tanggal rencana keluar/adopsi/reunifikasi, rekam pertumbuhan (berat badan, panjang badan), dan instruksi diet/alergi khusus.

#### C. Penjadwalan Shift Pengasuh (Rotasi 3 Shift 24/7)
- **Struktur Shift Harian:**
  1. **Shift Pagi:** 07:00 – 15:00 WIB
  2. **Shift Siang:** 15:00 – 23:00 WIB
  3. **Shift Malam:** 23:00 – 07:00 WIB
- **Atribut Data Shift:** Tanggal penugasan, jam shift, nama pengasuh bertugas, penugasan bayi asuhan (Bayi 1, Bayi 2, Bayi 3), tipe pengasuh, kualifikasi keahlian, dan catatan khusus operasional shift.
- **Validasi Otomatis:** Sistem mendeteksi secara otomatis potensi kekurangan staf (*understaffed shift*) dan menolak penugasan ganda pada jam yang beririsan untuk pengasuh yang sama.

#### D. Ekspor Jadwal Roster & Pengiriman WhatsApp
- **Ekspor Dokumen PDF Resmi (*Ruth Schedule Export*):** Jadwal mingguan dapat diekspor langsung ke format PDF berstandar cetak dengan header resmi yayasan (`ruthheader.jpg`).
- **Disposisi Pesan WhatsApp:** Sistem menyusun ringkasan roster shift ke dalam template pesan teks terstruktur yang dapat dikirimkan langsung ke kontak/grup WhatsApp staf shelter dengan satu klik.

---

## 5. Kebutuhan Fungsional Perangkat Lunak (Functional Requirements)

### Modul 1: Manajemen Identitas, Otentikasi & Otorisasi
- **FR-1.1:** Sistem wajib mengotentikasi pengguna melalui username dan kata sandi yang diproteksi algoritma hashing scrypt berkekuatan tinggi.
- **FR-1.2:** Sistem wajib menerapkan kontrol akses berbasis peran (RBAC) pada setiap antarmuka pengguna dan endpoint layanan API.
- **FR-1.3:** Token sesi wajib ditandatangani secara kriptografis (HMAC-SHA256) dengan masa kedaluwarsa terukur.
- **FR-1.4:** Sistem wajib menyediakan fitur pembuatan akun tertaut (*Linked Account*) secara instan bagi calon konselor yang telah disetujui.

### Modul 2: Pelayanan Konseling BOAS
- **FR-2.1:** Modul intake formulir wajib mendukung pengisian manual maupun sinkronisasi otomatis dari Google Form.
- **FR-2.2:** Modul penjadwalan konseling wajib mendukung integrasi agenda ke Google Calendar melalui Google Identity Services (GIS).
- **FR-2.3:** Sistem wajib menyediakan formulir rekam kemajuan sesi konseling klinis (*Progress Notes*) yang tersimpan aman.
- **FR-2.4:** Sistem wajib menyediakan fitur pengarsipan rekam medis konseling dengan fasilitas ekspor berkas ke dokumen PDF ber-header resmi (`boasheader.jpg`).

### Modul 3: Manajemen Shelter Bayi RUTH
- **FR-3.1:** Sistem wajib mencatat biodata bayi, riwayat medis, dan perkembangan fisik secara berkala.
- **FR-3.2:** Sistem wajib mengelola direktori staf pengasuh beserta preferensi shift dan status keaktifan.
- **FR-3.3:** Mesin penjadwalan wajib mengelola alokasi 3 shift harian secara 24/7 dan memberikan peringatan dini atas kekurangan kuota pengasuh per shift.
- **FR-3.4:** Sistem wajib menyediakan fitur ekspor jadwal jaga shelter ke dokumen PDF terstandarisasi dan template pengiriman pesan WhatsApp.

### Modul 4: Keamanan Data, Log Audit & Pencadangan Sistem
- **FR-4.1:** Setiap aktivitas mutasi data (tambah, ubah, hapus, unduh arsip) wajib dicatat dalam tabel audit yang bersifat *append-only* (tidak dapat diedit/dihapus).
- **FR-4.2:** Sistem wajib menyediakan mekanisme backup database terenkripsi AES-256-GCM yang diperkuat algoritma penurunan kunci PBKDF2-SHA256 (100.000 iterasi) dengan frasa sandi rahasia.
- **FR-4.3:** Fitur backup wajib mendukung pemilihan lingkup pencadangan data (*Scoped Backup*: Keseluruhan Sistem / Khusus BOAS / Khusus RUTH).
- **FR-4.4:** Sistem wajib menyediakan skema relasional PostgreSQL lengkap via generator DDL mandiri untuk memudahkan replikasi dan migrasi.

---

## 6. Kebutuhan Non-Fungsional (Non-Functional Requirements)

### 6.1 Keamanan & Privasi Data
- **NFR-1.1:** Seluruh lalu lintas data jaringan wajib menggunakan enkripsi transportasi TLS 1.3 / HTTPS.
- **NFR-1.2:** Rekam konseling kejiwaan dan data bayi asuhan diproteksi sebagai Protected Health Information (PHI) dan dilarang terekspos ke peran di luar haknya.
- **NFR-1.3:** Data cadangan wajib dienkripsi penuh sehingga tidak dapat dibaca tanpa frasa sandi yang sah.

### 6.2 Performa & Keandalan
- **NFR-2.1:** Waktu respon antarmuka untuk operasi pencarian dan penyaringan data rata-rata di bawah 300 milidetik.
- **NFR-2.2:** Pemuatan modul halaman operasional utama memanfaatkan *lazy loading* (`React.lazy` + `Suspense`) guna menjaga ukuran bundel JavaScript awal tetap ringan dan responsif.
- **NFR-2.3:** Target ketersediaan (*availability*) sistem adalah 99.9% selama jam operasional pelayanan.

### 6.3 Fleksibilitas & Adaptabilitas Infrastruktur
- **NFR-3.1:** Lapisan persistensi data dirancang modular dan independen terhadap penyedia hosting tertentu, memudahkan tim pengelola infrastruktur untuk menyesuaikan basis data operasional (PostgreSQL atau penyimpanan terkelola lainnya) sesuai kebutuhan masa depan.

---

## 7. Kriteria Penerimaan Pengguna (User Acceptance Criteria - UAC)

| Kode | Area Pengujian | Kriteria Keberhasilan yang Diharapkan |
|---|---|---|
| **UAC-01** | Pembatasan Hak Akses | Pengguna dengan peran `counselor` atau `caregiver` tidak dapat mengakses menu administrasi akun, log audit sistem, maupun halaman domain di luar tugasnya (sistem mengembalikan status HTTP 403 Forbidden). |
| **UAC-02** | Validasi Tumpang Tindih Shift | Upaya menugaskan pengasuh yang sama pada dua shift yang berbenturan jam operasionalnya pada tanggal yang sama langsung diblokir oleh sistem dengan pesan peringatan. |
| **UAC-03** | Integrasi Google Calendar | Pembuatan jadwal sesi konseling yang mengaktifkan sinkronisasi kalender berhasil menerbitkan agenda baru pada kalender Google konselor yang terhubung. |
| **UAC-04** | Validasi Dekripsi Cadangan | Berkas backup terenkripsi yang diunduh tidak dapat dibuka dengan editor teks biasa dan hanya dapat dipulihkan (*restore*) ke sistem apabila kata sandi dimasukkan dengan tepat. |
| **UAC-05** | Ekspor Dokumen Resmi | Seluruh hasil ekspor dokumen PDF (rekam konseling, riwayat audit, dan jadwal shift RUTH) secara konsisten memuat kop surat/header resmi yayasan. |
| **UAC-06** | Pembuatan Akun Konselor | Admin BOAS dapat membuat akun login langsung dari baris data calon konselor yang diterima tanpa perlu menginput ulang data secara terpisah. |
