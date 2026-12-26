# NEXT GEMAS (2027) — Web Management & Clinical Operations Dashboard

![Version](https://img.shields.io/badge/version-v4.0.6-059669)
![Release Date](https://img.shields.io/badge/release-26%20Des%202026-0d9488)
![Mode](https://img.shields.io/badge/mode-Standalone%20Web%20Dashboard-0284c7)
![RBAC](https://img.shields.io/badge/RBAC-8%20Peran%20(UU%20PDP)-475569)

**Gerakan Menjaga Periode Emas — Djarum Foundation**  
*Jangkauan Bunda • Tumbuh Prima • Generasi Juara*

**NEXT GEMAS (2027)** adalah purwarupa *Web-Based Management & Clinical Operations Dashboard* untuk mentransformasi Program GEMAS dari pencatatan berbasis kunjungan (*visit-based*) menjadi sistem pemantauan berbasis populasi dan risiko (*population & risk-based*) dengan alur rujukan tertutup (*closed-loop*), selaras dengan **Juknis Implementasi Klinis** dan **Policy Brief 6 Domain**.

![Dashboard Eksekutif & 6 Indikator Kunci NEXT GEMAS 2027](docs/screenshots/02-dashboard.png)

---

## Daftar Isi

1. [Tampilan Aplikasi (Screenshots)](#1-tampilan-aplikasi-screenshots)
2. [Ringkasan & Ruang Lingkup](#2-ringkasan--ruang-lingkup)
3. [Masalah yang Diselesaikan (Baseline S1 2026 vs Target 2027)](#3-masalah-yang-diselesaikan-baseline-s1-2026-vs-target-2027)
4. [Fitur Utama](#4-fitur-utama)
5. [Arsitektur Akses (8 Peran RBAC) & Akun Demo](#5-arsitektur-akses-8-peran-rbac--akun-demo)
6. [Cara Menjalankan (Quick Start)](#6-cara-menjalankan-quick-start)
7. [Struktur Repositori & Dependensi](#7-struktur-repositori--dependensi)
8. [Privasi & Kepatuhan Regulasi](#8-privasi--kepatuhan-regulasi)
9. [Riwayat Pembaruan (Changelog)](#9-riwayat-pembaruan-changelog)

---

## 1. Tampilan Aplikasi (Screenshots)

| Login Portal (2 Langkah + MFA) | Command Center GIS (9 Kecamatan Kudus) |
| :---: | :---: |
| ![Login NEXT GEMAS 2027](docs/screenshots/01-login.png) | ![Command Center GIS NEXT GEMAS 2027](docs/screenshots/03-gis-command-center.png) |
| **Skrining Klinis (3 Pintu Masuk)** | **Peta Jalan 4 Fase Implementasi (v4.0.6)** |
| ![Skrining Klinis NEXT GEMAS 2027](docs/screenshots/05-skrining-klinis.png) | ![Peta Jalan 4 Fase Implementasi](docs/screenshots/04-roadmap-4-fase.png) |

---

## 2. Ringkasan & Ruang Lingkup
| Aspek | Status | Keterangan |
| :--- | :--- | :--- |
| **Web Management & Clinical Operations Dashboard** | **In-Scope** | Aplikasi web responsif (desktop & mobile) dengan *Role-Scoped Sidebar* untuk **8 peran RBAC** internal dan jejaring rujukan. |
| **3 Pintu Masuk Layanan (*Entry*)** | **In-Scope** | **WUS** (15–49 thn; CKG HPV DNA 30–69 thn), **Ibu Hamil** (ANC K1–K6 + USG K1/K5), dan **Bayi & Anak** (0–59 bln + perluasan UKS/PKPR 5–18 thn). |
| **Master Data Terpusat (9 Modul)** | **In-Scope** | *Wilayah & Sasaran*, *Faskes & RS*, *Profesi & Jabatan*, *SDM & Tim Klinis*, *Obat & Suplemen*, *Diagnosis ICD-10*, *Protokol & WA*, *Hambatan LTFU*, dan *Alat & Kalibrasi*. |
| **WhatsApp Operasional Non-Sensitif** | **In-Scope** | Mode standalone `wa.me` (*click-to-chat*) siap beralih ke `AUTO_GATEWAY`, tanpa memuat diagnosis sensitif (UU PDP). |
| **Pelaporan 6 KPI & Peta Jalan 4 Fase** | **In-Scope** | Laporan agregat 6 KPI Bulanan (Juknis Bab 9), indikator Kualitas Data (Policy Brief), ekspor CSV, dan tracker 4 Fase Implementasi. |
---

## 3. Masalah yang Diselesaikan (Baseline S1 2026 vs Target 2027)

Berdasarkan evaluasi *Policy Brief GEMAS Domain 1, 4, 5, 6* dan *Juknis Klinis Bab 1 & 8*:

| Indikator / Celah Kritis | Baseline Semester I 2026 | Target NEXT GEMAS 2027 | Solusi Utama di Web Dashboard |
| :--- | :--- | :--- | :--- |
| **Akuisisi Peserta Baru & Denominator** | Anak baru turun **12,9%**; denominator sasaran belum tersedia | Denominator sasaran terpetakan **100%** | Master **Wilayah & Sasaran** (`population_master`) & pelacakan cakupan riil |
| **Ketepatan Waktu Kontrol 30 Hari** | **48%** (anak masalah berat 20% lebih kecil peluang kembali) | **≥85%** kontrol tepat waktu | Modul **Kontrol 30 Hari** + pengingat WA non-sensitif |
| **Rantai Data Ibu–Anak** | **54,6%** (5.206 dari 9.537 anak tertaut valid) | **≥95%** tertaut longitudinal | Tautan Ibu–Kehamilan–Anak & *Postpartum Handoff* di **Data Peserta** |
| **Rujukan *Closed-Loop*** | Hanya **18,1%** (47/260 anak bermasalah berat) tercatat dirujuk | Tindak lanjut **100%**, rujukan tepat waktu **≥90%** | Triase 4 warna, **Portal RS Jejaring**, umpan balik tertulis wajib, & eskalasi mangkir |
| **Kualitas Data & Anomali Antropometri** | Lompatan **HAZ >2 SD (20,5%)** & **WHZ >2 SD (18,5%)** | **0 anomali** lolos validasi | Validator Z-Score WHO LMS *real-time* & Master **Alat & Kalibrasi** |
| **Privasi & Keamanan Data** | Data lintas usia belum terhubung aman | *Informed consent* + *least privilege* | Gerbang *Consent* wajib, *masking* diagnosis sensitif, & 8 Peran RBAC |

---

## 4. Fitur Utama

- **Alur Terpadu 4 Tahap *Closed-Loop*:** **Temukan** (Skrining & *Consent*) → **Tapis** (Verifikasi Klinis Dokter Umum sesuai Permenkes No. 4/2026) → **Tindak Lanjuti** (Tata laksana FKTP / e-Resep / Rujukan) → **Tutup Lingkar** (Umpan balik RS tertulis & kembali ke layanan rutin GEMAS).
- **Guardrail Klinis Otomatis:**
  - **WUS:** Ambang Hb WHO 2024 (`<12,0` & `<8,0 g/dL`), *guardrail* usia CKG HPV DNA `30–69 tahun`, tanda bahaya perdarahan pascakoitus/pascamenopause, serta skrining jiwa/kekerasan aktif.
  - **Ibu Hamil:** Jadwal ANC K1–K6 (wajib USG K1 & K5), anti-duplikasi **TTD vs MMS UNIMMAP** + jeda 2 jam dari kalsium, pilihan ambang Hb T2 (**WHO 2024 `<10,5`** vs **Juknis PMT 2025 `10,0–10,9`**), KEK (LiLA `<23,5 cm`, PMT ≥120 hari), PUQE-24 + doksilamin-piridoksin, dan risiko preeklamsia (Aspirin 75–150 mg & hentikan ACE-I/ARB).
  - **Bayi & Anak:** Kalkulator Z-Score WHO LMS, **KPSP + Checklist SDIDTK Lanjutan** (`TDD`, `TDL`, `KMPE`, `M-CHAT-R`), MTBS (Oralit rendah osmolaritas + Zinc & kalkulator dosis **Amoksisilin 40 mg/kg/dosis tiap 12 jam, 5 hari**), PMT Lokal 14/28/56 hari, serta sub-form **Perluasan Usia 5–18 Tahun (UKS/PKPR)**.
- **Triase Rujukan 4 Warna & SLA:** **MERAH** (Gawat Darurat, konfirmasi `≤24 jam`, pascapulang `≤48–72 jam`), **ORANYE** (Urgent `≤72 jam`), **KUNING** (Terencana Cepat `≤14 hari`; HPV+ `≤30 hari`), dan **HIJAU** (Tindak Lanjut Primer `1–4 minggu`), lengkap dengan eskalasi mangkir.
- **Farmasi & Stok FEFO:** Dispensing obat/suplemen, pemotongan batch *First Expired, First Out*, anti-ganda lintas-kunjungan (Fe 30 hari, Vit A 180 hari), *Stock Opname*, Kartu Stok, dan *Pill Count*.
- **Tata Kelola, KPI & Peta Jalan:** 6 KPI Bulanan (Juknis Bab 9), panel Kualitas Data, Scorecard 9 Kecamatan / 19 Puskesmas, Command Center GIS, Audit LTFU, **Tracker Peta Jalan 4 Fase Implementasi**, serta tampilan **ERD Visual** & **State Machine**.

---

## 5. Arsitektur Akses (8 Peran RBAC) & Akun Demo

Login menggunakan alur 2 langkah (**Email + Password bebas non-kosong** → **MFA 6 digit bebas**). Peran ditentukan otomatis berdasarkan akun:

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

## 6. Cara Menjalankan (Quick Start)

Aplikasi ini berjalan sebagai *standalone web prototype* tanpa proses build:

### Opsi A — Buka Langsung di Browser
1. Clone atau unduh repositori ini:
   ```bash
   git clone https://github.com/echoTech187/next-gemas.git
   cd next-gemas
   ```
2. Buka file `index.html` langsung di browser modern (Chrome, Edge, Firefox, atau Safari).

### Opsi B — Jalankan dengan Local HTTP Server (Disarankan)
```bash
# Menggunakan Python
python -m http.server 8080

# atau menggunakan Node.js
npx serve .
```
Lalu akses `http://localhost:8080` di browser.

> **Catatan Penyimpanan Lokal:** Seluruh perubahan data demo disimpan secara otomatis di browser melalui `localStorage` (`next_gemas_state_v6`) dan IndexedDB. Untuk mereset ke data awal, hapus *site data* / `localStorage` browser Anda.

---

## 7. Struktur Repositori & Dependensi

### Struktur Repositori Saat Ini
```text
next-gemas/
├── index.html                   # Aplikasi Web Dashboard lengkap (UI, RBAC, Clinical Engine, GIS, ERD, State Machine)
├── README.md                    # Dokumentasi proyek, panduan akun demo, dan catatan rilis
└── docs/
    └── screenshots/             # Tangkapan layar asli antarmuka aplikasi untuk dokumentasi
```

### Dependensi Frontend (CDN)
- **UI & Ikon:** Tailwind CSS, Lucide Icons
- **Visualisasi:** Chart.js
- **Komponen Form:** `jquery@3.7.1`, `select2@4.1.0-rc.0`, `flatpickr@4.6.13` (+ `l10n/id.js`)

### Rekomendasi Arsitektur Target Produksi
- **Frontend:** Next.js (App Router) + TypeScript + Tailwind CSS + TanStack Query
- **Backend & Clinical Rule Engine:** NestJS (TypeScript) atau Go (Fiber/Gin)
- **Database & Antrean:** PostgreSQL 16 (`pgcrypto` untuk enkripsi kolom sensitif) + Redis + BullMQ (alarm SLA & WA Gateway)
- **Interoperabilitas:** Adapter HL7 FHIR R4 (SATUSEHAT Kemenkes RI) bila diaktifkan pada tahap integrasi.

---

## 8. Privasi & Kepatuhan Regulasi

- **UU PDP No. 27/2022:** Gerbang *Informed Consent* wajib sebelum skrining, pembatasan *least privilege* pada 8 peran RBAC (`canUnmask` hanya untuk tenaga klinis berwenang), dan pesan pengingat WA non-sensitif.
- **Permenkes No. 4/2026:** Verifikasi klinis, keputusan diagnosis kerja primer, dan resep obat keras dibatasi pada **Dokter Umum**; Kader hanya melakukan pengukuran terstandar dan eskalasi.
- **Catatan Purwarupa:** Implementasi saat ini adalah purwarupa *client-side* untuk validasi alur kerja dan Juknis. Enkripsi database *server-side* (AES-256), otentikasi MFA nyata, dan audit log permanen diimplementasikan pada tahap *backend* produksi.

---

## 9. Riwayat Pembaruan (Changelog)

### v4.0.6 — 26 Desember 2026 (Penyelarasan Penuh Juknis GEMAS)
- **Penyelarasan 1:1 pada 6 KPI Bulanan (Juknis Bab 9 / Hal. 17):** Disinkronkan pada **Dashboard**, tab **Laporan & LTFU → 6 KPI Juknis**, dan **Modal Export 6 KPI (CSV & Salin WA/Email)** — `01` Cakupan Skrining, `02` Tindak Lanjut Positif (*Target Awal 100%*), `03` Rujukan Tepat Waktu (*Target Awal ≥90%*), `04` Umpan Balik Diterima *(berdiri sendiri)*, `05` Kembali ke Program (*Closed-Loop*), dan `06` Putus Tindak Lanjut (*Loss to Follow-Up*). Indikator **Rantai Data Ibu–Anak Valid** dan **Validasi Anomali Antropometri (HAZ/WHZ >2 SD)** dipisahkan ke panel khusus **Kualitas Data (Policy Brief Domain 4–6)**.
- **Konsistensi Filter Obat `BAYI_ANAK`:** Menambahkan `amoksisilin|sirup|dispersible` pada `getDynamicMedicationOptions` agar selaras dengan Master Obat MTBS dan seluruh form resep.
- **Pendalaman Paket SDIDTK & Perluasan UKS/PKPR (5–18 Tahun):** Menambahkan **Checklist SDIDTK Lanjutan** (`TDD`, `TDL`, `KMPE`, `M-CHAT-R`) terintegrasi dengan KPSP dan eskalasi triase otomatis **KUNING** (`≤14 hari` rujuk Sp.A), serta **Sub-Form Terstruktur UKS/PKPR (5–18 Tahun)** meliputi usia 5–18 thn, kalkulasi **IMT/U** otomatis, skrining **Hb Remaja** (`<12,0` Anemia / `<8,0` Anemia Berat), checkbox **TTD Remaja Mingguan**, dan multi-pilihan **Konseling PKPR** (Gizi, Kespro, Jiwa/Anti-Bullying, Rokok & NAPZA).
- **Tracker Peta Jalan 4 Fase Implementasi (Juknis Bab 9.2 / Hal. 18):** Menambahkan tab interaktif **Peta Jalan 4 Fase** di modul **Laporan & LTFU** (khusus Manajer Program) mencakup *Fase 1 (Bulan 0)*, *Fase 2 (Bulan 1–3)*, *Fase 3 (Bulan 4–12)*, dan *Fase 4 (Tahunan)*, lengkap dengan progress bar, *owner*, persistensi state (`implementationRoadmap`), dan pencatatan Audit Log.

### v4.0.5 — 24 Desember 2026
- **6 Form Rekam Peserta 360 Berbasis Modal & Bottom-Drawer:** Catatan SOAP, Order Lab, e-Resep/Suplemen & PMT, Pill Count, Rujukan RS, dan Tambah Jadwal Kontrol kini dibuka lewat modal (desktop) atau bottom-drawer (mobile `< 640px`).
- **Select2 Custom + Placeholder Wajib Pilih:** Dropdown form menampilkan `-- Pilih [Nama Field] --` dengan validasi wajib pilih sebelum submit.
- **Custom Datepicker (Flatpickr + Locale ID):** Tema *frosted-glass* Emerald–Teal–Slate, grid 7 kolom simetris, custom month picker grid 3×4, dukungan Dark Mode, dan default tanggal hari ini.
- **Single-Line Pill Badges:** Label dipersingkat (`K1`, `Menunggu Serah`, `Diserahkan ✓`, `UU PDP`) dan distabilkan satu baris.

### v4.0.1 — 23 Desember 2026
- Penyeragaman label `Profil 360°` → **Rekam Peserta** dan `Lihat Due List ›` → **Lihat Semua ›**.
- Pemisahan 8 Peran RBAC (*least privilege*) dengan isolasi `Admin Sistem` dari data medis dan pemisahan `Petugas Farmasi / Apoteker` dari `Bidan` & `Dokter`.
- Penyembunyian kartu `+ Buat Resep Multi-Obat / e-Resep` bagi `bidan` di Tab *Obat & PMT* (dengan kartu *Pill Count* terpisah).

<details>
<summary><strong>Lihat Riwayat Versi Sebelumnya (v2.9.2 – v1.4.0)</strong></summary>

#### v2.9.2
- Login produksi 2 langkah (Email + Password → MFA TOTP 6 digit) dengan peran otomatis dari akun.
- Perbaikan SLA triase KUNING, Auto-Rx TTD/MMS (30 unit), Kartu Stok otomatis pada Auto-Rx & Void Dispensing, serta filter data void pada KPI dan notifikasi.

#### v2.8.0
- Penambahan modul **Hasil Lab** (Hb, Triple Eliminasi K1, HPV DNA, OGTT 75 g) dengan eskalasi triase otomatis & pilihan ambang Hb T2 (WHO 2024 vs Juknis PMT 2025).
- Gerbang **Informed Consent** wajib (UU PDP), input skrining aktif (10T/Buku KIA, USG K1/K5, Edema Bilateral, MTBS Diare, Tanda Bahaya Umum MTBS, PMT Lokal 14/28/56/120 hari), dan Master Data ke-9 (**Alat & Kalibrasi**).
- Cetak / Simpan PDF **Surat Rujukan Digital Closed-Loop** (`@media print`), **Void Tercatat** tanpa hapus data, serta live search, sorting, dan paginasi seragam di seluruh modul.

#### v1.5.0
- Penambahan modul **Farmasi & Stok** (Dispensing FEFO, pemantauan batch & ED ≤90 hari, anti-ganda lintas-kunjungan TTD/MMS & Vit A, serta kepatuhan minum obat *Pill Count*).

#### v1.4.0
- Standardisasi terminologi **Wilayah**, 8 modul Master Data awal, alur *List → Detail* di seluruh modul klinis, rekonsiliasi Tautan Ibu–Anak & *Postpartum Handoff*, serta validator Z-Score WHO.

</details>
