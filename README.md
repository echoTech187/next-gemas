# STATUS RILIS AKTIF: NEXT GEMAS (2027) — v4.0.6 (26 Des 2026)

> Dokumentasi di bawah mencakup arsitektur dasar `v2.9.4`. Ringkasan di atas ini adalah **acuan terkini v4.0.6** yang sesuai dengan `index.html` (`localStorage` key `next_gemas_state_v6`).

- **Mode Operasional:** Standalone Web Management Dashboard + WhatsApp (`wa.me` *click-to-chat*, siap *toggle* `AUTO_GATEWAY` tanpa ketergantungan integrasi SATUSEHAT/SIMRS).
- **Input Master Data:** Input manual tervalidasi (tanpa fitur *Import Excel* massal).
- **Arsitektur Akses:** **8 Peran RBAC** sesuai prinsip *least privilege* UU PDP No. 27/2022 (`Manajer Program` *view-only*, `Admin Sistem` terpisah dari data medis, `Petugas Farmasi / Apoteker` terpisah dari `Bidan` & `Dokter`).
- **Pembaruan v4.0.6 (26 Des 2026):** Penyelarasan 1:1 pada **6 KPI Bulanan** (Juknis Bab 9), konsistensi filter obat `BAYI_ANAK` (*Amoksisilin* MTBS), pendalaman **Checklist SDIDTK Lanjutan** & sub-form **UKS/PKPR (5–18 tahun)**, serta penambahan tab **Peta Jalan 4 Fase Implementasi** (Juknis Bab 9.2) bagi Manajer Program.
- **Pembaruan v4.0.1 (23 Des 2026):** Penyeragaman label `Profil 360°` → **Rekam Peserta** dan `Lihat Due List ›` → **Lihat Semua ›**, penyembunyian kartu `+ Buat Resep Multi-Obat / e-Resep` bagi `bidan` di Tab *Obat & PMT* (dengan kartu *Pill Count* terpisah), serta finalisasi **Video 2: Bidan, Perawat & Tenaga Gizi** (`36:07`, `62 beats`).

## Akun Demo Aktif (Password bebas non-kosong + MFA 6 digit bebas)
| Peran | Nama | Email | Institusi / Unit |
| :--- | :--- | :--- | :--- |
| **Manajer Program** | dr. Hendra Wijaya | `dr.hendra@gemas.djarumfoundation.org` | Djarum Foundation • Kab. Kudus |
| **Admin Sistem** | Raka Pratama | `admin@gemas.djarumfoundation.org` | Tim Sistem • Kab. Kudus |
| **Dokter Pemeriksa** | dr. Adi Pratama | `dr.adi@gemas.djarumfoundation.org` | Klinik Pratama GEMAS Kudus |
| **Bidan & Tenaga Gizi** | Bidan Sari, A.Md | `bd.sari@gemas.djarumfoundation.org` | Puskesmas Jati • Kudus |
| **Petugas Farmasi** | Apt. Dewi Rahma | `farmasi@gemas.djarumfoundation.org` | Instalasi Farmasi • Pkm Jati |
| **Pendamping Rujukan** | Rini Kartika, S.KM | `rini.navigator@gemas.djarumfoundation.org` | Unit Kendali Rujukan GEMAS |
| **Dokter / Petugas RS** | dr. Nadia Kusuma | `dr.nadia@rsudkudus.go.id` | RSUD dr. Loekmono Hadi Kudus |
| **Kader Posyandu** | Kader Tuti | `kader.tuti@gemas.djarumfoundation.org` | Posyandu Melati 3 • Desa Jati |

---

# NEXT GEMAS (2027) — Web-Based Management Dashboard

**Gerakan Menjaga Periode Emas (Djarum Foundation)**
*Jangkauan Bunda • Tumbuh Prima • Generasi Juara*

NEXT GEMAS (2027) adalah sistem **Web-Based Management & Clinical Operations Dashboard** yang dirancang untuk mentransformasi Program GEMAS dari pencatatan berbasis kunjungan (*visit-based*) menjadi sistem pemantauan berbasis populasi dan risiko (*population & risk-based*) dengan alur rujukan tertutup (*closed-loop*).

---

## 1. Ruang Lingkup Proyek (Keputusan Klien)

| Aspek | Status | Keterangan |
| :--- | :--- | :--- |
| **Web Management & Clinical Operations Dashboard** | **In-Scope** | Aplikasi web responsif (desktop & tablet) dengan *Role-Scoped Sidebar* untuk 6 peran pengguna internal dan jejaring rujukan. |
| **Master Data Terpusat (9 Modul Khusus Manajer)** | **In-Scope** | Pengelolaan *Wilayah & Sasaran*, *Faskes & RS*, *Profesi & Jabatan*, *SDM & Tim Klinis*, *Obat & Suplemen*, *Diagnosis ICD-10*, *Hambatan LTFU*, *Protokol & WA*, serta *Alat & Kalibrasi* dalam grup akordeon sidebar. |
| **Import Excel & Ekspor Laporan Eksekutif 6 KPI** | **In-Scope** | Unggah rekap skrining/peserta dengan validasi otomatis anomali Z-score/NIK langsung dari *Data Peserta* serta ekspor laporan CSV/PDF/Excel bulanan. |
| **WhatsApp / SMS Gateway (Terpusat dari Dashboard)** | **In-Scope** | Pengingat kontrol 30 hari dan *follow-up* mangkir ke peserta tanpa memuat diagnosis sensitif (`contains_sensitive_dx = FALSE`). |
| **Interoperabilitas SATUSEHAT (HL7 FHIR R4)** | **In-Scope** | Skema data dan bridge ekspor siap integrasi dengan ekosistem Kemenkes RI. |
| **Aplikasi Android / iOS untuk Pasien** | **Out-of-Scope** | Klien tidak membutuhkan aplikasi mobile di sisi pasien; seluruh layanan dan komunikasi dikendalikan dari Web Dashboard. |

## 2. Masalah yang Diselesaikan (Baseline S1 2026 vs Target 2027)

Berdasarkan evaluasi *Policy Brief GEMAS Domain 1, 4, 5, 6* dan *Juknis Klinis Bab 1 & 8*, sistem baru ini dibangun untuk menutup enam celah kritis berikut:

| Indikator / Celah Kritis | Baseline Semester I 2026 | Target NEXT GEMAS 2027 | Solusi Utama di Web Dashboard |
| :--- | :--- | :--- | :--- |
| **Akuisisi Peserta Baru & Denominator** | Anak baru turun **12,9%**; denominator sasaran belum ada | Basis data denominator utuh per wilayah | Master **Wilayah & Sasaran** (`population_master`) & pelacakan cakupan riil |
| **Ketepatan Waktu Kontrol 30 Hari** | **48%** (anak masalah berat 20% lebih kecil peluang kembali) | **≥85%** (dengan prioritas kohort risiko berat) | Kalender kontrol 30 hari di **Rekam Peserta** + pengingat WA/SMS Gateway |
| **Keterhubungan Rantai Data Ibu–Anak** | **54,6%** (5.206 dari 9.537 anak tertaut valid) | **≥95%** tertaut longitudinal | *Mandatory Mother–Pregnancy–Child Linkage* di **Data Peserta** |
| **Rujukan *Closed-Loop*** | Baru **18,1%** (47/260 anak masalah berat) tercatat dirujuk | Rujukan tepat waktu **≥90%** & Tindak lanjut **100%** | *State Machine* rujukan 4 warna + wajib umpan balik tertulis **Portal RS Jejaring** |
| **Kualitas Data & Anomali Pengukuran** | Lompatan **HAZ >2 SD (20,5%)** & **WHZ >2 SD (18,5%)** | Anomali terblokir sebelum tersimpan | *Plausibility Jump Check* real-time di **Skrining Klinis** & validator **Import Excel** |
| **Kelengkapan Data & Privasi** | IMT awal, HIV/HBsAg, usia gestasi lahir belum lengkap | Mandatory gate + enkripsi data sensitif | *Field gate* K1/kelahiran, **Mode Privasi Brak** (UU PDP) & enkripsi AES-256 |

## 3. Peta Dokumentasi Repositori

Gunakan panduan urutan baca berikut sesuai peran Anda di tim pengembangan:

| File | Fokus Utama | Pembaca Utama |
| :--- | :--- | :--- |
| `readme.md` | Ringkasan proyek, ruang lingkup, arsitektur ringkas, dan cara *setup* lokal | Semua Anggota Tim |
| `plan.md` | Rencana pengembangan 8 Sprint, peta jalan 4 Fase Juknis, migrasi data, dan mitigasi risiko | Project Manager, Tech Lead, QA |
| `specification.md` | Spesifikasi fungsional modul (Layanan Klinis, Operasional & Laporan, Master Data), RBAC 6 peran, dan syarat non-fungsional | Product Manager, Engineer, Tim Klinis |
| `design.md` | Arsitektur sistem web, desain database 33 entitas, kontrak REST API, *state machine*, dan UI/UX (*Role-Scoped Sidebar* & *Rekam Peserta*) | Architect, Backend, Frontend, UI/UX |
| `rules.md` | Seluruh ambang klinis WHO/Kemenkes, *guardrail* sistem, SLA triase 4 warna, UU PDP, aturan UI/Navigasi, dan standar kode | Backend, Frontend, QA, Koordinator Klinis |
| `next_gemas_schema.sql` | Skrip DDL PostgreSQL 16 siap eksekusi (33 tabel, *constraint*, indeks, dan 2 KPI *views*) | Backend & Database Engineer |
| `next_gemas_openapi.yaml` | Kontrak spesifikasi OpenAPI 3.1.0 (v2.9.2: 49 path / 58 operasi) siap impor ke Swagger / Postman | Backend, Frontend, QA |
| `skrip_storyboard_video_next_gemas_2027.md` | Storyboard siap rekam: 1 video pengenalan + 6 video tutorial per peran RBAC, lengkap dengan detail halaman, aksi, dan efek lintas-modul | Tim Produksi Video, Trainer, Koordinator Klinis |
| `voice_over_text_next_gemas_2027.md` | Naskah voice-over (teleprompter/TTS) untuk 7 video, sinkron dengan storyboard dan alur login 2 langkah | Pengisi Suara, Tim Produksi Video |
| `next_gemas_prototype_erd.html` | Purwarupa Web Dashboard interaktif siap pakai (Overview, Data Peserta, Rekam Peserta, Skrining Klinis, Verifikasi Dokter, Rujukan & SLA, Portal RS, Laporan & LTFU, Kontrol 30 Hari, serta 8 Master Data termasuk Obat & Suplemen) | Semua Pemangku Kepentingan |

## 4. Rekomendasi Tech Stack

- **Frontend (Unified Web Dashboard):** React / Next.js (App Router) + TypeScript + Tailwind CSS + TanStack Query + Chart.js / Recharts.
- **Backend API & Clinical Rule Engine:** Node.js (NestJS + TypeScript) atau Go (Fiber/Gin) dengan arsitektur *Modular Monolith* siap *scale-out*.
- **Database & Cache:** PostgreSQL 16 (dengan ekstensi `uuid-ossp` dan `pgcrypto` untuk enkripsi kolom sensitif) + Redis (cache sesi MFA & antrean *worker*).
- **Job Queue & Notifikasi:** BullMQ / RabbitMQ untuk alarm SLA triase 4 warna, *follow-up* mangkir (≤24 jam / 48–72 jam), dan pengiriman WhatsApp Business API / SMS Gateway.
- **Ekspor Laporan & Integrasi:** Puppeteer/Playwright (PDF Laporan 6 KPI), ExcelJS (Bulk Import/Export XLSX/CSV), dan adapter HL7 FHIR R4 (SATUSEHAT Kemenkes).

## 5. Struktur Direktori Repositori yang Disarankan

```text
next-gemas-web/
├── docs/
│   ├── readme.md
│   ├── plan.md
│   ├── specification.md
│   ├── design.md
│   ├── rules.md
│   ├── next_gemas_openapi.yaml
│   └── next_gemas_prototype_erd.html
├── database/
│   ├── migrations/
│   │   └── 001_next_gemas_schema.sql
│   └── seeds/
│       └── reference_who_zscore_lms.sql
├── apps/
│   ├── web-dashboard/          # Next.js + TypeScript (6 Peran RBAC, Role-Scoped Sidebar)
│   └── api-server/             # NestJS / Go REST API + Clinical Rule Engine + Workers
└── docker-compose.yml          # PostgreSQL 16 + Redis + Mail/WA Mock Server
```

## 6. Panduan Setup Lingkungan Lokal (Quick Start)

1. **Siapkan Prasyarat:** Node.js v20 LTS, PostgreSQL 16, Redis 7, dan Docker Desktop.
2. **Konfigurasi Variabel Lingkungan:** Salin `.env.example` menjadi `.env` pada `apps/api-server/` dan isi parameter wajib:
   - `DATABASE_URL` (koneksi PostgreSQL 16)
   - `REDIS_URL` (koneksi antrean SLA & sesi)
   - `JWT_SECRET` & `DATA_ENCRYPTION_KEY_AES256` (kunci enkripsi kolom sensitif HIV/IMS/Jiwa/Kekerasan)
   - `WA_GATEWAY_API_URL` & `WA_GATEWAY_TOKEN` (layanan WhatsApp Business API)
   - `SATUSEHAT_CLIENT_ID` & `SATUSEHAT_CLIENT_SECRET` (opsional untuk mode staging FHIR R4)
3. **Inisialisasi Database:** Jalankan `psql "$DATABASE_URL" -f database/migrations/001_next_gemas_schema.sql` untuk membentuk 33 tabel, seluruh *check constraint* klinis, indeks, dan *views* KPI bulanan.
4. **Jalankan Layanan:** Jalankan backend API di port `4000` dan frontend Web Dashboard di port `3000`.
5. **Verifikasi Kontrak API:** Impor `docs/next_gemas_openapi.yaml` ke Swagger UI atau Postman untuk menjalankan pengujian endpoint RBAC, Master Data, dan *guardrail* klinis.

## Riwayat Pembaruan v1.4.0 (Sinkronisasi Prototipe Final)
- **Terminologi Baku Wilayah**: Seluruh istilah *Unit* / *Pabrik* telah distandardisasi menjadi **Wilayah** (`Wilayah & Sasaran`, kode `WIL-01..04`, filter lintas-modul per Wilayah).
- **8 Sub-Modul Master Data Terintegrasi**:
  1. **Wilayah & Sasaran** (`population_master` — kode `WIL-01..04`, denominator WUS/Ibu Hamil/Balita, PIC wilayah).
  2. **Faskes & RS** (`facilities` — FKTP, Puskesmas, RS Jejaring, layanan PONEK 24 jam).
  3. **Profesi & Jabatan** (`master_professions` — mengisi otomatis RBAC default & aturan wajib STR/SIP pada form SDM).
  4. **SDM & Tim Klinis** (`app_users` — tenaga klinis & navigator terhubung ke Master Profesi & Wilayah).
  5. **Obat & Suplemen** (`master_medications` — formularium klinis 8 item inti: TTD 60 mg Fe + 400 µg Folat, MMS UNIMMAP, Aspirin 100 mg, Kalsium 500 mg, Amoksisilin Sirup Kering MTBS, Vitamin A Kapsul Merah 200.000 IU, Zinc 20 mg, dan referensi kontraindikasi Captopril/ACE-I; dilengkapi kunci anti-ganda `IRON_FOLATE_DAILY` / `VIT_A_HIGH_DOSE` serta status keamanan kehamilan `AMAN HAMIL` / `KONDISIONAL` / `KONTRAINDIKASI HAMIL` yang otomatis menyaring opsi resep di **Verifikasi Dokter** untuk pasien ibu hamil).
  6. **Diagnosis ICD-10 Pilihan** (`master_icd10` — terhubung ke dropdown Verifikasi Dokter & Portal RS dengan saran triase otomatis).
  7. **Hambatan LTFU** (`master_barriers` — katalog hambatan lapangan untuk audit LTFU & navigasi rujukan).
  8. **Protokol & WA** (`clinical_protocols` — regimen PMT lokal 14/28/56/120 hari & template WA Gateway non-sensitif UU PDP).
- **Alur Klinis List → Detail & Wizard Dinamis**:
  - **Data Peserta (MPI)**: Filter per Wilayah, modal rekonsiliasi **Tautan Ibu–Anak** (ibu kandung, gestasi, BBL), serta **Postpartum Handoff (Catat Kelahiran)** otomatis dari *Rekam Peserta* Ibu Hamil.
  - **Jadwal Kontrol 30 Hari (*Due List*)**: Halaman khusus jatuh tempo (`Semua`, `Lewat H+7`, `Minggu Ini`, `Terjadwal`, `Hadir`) dengan tombol **Kirim WA Massal Non-Sensitif (UU PDP)** dan **Tandai Hadir**.
  - **Skrining Klinis**: Wizard 2-langkah (dari baris peserta) / 3-langkah (dari `+ Skrining Baru`, memfilter peserta belum skrining saja) + **Validator Z-Score WHO Langsung** dengan peringatan *outlier* (>2,5 SD) wajib ukur ulang.
  - **Rekam Peserta**: Log evaluasi berkala **PMT Lokal & Suplementasi** (Hari ke-14/28/56/120, ΔBB gram, keputusan lanjut/tuntas/eskalasi rujuk).
  - **Verifikasi Dokter, Rujukan & SLA, Portal RS Jejaring**: Alur bersih *List → Detail*, dropdown ICD-10 & Obat/Suplemen aktif dari Master Data (bebas kontraindikasi hamil untuk ibu hamil), serta form umpan balik RS terstruktur (Dokter pemeriksa, Diagnosis Akhir ICD-10, Terapi Pulang, Instruksi Kontrol Balik FKTP).
  - **Laporan & LTFU**: 4 tab terpisah (`Kasus LTFU`, `WA Gateway`, `Import Excel`, `Audit Log`) serta **Export 6 KPI CSV** mencakup rekap per Wilayah bebas PII.

### Pembaruan v1.5.0 — Modul Farmasi, Dispensing, Stok FEFO & Kepatuhan Obat
- **Modul Operasional Baru (`Farmasi & Stok`):** Dapat diakses oleh Manajer, Dokter Umum, Bidan/Nakes, dan Navigator untuk mengelola:
  1. **Dispensing Obat:** Penyerahan obat/suplemen dari Master Formularium yang otomatis menyaring kontraindikasi kehamilan (`422`), memeriksa **anti-ganda lintas-kunjungan** (blokir TTD/MMS dalam 30 hari dan Vitamin A dosis tinggi dalam 180 hari — `409`), serta langsung memotong stok batch FEFO.
  2. **Stok & Batch per Wilayah:** Pemantauan sisa stok & kedaluwarsa (*First Expired, First Out*) per Wilayah (`WIL-01..04`) dengan penanda **Stok Menipis** dan **Dekat ED ≤90 Hari**, dilengkapi modal **+ Restok Batch**.
  3. **Kepatuhan Minum Obat (*Pill Count* 30 Hari):** Perhitungan otomatis persentase konsumsi (`TUNTAS 100%`, `PATUH ≥80%`, `KURANG PATUH <80%`) dan catatan efek samping/edukasi.
- **Integrasi Verifikasi Dokter:** Dropdown resep obat di *Verifikasi Dokter* kini ikut menjalankan cek anti-ganda lintas-kunjungan secara langsung sebelum verifikasi dapat disimpan.
- **Skema & Kontrak API v1.5.0:** Total **30 tabel PostgreSQL** (`pharmacy_stock_batches`, `medication_dispensing_logs`, `medication_adherence_logs`) dan **38 endpoint REST API** (`/pharmacy/batches`, `/pharmacy/dispensing`, `/pharmacy/adherence`).

### Pembaruan v2.8.0 — Hasil Lab & Eskalasi Triase Otomatis + Gerbang Informed Consent Wajib
- **Modul Baru (`Hasil Lab`):** Tersedia bagi Manajer, Dokter Umum, Bidan/Nakes, dan RS Jejaring untuk mencatat hasil **Hemoglobin (Hb)**, **Triple Eliminasi K1 (HIV/Sifilis/Hepatitis B)**, dan **HPV DNA Serviks (CKG)**.
- **Eskalasi Triase Otomatis:** Hb <8,0 g/dL otomatis memicu triase **MERAH**, Triple Eliminasi reaktif memicu **ORANYE** + menandai data sensitif UU PDP, sedangkan anemia ringan–sedang atau HPV DNA positif memicu **KUNING**—seluruh hasil non-HIJAU otomatis masuk ke antrean **Verifikasi Dokter** dan tercatat di `audit_logs`.
- **Gerbang Wajib Informed Consent (UU PDP No. 27/2022):** Peserta yang belum memiliki rekam persetujuan digital (`consent = FALSE`, mis. `Dewi Lestari`) tertahan pada gerbang persetujuan 3 poin sebelum dapat masuk ke form **Skrining Klinis** Tahap 1.
- **Skema & Kontrak API v2.8.0:** Total **30 tabel PostgreSQL** (`lab_results`) dan **45 endpoint REST API** *(angka saat v2.8.0; kondisi terkini v2.9.2: 33 tabel, 49 path / 58 operasi)* (`/labs/results`, `/persons/{mrn}/consent`).

### Pembaruan v2.8.0 (Prioritas 3 — Import CSV Nyata & Cetak Surat Rujukan PDF)
- **Import Rekap CSV Nyata (`FileReader`) & Unduh Template Baku**: Di **Laporan & LTFU → Import Excel/CSV**, petugas dapat mengunduh `template_import_next_gemas_2027.csv`, mengunggah file `.csv` lokal, melihat preview validasi baris-per-baris (NIK 16 digit, anti-duplikasi peserta, karantina otomatis `|HAZ| > 2 SD` atau `|WHZ| > 2 SD`), lalu menyimpan baris valid langsung ke `Data Peserta` (`consent: false` untuk gerbang UU PDP).
- **Cetak / Simpan PDF Surat Rujukan Digital (`@media print`)**: Modal **Surat Rujukan Digital Closed-Loop** kini dilengkapi kop resmi, tanggal terbit, blok tanda tangan Dokter Perujuk FKTP & Petugas RS Jejaring, CSS `@media print` bersih (hanya mencetak kartu surat rujukan), serta pencatatan log audit `REFERRAL_LETTER_PRINTED`.

### Pembaruan v2.8.0 (Prioritas 4 — Paginasi, Sorting & Koreksi/Void Tercatat)
- **Paginasi & Sorting Data Peserta**: Daftar **Data Peserta** dilengkapi pilihan pengurutan (**MRN**, **Nama A–Z/Z–A**, **Risiko Tertinggi**, **Wilayah A–Z**) serta navigasi paginasi (`3 / 5 / 10` baris per halaman) agar tetap cepat untuk ribuan peserta.
- **Koreksi / Void Tercatat (Tanpa Hapus Data)**: Pada **Farmasi & Stok (Dispensing)** dan **Hasil Lab**, petugas dapat menandai transaksi/hasil keliru sebagai `VOID TERCATAT` dengan alasan wajib; untuk dispensing, stok batch FEFO otomatis dipulihkan dan kunci anti-ganda dibuka, sementara seluruh aksi terekam permanen di Log Audit (`DISPENSING_VOIDED`, `LAB_RESULT_VOIDED`).

### Pembaruan v2.8.0 (Universal Paginasi & Sorting — Seluruh Modul & 8 Master Data)
- **Mesin Paginasi & Sorting Seragam**: Paginasi (`3 / 5 / 10 / 25` baris per halaman) dan pilihan pengurutan kini aktif menyeluruh di **Data Peserta**, **Kontrol 30 Hari**, **Farmasi & Stok** (Dispensing, Batch FEFO, Kepatuhan), **Hasil Lab**, **Rujukan & SLA**, **Laporan & LTFU** (WA Gateway, Batch Import, Log Audit), serta **seluruh 8 modul Master Data**.

### Pembaruan v2.8.0 (Integrasi Menyeluruh Prioritas 1–4)
- **Auto-Dispensing FEFO dari Verifikasi Dokter**: Resep obat/suplemen yang disahkan dokter otomatis tercatat ke **Farmasi & Stok** dan memotong stok batch FEFO.
- **Sinkronisasi Badge Consent UU PDP**: Daftar **Data Peserta** membaca `p.consent` secara nyata (`Consent OK` vs `Belum Consent`).
- **Penyatuan Import CSV & Cetak Rujukan**: Tombol **Import Excel** di Data Peserta langsung membuka Import CSV nyata; tombol **Surat Rujukan** (cetak PDF) juga tersedia di **Portal RS Jejaring**.
- **Kelengkapan Paginasi & Void Tercatat**: Tabel **Kasus LTFU** kini memiliki sorting & paginasi, dan **Koreksi / Void Tercatat** (`REFERRAL_VOIDED`) aktif pada **Rujukan & SLA**.

### Pembaruan v2.8.0 (Pencarian Langsung Seragam di Seluruh Modul)
- **Live Search + Sort + Paginasi Universal**: Seluruh daftar operasional (**Data Peserta**, **Kontrol 30 Hari**, **Verifikasi Dokter**, **Farmasi & Stok**, **Hasil Lab**, **Rujukan & SLA**, **Portal RS Jejaring**, **Laporan & LTFU** seluruh 4 tab) dan **semua 8 modul Master Data** kini memiliki kolom pencarian instan (tanpa kehilangan fokus kursor), pilihan pengurutan, dan navigasi paginasi yang seragam.


## Pembaruan Penyelarasan Klinis Juknis 2027 (v2.8.0)
- **Ambang Hb & Panel OGTT 75 g**: Triase otomatis Lab Hb diselaraskan (`Hb < 7,0 g/dL` = MERAH; WUS `< 8,0 g/dL` = ORANYE; Ibu Hamil Trimester II memilih WHO 2024 `< 10,5 g/dL` vs Juknis PMT 2025 `10,0–10,9 g/dL`) + panel ke-4 **OGTT 75 g (24–28 minggu)**.
- **Input Skrining Aktif**: Ceklis Verifikasi 10T & Buku KIA, Dokter + USG K1/K5, Edema Bilateral (eskalasi MERAH), Imunisasi Tertinggal, MTBS Diare Cair Akut (Oralit + Zinc tanpa antibiotik rutin), Perluasan Usia 5–18 thn (UKS/PKPR), serta dropdown Alat Ukur Terkalibrasi.
- **SLA Khusus HPV+**: Rujukan KUNING HPV DNA positif tanpa gejala otomatis memakai SLA `≤30 hari` (lainnya `≤14 hari`).
- **Kurva Tren Pertumbuhan Anak**: Grafik longitudinal 4 kunjungan (BB vs batas bawah WHO -2 SD) di Rekam Peserta Anak untuk deteksi *BB tidak naik (1T)*.
- **Master Data ke-9 (`master_equipment`)**: Modul CRUD Alat Ukur & Kalibrasi terintegrasi penuh dengan pencarian, pengurutan, paginasi, dan form Skrining Klinis.

## Pembaruan v2.8.0 (Penyelarasan Final Juknis 2027)
- **Skrining Ibu Hamil (Slide 13 & 14):** Input aktif Tekanan Darah (TD ≥160/110 MERAH; ≥140/90 ORANYE), LiLA/KEK (<23,5 cm → PMT ≥120 hari), ceklis Risiko Preeklamsia Tinggi (Aspirin 75–150 mg/hari mulai 12 mg & hentikan ACE-I/ARB), serta Skrining Jiwa Ibu Hamil (Awal & T3).
- **Skrining WUS (Slide 12 & 16):** Penyelarasan ambang Hb (`<7,0` MERAH, `<8,0` ORANYE, `<12,0` KUNING) dan input aktif Tekanan Darah WUS dengan catatan konfirmasi ulang TD tinggi.
- **Verifikasi Dokter — Order Lab (Slide 13):** Pemilih panel lab mencakup `OGTT 75 g (24–28 Minggu)`, `Hemoglobin (Hb)`, `Triple Eliminasi K1`, dan `HPV DNA` yang langsung masuk ke antrean Hasil Lab.
- **Skrining Bayi & Anak (Slide 15 & 16):** Ceklis aktif Tanda Bahaya Umum MTBS (otomatis `MERAH` sebelum protokol pneumonia/diare) serta pemilih aktif Paket PMT Lokal (1T 14 hari / BB Kurang 28 hari / Gizi Kurang 56 hari).


## Pembaruan v2.9.2 (Sinkronisasi Prototipe, Skema, Kontrak API & Materi Video)
- **Login produksi 2 langkah:** Email + Password, lalu verifikasi MFA TOTP 6 digit. Peran ditentukan otomatis dari akun (dropdown peran dihapus), layar login fullscreen.
- **Perbaikan bug prototipe:** ReferenceError pada SLA triase KUNING, kuantitas Auto-Rx TTD/MMS (30 unit), pencatatan Kartu Stok saat Auto-Rx dan Void Dispensing, filter data void pada KPI/notifikasi, serta penyelarasan data contoh.
- **`next_gemas_schema.sql`:** FK obat diperbaiki ke `master_medications(code)`, `ALTER TABLE` void diarahkan ke `medication_dispensing_logs` dan `referral_cases`, panel `OGTT_75G` ditambahkan, kolom `daily_need`, serta tabel baru `stock_opname_logs` dan `stock_movements` (total 33 tabel + 2 view).
- **`next_gemas_openapi.yaml` (v2.9.2):** endpoint yang salah letak dipindah ke `paths`, ditambah `/pharmacy/opname`, `/pharmacy/ledger`, `/pharmacy/stock-alerts` (total 49 path / 58 operasi).
- **Materi video:** storyboard dan naskah voice-over (7 video) ditambahkan ke repositori.
## Pembaruan Terbaru v4.0.5 (24 Desember 2026)

- **6 Form Rekam Peserta 360 Berbasis Modal & Drawer-Bottom**: seluruh form inline (**Catatan SOAP**, **Order Lab**, **e-Resep / Suplemen & PMT**, **Pill Count**, **Rujukan RS**, dan **Tambah Jadwal Kontrol**) kini dibuka lewat modal (desktop) atau bottom-drawer (mobile `< 640px`) dengan footer tombol berpadding rapi.
- **Select2 Custom + Placeholder Wajib Pilih**: seluruh dropdown form otomatis menampilkan `-- Pilih [Nama Field] --` dengan validasi wajib pilih sebelum submit, sementara dropdown filter (`Semua ...`), sort, dan pagination tetap aman.
- **Custom Datepicker (Flatpickr + Locale ID)**: seluruh `<input type="date">` (termasuk tanggal kontrol pada `#p360-cal-modal`) menggunakan tema frosted-glass Emerald–Teal–Slate, grid 7 kolom simetris, **custom month picker grid 3×4** (tanpa popup bawaan browser), dukungan Dark Mode, dan default tanggal mengikuti hari ini (`new Date()`).
- **Single-Line Pill Badges**: label verbose dipersingkat (`Kunjungan 1` → `K1`, `Menunggu Serah`, `Diserahkan ✓`, `UU PDP`) dan distabilkan satu baris di seluruh aplikasi.
- **Dependensi CDN tambahan**: `jquery@3.7.1`, `select2@4.1.0-rc.0`, `flatpickr@4.6.13` (+ `l10n/id.js`) — seluruhnya di-cache otomatis oleh `sw.js`.

## Pembaruan Terbaru v4.0.6 (26 Desember 2026 — Penyelarasan Penuh Juknis GEMAS)

- **Penyelarasan 1:1 pada 6 KPI Bulanan (Juknis Bab 9 / Hal. 17)**: Disinkronkan di **Dashboard**, tab **Laporan & LTFU → 6 KPI Juknis**, dan **Modal Export 6 KPI (CSV & Salin WA/Email)** — `01` Cakupan Skrining, `02` Tindak Lanjut Positif (*Target Awal 100%*), `03` Rujukan Tepat Waktu (*Target Awal ≥90%*), `04` Umpan Balik Diterima *(berdiri sendiri)*, `05` Kembali ke Program (*Closed-Loop*), dan `06` Putus Tindak Lanjut (*Loss to Follow-Up*). Indikator **Rantai Data Ibu–Anak Valid** dan **Validasi Anomali Antropometri (HAZ/WHZ >2 SD)** dipisahkan ke panel khusus **Kualitas Data (Policy Brief Domain 4–6)**.
- **Konsistensi Filter Obat `BAYI_ANAK` (`getDynamicMedicationOptions`)**: Menambahkan `amoksisilin|sirup|dispersible` ke filter obat anak agar selaras dengan Master Obat MTBS dan form resep lainnya.
- **Pendalaman Paket SDIDTK & Perluasan UKS/PKPR (5–18 Tahun)**: Menambahkan **Checklist SDIDTK Lanjutan** (`TDD`, `TDL`, `KMPE`, `M-CHAT-R`) terintegrasi dengan KPSP dan eskalasi triase otomatis **KUNING** (`≤14 hari` rujuk Sp.A), serta **Sub-Form Terstruktur UKS/PKPR (5–18 Tahun)** meliputi usia 5–18 thn, kalkulasi **IMT/U** otomatis, skrining **Hb Remaja** (`<12,0` Anemia / `<8,0` Anemia Berat), checkbox **TTD Remaja Mingguan**, dan multi-pilihan **Konseling PKPR** (Gizi, Kespro, Jiwa/Anti-Bullying, Rokok & NAPZA).
- **Tracker Peta Jalan 4 Fase Implementasi (Juknis Bab 9.2 / Hal. 18)**: Menambahkan tab interaktif **Peta Jalan 4 Fase** di modul **Laporan & LTFU** (khusus Manajer Program) mencakup *Fase 1: Persiapan & Tata Kelola (Bulan 0)*, *Fase 2: Baseline & Kalibrasi (Bulan 1–3)*, *Fase 3: Implementasi Penuh & Monitoring (Bulan 4–12)*, dan *Fase 4: Evaluasi & Pemutakhiran (Tahunan)*, lengkap dengan progress bar, *owner* tiap fase, persistensi state (`implementationRoadmap`), dan pencatatan Audit Log.
