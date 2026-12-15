# Dokumen Kebutuhan Bisnis (Business Requirements Document - BRD)

**Nama Proyek:** Sistem Manajemen Terpadu BOAS dan RUTH  
**Nama Klien:** Yayasan BOAS Peduli Generasi dan Yayasan RUTH  
**Penyusun:** Tim Pengembang Aplikasi (TBA)  
**Tanggal:** 15 Desember 2026  
**Versi Dokumen:** 2.1.0  
**Status:** Draft (Menunggu Persetujuan dan Sign-Off)  
**Klasifikasi:** Rahasia (Internal dan Pemangku Kepentingan Berwenang)  
**Target Rilis:** Rilis Produksi (Tanggal Target: TBA)  

---

## Kontrol Dokumen (Document Control)

### Riwayat Revisi

| Versi | Tanggal | Penyusun | Ringkasan Perubahan | Status |
|---|---|---|---|---|
| 1.0.0 | 16 November 2026 | Tim Pengembang | Penyusunan awal BRD operasional BOAS dan RUTH. | Digantikan |
| 2.0.0 | 23 November 2026 | Tim Pengembang | Integrasi flowchart sistem, pembaruan fitur akun konselor tertaut dan ekspor PDF. | Digantikan |
| 2.1.0 | 15 Desember 2026 | Tim Pengembang | Revisi menyeluruh sesuai hasil review: penambahan kontrol dokumen, ruang lingkup, migrasi data, risiko, penyesuaian peran aktual, pemisahan detail teknis ke TSD, penandaan TBA, serta blok persetujuan. | Draft |

### Distribusi Dokumen

| Pihak Penerima | Peran / Jabatan | Keterangan |
|---|---|---|
| Perwakilan Yayasan BOAS Peduli Generasi | Pemilik Proyek / Stakeholder Utama | Review dan persetujuan kebutuhan bisnis BOAS |
| Perwakilan Yayasan RUTH | Pemilik Proyek / Stakeholder Utama | Review dan persetujuan kebutuhan bisnis RUTH |
| Tim Pengembang dan Infrastruktur | Pelaksana Teknis | Acuan perancangan dan implementasi sistem |

---

## 1. Ringkasan Eksekutif (Executive Summary)

**Sistem Manajemen Terpadu BOAS dan RUTH** adalah aplikasi web operasional yang menyatukan pengelolaan layanan konseling krisis kehamilan dan kesehatan mental (Yayasan BOAS Peduli Generasi) serta operasional shelter dan pengasuhan bayi 24 jam (Yayasan RUTH). Sistem ini menggantikan pencatatan manual berbasis spreadsheet, berkas fisik, dan pesan instan dengan satu portal terpadu yang menerapkan pembagian hak akses berbasis peran untuk menjaga kerahasiaan Data Medis dan Data Pribadi Sensitif (PHI/PII).

Dengan adanya sistem ini, yayasan memperoleh efisiensi pada proses penerimaan klien, penjadwalan konseling yang terhubung ke kalender konselor, pengelolaan rotasi shift pengasuh bayi secara terstruktur, pelaporan klinis, pengarsipan digital, serta pencadangan data terenkripsi untuk mendukung keberlanjutan layanan.

---

## 2. Latar Belakang dan Tujuan Proyek

### 2.1 Kondisi Saat Ini (As-Is)
Saat ini, operasional harian pada kedua yayasan masih mengandalkan beberapa media pencatatan yang terpisah. Data intake klien, rekam perkembangan sesi konseling, data identitas serta pertumbuhan bayi, hingga jadwal jaga pengasuh dikelola melalui spreadsheet, dokumen fisik, dan percakapan pesan instan.

### 2.2 Permasalahan Utama (Pain Points)
- **Fragmentasi Data:** Berkas klien konseling dan data operasional shelter tersebar di banyak file sehingga menyulitkan pencarian dan rekapitulasi.
- **Risiko Kerahasiaan Data Sensitif (PHI/PII):** Berkas spreadsheet dan chat tidak memiliki pembatasan akses per peran maupun jejak audit aktivitas pengguna.
- **Konflik dan Beban Penyusunan Jadwal:** Penyusunan jadwal jaga pengasuh 24 jam dilakukan manual sehingga rawan terjadi bentrok jadwal atau kekurangan pengasuh pada shift tertentu.
- **Keterlambatan Penugasan Konselor:** Proses dari penerimaan formulir klien hingga penugasan konselor dan penjadwalan sesi memakan waktu lama karena verifikasi manual.
- **Risiko Kehilangan Data:** Belum tersedia mekanisme pengarsipan terpusat dan pencadangan data terenkripsi yang terstandarisasi.

### 2.3 Tujuan Proyek dan Metrik Keberhasilan (KPI)
- **Sentralisasi Kasus dan Shelter:** Menyatukan seluruh data BOAS dan RUTH dalam satu sistem terpadu.
- **Perlindungan Data dan Kepatuhan:** Membatasi akses PHI/PII berdasarkan peran pengguna, menyediakan penyamaran data (masking) sesuai hak akses, dan mencatat log audit aktivitas.
- **Otomatisasi Validasi Jadwal dan Ekspor Laporan:** Memvalidasi kecukupan pengasuh 24 jam untuk setiap bayi aktif, menyusun template pesan jadwal WhatsApp, dan mengekspor dokumen PDF resmi yayasan.
- **Keberlanjutan Data:** Menyediakan fitur arsip digital serta ekspor dan pemulihan cadangan data terenkripsi.

| Metrik Keberhasilan | Kondisi Awal (Baseline) | Target Sistem Baru | Catatan Konfirmasi |
|---|---|---|---|
| Waktu penerimaan klien hingga penugasan konselor | 2 s.d. 3 hari (TBA) | Kurang dari 4 jam (TBA) | Angka baseline dan target perlu konfirmasi pemilik proyek |
| Tingkat konflik atau kekurangan cakupan shift pengasuh | Sekitar 12% per bulan (TBA) | 0% tervalidasi sistem | Angka baseline perlu konfirmasi pemilik proyek |
| Cakupan pencatatan jejak audit aktivitas utama | Manual / Parsial | 100% mutasi utama dan ekspor tercatat | Kebijakan retensi audit perlu konfirmasi |
| Waktu pemulihan data saat insiden (RTO) | Tidak terstandarisasi | Kurang dari 15 menit (TBA) | Bergantung pada strategi backup infrastruktur |

---

## 3. Ruang Lingkup (Scope)

### 3.1 Dalam Ruang Lingkup (In Scope)
- **Modul Umum dan Keamanan:** Autentikasi pengguna, manajemen akun dan permintaan reset kata sandi, pembatasan akses berbasis peran, dashboard kalender terpadu, notifikasi sistem, riwayat pencarian, log audit aktivitas, ekspor PDF log audit, serta pembuatan dan pemulihan cadangan data terenkripsi.
- **Modul BOAS (Konseling):** Manajemen calon konselor dan pembuatan akun tertaut, direktori daftar konselor, formulir intake klien (input manual dan impor CSV/tautan Google Sheets dari Google Form), penjadwalan sesi konseling, integrasi Google Calendar (sisi klien/browser), folder berkas klien, laporan perkembangan sesi konseling, ekspor PDF logbook konseling, dan arsip BOAS.
- **Modul RUTH (Shelter dan Bayi):** Manajemen data bayi asuhan (status tinggal atau keluar/diadopsi, berat/tinggi badan, catatan medis), direktori data pengasuh, penyusunan jadwal shift pengasuh 24 jam beserta validasi cakupan bayi, penghapusan otomatis jadwal shift berumur lebih dari 1 bulan, ekspor PDF/CSV jadwal mingguan, penyusunan draf pesan jadwal WhatsApp satu klik, dan arsip RUTH.

### 3.2 Di Luar Ruang Lingkup (Out of Scope)
- Integrasi payment gateway atau pemrosesan transaksi keuangan otomatis.
- Pengiriman pesan WhatsApp secara otomatis penuh di latar belakang melalui WhatsApp Business API berbayar (sistem menyediakan tautan manual satu klik via browser).
- Aplikasi mobile native (Android atau iOS); sistem diakses melalui peramban web responsif.
- Integrasi langsung dengan sistem rekam medis eksternal rumah sakit atau BPJS Kesehatan.
- Penyediaan infrastruktur server, domain, atau layanan hosting pihak ketiga di luar kode aplikasi.

---

## 4. Stakeholder dan Pengguna Sistem

### 4.1 Tabel Stakeholder

| Nama Stakeholder | Peran / Jabatan | Organisasi | Kontak |
|---|---|---|---|
| TBA | Pengurus / Penanggung Jawab Utama | Yayasan BOAS Peduli Generasi | TBA |
| TBA | Pengurus / Penanggung Jawab Utama | Yayasan RUTH | TBA |
| TBA | Koordinator Konselor | Yayasan BOAS Peduli Generasi | TBA |
| TBA | Koordinator Shelter | Yayasan RUTH | TBA |
| TBA | Project Manager / Lead Developer | Tim Pelaksana | TBA |

### 4.2 Peran Pengguna dan Matriks Hak Akses (Sesuai Implementasi Sistem)

Catatan penting: Pengasuh bayi (babysitter) dikelola sebagai **entitas data operasional** di dalam modul RUTH dan bukan sebagai akun login pengguna sistem. Peran login aktual dalam sistem adalah sebagai berikut:

| Peran Sistem (Kode Role) | Nama Tampilan | Lingkup Domain | Hak Akses Utama |
|---|---|---|---|
| `admin` | Head Admin | Global (BOAS, RUTH, Keamanan) | Akses penuh baca, ubah, arsip, hapus permanen, manajemen akun, permintaan reset sandi, log audit, dan backup/restore. |
| `counselor_boas` | Admin BOAS | BOAS dan Keamanan | Akses penuh modul BOAS, manajemen arsip BOAS, serta akses manajemen backup/restore sesuai konfigurasi aplikasi saat ini. |
| `boas_counselor` / `counselor` | Konselor BOAS | BOAS (Terbatas) | Melihat kalender jadwal dan folder/laporan sesi konseling yang ditugaskan kepadanya atau dibagikan melalui daftar akses folder. |
| `boas_intake` | Petugas Intake BOAS | BOAS (Terbatas) | Mengelola data formulir pendaftaran intake klien BOAS. |
| `counselor_ruth` / `ruth_coordinator` | Admin / Koordinator RUTH | RUTH dan Keamanan | Akses penuh modul RUTH (data bayi, data pengasuh, jadwal shift, arsip RUTH) serta akses manajemen backup/restore sesuai konfigurasi aplikasi saat ini. |
| `security_auditor` | Auditor Keamanan | Audit (Baca Terbatas) | Melihat ringkasan keamanan dan jejak audit sistem secara terbatas (read-only). |

### 4.3 Ringkasan Use Case per Aktor

![Use Case Diagram Sistem Manajemen Terpadu BOAS dan RUTH](assets/03_use_case_diagram.png)

- **Head Admin (`admin`):** Login, mengelola akun pengguna dan persetujuan reset kata sandi, memantau log audit dan integritas data, membuat dan memulihkan cadangan data, serta mengakses seluruh modul BOAS dan RUTH.
- **Admin BOAS (`counselor_boas`):** Login, menarik data formulir klien atau calon konselor dari CSV Google Form, menyeleksi calon konselor dan membuat akun tertaut, menjadwalkan sesi konseling, mengelola folder klien, dan mengarsipkan kasus selesai.
- **Konselor BOAS (`boas_counselor` / `counselor`):** Login, melihat jadwal konseling pribadi, menghubungkan Google Calendar, mencatat laporan sesi konseling pada folder klien yang ditugaskan, dan mengekspor PDF logbook jika sesi telah selesai.
- **Petugas Intake (`boas_intake`):** Login dan mengelola pengisian serta pembaruan formulir intake pendaftaran klien BOAS.
- **Admin / Koordinator RUTH (`counselor_ruth` / `ruth_coordinator`):** Login, mengelola data bayi asuhan dan data pengasuh, menyusun jadwal shift 24 jam, memantau cakupan bayi dan jam kerja pengasuh, mengekspor jadwal mingguan (PDF/CSV), mengirim draf jadwal via tautan WhatsApp, dan mengelola arsip RUTH.
- **Auditor Keamanan (`security_auditor`):** Login dan meninjau jejak audit sistem serta status integritas data secara *read-only*.

---

## 5. Alur Proses Bisnis (Business Process Flow)

### 5.1 Peta Proses Bisnis Level 0

![Peta Proses Bisnis Level 0 BOAS dan RUTH](assets/01_peta_proses_level0.png)

1. **Proses Manajemen Akses dan Keamanan:** Autentikasi pengguna, pengelolaan akun dan reset kata sandi, pencatatan log audit, serta pencadangan dan pemulihan data terenkripsi.
2. **Proses Pelayanan Konseling (BOAS):** Penerimaan dan skrining calon konselor, penerimaan formulir intake klien, triase dan penjadwalan sesi, dokumentasi laporan sesi per folder klien, serta pengarsipan.
3. **Proses Operasional Shelter (RUTH):** Registrasi bayi asuhan, pendataan pengasuh, penyusunan roster shift 24 jam, validasi cakupan pengasuhan, distribusi jadwal WhatsApp, dan pengarsipan.

### 5.2 Alur Kondisi Saat Ini (As-Is)
Pada kondisi sebelum sistem diterapkan, formulir klien diterima melalui Google Form lalu disalin manual ke spreadsheet, penjadwalan dilakukan lewat pesan WhatsApp tanpa deteksi bentrok, catatan sesi disimpan terpisah di dokumen lokal masing-masing konselor, dan jadwal shift pengasuh RUTH disusun manual di spreadsheet mingguan.

![Flowchart Kondisi Saat Ini As-Is](assets/02_flowchart_as_is.png)

### 5.3 Alur Kondisi Target (To-Be) per Domain
Untuk keterbacaan yang optimal, diagram alir kondisi target (To-Be) dipecah menjadi dua diagram beresolusi tinggi dengan pemisahan peran (*swimlane*), mencakup jalur gagal login, simbol Start/End, seluruh proses validasi, ekspor PDF/WhatsApp, serta pemeliharaan integritas data:

![Flowchart To-Be Autentikasi, Keamanan dan Domain BOAS](assets/04_flowchart_to_be_boas.png)

![Flowchart To-Be Operasional Shelter Bayi Domain RUTH](assets/05_flowchart_to_be_ruth.png)

---

## 6. Kebutuhan Fungsional (Functional Requirements)

| ID | Modul | Deskripsi Kebutuhan Bisnis | Prioritas | Catatan |
|---|---|---|---|---|
| **FR-001** | Autentikasi dan Sesi | Sistem menyediakan halaman login menggunakan username dan kata sandi dengan pembatasan percobaan login dan batas waktu sesi tidak aktif. | Must | Tanpa fitur login cepat akun uji coba di produksi. |
| **FR-002** | Manajemen Akun dan Reset Sandi | Head Admin dapat membuat, mengubah peran, mengganti kata sandi, dan menghapus akun pengguna. Pengguna dapat mengajukan permintaan reset kata sandi melalui menu lupa kata sandi yang tampil di dashboard admin. | Must | Terintegrasi dengan notifikasi dashboard. |
| **FR-003** | Dashboard Kalender dan Notifikasi | Sistem menampilkan ringkasan agenda konseling BOAS, jadwal shift RUTH, indikator status sistem, dan panel notifikasi aktivitas terbaru sesuai peran pengguna. | Must | Mengikuti hak akses domain masing-masing. |
| **FR-004** | Pencarian, Filter, dan Riwayat Pencarian | Setiap modul daftar data menyediakan fitur pencarian teks, filter multi-kriteria, pengurutan data, serta penyimpanan riwayat pencarian terakhir per pengguna. | Should | Mempercepat penelusuran berkas. |
| **FR-005** | BOAS: Formulir Intake Klien | Sistem mendukung pencatatan formulir intake klien kategori Klien External dan Klien Ruth beserta status persetujuan (informed consent), keluhan utama, dan riwayat medis. | Must | Data sensitif disamarkan (masking) sesuai peran. |
| **FR-006** | BOAS: Impor Data Google Form | Admin BOAS dapat mengimpor data formulir klien dan calon konselor melalui unggah file CSV lokal atau tautan CSV Google Sheets yang dipublikasikan dengan pemetaan kolom otomatis. | Must | Sinkronisasi dilakukan melalui modal impor CSV. |
| **FR-007** | BOAS: Calon Konselor dan Akun Tertaut | Admin BOAS dapat mengelola pelamar konselor melalui tahapan seleksi. Pelamar yang berstatus Lolos Seleksi dapat langsung dibuatkan akun login tertaut ke daftar konselor resmi. | Must | Mengurangi input berulang saat onboarding konselor. |
| **FR-008** | BOAS: Daftar Konselor dan Google Calendar | Sistem menampilkan direktori konselor aktif/cuti/nonaktif dan menyediakan koneksi akun Google Calendar pada profil konselor. | Should | Koneksi Google Calendar bersifat opsional per konselor. |
| **FR-009** | BOAS: Penjadwalan Klien | Admin BOAS dapat menjadwalkan sesi konseling, menetapkan konselor penanggung jawab, memperbarui status triase secara cepat, dan memantau status sesi (Menunggu Sesi, Aktif Konseling, Selesai). | Must | Terhubung dengan data formulir klien. |
| **FR-010** | BOAS: Folder Klien dan Laporan Sesi | Konselor dan Admin BOAS dapat mengelola folder klien, berbagi akses folder ke konselor tambahan, mencatat laporan perkembangan tiap sesi, dan mengekspor logbook PDF setelah sesi dinyatakan selesai. | Must | Akses folder dibatasi ketat untuk konselor. |
| **FR-011** | RUTH: Data Bayi Asuhan | Admin RUTH dapat mencatat, memperbarui, mengarsipkan, atau menghapus permanen data bayi meliputi tanggal masuk/keluar, berat/tinggi badan, status tinggal/diadopsi, dan catatan medis. | Must | Mutasi data bayi dibatasi khusus Admin. |
| **FR-012** | RUTH: Data Pengasuh | Admin RUTH dapat mengelola direktori staf pengasuh beserta tipe (Tetap, Volunteer, Shift), status kerja, kontak, dan rekap jam kerja terjadwal. | Must | Pengasuh tidak login langsung ke sistem. |
| **FR-013** | RUTH: Jadwal Shift 24 Jam dan Validasi | Admin RUTH dapat menyusun jadwal shift pengasuh mingguan (Senin s.d. Minggu), memantau cakupan 24 jam setiap bayi aktif, melacak jumlah hari kerja mingguan pengasuh, dan mengekspor jadwal mingguan ke PDF atau CSV. | Must | 1 pengasuh menangani maksimal 3 bayi per shift. |
| **FR-014** | RUTH: Pengiriman Jadwal WhatsApp | Sistem menyediakan modal penyusunan draf pesan jadwal mingguan per pengasuh dan membuka tautan WhatsApp (wa.me) untuk pengiriman satu klik oleh admin. | Should | Pengiriman tetap memerlukan konfirmasi klik admin. |
| **FR-015** | RUTH: Kebijakan Retensi Jadwal Shift | Sistem menghapus otomatis jadwal shift pengasuh yang berumur 1 bulan atau lebih dan menampilkan peringatan mingguan sebelum jadwal terhapus agar admin dapat mengekspor arsip PDF/CSV terlebih dahulu. | Should | Perlu konfirmasi kebijakan retensi oleh yayasan (TBA). |
| **FR-016** | Pengarsipan Digital (Arsip BOAS dan RUTH) | Data klien, konselor, laporan sesi, bayi, pengasuh, dan jadwal dapat dipindahkan ke modul arsip, dipulihkan kembali (satuan atau massal), atau dihapus permanen dengan alasan penghapusan. | Must | Mendukung ekspor daftar arsip ke PDF. |
| **FR-017** | Jejak Audit dan Ekspor PDF Audit | Sistem mencatat aktivitas login, logout, ekspor, pembuatan/pemulihan backup, sinkronisasi, dan penghapusan data ke dalam log audit, serta mendukung ekspor laporan audit ke PDF. | Must | Kebijakan pembatasan hapus log audit perlu konfirmasi (TBA). |
| **FR-018** | Pembuatan Cadangan Data Terenkripsi | Pengguna berwenang dapat mengunduh snapshot cadangan data terenkripsi berbasis frasa sandi dengan pilihan cakupan data (Semua, BOAS saja, atau RUTH saja). | Must | Berkas cadangan tersimpan juga di riwayat backup sistem. |
| **FR-019** | Pemulihan Data (Restore Backup) | Pengguna berwenang dapat memulihkan data sistem dari berkas cadangan terenkripsi atau riwayat backup tersimpan setelah memverifikasi kecocokan frasa sandi dekripsi. | Must | Mendukung validasi integritas berkas sebelum restore. |
| **FR-020** | Verifikasi Integritas Data | Sistem menyediakan fitur pemeriksaan integritas rekaman data untuk mendeteksi apabila terdapat perubahan data di luar jalur aplikasi resmi. | Should | Menggunakan tanda tangan integritas per rekaman. |

---

## 7. Kebutuhan Non-Fungsional (Non-Functional Requirements)

### 7.1 Keamanan, Kepatuhan, dan Privasi Data
- **Perlindungan Data PHI/PII:** Data klien konseling dan bayi asuhan hanya dapat diakses oleh peran yang berhak dan disamarkan (masked) pada tampilan antarmuka apabila peran pengguna tidak memiliki izin lihat penuh.
- **Kepatuhan Regulasi:** Sistem dirancang mendukung prinsip perlindungan data pribadi sesuai peraturan perundang-undangan yang berlaku di Indonesia (misalnya UU PDP, perlu konfirmasi tim hukum yayasan: TBA).
- **Informed Consent dan Retensi Data:** Formulir intake klien mencatat persetujuan layanan (informed consent). Kebijakan lama penyimpanan data klien dan log audit ditentukan bersama pemilik proyek (TBA).
- **Keamanan Transportasi dan Kredensial:** Seluruh akses produksi wajib menggunakan HTTPS/TLS, kata sandi pengguna disimpan dalam bentuk hash satu arah, dan akses tanpa izin ditolak oleh server.

### 7.2 Performa dan Kapasitas
- **Waktu Respon:** Operasi pencarian, penyaringan, dan pemuatan halaman ditargetkan selesai di bawah 300 milidetik pada jaringan broadband standar (TBA, perlu pengujian dengan volume data nyata).
- **Optimasi Muat Halaman:** Modul antarmuka dimuat secara bertahap agar waktu muat awal aplikasi tetap ringan pada perangkat kantor maupun seluler.

### 7.3 Ketersediaan dan Keandalan (Availability)
- **Target Ketersediaan:** Target layanan operasional adalah 99,9% selama jam pelayanan yayasan (TBA, bergantung pada paket infrastruktur hosting yang dipilih).
- **Pemulihan Bencana:** Target Recovery Point Objective (RPO) dan Recovery Time Objective (RTO) ditetapkan bersama pemilik proyek dan tim infrastruktur (TBA).

### 7.4 Skalabilitas, Kompatibilitas, dan Bahasa Sistem
- **Skalabilitas:** Arsitektur aplikasi mendukung peningkatan kapasitas basis data dan penyesuaian jumlah instans server apabila diperlukan di masa depan (TBA).
- **Kompatibilitas:** Aplikasi dapat dijalankan pada peramban web modern (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari versi terbaru) di perangkat desktop, tablet, dan ponsel.
- **Bahasa Sistem:** Seluruh antarmuka pengguna, pesan validasi, dan dokumen keluaran PDF menggunakan Bahasa Indonesia.

---

## 8. Data dan Integrasi Sistem

### 8.1 Migrasi Data Awal
Data awal yang berasal dari spreadsheet operasional, berkas fisik, atau catatan pesan instan dimigrasikan ke sistem melalui mekanisme berikut:

| Jenis Data | Sumber Asal | Format Migrasi | Perkiraan Volume |
|---|---|---|---|
| Data formulir intake klien BOAS | Spreadsheet / Google Form | File CSV melalui modal impor | TBA |
| Data calon konselor | Spreadsheet / Google Form | File CSV melalui modal impor | TBA |
| Data bayi dan pengasuh RUTH | Spreadsheet / Berkas fisik | Input bertahap via antarmuka admin | TBA |
| Data pengguna awal (Akun) | Daftar personel yayasan | Pembuatan akun oleh Head Admin | TBA |

### 8.2 Integrasi Sistem Eksternal

| Sistem Eksternal | Tujuan Integrasi | Mekanisme Saat Ini | Catatan |
|---|---|---|---|
| **Google Form / Google Sheets** | Menarik data pendaftar klien dan calon konselor | Unggah file CSV lokal atau ambil dari URL CSV Google Sheets publik di browser | Penggunaan tautan publik harus dibatasi agar data sensitif tidak terekspos. |
| **Google Calendar** | Menambahkan agenda sesi konseling ke kalender konselor | OAuth2 sisi klien melalui Google Identity Services (GIS) | Membutuhkan Google Cloud OAuth Client ID yang terdaftar. |
| **WhatsApp** | Mengirimkan rincian jadwal shift mingguan ke pengasuh | Pembuatan draf pesan dan pembukaan tautan URI `wa.me` | Pengiriman dilakukan satu klik secara manual oleh admin. |

---

## 9. Referensi Wireframe dan Mockup

Antarmuka pengguna sistem telah diimplementasikan secara langsung sebagai aplikasi web interaktif. Dokumen wireframe terpisah berstatus **Tidak Terpakai / TBA** (apabila diperlukan lampiran tangkapan layar antarmuka terbaru dari sistem produksi, akan ditambahkan pada revisi berikutnya).

---

## 10. Asumsi dan Batasan (Assumptions and Constraints)

### 10.1 Asumsi
- Yayasan BOAS dan Yayasan RUTH menunjuk personel penanggung jawab (Head Admin dan Admin Domain) untuk mengelola akun serta operasional harian.
- Perangkat pengguna di kantor dan shelter memiliki koneksi internet yang stabil serta peramban web modern.
- Kebijakan retensi jadwal RUTH 1 bulan, retensi data klien, dan cakupan backup disepakati bersama sebelum go-live.

### 10.2 Batasan
- **Anggaran dan Infrastruktur:** Pemilihan layanan hosting dan kapasitas server mengikuti persetujuan anggaran pemilik proyek (TBA).
- **Jadwal Rilis:** Tanggal rilis produksi final mengikuti penyelesaian tindak lanjut temuan keamanan dan persetujuan dokumen ini (TBA).
- **Batasan Teknis:** Pengiriman WhatsApp tidak berjalan otomatis di latar belakang tanpa API pihak ketiga, dan sinkronisasi Google Calendar membutuhkan login akun Google masing-masing konselor.

---

## 11. Risiko Proyek

| ID Risiko | Deskripsi Risiko | Dampak | Rencana Mitigasi |
|---|---|---|---|
| **RSK-01** | Kebocoran data PHI klien konseling atau bayi akibat tautan Google Sheet publik atau kredensial awal yang mudah ditebak. | Tinggi | Menghapus kredensial bawaan yang lemah, mewajibkan ganti sandi saat login pertama, dan mengamankan mekanisme impor data Google Form. |
| **RSK-02** | Kehilangan riwayat jadwal shift RUTH akibat penghapusan otomatis setiap 1 bulan. | Sedang | Menampilkan peringatan dini di dashboard jadwal, mewajibkan ekspor arsip PDF/CSV sebelum terhapus, dan mengonfirmasi kebijakan retensi dengan yayasan. |
| **RSK-03** | Ketergantungan operasional pada satu akun Head Admin. | Sedang | Menunjuk minimal dua personel cadangan yang memahami prosedur reset sandi, audit, dan restore backup. |
| **RSK-04** | Ketidakkonsistenan format data saat migrasi awal dari spreadsheet lama. | Sedang | Menyediakan fitur pemetaan kolom otomatis dan pratinjau data sebelum impor disimpan ke basis data. |

---

## 12. Kriteria Penerimaan Pengguna (User Acceptance Criteria - UAC)

| Kode UAC | Kode FR Terkait | Area Pengujian | Kriteria Penerimaan |
|---|---|---|---|
| **UAC-01** | FR-001, FR-010, FR-011 | Pembatasan Hak Akses | Pengguna dengan peran `boas_counselor` tidak dapat membuka modul RUTH, log audit, maupun folder klien yang tidak ditugaskan kepadanya (API mengembalikan status HTTP 403). |
| **UAC-02** | FR-013 | Validasi Cakupan Shift RUTH | Dashboard jadwal pengasuh menampilkan indikator kekurangan pengasuh apabila terdapat bayi aktif yang belum tercakup penuh 24 jam pada hari tertentu. |
| **UAC-03** | FR-008, FR-009 | Integrasi Google Calendar | Konselor yang telah menghubungkan akun Google Calendar dapat melihat dan menyinkronkan agenda sesi konselingnya ke Google Calendar. |
| **UAC-04** | FR-018, FR-019 | Integritas Cadangan Data | File cadangan terenkripsi tidak dapat dibaca menggunakan editor teks biasa dan proses restore gagal apabila frasa sandi tidak sesuai. |
| **UAC-05** | FR-010, FR-013, FR-017 | Ekspor Dokumen PDF Resmi | Ekspor PDF logbook konseling, jadwal mingguan RUTH, dan log audit berhasil diunduh dengan kop surat resmi dan tercatat di audit log. |
| **UAC-06** | FR-007 | Onboarding Konselor | Admin BOAS dapat membuat akun login langsung dari data calon konselor berstatus Lolos Seleksi tanpa menginput ulang biodata dasar. |

---

## 13. Persetujuan dan Sign-Off (Approval)

Dokumen ini menjadi dasar kesepakatan kebutuhan bisnis sebelum penetapan rilis produksi. Status dokumen akan berubah dari **Draft** menjadi **Disetujui** setelah seluruh pihak di bawah ini menandatangani persetujuan.

| Peran Penanda Tangan | Nama Lengkap | Organisasi | Tanda Tangan | Tanggal |
|---|---|---|---|---|
| Pemilik Proyek (BOAS) | TBA | Yayasan BOAS Peduli Generasi | ______________________ | ____ / ____ / 2026 |
| Pemilik Proyek (RUTH) | TBA | Yayasan RUTH | ______________________ | ____ / ____ / 2026 |
| Penanggung Jawab Teknis | TBA | Tim Pelaksana | ______________________ | ____ / ____ / 2026 |
