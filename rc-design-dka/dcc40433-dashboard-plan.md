# Plan: Dashboard DCC40433 Reinforced Concrete Design

## Top-Level Overview

Membangunkan sebuah dashboard web komprehensif untuk kursus **DCC40433 Reinforced Concrete Design**, Program Diploma Kejuruteraan Awam, Politeknik Malaysia.

**Matlamat:** Menyediakan pusat rujukan dan pengurusan pengajaran yang bersepadu untuk semua pensyarah di semua politeknik yang mengajar kursus ini, serta akses terhad untuk pelajar.

**Skop:**
- Fasa 1: Prototaip HTML statik (satu fail `.html` interaktif)
- Fasa 2: Pembangunan aplikasi web penuh (React/Next.js + backend)

**Pengguna Sasaran:**
- **Pensyarah** — akses penuh kepada semua modul pengurusan
- **Pelajar** — akses terhad kepada bahan pengajaran, design aids, dan chatbot

**Kod Reka Bentuk:** MS EN 1992-1-1 (Eurocode 2)

**Modul-Modul:**
1. Semakan Kursus (Course Overview)
2. Profil Pensyarah & Politeknik
3. Kandungan Teknikal — Design Aids (Eurocode 2)
4. Pentaksiran / Assessment Tracker
5. Repositori Bahan Pengajaran
6. JSU (Jadual Spesifikasi Ujian)
7. CAT (Continuous Assessment Tools)
8. Surat-surat Kurikulum
9. Notifikasi & Kalendar
10. Chatbot RC Assistant (AI — OpenAI/watsonx)

---

## Design System — Panduan Visual & Tema

### 🎨 Palet Warna (RC-Inspired Theme)

| Peranan | Nama | Kod Hex | Inspirasi |
|---|---|---|---|
| **Primary Dark** | Concrete Charcoal | `#2C3E50` | Warna konkrit gelap |
| **Primary Mid** | Steel Blue | `#1e3a5f` | Keluli tetulang (reinforcement) |
| **Accent** | Rebar Gold | `#F39C12` | Warna keluli yang teroksida |
| **Success** | Safe Green | `#27AE60` | Reka bentuk OK / pass |
| **Warning** | Caution Amber | `#E67E22` | Semak semula |
| **Danger** | Failure Red | `#E74C3C` | Gagal / tidak lulus |
| **Background** | Cement White | `#F4F6F8` | Latar seperti permukaan konkrit |
| **Surface Card** | Pure White | `#FFFFFF` | Kad dan panel |
| **Text Primary** | Dark Slate | `#2C3E50` | Teks utama |
| **Text Muted** | Warm Grey | `#7F8C8D` | Teks kecil / sub-label |

### 🖋️ Tipografi

| Elemen | Font | Saiz | Berat |
|---|---|---|---|
| Heading utama (H1) | Inter / Poppins | 24px | 700 Bold |
| Heading seksyen (H2) | Inter / Poppins | 18px | 600 SemiBold |
| Teks kandungan | Inter | 14px | 400 Regular |
| Label / Badge | Inter | 12px | 500 Medium |
| Kod / Formula | JetBrains Mono | 13px | 400 Regular |

> Sumber font: Google Fonts CDN (Inter + Poppins + JetBrains Mono)

### 🧱 Elemen Visual Bertema RC

Elemen-elemen berikut memberi identiti visual yang kuat berkaitan Reinforced Concrete:

- **Header background:** Corak tekstur mikro konkrit (subtle concrete texture CSS) atau kecerunan gelap `#1e3a5f → #2C3E50`
- **Sidebar:** Latar `#1e3a5f` dengan garis menegak nipis berwarna `#F39C12` pada item aktif (seperti tetulang keluli)
- **Kad modul:** Sudut membulat (8px), bayang lembut (`box-shadow: 0 2px 8px rgba(0,0,0,0.08)`), border atas berwarna aksen
- **Ikon modul:** Font Awesome 6 — ikon berkaitan kejuruteraan awam
- **Kalkulator Design Aids:** Latar kod formula menggunakan `JetBrains Mono` seperti terminal
- **Badge status:** Pil membulat (pill badge) — Selesai (hijau), Sedang (oren), Belum (kelabu)
- **Progress bar:** Animasi mengisi dari kiri dengan warna `#F39C12`
- **Jadual:** Baris berselang-seli (zebra striping) dengan header berwarna `#1e3a5f` teks putih

### 🧩 Komponen UI Standard

| Komponen | Spesifikasi |
|---|---|
| **Button Primary** | Latar `#1e3a5f`, teks putih, hover `#F39C12`, border-radius 6px |
| **Button Secondary** | Border `#1e3a5f`, teks `#1e3a5f`, hover latar biru muda |
| **Input Field** | Border `#BDC3C7`, focus border `#1e3a5f`, border-radius 4px |
| **Card** | Putih, border-radius 8px, box-shadow lembut, border-top 3px aksen |
| **Badge/Tag** | Pill shape, warna mengikut status |
| **Modal** | Overlay gelap 50%, panel putih, animasi fade-in |
| **Tooltip** | Latar gelap, teks putih kecil, muncul pada hover formula |

### 📱 Responsif

| Skrin | Sidebar | Layout |
|---|---|---|
| Desktop `>1200px` | Expanded 240px | 2-kolum penuh |
| Tablet `768–1200px` | Collapsed 64px | 2-kolum, sidebar ikon |
| Mobile `<768px` | Tersembunyi, toggle hamburger | 1-kolum penuh |

---

## Sub-Task 1 — Struktur HTML & Navigasi Dashboard

**Status:** `[ ] pending`

### Intent
Menyediakan rangka kerja (skeleton) HTML lengkap dengan navigasi sidebar di sebelah kiri, header di bahagian atas, dan kawasan kandungan utama. Ini adalah asas kepada semua modul lain.

### Layout Keseluruhan

```
+--------------------------------------------------+
|  HEADER: Logo | Nama Kursus | Toggle | User Rol  |
+----------+---------------------------------------+
|          |                                       |
| SIDEBAR  |        MAIN CONTENT AREA             |
|  (Kiri)  |   (Modul aktif dipaparkan di sini)   |
|          |                                       |
| [M1] 📋  |                                       |
| [M2] 👩  |                                       |
| [M3] 📐  |                                       |
| [M4] 📝  |                                       |
| [M5] 📚  |                                       |
| [M6] 📄  |                                       |
| [M7] 🗂️  |                                       |
| [M8] 📁  |                                       |
| [M9] 🔔  |                                       |
| [M10] 🤖 |                                       |
|          |                                       |
+----------+---------------------------------------+
|  FOOTER: JPP | DCC40433 | Versi | Tahun         |
+--------------------------------------------------+
```

### Spesifikasi Sidebar Kiri

- **Lebar:** 240px (expanded) / 64px (collapsed — ikon sahaja)
- **Warna latar:** Biru gelap (#1e3a5f) — warna rasmi Politeknik Malaysia
- **Teks/Ikon:** Putih
- **Item aktif:** Diserlahkan dengan warna aksen (emas/kuning #f0a500)
- **Hover effect:** Latar cerah sedikit
- **Toggle collapse:** Butang anak panah di bahagian atas sidebar
- **Susunan item:** Ikon + Label teks (tersembunyi apabila collapsed)
- **Badge notifikasi:** Nombor bulat merah pada ikon Modul 9 (Notifikasi)
- **Responsif:** Di skrin kecil (tablet), sidebar auto-collapse

### Expected Outcomes
- Satu fail `dcc40433-dashboard.html` yang boleh dibuka di pelayar
- Sidebar navigasi di sebelah **kiri** dengan 10 modul (ikon + label)
- Sidebar boleh dikuncup (collapse) dan dikembang (expand)
- Header di bahagian atas dengan nama kursus, logo, dan toggle pengguna
- Kawasan kandungan utama bertukar mengikut modul dipilih (tab switching)
- Responsive design — berfungsi di desktop dan tablet
- Dua mod paparan: **Pensyarah** dan **Pelajar** (toggle mudah dalam prototaip)

### Todo List
- [ ] Cipta fail `dcc40433-dashboard.html`
- [ ] Bina layout 3-bahagian: sidebar kiri (fixed) + header atas + main content
- [ ] Reka bentuk sidebar kiri: warna #1e3a5f, lebar 240px expanded / 64px collapsed
- [ ] Tambah 10 item navigasi dalam sidebar dengan ikon Font Awesome + label
- [ ] Laksanakan fungsi collapse/expand sidebar dengan animasi CSS
- [ ] Tambah sorotan aktif (active state) pada item sidebar yang dipilih
- [ ] Tambah header dengan logo, tajuk kursus DCC40433, dan toggle Pensyarah/Pelajar
- [ ] Laksanakan fungsi JavaScript tab switching untuk tukar kandungan modul
- [ ] Tambah CSS responsif menggunakan Tailwind CDN atau Bootstrap CDN
- [ ] Pastikan placeholder content untuk setiap 10 modul

### Relevant Context
- Fail output: `dcc40433-dashboard.html`
- CDN: Tailwind CSS v3 atau Bootstrap 5 (pilih satu yang konsisten)
- Ikon: Font Awesome CDN (fa-book, fa-chalkboard-teacher, fa-drafting-compass, dll.)
- Warna utama sidebar: #1e3a5f (biru gelap), aksen: #f0a500 (emas)

---

## Sub-Task 2 — Modul 1: Semakan Kursus

**Status:** `[ ] pending`

### Intent
Memaparkan maklumat am kursus DCC40433 termasuk CLO, PLO, dan jadual pengajaran mingguan dengan pemetaan Bloom's Taxonomy.

### Expected Outcomes
- Kad maklumat am kursus (kod, kredit jam, prasyarat)
- Jadual pemetaan CLO → PLO → Domain Bloom's Taxonomy
- Jadual pengajaran mingguan (Minggu 1–15) dengan topik dan CLO berkaitan
- Penanda status pengajaran: Belum / Sedang / Selesai (hanya pensyarah boleh kemaskini)

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 1
- [ ] Tambah kad maklumat am kursus
- [ ] Bina jadual CLO-PLO-Bloom's Taxonomy (5 CLO standard DCC40433)
- [ ] Bina jadual minggu pengajaran dengan topik RC Design
- [ ] Tambah badge status (colour-coded) untuk setiap minggu
- [ ] Sembunyikan fungsi kemaskini status jika pengguna adalah Pelajar

### Relevant Context
- CLO DCC40433 merangkumi: Reka bentuk rasuk, plat, tiang, asas
- Topik utama: Intro RC, Beam Design, Slab Design, Column Design, Footing Design
- Fail: `dcc40433-dashboard.html` (seksyen modul-1)

---

## Sub-Task 3 — Modul 2: Profil Pensyarah & Politeknik

**Status:** `[ ] pending`

### Intent
Menyenaraikan semua politeknik yang menjalankan kursus ini bersama pensyarah bertuggas dan kadar penyampaian.

### Expected Outcomes
- Senarai kad politeknik (nama, negeri, bilangan pensyarah)
- Modal/popup profil pensyarah apabila kad diklik
- Paparan kadar penyampaian (progress bar % minggu diajar)
- Hanya pensyarah boleh lihat maklumat lengkap; pelajar lihat versi ringkas

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 2
- [ ] Tambah grid kad politeknik dengan data contoh (5–8 politeknik)
- [ ] Bina modal profil pensyarah dengan maklumat (nama, kelayakan, politeknik)
- [ ] Tambah progress bar kadar penyampaian per politeknik
- [ ] Laksanakan kawalan paparan berdasarkan peranan pengguna

### Relevant Context
- Data adalah data contoh/dummy untuk prototaip
- Fail: `dcc40433-dashboard.html` (seksyen modul-2)

---

## Sub-Task 4 — Modul 3: Kandungan Teknikal (Design Aids)

**Status:** `[ ] pending`

### Intent
Menyediakan alat bantu reka bentuk interaktif berdasarkan MS EN 1992-1-1 (Eurocode 2) — kalkulator, formula, dan jadual rujukan.

### Expected Outcomes
- Sub-tab untuk 4 topik: Beam, Slab, Column, Footing
- Kalkulator JavaScript berfungsi untuk setiap topik
- Paparan formula Eurocode 2 yang relevan
- Jadual rujukan — gred konkrit (C20/25–C40/50), saiz bar tetulang

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 3 dengan sub-tab navigasi
- [ ] **Beam Design:** Kalkulator Momen Rintang (singly reinforced), semak As_min dan As_max mengikut EC2
- [ ] **Slab Design:** Kalkulator plat sehala (one-way slab), semak ketebalan minimum
- [ ] **Column Design:** Kalkulator beban paksi mudah (axially loaded column)
- [ ] **Footing Design:** Kalkulator asas terpencil (isolated footing)
- [ ] Tambah jadual rujukan: fck, fyk, Es, partial factors (γc, γs)
- [ ] Tambah jadual saiz bar tetulang standard (T6–T32) dengan luas keratan rentas

### Relevant Context
- Kod rujukan: MS EN 1992-1-1:2010 (Eurocode 2)
- Partial factors: γc = 1.5, γs = 1.15
- fcd = αcc × fck / γc (αcc = 0.85 untuk flexure)
- Fail: `dcc40433-dashboard.html` (seksyen modul-3)

---

## Sub-Task 5 — Modul 4 & 5: Pentaksiran & Repositori Bahan

**Status:** `[ ] pending`

### Intent
Menyediakan tracker pentaksiran dan repositori bahan pengajaran dalam satu sub-task kerana kedua-duanya melibatkan paparan senarai dan upload simulasi.

### Expected Outcomes
- **Modul 4 (Assessment Tracker):** Jadual CAT dengan weightage, tarikh hantar, status penyerahan
- **Modul 5 (Repositori):** Senarai bahan (nota, slaid, video, soalan lepas) dengan fungsi muat turun simulasi

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 4 — jadual pentaksiran dengan status badge
- [ ] Tambah butang "Muat Naik" (hanya pensyarah) dan "Muat Turun" untuk setiap item
- [ ] Cipta seksyen HTML untuk Modul 5 — grid bahan pengajaran dengan kategori
- [ ] Tambah fungsi carian/filter bahan mengikut topik
- [ ] Kawalan akses: Pelajar boleh muat turun tetapi tidak boleh muat naik

### Relevant Context
- Fail: `dcc40433-dashboard.html` (seksyen modul-4 dan modul-5)

---

## Sub-Task 6 — Modul 6 & 7: JSU dan CAT

**Status:** `[ ] pending`

### Intent
Menyediakan modul pengurusan JSU (Jadual Spesifikasi Ujian) dan CAT (Continuous Assessment Tools) yang merupakan keperluan utama pensyarah untuk pentaksiran.

### Expected Outcomes
- **Modul 6 (JSU):** Template JSU boleh papar/muat turun, semakan wajaran soalan, status kelulusan
- **Modul 7 (CAT):** Senarai instrumen CAT, rubrik penilaian, status moderation per politeknik

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 6 — paparan template JSU DCC40433
- [ ] Tambah jadual JSU: CLO → Topik → Aras Bloom → % Soalan
- [ ] Tambah badge status JSU: Draft / Disemak / Diluluskan
- [ ] Cipta seksyen HTML untuk Modul 7 — senarai instrumen CAT (Tugasan 1&2, Ujian, Lab)
- [ ] Tambah paparan rubrik penilaian dalam modal
- [ ] Tambah status moderation per politeknik (hanya pensyarah)

### Relevant Context
- JSU perlu align dengan CLO dan Aras Bloom (C1–C6, A1–A5, P1–P7)
- CAT biasanya: 2 Tugasan + 1 Ujian + 1 Lab + Peperiksaan Akhir
- Fail: `dcc40433-dashboard.html` (seksyen modul-6 dan modul-7)

---

## Sub-Task 7 — Modul 8 & 9: Surat Kurikulum & Notifikasi

**Status:** `[ ] pending`

### Intent
Menyediakan repositori surat-surat rasmi kurikulum dan sistem notifikasi/kalendar untuk tarikh penting.

### Expected Outcomes
- **Modul 8 (Surat Kurikulum):** Senarai dokumen rasmi dengan carian dan muat turun simulasi
- **Modul 9 (Notifikasi & Kalendar):** Paparan tarikh penting dalam format kalendar dan senarai notifikasi

### Todo List
- [ ] Cipta seksyen HTML untuk Modul 8 — jadual dokumen dengan kolum: Jenis, Tajuk, Tahun, Status
- [ ] Tambah fungsi carian mengikut kata kunci dan tahun
- [ ] Cipta seksyen HTML untuk Modul 9 — mini kalendar dan senarai upcoming events
- [ ] Tambah badge notifikasi pada ikon modul di sidebar
- [ ] Kawalan akses: Hanya pensyarah boleh lihat surat kurikulum penuh

### Relevant Context
- Jenis dokumen: Surat Siaran, Surat Arahan, Minit Mesyuarat, Pekeliling, Borang Semakan
- Fail: `dcc40433-dashboard.html` (seksyen modul-8 dan modul-9)

---

## Sub-Task 8 — Modul 10: Chatbot RC Assistant (AI)

**Status:** `[ ] pending`

### Intent
Mengintegrasikan chatbot AI menggunakan OpenAI API (atau watsonx) untuk menjawab soalan teknikal berkaitan Reinforced Concrete Design dan soalan berkaitan kursus DCC40433.

### Expected Outcomes
- UI chatbot (floating button + chat window) di penjuru kanan bawah
- Integrasi dengan OpenAI Chat Completions API (gpt-4o atau gpt-3.5-turbo)
- System prompt khusus: RC Design assistant berdasarkan Eurocode 2, konteks kursus DCC40433
- Riwayat perbualan dalam sesi semasa
- Boleh diakses oleh pensyarah dan pelajar

### Todo List
- [ ] Cipta UI chatbot: butang floating + panel chat pop-up
- [ ] Tambah input field dan butang hantar mesej
- [ ] Laksanakan panggilan fetch() ke OpenAI API (`/v1/chat/completions`)
- [ ] Reka system prompt: "Anda adalah pembantu teknikal RC Design berdasarkan MS EN 1992-1-1..."
- [ ] Tambah field input untuk API key pengguna (disimpan dalam sessionStorage)
- [ ] Paparkan mesej loading semasa menunggu respons
- [ ] Tambah pengendalian ralat (error handling) untuk API key tidak sah

### Relevant Context
- API endpoint: `https://api.openai.com/v1/chat/completions`
- Model: `gpt-4o` (atau boleh ditukar kepada watsonx)
- API key perlu diisi oleh pengguna sendiri (tidak hardcode) kerana ini prototaip
- Fail: `dcc40433-dashboard.html` (floating chatbot component)

---

## Sub-Task 9 — Semakan Akhir & Polish UI

**Status:** `[ ] pending`

### Intent
Menyemak keseluruhan prototaip, memastikan konsistensi visual, kawalan akses berfungsi dengan betul, dan dashboard sedia untuk dikongsi kepada pensyarah lain.

### Expected Outcomes
- Semua 10 modul berfungsi dengan betul
- Toggle Pensyarah/Pelajar menyembunyikan/memaparkan elemen yang sesuai
- Tiada ralat konsol JavaScript
- Reka bentuk visual konsisten dan profesional
- Fail HTML tunggal boleh dibuka tanpa server (kecuali chatbot yang perlukan internet untuk API)

### Todo List
- [ ] Semak semua pautan modul di sidebar berfungsi
- [ ] Uji toggle kawalan akses (Pensyarah vs Pelajar) untuk semua modul
- [ ] Semak responsif reka bentuk di saiz skrin berbeza
- [ ] Tambah footer dengan maklumat: Jabatan Pengajian Politeknik, versi, tahun
- [ ] Semak dan betulkan sebarang ralat JavaScript
- [ ] Pastikan chatbot UI bersih dan mesej dipaparkan dengan betul

### Relevant Context
- Fail akhir: `dcc40433-dashboard.html`
- Tiada dependencies luaran selain CDN (Tailwind/Bootstrap, Font Awesome, OpenAI API)
