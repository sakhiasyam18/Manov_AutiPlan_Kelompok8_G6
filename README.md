<div align="center">

<img src="design/branding/logo-autiplan.png" alt="Logo AutiPlan" width="165" />&nbsp;&nbsp;&nbsp;&nbsp;<img src="design/branding/logo-um.png" alt="Logo Universitas Negeri Malang" width="108" />

# AutiPlan

**Aplikasi Penjadwalan Visual Tenang Dua Sisi untuk Anak dengan *Autism Spectrum Disorder (ASD)* dan *Caregiver***

*Rutinitas Tenang, Tanpa Cemas Mendadak.*

[![Source Code Flutter](https://img.shields.io/badge/Flutter%20Source%20Code-adityaanandaa1%2FAutiplan-02569B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adityaanandaa1/Autiplan)
[![Platform](https://img.shields.io/badge/Platform-Android%20APK%20v1.0.0-2E7487?style=for-the-badge&logo=android&logoColor=white)](https://drive.google.com/drive/folders/1KMM0Be2G74Jf6DODG_xQ9775nt91CeUQ)
[![Tech Stack](https://img.shields.io/badge/Stack-Flutter%20%2B%20Firebase%20%2B%20Cloudflare-183B4A?style=for-the-badge&logo=flutter&logoColor=white)](#arsitektur--alur-kerja)
[![Figma UI/UX](https://img.shields.io/badge/UI%2FUX-Figma%20High--Fidelity-378194?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/yqSO2up8YLcWjsaHFDsAn3/Untitled?node-id=0-1&t=5jk4ARsPGZl5ykrO-1)
[![Usability Score](https://img.shields.io/badge/Kelayakan-78.3%25%20(Baik)-1E6D64?style=for-the-badge)](#hasil-uji-coba-lapangan)
[![Isi & Materi](https://img.shields.io/badge/Isi%20%26%20Materi-86.7%25%20(Sangat%20Baik)-236A7E?style=for-the-badge)](#hasil-uji-coba-lapangan)

**Pameran Inovasi · Mata Kuliah Manajemen Inovasi Pendidikan · Offering G6 · Kelompok 8 · Tahun 2026**
*Universitas Negeri Malang*

[Source Code Flutter (@adityaanandaa1)](https://github.com/adityaanandaa1/Autiplan) · [Unduh APK (Google Drive)](https://drive.google.com/drive/folders/1KMM0Be2G74Jf6DODG_xQ9775nt91CeUQ) · [Lihat Desain Figma](https://www.figma.com/design/yqSO2up8YLcWjsaHFDsAn3/Untitled?node-id=0-1&t=5jk4ARsPGZl5ykrO-1) · [Dokumentasi PDF](docs/05-Laporan-Akhir.pdf) · [Poster & X-Banner](#media-pameran-poster--x-banner)

</div>

> [!IMPORTANT]
> **Pembagian Repositori & Kredit Tim (Transparansi Kontribusi)**
>
> * **Repositori Dokumentasi & Desain (`sakhiasyam18/Manov_AutiPlan_Kelompok8_G6` — Repo Ini):** Dikelola oleh **Asyam Sakhi Maulana** ([@sakhiasyam18](https://github.com/sakhiasyam18) — *Ketua Tim & Penanggung Jawab Dokumentasi*), berisi arsip lengkap *Design Thinking* (Empathize–Test), desain UI/UX Figma, media pameran (Poster A3 & X-Banner), dan hasil evaluasi uji coba.
> * **Repositori Source Code Aplikasi ([`adityaanandaa1/Autiplan`](https://github.com/adityaanandaa1/Autiplan)):** **Dibuat, dikembangkan, dan dimiliki oleh Aditya Ananda Kasi** ([@adityaanandaa1](https://github.com/adityaanandaa1) — *Developer*), berisi seluruh kode sumber **Flutter (Dart)**, konfigurasi **Firebase** (*Auth, Cloud Firestore, FCM*), dan **Cloudflare Workers**.

---

## Ringkasan Inovasi

Anak dan individu dengan *Autism Spectrum Disorder (ASD)* sangat bergantung pada rutinitas harian yang terstruktur dan konsisten. Perubahan jadwal secara mendadak—seperti jadwal les bergeser atau pengajar berhalangan—sering memicu rasa kaget, cemas, penurunan *mood*, hingga kebingungan mengenai langkah kegiatan selanjutnya.

**AutiPlan** dirancang menggunakan kerangka **Design Thinking** sebagai aplikasi penjadwalan visual dua sisi (**Pengasuh ↔ Anak**) yang ramah sensorik (*Calm Sensory UI*). Alih-alih menampilkan *pop-up* mengejutkan atau antarmuka padat tombol, AutiPlan memisahkan pengalaman sesuai kebutuhan masing-masing peran:

* **Sisi Pengasuh (*Caregiver*):** Mengelola profil multi-anak, menyusun jadwal dengan 9 kategori ikon dan langkah opsional, mengirim penyesuaian disertai pesan penenang (maks. 120 karakter), melihat pratinjau langsung tampilan di HP anak, serta memantau status **"Sudah Dilihat Anak"**.
* **Sisi Anak (*Child*):** Melihat urutan jadwal visual dengan palet warna pastel lembut (**Ocean Calm**, **Sunny Meadow**, **Warm Sunrise**), mencentang langkah kegiatan hingga layar apresiasi **"Kamu berhasil!"**, memahami perubahan jadwal lewat kartu perbandingan **"Dulu → Sekarang"**, dan menekan **Tombol Darurat 1 Sentuhan** jika membutuhkan bantuan pengasuh.

### Perbandingan dengan Solusi Eksisting

| Aspek | Google Kalender | Jadwal Tempel Dinding (SLB) | Aplikasi To-Do List Biasa | **AutiPlan (Inovasi Kami)** |
| :--- | :--- | :--- | :--- | :--- |
| **Kenyamanan Sensorik** | Padat tombol & *pop-up* agresif | Ramah visual di dinding | Teks polos, kurang ramah anak | **3 tema pastel lembut, ubin ikon 48dp, tanpa *pop-up* kaget** |
| **Perubahan Mendadak** | Notifikasi standar, membingungkan anak | Statis, tidak bisa *update real-time* | Tidak ada mekanisme penenang | **Banner komparatif "Dulu → Sekarang" + pesan penenang** |
| **Panduan Langkah** | Hanya deskripsi teks biasa | Gambar kegiatan dasar | Daftar centang teks saja | **Langkah bernomor 1–3 + layar apresiasi selesai** |
| **Konektivitas Pengasuh** | Akun tunggal/kalender bersama umum | Manual tanpa status terbaca | Umumnya single-user | **Dua peran *real-time* + status "Sudah Dilihat Anak" + pengingat 15 menit** |
| **Keamanan Darurat** | Tidak tersedia | Tidak tersedia | Tidak tersedia | **Tombol Darurat mengambang 1 sentuhan langsung ke telepon pengasuh** |

---

## Tema Sensorik & 6 Fitur Utama

| 3 Pilihan Tema Ramah Mata (*Calm Sensory*) | 6 Fitur Inti AutiPlan |
| :--- | :--- |
| **Ocean Calm** — Biru laut yang sejuk & menenangkan | **1. Jadwal Visual & Ceklis Langkah** — Memandu anak langkah demi langkah secara mandiri |
| **Sunny Meadow** — Hijau daun yang segar & damai | **2. Pemberitahuan Kalm ("Dulu → Sekarang")** — Membandingkan jadwal lama & baru dengan tenang |
| **Warm Sunrise** — Krem hangat yang lembut & ramah | **3. Manajemen Jadwal Multi-Anak** — 9 ikon visual, deteksi jeda transisi, & pengulangan mingguan |
| *(Tipografi **Lexend** & **Inter** ramah keterbacaan)* | **4. Pengingat Transisi Otomatis** — Notifikasi dikirim 15 menit sebelum kegiatan dimulai |
| *(Ikon vektor **Lucide Icons** & **Material Icons**)* | **5. Status Terbaca ("Sudah Dilihat Anak")** — Pengasuh tahu perubahan telah dilihat anak |
| *(Package Android `com.adit.autiplan` v1.0.0)* | **6. Tombol Darurat Cepat** — Satu sentuhan langsung menelepon pengasuh utama |

---

## Arsitektur & Alur Kerja

### 1. Sinkronisasi Dua Peran (*Flutter + Firebase + Cloudflare Workers*)

> Kode sumber implementasi aplikasi (*Flutter, Firebase, & Cloudflare Workers*) berada di repositori resmi milik **Aditya Ananda Kasi**: **[github.com/adityaanandaa1/Autiplan](https://github.com/adityaanandaa1/Autiplan)**.

```mermaid
flowchart LR
    P["Pengasuh / Orang Tua (Bu Sari)"] -->|"Tambah / Ubah Jadwal & Pesan <= 120 Karakter"| FB["Firebase & Cloudflare Workers (Auth, Firestore, FCM)"]
    FB -->|"Notifikasi Transisi 15 Menit & Banner Dulu -> Sekarang"| A["Anak ASD (Rafi / Atalia)"]
    A -->|"Buka Perubahan & Ceklis Langkah"| FB
    FB -->|"Update Status Sudah Dilihat Anak & Progres Harian"| P
    A -.->|"Tombol Darurat 1 Sentuhan (URL Launcher)"| CALL["Panggilan Telepon ke Pengasuh"]
```

### 2. Siklus *Design Thinking* Kelompok 8

```mermaid
flowchart LR
    E["1. Empathize (Observasi & Empathy Map)"] --> D["2. Define (10 Masalah, 5 HMW, Journey Map)"]
    D --> I["3. Ideate (Matriks Manfaat x Kompleksitas)"]
    I --> PR["4. Prototype (Figma & APK Flutter v1-v2)"]
    PR --> T["5. Test (Uji Tatap Muka 3 Responden · 78,3%)"]
```

---

## Galeri Antarmuka UI/UX

### Sisi Anak (*Child Mode* — Tema Ocean Calm)

| 1. Jadwal Hari Ini | 2. Perubahan "Dulu → Sekarang" | 3. Detail & Ceklis Langkah | 4. Tombol Darurat Cepat | 5. Apresiasi Mandiri |
| :---: | :---: | :---: | :---: | :---: |
| <img src="design/ui-screens/child/01-jadwal-hari-ini.png" width="155" alt="Jadwal Hari Ini" /> | <img src="design/ui-screens/child/02-perubahan-dulu-sekarang.png" width="155" alt="Perubahan Dulu Sekarang" /> | <img src="design/ui-screens/child/03-detail-ceklis-langkah.png" width="155" alt="Detail & Ceklis Langkah" /> | <img src="design/ui-screens/child/04-tombol-darurat.png" width="155" alt="Tombol Darurat" /> | <img src="design/ui-screens/child/05-apresiasi-berhasil.png" width="155" alt="Kamu Berhasil" /> |

### Sisi Pengasuh (*Caregiver Mode*)

| Beranda & Status "Sudah Dilihat Anak" | Tambah Jadwal (9 Ikon & Langkah) | Ubah Jadwal & Pratinjau di HP Anak |
| :---: | :---: | :---: |
| <img src="design/ui-screens/caregiver/OT-03-beranda-dilihat-anak.png" width="210" alt="Beranda Dilihat Anak" /> | <img src="design/ui-screens/caregiver/OT-08-tambah-jadwal.png" width="210" alt="Tambah Jadwal" /> | <img src="design/ui-screens/caregiver/OT-11-ubah-jadwal-pratinjau.png" width="210" alt="Ubah Jadwal & Pratinjau" /> |

<details>
<summary><strong>Lihat Galeri Lengkap Sisi Pengasuh (13 Layar) & Kit Komponen v2</strong></summary>

<br/>

| Alur Beranda & Jadwal | Pengaturan & Perubahan Jadwal |
| :--- | :--- |
| • [OT-01 Beranda Pengasuh](design/ui-screens/caregiver/OT-01-beranda-pengasuh.png)<br/>• [OT-02 Beranda — Perubahan Terkirim](design/ui-screens/caregiver/OT-02-beranda-perubahan-terkirim.png)<br/>• [OT-03 Beranda — Sudah Dilihat Anak](design/ui-screens/caregiver/OT-03-beranda-dilihat-anak.png)<br/>• [OT-04 Jadwal Awal](design/ui-screens/caregiver/OT-04-jadwal-awal.png)<br/>• [OT-05 Jadwal — Perubahan Terkirim](design/ui-screens/caregiver/OT-05-jadwal-perubahan-terkirim.png)<br/>• [OT-06 Jadwal Profil Atalia](design/ui-screens/caregiver/OT-06-jadwal-atalia.png)<br/>• [OT-07 Jadwal Sabtu Kosong](design/ui-screens/caregiver/OT-07-jadwal-sabtu-kosong.png) | • [OT-08 Tambah Jadwal](design/ui-screens/caregiver/OT-08-tambah-jadwal.png)<br/>• [OT-09 Jadwal Mandi Tersimpan](design/ui-screens/caregiver/OT-09-jadwal-mandi-tersimpan.png)<br/>• [OT-10 Ubah Jadwal — Pesan Kosong](design/ui-screens/caregiver/OT-10-ubah-jadwal-pesan-kosong.png)<br/>• [OT-11 Ubah Jadwal — Alasan & Pratinjau](design/ui-screens/caregiver/OT-11-ubah-jadwal-pratinjau.png)<br/>• [OT-12 Konfirmasi Hapus Jadwal](design/ui-screens/caregiver/OT-12-konfirmasi-hapus-jadwal.png)<br/>• [OT-13 Jadwal Dihapus](design/ui-screens/caregiver/OT-13-jadwal-dihapus.png) |

**Ringkasan Kanvas Desain:** [Semua Layar Anak](design/ui-screens/overview/anak-all-screens.png) · [Semua Alur Pengasuh](design/ui-screens/overview/caregiver-all-flows.png) · [Kit Komponen UI v2](design/ui-screens/overview/ui-components-v2.png)

</details>

---

## Media Pameran: Poster A3 & X-Banner

| Poster A3 Portrait (`2480 × 3508 px`) | X-Banner 60×160 cm (`1800 × 4800 px`) |
| :---: | :---: |
| <img src="design/exhibition/Poster-A3-AutiPlan.png" width="380" alt="Poster A3 AutiPlan" /> | <img src="design/exhibition/XBanner-60x160-AutiPlan.png" width="235" alt="X-Banner 60x160 AutiPlan" /> |
| [Buka Resolusi Penuh](design/exhibition/Poster-A3-AutiPlan.png) · [Source HTML](design/exhibition/source/poster.html) | [Buka Resolusi Penuh](design/exhibition/XBanner-60x160-AutiPlan.png) · [Source HTML](design/exhibition/source/xbanner.html) |

---

## Hasil Uji Coba Lapangan

Pengujian dilakukan secara tatap muka di Malang (pelaporan 8 November 2026, rentang sesi 4–9 November 2026) terhadap **3 responden**: 2 mahasiswa/*peer reviewer* dan 1 orang tua/pengasuh anak berkebutuhan khusus menggunakan 4 skenario tugas dan angket skala Likert 1–5 ([Google Form](https://forms.gle/X3Rri5wdKEpv3fw68) · [Data CSV](evaluation/kuesioner-uji-coba.csv)).

| Aspek Penilaian | Jumlah Skor (Maks. 15) | Persentase | Kategori |
| :--- | :---: | :---: | :---: |
| **Isi / Materi** | **13** | **86,7%** | **Sangat Baik** |
| Kemanfaatan | 12 | 80,0% | Baik |
| Tampilan | 12 | 80,0% | Baik |
| Kesesuaian dengan Kebutuhan | 12 | 80,0% | Baik |
| Keterbacaan | 12 | 80,0% | Baik |
| Kemenarikan | 12 | 80,0% | Baik |
| Kemudahan Penggunaan | 11 | 73,3% | Baik |
| Kepraktisan | 10 | 66,7% | Baik |
| **Keseluruhan (8 Aspek)** | **94 / 120** | **78,3%** | **Baik** |

* **Temuan & Rencana Perbaikan Prioritas Tinggi:** Menyediakan fitur *template* rutinitas siap pakai satu klik (*Rutinitas Pagi*, *Sekolah*, *Menjelang Tidur*) untuk meningkatkan kepraktisan (`66,7%`), menambahkan panduan visual awal (*onboarding*) interaktif untuk kemudahan penggunaan (`73,3%`), serta mengkaji penanda warna tambahan dan getaran lembut ketenangan anak.

---

## Dokumentasi Tahapan *Design Thinking* (PDF)

Seluruh dokumen di bawah ini telah dikonversi ke format PDF/PNG agar dapat langsung di-*preview* di GitHub. *(Demi keamanan privasi di repositori publik, halaman biodata kontak pribadi dan lembar tanda tangan asli telah dilepas dari versi PDF publik.)*

| Tahap | Dokumen | Format | Tautan |
| :---: | :--- | :---: | :--- |
| **1. Empathize** | Peta Empati (*Empathy Map* Kelompok 8) | PNG | [01-Empathy-Map.png](docs/01-Empathy-Map.png) |
| **2. Define** | Peta Definisi Masalah, Matriks Mendesak–Penting, 5 HMW, & *Journey Map* | PDF (5 hal.) | [02-Define-Map.pdf](docs/02-Define-Map.pdf) |
| **3. Ideate** | Peta Ideasi & Matriks Pemilihan Ide | PDF (2 hal.) / PNG | [03-Ideate-Map.pdf](docs/03-Ideate-Map.pdf) · [03-Ideate-Matrix.png](docs/03-Ideate-Matrix.png) |
| **4. Prototype & Test** | Laporan Tahap Prototype & Test (Iterasi v1–v2, Uji Coba, *Learning Card*) | PDF (9 hal.) | [04-Laporan-Prototype-Test.pdf](docs/04-Laporan-Prototype-Test.pdf) |
| **5. Laporan Akhir** | Laporan Akhir Manajemen Inovasi — *Design Thinking* Lengkap | PDF (34 hal.) | [05-Laporan-Akhir.pdf](docs/05-Laporan-Akhir.pdf) |
| **Evaluasi** | Data Mentah Ekspor Angket Uji Coba (3 Responden) | CSV | [kuesioner-uji-coba.csv](evaluation/kuesioner-uji-coba.csv) |

---

## Panduan Source Code, Instalasi APK & Akses Prototipe

1. **Source Code Flutter (Karya Aditya Ananda Kasi — `@adityaanandaa1`):**
   Seluruh kode sumber aplikasi Flutter/Dart (`lib/`, `android/`, `ios/`, `firebase/`, `worker/`, `test/`) dapat diakses langsung pada repositori resmi pengembang di **[github.com/adityaanandaa1/Autiplan](https://github.com/adityaanandaa1/Autiplan)**:
   ```bash
   git clone https://github.com/adityaanandaa1/Autiplan.git
   ```
2. **Unduh APK Android:** Buka folder Google Drive rilis melalui tautan [app-release.apk (Google Drive)](https://drive.google.com/drive/folders/1KMM0Be2G74Jf6DODG_xQ9775nt91CeUQ) *(versi `1.0.0`, package `com.adit.autiplan`, ukuran ~62,5 MB)*.
3. **Instal di Perangkat Android:** Aktifkan izin *Install from unknown sources* pada perangkat Android, lalu pasang `app-release.apk` dan izinkan notifikasi (`POST_NOTIFICATIONS`) serta panggilan saat diminta.
4. **Eksplorasi Desain Figma:** Buka kanvas interaktif di [Desain UI/UX Figma AutiPlan](https://www.figma.com/design/yqSO2up8YLcWjsaHFDsAn3/Untitled?node-id=0-1&t=5jk4ARsPGZl5ykrO-1).
5. **Arsip Dokumentasi Uji Coba:** Tersedia pada [Folder Prototipe Awal](https://drive.google.com/drive/folders/1IwwNx1UoFmiMcyqrfUcMNQwsxjtm5KVu?usp=sharing) dan [Folder Dokumentasi Uji Coba](https://drive.google.com/drive/folders/1ciN8yvGHR8sUGXW0Jy-RpFOUznXLtXIxdU-58KEX55HZ4q4_tAXEMjidLJAaUXFM3KkmZnAP?usp=sharing).

---

## Struktur Repositori

```text
Manov_AutiPlan_Kelompok8_G6/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-Empathy-Map.png
│   ├── 02-Define-Map.pdf
│   ├── 03-Ideate-Map.pdf
│   ├── 03-Ideate-Matrix.png
│   ├── 04-Laporan-Prototype-Test.pdf
│   └── 05-Laporan-Akhir.pdf
├── design/
│   ├── branding/
│   │   ├── logo-autiplan.png
│   │   └── logo-um.png
│   ├── exhibition/
│   │   ├── Poster-A3-AutiPlan.png
│   │   ├── XBanner-60x160-AutiPlan.png
│   │   └── source/
│   │       ├── poster.html
│   │       ├── xbanner.html
│   │       └── assets/
│   └── ui-screens/
│       ├── child/                  # 5 layar utama Sisi Anak
│       ├── caregiver/              # 13 layar Sisi Pengasuh (OT-01 s.d. OT-13)
│       └── overview/               # Kanvas penuh Figma & Kit Komponen v2
└── evaluation/
    └── kuesioner-uji-coba.csv
```

---

## Tim Pengembang & Dosen Pengampu

**Kelompok 8 · Offering G6 · Universitas Negeri Malang (2026)**

| No | Nama Lengkap | NIM | Program Studi | Peran & Kontribusi Utama | Repositori |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | **Asyam Sakhi Maulana** | `240535600363` | S1 Teknik Informatika | **Ketua** — Manajemen proyek, *Design Thinking*, dokumentasi laporan, & media pameran | [`sakhiasyam18/Manov_AutiPlan_Kelompok8_G6`](https://github.com/sakhiasyam18/Manov_AutiPlan_Kelompok8_G6) *(Repo Dokumen)* |
| 2 | **Aditya Ananda Kasi** | `240535606063` | S1 Teknik Informatika | **Developer** — Pemrograman aplikasi **Flutter**, integrasi **Firebase & Cloudflare Workers**, & desain Figma | [`adityaanandaa1/Autiplan`](https://github.com/adityaanandaa1/Autiplan) *(Repo Flutter Asli)* |
| 3 | **Zainur Rohman** | `250771623553` | S1 Pariwisata | **Memandu Uji Coba** — Uji coba tatap muka & observasi responden | — |
| 4 | **Muchammad Zainuddin** | `250611602556` | S1 Pend. Jasmani, Kesehatan, & Rekreasi (PJKR) | **Menyusun Pertanyaan Wawancara** — Instrumen wawancara, angket, & analisis umpan balik | — |
| 5 | **Martinoes Cristian Saputra** | `250771602183` | S1 Pariwisata | **Memandu Uji Coba** — Pendampingan skenario pengujian & dokumentasi lapangan | — |

**Dosen Pengampu:** Dr. M. Luthfi Oktarianto, M.Pd., MCE. — *Mata Kuliah Manajemen Inovasi Pendidikan*
