# Product Requirements Document (PRD)
## Aplikasi Web Manajemen Klub Allstar Inline Skate

**Versi:** 1.4  
**Tanggal:** 17 Desember 2026  
**Status:** Draft  
**Disusun oleh:** Tim Teknologi Allstar Inline Skate

**Perubahan di v1.4:**
- **Disiplin** diganti menjadi **Beginner, Classic Slalom, Speed Slalom, Battle Slide** (F-13b), mengikuti desain v3
- **Level dua lapis**: *tingkat* kurikulum (Pemula / Menengah / Mahir) dan *level kelas* (Swift, Canopus 1–3, Sirius) yang masing-masing terikat ke satu tingkat (F-13b)
- Modul baru **Pelatihan** (§6.3b): Master data pelatihan (F-31), Kelola pelatihan (F-32), Pelatihan studio (F-33)
- Pengelolaan kategori kurikulum dipindah ke **Master data → Kurikulum**; halaman *Kurikulum* dipakai untuk materi
- Harga program/level menunggu modul Keuangan

**Perubahan di v1.3:**
- **Kartu materi** dirinci: tujuan, langkah, kesalahan umum & aba-aba koreksi, alat, tingkat risiko & pelindung wajib, rubrik per tingkat penguasaan (F-13)
- **Prasyarat** boleh lebih dari satu materi dan tidak boleh melingkar; **peta kurikulum** per level dan disiplin (F-13c)
- **Draft & persetujuan Head Coach** untuk materi baru dan perubahan materi (F-13d); peran **Head Coach** ditambahkan (§3)
- Nilai awal: disiplin **Speed** dan **Slalom** (tanpa disiplin = *Umum*), level **Pemula / Menengah / Mahir**, video berupa **tautan** (unggah video menyusul)
- Struktur data: `MaterialPrerequisites`, kolom kartu materi, status & persetujuan materi (§8)

**Perubahan di v1.2:**
- **Kategori kurikulum** diganti dari dua kategori (Teknik Skating / Fisik) menjadi lima kategori dengan subkategori: **Teknik; Trik; Fisik; Pemanasan, Pendinginan & Pemulihan; Tambahan/Pengayaan** (§6.3, F-13a)
- Penambahan atribut materi: **disiplin**, **cara ukur** (per subkategori), dan penanda **wajib untuk naik level** (per materi)
- Struktur data kurikulum diperbarui: `MaterialCategories`, `Disciplines`, `MaterialDisciplines` (§8)

Riwayat lengkap: [`CHANGELOG.md`](CHANGELOG.md). Versi sebelumnya diarsipkan di [`versions/`](versions/).

**Perubahan di v1.1:**
- Penambahan **Landing Page publik** (hero, profil coach, jadwal latihan, testimoni, galeri, CTA pendaftaran)
- Perubahan **arsitektur jaringan ESP32**: ESP32 Start berperan sebagai Access Point, ESP32 Finish terkoneksi ke AP tersebut
- Penambahan modul **Master Data Trick & Materi Latihan** (teknik skating + program fisik, berjenjang per level)
- Penambahan modul **Pencatatan Hasil Latihan per Materi** oleh pelatih, terikat pada materi yang sudah ditentukan di jadwal

---

## 1. Ringkasan Eksekutif

Aplikasi web **Allstar Inline Skate Management System** adalah platform digital terpadu untuk mengelola operasional Klub Allstar Inline Skate. Aplikasi ini mengintegrasikan sistem pencatat waktu otomatis berbasis ESP32 (sensor laser) di lintasan latihan dengan manajemen data atlet, kurikulum latihan berjenjang, sesi latihan, progress tracking, dan pembayaran iuran — semuanya dalam satu platform berbasis web yang juga berfungsi sebagai wajah publik klub.

**Tujuan utama:** Mengotomatisasi pencatatan waktu tempuh atlet saat latihan agar data yang masuk ke database akurat dan real-time, sekaligus menstandarkan kurikulum latihan sehingga perkembangan setiap atlet dapat diukur secara objektif.

---

## 2. Latar Belakang & Masalah yang Diselesaikan

### 2.1 Kondisi Saat Ini (Pain Points)
- Pencatatan waktu tempuh atlet masih manual (stopwatch) sehingga rawan error dan tidak konsisten
- Data latihan tersebar di buku catatan fisik atau grup chat sehingga sulit dianalisis
- Materi latihan belum terstandar — setiap pelatih punya pendekatan berbeda, sulit mengukur progres teknik atlet
- Tidak ada visibilitas progres atlet secara historis
- Pengelolaan iuran dan administrasi member masih manual
- Orang tua tidak punya akses real-time untuk memantau perkembangan anaknya
- Klub belum punya wajah digital untuk menarik calon member baru

### 2.2 Solusi yang Dibangun
- Landing page publik yang memperkenalkan klub, pelatih, jadwal, dan testimoni untuk menarik calon member
- Sistem timing otomatis dengan sensor laser dan ESP32 yang langsung menyimpan data ke database
- Master data kurikulum latihan berjenjang sehingga progres teknik atlet terukur, bukan hanya waktu tempuh
- Dashboard terpusat untuk semua pemangku kepentingan
- Manajemen pembayaran iuran dan pendaftaran member secara digital

---

## 3. Pengguna & Peran (User Roles)

| Peran | Deskripsi | Hak Akses Utama |
|-------|-----------|-----------------|
| **Admin / Pengurus** | Mengelola seluruh operasional klub | Full access: atlet, pelatih, kurikulum, pembayaran, konten landing page, konfigurasi sistem, laporan |
| **Head Coach** (v1.3) | Pelatih kepala, penjaga standar kurikulum | Seluruh hak Pelatih, ditambah mengelola kategori/disiplin/level kurikulum dan menyetujui atau mengembalikan draft materi |
| **Pelatih (Coach)** | Memantau dan melatih atlet | Kelola sesi latihan, tentukan materi latihan, ajukan draft materi baru, input penilaian dan coaching notes, lihat data atlet, operasikan timing |
| **Atlet** | Anggota aktif klub | Lihat data pribadi, catatan waktu, progres kurikulum, jadwal latihan |
| **Orang Tua** | Wali dari atlet yang masih minor | Lihat data dan progres anak, status pembayaran iuran |
| **Calon Member** | Pendaftar baru yang belum aktif | Akses landing page dan form pendaftaran online, lacak status pendaftaran |
| **Pengunjung Publik** | Siapa saja yang membuka website | Lihat landing page, profil pelatih, jadwal latihan, testimoni, leaderboard publik |

---

## 4. Arsitektur Sistem

### 4.1 Diagram Komponen Tingkat Tinggi

```
┌──────────────────────────────────────────────────────────────┐
│                     FRONTEND (ReactJS)                        │
│  Landing Page (Publik)  │  Aplikasi Internal (Login)          │
│  Hero/Coach/Jadwal/     │  Dashboard │ Timing Panel │ Atlet   │
│  Testimoni/Galeri       │  Kurikulum │ Pembayaran │ Laporan   │
└──────────────────────┬───────────────────────────────────────┘
                       │ HTTP / WebSocket
┌──────────────────────▼───────────────────────────────────────┐
│                  BACKEND (Python FastAPI)                      │
│  REST API  │  WebSocket Server  │  MQTT Subscriber │ Auth JWT │
└──────┬──────────────────────────────────────┬────────────────┘
       │                                      │
┌──────▼──────┐                      ┌────────▼────────┐
│  PostgreSQL │                      │  MQTT Broker    │
│  Database   │                      │  (Mosquitto)    │
└─────────────┘                      └────────┬────────┘
                                              │
                                     WiFi Venue (STA)
                                              │
                            ┌─────────────────▼──────────────────┐
                            │   ESP32 START (Mode AP + STA)      │
                            │   • Access Point: "AllstarTiming"  │
                            │   • Sensor laser START             │
                            │   • Gateway data ke server         │
                            └─────────────────┬──────────────────┘
                                              │ WiFi lokal (AP)
                            ┌─────────────────▼──────────────────┐
                            │   ESP32 FINISH (Mode STA)          │
                            │   • Client dari AP ESP32 Start     │
                            │   • Sensor laser FINISH            │
                            └────────────────────────────────────┘
```

### 4.2 Stack Teknologi

| Layer | Teknologi |
|-------|-----------|
| Frontend | ReactJS + Tailwind CSS + Recharts (grafik) |
| Backend | Python FastAPI |
| Database | PostgreSQL |
| Real-time ke browser | WebSocket (FastAPI) |
| Komunikasi hardware | WiFi (ESP32 AP + STA) + HTTP/MQTT ke server |
| ESP32 Firmware | Arduino C++ (ESP32 WiFi library) |
| Auth | JWT (JSON Web Token) |
| Penyimpanan media | Local filesystem atau object storage (foto coach, galeri, bukti bayar) |
| Deployment | Docker Compose, di-host lokal (LAN) atau VPS |

---

## 5. Integrasi Hardware ESP32

### 5.1 Topologi Jaringan (Revisi v1.1)

ESP32 **Start** berperan ganda sebagai **Access Point (AP)** sekaligus **Station (STA)**:

- **Sebagai Access Point:** memancarkan jaringan WiFi lokal sendiri (misal SSID `AllstarTiming`). ESP32 Finish terhubung ke jaringan ini. Komunikasi antar-gate tidak bergantung pada WiFi venue sehingga lebih stabil dan latensi rendah.
- **Sebagai Station:** ESP32 Start juga terhubung ke WiFi venue untuk mengirim hasil akhir ke server aplikasi.

Dengan kata lain, **ESP32 Start adalah "master" dan gateway tunggal ke server**. ESP32 Finish tidak perlu tahu apapun tentang server.

```
[Atlet] ──→ [LASER GATE START] ──────────────→ [LASER GATE FINISH]
                   │                                    │
            ┌──────▼──────┐                    ┌────────▼────────┐
            │ ESP32 START │◄───── WiFi AP ─────│  ESP32 FINISH   │
            │  (AP + STA) │   "AllstarTiming"  │     (STA)       │
            │   MASTER    │                    │     SLAVE       │
            └──────┬──────┘                    └─────────────────┘
                   │
           WiFi Venue (STA)
                   │
          ┌────────▼────────┐
          │  FastAPI Server │
          │  + PostgreSQL   │
          └─────────────────┘
```

### 5.2 Pembagian Peran Perangkat

| Perangkat | Mode WiFi | Tugas |
|-----------|-----------|-------|
| **ESP32 Start** | AP + STA (dual) | Memancarkan AP untuk Finish; mendeteksi laser start; menerima event finish dari slave; menghitung durasi; mengirim hasil ke server |
| **ESP32 Finish** | STA (client ke AP Start) | Mendeteksi laser finish; mengirim event finish ke ESP32 Start |

### 5.3 Sinkronisasi Waktu

Karena perhitungan durasi dilakukan di ESP32 Start (master), **tidak diperlukan sinkronisasi jam absolut antar perangkat**. Yang digunakan adalah selisih waktu internal master:

1. ESP32 Start mencatat `t_start` dari clock internalnya saat laser start terputus
2. ESP32 Finish mengirim sinyal finish ke master melalui WiFi AP
3. ESP32 Start mencatat `t_finish` saat sinyal diterima
4. Durasi = `t_finish - t_start` (dikoreksi dengan estimasi latensi jaringan lokal)

> **Catatan teknis:** Latensi komunikasi di jaringan AP lokal umumnya 2–10ms. Nilai kalibrasi offset latensi disimpan di konfigurasi perangkat dan dapat disesuaikan dari dashboard admin agar akurasi terjaga di bawah 50ms.

### 5.4 Alur Kerja Timing (Step-by-Step)

```
1.  Operator membuka Timing Panel di aplikasi
2.  Operator memilih Sesi Latihan dan nama Atlet
3.  Operator menekan "Siapkan Gate"
    → Server mengirim perintah ARM ke ESP32 Start
    → ESP32 Start meneruskan status ARM ke ESP32 Finish via AP
    → Indikator di layar berubah hijau (READY)
4.  Atlet bersiap di garis start
5.  Atlet melintas START → laser terputus
    → ESP32 Start mencatat t_start, status menjadi RUNNING
    → ESP32 Start mengirim notifikasi "started" ke server
    → Aplikasi menampilkan timer berjalan real-time via WebSocket
6.  Atlet melintas FINISH → laser terputus
    → ESP32 Finish mengirim paket "finish" ke ESP32 Start via WiFi AP
    → ESP32 Start mencatat t_finish dan menghitung durasi
    → ESP32 Start mengirim hasil final ke server via WiFi venue
7.  Server menyimpan ke tabel lap_records dan menautkannya ke atlet + sesi
8.  Aplikasi menampilkan waktu tempuh di layar beserta notifikasi personal best
9.  Sistem kembali ke status IDLE, siap untuk atlet berikutnya
```

### 5.5 Format Data

**ESP32 Finish → ESP32 Start** (dalam jaringan AP lokal, HTTP POST atau UDP):
```json
{
  "event": "finish",
  "gate_id": "gate_finish_01",
  "sequence": 42
}
```

**ESP32 Start → Server** (MQTT topic `allstar/timing/result` atau HTTP POST):
```json
{
  "event": "run_completed",
  "session_token": "a3f9c2",
  "duration_ms": 15342,
  "t_start_epoch": 1796123400.123,
  "t_finish_epoch": 1796123415.465,
  "gate_pair_id": "track_01",
  "battery_finish": 87
}
```

**Server → ESP32 Start** (perintah kontrol):
```json
{
  "command": "arm",
  "session_token": "a3f9c2",
  "timeout_seconds": 120
}
```

### 5.6 Penanganan Kondisi Khusus

| Kondisi | Penanganan |
|---------|------------|
| Laser terputus saat status IDLE | Sinyal diabaikan (anti false-trigger) |
| Atlet tidak sampai finish (timeout) | Setelah `timeout_seconds` terlampaui, sesi dibatalkan otomatis dan status kembali IDLE |
| ESP32 Finish terputus dari AP | ESP32 Start menampilkan status "Finish Offline" ke dashboard; timing tidak bisa di-ARM |
| WiFi venue terputus | ESP32 Start menyimpan hasil di buffer lokal (maksimal 50 record) dan mengirim ulang saat koneksi pulih |
| Sensor terganggu / hasil tidak wajar | Operator dapat menghapus atau mengoreksi record secara manual dari Timing Panel |
| Dua trigger beruntun < 300ms | Dianggap pantulan sensor (debounce), trigger kedua diabaikan |

### 5.7 Monitoring Perangkat
- Dashboard admin menampilkan status real-time: ESP32 Start (online/offline), ESP32 Finish (terhubung ke AP/tidak), kekuatan sinyal, level baterai
- Fitur uji sensor (test fire) untuk memverifikasi laser bekerja sebelum sesi dimulai
- Pengaturan kalibrasi offset latensi

---

## 6. Fitur & Persyaratan Fungsional

### 6.1 Modul Landing Page Publik (Baru di v1.1)

**F-01: Halaman Utama (Hero Section)**
- Banner utama dengan foto/video atlet klub, nama klub, tagline, dan tombol CTA "Daftar Sekarang"
- Ringkasan singkat tentang klub (siapa kami, sejak kapan berdiri, prestasi)
- Statistik ringkas: jumlah anggota aktif, jumlah pelatih, jumlah prestasi/medali

**F-02: Daftar Pelatih (Coaches)**
- Menampilkan profil setiap pelatih: foto, nama, jabatan/spesialisasi, sertifikasi, pengalaman, deskripsi singkat
- Admin dapat menambah, mengubah, dan mengurutkan tampilan pelatih dari dashboard
- Pelatih dapat ditandai aktif/nonaktif untuk tampil atau disembunyikan dari publik

**F-03: Jadwal Latihan Publik**
- Menampilkan jadwal latihan rutin klub: hari, jam, lokasi, kelompok/level, pelatih yang bertugas
- Data ditarik dari modul Sesi Latihan sehingga tidak perlu input ganda
- Admin dapat memilih jadwal mana yang ditampilkan ke publik

**F-04: Testimoni**
- Menampilkan testimoni dari atlet, orang tua, atau alumni: foto, nama, peran, isi testimoni, rating (opsional)
- Admin dapat menambah, menyunting, menyetujui, dan menyembunyikan testimoni
- Tampilan berbentuk carousel atau grid kartu

**F-05: Galeri & Prestasi**
- Galeri foto dan video kegiatan latihan serta kompetisi
- Daftar prestasi klub dan atlet (nama kejuaraan, tahun, hasil)
- Dikelola melalui dashboard admin

**F-06: Program & Level Latihan**
- Menjelaskan program latihan yang ditawarkan klub beserta jenjang levelnya (pemula, menengah, mahir)
- Terhubung dengan data Master Trick & Materi Latihan sehingga calon member tahu apa yang akan dipelajari

**F-07: Informasi Kontak & Lokasi**
- Alamat lokasi latihan, peta (embed), nomor WhatsApp, email, tautan media sosial
- Formulir kontak sederhana untuk pertanyaan umum

**F-08: Call to Action Pendaftaran**
- Tombol pendaftaran yang tersedia di beberapa titik halaman, mengarah ke form pendaftaran calon member
- Informasi biaya pendaftaran dan iuran bulanan (opsional, dapat disembunyikan)

**F-09: Manajemen Konten Landing Page**
- Admin dapat mengubah seluruh konten landing page dari dashboard tanpa menyentuh kode: teks hero, statistik, profil pelatih, testimoni, galeri, prestasi, kontak
- Setiap seksi dapat diaktifkan atau dinonaktifkan

---

### 6.2 Modul Manajemen Member & Atlet

**F-10: Pendaftaran Calon Member (Online Registration)**
- Calon member dapat mengisi form pendaftaran online tanpa login melalui landing page
- Form berisi: nama lengkap, tanggal lahir, jenis kelamin, nomor WhatsApp, email, nama orang tua/wali, pengalaman sebelumnya, foto
- Status pendaftaran dapat dilacak: Pending → Diverifikasi → Aktif
- Admin menerima notifikasi saat ada pendaftaran baru dan dapat menyetujui atau menolak

**F-11: Manajemen Profil Atlet**
- Data lengkap atlet: nama, foto, tanggal lahir, kategori usia, nomor anggota, level kurikulum saat ini
- Riwayat latihan, catatan waktu, dan progres kurikulum terhubung ke profil
- Status aktif/nonaktif/alumni

**F-12: Manajemen Akun Pengguna**
- Admin dapat membuat akun untuk pelatih, atlet, dan orang tua
- Orang tua dapat ditautkan ke satu atau lebih profil atlet
- Reset password oleh admin

---

### 6.3 Modul Master Data Trick & Materi Latihan (Baru di v1.1, kategori v1.2, kartu materi & persetujuan v1.3)

**F-13: Master Data Trick / Materi Latihan**
- Admin dan pelatih dapat mengelola katalog materi latihan yang menjadi acuan seluruh kegiatan klub
- Setiap materi memiliki atribut:
  - Nama materi (contoh: *Crossover Kanan*, *Backward Skating*, *Sprint 100m*, *Core Strength Drill*)
  - **Kategori dan subkategori** (lihat F-13a)
  - **Disiplin:** satu atau lebih cabang (mis. Speed, Slalom), atau *Umum* untuk semua disiplin
  - **Level: Pemula / Menengah / Mahir** (dapat diperluas, misalnya Level 1–5)
  - **Wajib untuk naik level:** ya/tidak (bawaan mengikuti subkategori, dapat diubah per materi)
  - **Cara ukur:** rubrik, rubrik + waktu tempuh, angka (repetisi/detik/meter), atau skala 1–5 (bawaan mengikuti subkategori)
  - **Tujuan** latihan dan deskripsi singkat
  - Instruksi pelaksanaan langkah demi langkah
  - **Kesalahan umum & aba-aba koreksi** (v1.3): pasangan "kesalahan → aba-aba" yang diucapkan pelatih di lapangan
  - Media pendukung: tautan video referensi (mis. YouTube) dan foto. Unggah video langsung menyusul di versi berikutnya
  - **Alat** yang dibutuhkan (mis. cone, tali, matras)
  - **Tingkat risiko** (rendah/sedang/tinggi) dan **pelindung wajib** (helm, pelindung lutut, siku, pergelangan)
  - **Rubrik**: kriteria untuk tiap tingkat penguasaan *Belum Bisa / Dalam Proses / Cukup Baik / Mahir*, atau target angka untuk materi berukuran angka
  - Estimasi durasi latihan, repetisi/set standar
  - Materi prasyarat (lihat F-13c)

**F-13a: Kategori Kurikulum (v1.2)**

Kurikulum memakai **lima kategori**, masing-masing berisi subkategori. Struktur maksimal dua tingkat (kategori → subkategori); setiap materi masuk tepat **satu subkategori**.

| Kategori | Subkategori | Cara ukur bawaan | Wajib naik level (bawaan) |
|---|---|---|---|
| **Teknik** | Posisi & keseimbangan; Jatuh & bangun aman; Pengereman; Dorongan & meluncur; Meluncur mundur; Belok & crossover; Transisi; Start; Taktik lomba; Mental | Rubrik. *Start* dan *Taktik lomba*: rubrik + waktu tempuh. *Mental*: skala 1–5 | Ya, kecuali subkategori *Mental* |
| **Trik** | Slalom cone; Lompatan; Sliding | Rubrik + jumlah cone/percobaan berhasil | Ya, hanya bagi atlet di disiplin yang sama dengan materinya (mis. trik slalom wajib untuk atlet Slalom, tidak untuk atlet Speed) |
| **Fisik** | Kekuatan; Daya ledak; Daya tahan; Kecepatan & sprint; Kelincahan; Keseimbangan & koordinasi; Kelenturan | Angka (repetisi, detik, meter). *Kecepatan & sprint* dapat diukur dengan timing ESP32 | Ya, dengan target angka per level |
| **Pemanasan, Pendinginan & Pemulihan** | Pemanasan dinamis; Peregangan; Pendinginan; Pemulihan | Tidak dinilai | Tidak (dipakai sebagai pembuka/penutup template sesi) |
| **Tambahan / Pengayaan** | Perawatan perlengkapan; Gizi & hidrasi; Peraturan lomba; Materi tamu/workshop | Tidak dinilai (cukup dicatat ikut) | Tidak |

Aturan:
- Lima kategori dan subkategori di atas disiapkan sebagai data awal; admin dapat menambah, mengganti nama, atau menonaktifkan tanpa mengubah kode.
- Setiap kategori memiliki **warna dan ikon** untuk ditampilkan di jadwal dan dashboard.
- **Keselamatan sebagai pintu pertama:** materi pada subkategori *Jatuh & bangun aman* dan *Pengereman* tingkat Pemula bersifat wajib dan menjadi prasyarat materi lain.
- **Mental dinilai tetapi tidak menjadi syarat naik level** (bawaan), karena sebagian besar atlet adalah anak-anak.
- **Taktik lomba** ditujukan untuk level Menengah ke atas dan disiplin Speed.
- Kategori *Tambahan / Pengayaan* **berbeda** dengan penanda "materi tambahan saat sesi" (F-20): F-20 adalah penanda untuk materi kategori apa pun yang diberikan di luar jadwal.

**F-13b: Disiplin & Level (v1.3, direvisi v1.4)**
- Disiplin awal: **Beginner, Classic Slalom, Speed Slalom, Battle Slide**. Materi tanpa disiplin berarti **Umum** (berlaku untuk semua disiplin). Di aplikasi disebut *Disiplin* supaya tidak tertukar dengan kategori kurikulum
- **Tingkat** kurikulum: **Pemula, Menengah, Mahir** (urutan menentukan jenjang). Materi diberi tingkat
- **Level kelas** berada di bawah satu tingkat: **Swift** (Pemula); **Canopus 1, Canopus 2, Canopus 3** (Menengah); **Sirius** (Mahir). Nomor L1–L5 mengikuti urutan, bukan disimpan. Desain v3 menyebut kelompok tingkat ini Beginner / Elite / Pro
- Pelatihan studio menyaring materi berdasarkan tingkat dan disiplin dari level kelas yang dipilih
- Disiplin, tingkat, dan level kelas dikelola manajemen dari *Master data*: tambah, ganti nama, ubah urutan, nonaktifkan. Yang masih dipakai tidak dapat dihapus, hanya dinonaktifkan

**F-13c: Prasyarat & Peta Kurikulum (v1.3)**
- Satu materi boleh punya **beberapa** prasyarat
- Sistem menolak prasyarat yang **melingkar** (A butuh B, B butuh A) dan prasyarat ke materi di level yang lebih tinggi
- **Peta kurikulum**: tampilan jalur materi per level dan disiplin, dengan garis prasyarat, sehingga terlihat urutan yang harus dikuasai atlet

**F-13d: Draft & Persetujuan Head Coach (v1.3)**
- Materi baru dan perubahan materi dari Pelatih berstatus **Draft**, lalu diajukan untuk ditinjau
- Head Coach memilih **Setujui** (materi aktif) atau **Kembalikan** dengan catatan wajib
- Perubahan pada materi yang sudah aktif tidak mengubah versi aktif sampai disetujui
- Hanya materi **Aktif** yang dapat dipakai di sesi, paket, dan penilaian, serta terlihat oleh atlet
- Head Coach mendapat notifikasi saat ada draft baru; pelatih pengaju mendapat notifikasi hasilnya
- Admin/Head Coach yang membuat materi sendiri dapat langsung mengaktifkannya

**F-14: Pengelompokan Berjenjang**
- Materi dikelompokkan berdasarkan kategori, subkategori, disiplin, dan level sehingga membentuk kurikulum bertingkat
- Persentase penguasaan dan syarat naik level hanya menghitung materi yang bertanda **wajib**
- Setiap atlet memiliki level kurikulum saat ini
- Sistem dapat menampilkan materi mana yang sudah dikuasai, sedang dipelajari, dan belum dipelajari oleh seorang atlet

**F-15: Paket / Modul Latihan**
- Beberapa materi dapat dirangkai menjadi satu paket latihan siap pakai (contoh: "Paket Pemula Minggu 1")
- Pelatih dapat memilih paket saat membuat jadwal agar tidak perlu memilih materi satu per satu

---

### 6.3b Modul Pelatihan (v1.4)

**F-31: Master Data Pelatihan**
- Halaman *Master data* bertab: **Kurikulum** (kategori & subkategori, F-13a), **Program**, **Level** (tingkat & level kelas), **Disiplin**, **Tempat**
- **Program**: nama, jenis (Rutin / Privat / Musiman / Event), deskripsi, dan **slot jadwal** terstruktur (hari, jam mulai–selesai, tempat, berlaku untuk level kelas tertentu atau semua level). Slot dipakai Pelatihan studio untuk membuat sesi
- **Level kelas**: nama, tingkat, kapasitas, coach utama (pengguna berperan Pelatih/Head Coach), disiplin (satu atau lebih), keterangan
- **Tempat**: nama, alamat, catatan
- Aturan seragam: nama unik (tanpa membedakan huruf besar), urutan dapat diatur, data yang dipakai hanya dapat dinonaktifkan
- Hanya manajemen yang melihat menu ini. Iuran program menunggu modul Keuangan

**F-32: Kelola Pelatihan**
- Tangga level kelas per tingkat beserta kapasitas, coach utama, disiplin, dan program & jadwal
- **Syarat naik level** per level kelas: kehadiran minimal (%), seluruh materi wajib tingkatnya *Mahir*, masa minimal di level (bulan), lulus uji level
- Ringkasan: program aktif, kapasitas. Angka yang bergantung pada data atlet (terisi, siap naik level) tampil "—" sampai modul Anggota & Penilaian tersedia

**F-33: Pelatihan Studio**
- Head Coach menyusun **rencana latihan bulanan** untuk satu level kelas dan satu program
- Wizard 3 langkah: (1) level, program, bulan; (2) sesi & materi; (3) review & terbitkan
- Sesi dibuat otomatis dari slot jadwal program di bulan itu; dapat ditambah/dihapus manual
- Tiap sesi berisi materi berurutan dengan menit; total dibandingkan dengan durasi slot. Coach bertugas dipilih per sesi
- Pustaka kurikulum hanya menampilkan materi **aktif** yang sesuai tingkat dan disiplin level kelas
- Status rencana: Draft → Terbit. Draft tersimpan otomatis

### 6.4 Modul Sesi Latihan & Penjadwalan

**F-16: Manajemen Jadwal Latihan**
- Admin dan pelatih dapat membuat sesi latihan dengan atribut: tanggal, waktu mulai dan selesai, lokasi, kelompok/level, pelatih yang bertugas, dan peserta
- **Setiap sesi wajib mencantumkan materi latihan yang akan diajarkan**, dipilih dari Master Data Trick atau dari Paket Latihan
- Jadwal dapat dibuat berulang (mingguan)
- Jadwal dapat ditandai untuk ditampilkan di landing page publik

**F-17: Absensi Latihan**
- Pelatih dapat menandai kehadiran atlet per sesi: Hadir / Izin / Sakit / Alpa
- Riwayat absensi tersimpan dan dapat dilihat per atlet maupun per periode

---

### 6.5 Modul Pencatatan Hasil Latihan per Materi (Baru di v1.1)

**F-18: Lembar Penilaian Latihan (Training Record Sheet)**
- Saat sesi berlangsung atau setelah selesai, pelatih membuka sesi tersebut dan melihat daftar atlet yang hadir beserta **materi latihan yang sudah ditentukan di jadwal**
- Untuk setiap kombinasi atlet dan materi, pelatih mencatat:
  - **Status pencapaian:** Belum Bisa / Dalam Proses / Cukup Baik / Mahir
  - **Skor** (opsional, skala 1–5 atau 1–100)
  - **Jumlah repetisi atau durasi** yang dikerjakan
  - **Catatan singkat** khusus materi tersebut
- Antarmuka berbentuk tabel atau kartu yang ringkas agar cepat diisi di lapangan menggunakan tablet
- Pelatih dapat mengisi secara massal (misalnya menandai seluruh atlet "Dalam Proses" sekaligus) lalu menyesuaikan per individu

**F-19: Penandaan Penguasaan Materi**
- Ketika seorang atlet mendapat status "Mahir" pada suatu materi, materi tersebut ditandai dikuasai pada profil atlet
- Sistem menampilkan persentase penguasaan materi per level
- Ketika seluruh materi wajib pada suatu level telah dikuasai, sistem memberi notifikasi bahwa atlet siap naik level; keputusan akhir tetap di tangan pelatih atau admin

**F-20: Penambahan Materi Tambahan Saat Sesi**
- Jika pelatih menjalankan materi di luar yang dijadwalkan, pelatih dapat menambahkan materi tambahan ke sesi berjalan dan mencatat hasilnya
- Materi tambahan ditandai berbeda dari materi terjadwal untuk keperluan evaluasi kurikulum

---

### 6.6 Modul Timing Otomatis (Core Feature)

**F-21: Timing Panel (Antarmuka Operator)**
- Halaman khusus untuk pelatih atau operator, dioptimalkan untuk tampilan tablet di lapangan
- Pemilihan sesi latihan dan atlet sebelum start
- Tombol "Siapkan Gate" untuk mengaktifkan perangkat
- Indikator status perangkat: ESP32 Start dan ESP32 Finish online/offline
- Tampilan timer real-time saat atlet berlari melalui WebSocket
- Hasil waktu tampil otomatis setelah atlet melintas finish, lengkap dengan penanda personal best
- Tombol koreksi dan hapus manual jika terjadi gangguan sensor
- Mode antrian: daftar atlet yang akan diukur dapat disusun lebih dulu sehingga operator cukup menekan "Berikutnya"

**F-22: Penyimpanan Catatan Waktu**
- Setiap catatan waktu menyimpan: atlet, tanggal, sesi latihan, nomor percobaan, waktu tempuh dalam milidetik, kondisi lintasan, dan catatan
- Satu sesi latihan dapat terdiri dari beberapa percobaan per atlet
- Catatan waktu dapat ditautkan ke materi latihan tertentu (contoh: materi "Sprint 100m")
- Personal best otomatis diidentifikasi dan ditandai

**F-23: Konfigurasi Perangkat ESP32**
- Admin dapat melihat status koneksi, kekuatan sinyal, dan baterai kedua perangkat
- Uji sensor dan kalibrasi offset latensi dari dashboard
- Pengaturan SSID dan password Access Point ESP32 Start
- Arsitektur mendukung penambahan pasangan gate di masa depan

---

### 6.7 Modul Coaching Notes

**F-24: Catatan Pelatih**
- Pelatih dapat menulis catatan tekstual per atlet per sesi latihan, terpisah dari penilaian per materi
- Catatan dapat dikategorikan: teknis, fisik, mental, atau umum. Kategori catatan ini **terpisah** dari kategori kurikulum (F-13a) dan tidak merujuk ke `MaterialCategories`
- Atlet dan orang tua dapat membaca catatan yang ditujukan untuk mereka
- Pelatih dapat menandai catatan sebagai privat (hanya terlihat oleh pelatih dan admin)

---

### 6.8 Modul Analisis & Visualisasi Progres

**F-25: Dashboard Progres Atlet**
- Grafik perkembangan waktu tempuh dari waktu ke waktu
- **Grafik penguasaan kurikulum**: berapa materi yang sudah dikuasai per level dan per kategori
- Perbandingan personal best dengan rata-rata
- Filter berdasarkan periode dan jenis sesi
- Statistik ringkas: total sesi diikuti, tingkat kehadiran, best time, average time, persentase penguasaan materi

**F-26: Dashboard Pelatih**
- Ringkasan seluruh atlet yang dibimbing
- Indikator atlet yang menunjukkan progres baik maupun yang stagnan
- Perbandingan antar atlet dalam kelompok latihan yang sama
- **Rekap materi**: materi mana yang paling sulit dikuasai oleh mayoritas atlet, sebagai bahan evaluasi kurikulum

---

### 6.9 Modul Leaderboard

**F-27: Papan Peringkat**
- Peringkat berdasarkan best time per kategori usia dan jenis kelamin
- Filter berdasarkan periode: minggu ini, bulan ini, sepanjang waktu
- Dapat ditampilkan di landing page publik untuk motivasi atlet
- Dapat difilter per materi latihan atau jarak lintasan

---

### 6.10 Modul Pembayaran

**F-28: Manajemen Iuran Bulanan**
- Admin menginput jumlah iuran yang berlaku per bulan
- Status pembayaran per atlet per bulan: Belum Bayar / Sudah Bayar / Dispensasi
- Pengingat bagi atlet dan orang tua jika iuran belum dibayar
- Riwayat pembayaran per atlet dan rekap bulanan untuk pengurus

**F-29: Biaya Pendaftaran Member Baru**
- Saat admin mengaktifkan calon member, sistem mencatat kewajiban biaya pendaftaran
- Status: Belum Lunas / Lunas
- Bukti pembayaran dapat diunggah berupa foto struk transfer

**F-30: Laporan Keuangan Sederhana**
- Rekap pemasukan dari iuran dan pendaftaran per bulan dan per tahun
- Ekspor laporan ke format PDF atau Excel

> **Catatan:** Pada versi pertama, pembayaran dilakukan secara offline melalui transfer bank dan admin menandai status lunas secara manual. Integrasi payment gateway dipertimbangkan untuk versi berikutnya.

---

## 7. Persyaratan Non-Fungsional

| Kategori | Persyaratan |
|----------|-------------|
| **Performa** | Latensi data timing dari ESP32 sampai tampil di layar di bawah 500ms |
| **Akurasi Timing** | Resolusi waktu tempuh minimal 10ms, dengan deviasi terhadap pengukuran referensi di bawah 50ms |
| **Jangkauan Hardware** | AP ESP32 Start mampu menjangkau ESP32 Finish pada jarak lintasan hingga 100 meter dengan garis pandang bebas |
| **Ketersediaan** | Aplikasi dapat diakses selama jam latihan; timing tetap berfungsi meski WiFi venue sempat terputus |
| **Skalabilitas** | Mendukung minimal 200 atlet terdaftar, 300 materi latihan, dan 15 sesi per minggu |
| **Keamanan** | Data atlet hanya dapat diakses oleh pengguna berwenang melalui autentikasi JWT dan kontrol akses berbasis peran |
| **Kemudahan Penggunaan** | Timing Panel dapat dioperasikan dalam tiga langkah; lembar penilaian satu sesi dapat diisi dalam waktu di bawah 5 menit |
| **Responsif** | Antarmuka optimal untuk tablet (lapangan), desktop (kantor), dan mobile (orang tua dan atlet) |
| **SEO Landing Page** | Landing page dioptimalkan untuk mesin pencari dan tampil baik saat dibagikan di media sosial |
| **Offline Resilience** | ESP32 Start menyimpan hingga 50 record di buffer lokal saat koneksi server terputus |

---

## 8. Struktur Data Utama (Entity Overview)

```
Members (Atlet / Calon Member)
├── member_id, name, dob, gender, photo, status
├── current_level_id, member_number, joined_date

Users (Akun Login)
├── user_id, email, password_hash, role, linked_member_id

Coaches (Profil Pelatih)
├── coach_id, user_id, name, photo, specialization
├── certifications, experience, bio, display_order, is_public

MaterialCategories (Kategori & Subkategori, v1.2)
├── category_id, parent_id (null = kategori), name, color, icon
├── maksimal 2 tingkat: parent_id hanya boleh menunjuk baris yang parent_id-nya null
├── default_measurement (rubric/rubric_time/rubric_count/numeric/scale/none)
├── default_required (bool), order_index, is_active

Disciplines (Disiplin, v1.2)
├── discipline_id, name (Speed, Slalom, ...), is_active

TrainingMaterials (Master Trick & Materi Latihan)
├── material_id, name, category_id (subkategori)
├── level_id, objective, description, instructions, media_url
├── success_criteria, estimated_duration
├── measurement_type, is_required (v1.2)
├── common_mistakes [{mistake, cue}], equipment, risk_level, protective_gear,
│   rubric (per tingkat penguasaan), repetitions (v1.3)
├── status (draft/in_review/active/inactive), submitted_by, reviewed_by,
│   reviewed_at, review_note, pending_changes (v1.3)

MaterialPrerequisites (v1.3, menggantikan prerequisite_material_id)
├── material_id, prerequisite_id   (tanpa siklus, prasyarat tidak di level lebih tinggi)

MaterialDisciplines (v1.2)
├── material_id, discipline_id   (tanpa baris = Umum)

TrainingDisciplines (v1.4)
├── id, name, color, description, order_index, is_active

TrainingTiers (Tingkat, v1.4; menggantikan MaterialLevels)
├── id, name, color, description, order_index, is_active

ClassLevels (Level kelas, v1.4)
├── id, tier_id, name, capacity, head_coach_id, description, order_index, is_active
├── min_attendance_pct, min_months, requires_test        (F-32)
└── ClassLevelDisciplines: class_level_id, discipline_id

Venues (Tempat, v1.4)
├── id, name, address, notes, order_index, is_active

Programs (v1.4)
├── id, name, kind (regular/private/seasonal/event), description, order_index, is_active
└── ProgramSlots: program_id, weekday, start_time, end_time, venue_id, class_level_id (null = semua level)

TrainingPlans (Rencana bulanan, v1.4)
├── id, class_level_id, program_id, month, status (draft/published), created_by
└── PlanSessions: plan_id, date, start_time, end_time, venue_id, coach_id
    └── PlanSessionItems: session_id, material_id, minutes, order_index

MaterialLevels (Jenjang; digantikan TrainingTiers sejak v1.4)
├── level_id, name, order_index, description

TrainingPackages (Paket Materi)
├── package_id, name, level_id, description
└── PackageItems: package_id, material_id, order_index

TrainingSessions (Sesi Latihan)
├── session_id, date, start_time, end_time, location
├── group_level_id, coach_id, type, notes, is_public

SessionMaterials (Materi yang Dijadwalkan di Sesi)
├── session_id, material_id, is_additional (bool), order_index

SessionParticipants (Kehadiran)
├── session_id, member_id, attendance_status

MaterialAssessments (Penilaian per Materi per Atlet)
├── assessment_id, session_id, member_id, material_id
├── achievement_status, score, repetitions, duration, note
├── assessed_by (coach_id), assessed_at

MemberMaterialMastery (Penguasaan Materi)
├── member_id, material_id, is_mastered, mastered_at, verified_by

LapRecords (Catatan Waktu)
├── record_id, member_id, session_id, material_id (nullable)
├── run_number, duration_ms, t_start, t_finish
├── is_personal_best, track_condition, notes, is_manual_override

CoachingNotes (Catatan Pelatih)
├── note_id, member_id, session_id, coach_id
├── category (teknis/fisik/mental/umum; bukan MaterialCategories), content, is_private, created_at

PaymentRecords (Pembayaran)
├── payment_id, member_id, type, amount
├── period_month, period_year, status, paid_at, proof_photo

ESP32Devices (Perangkat Hardware)
├── device_id, role (start_master/finish_slave), mac_address
├── gate_pair_id, last_seen, battery_level, signal_strength
├── latency_offset_ms, ap_ssid

Testimonials (Testimoni Landing Page)
├── testimonial_id, author_name, author_role, photo
├── content, rating, is_approved, display_order

GalleryItems (Galeri)
├── item_id, type (photo/video), url, caption, event_date

Achievements (Prestasi)
├── achievement_id, member_id (nullable), competition_name
├── year, result, description, is_public

SiteContent (Konten Landing Page)
├── section_key, title, body, media_url, is_enabled
```

---

## 9. Alur Pengguna Utama (User Flows)

### Flow 1: Rekam Waktu Latihan
```
Pelatih membuka Timing Panel
  → Pilih Sesi Latihan hari ini
  → Sistem memeriksa status ESP32 Start dan Finish (keduanya harus online)
  → Pilih nama Atlet dari daftar peserta hadir
  → Klik "Siapkan Gate" → indikator hijau (READY)
  → Atlet melintas START → timer berjalan di layar
  → Atlet melintas FINISH → ESP32 Finish kirim ke ESP32 Start via AP
  → ESP32 Start hitung durasi → kirim ke server
  → Waktu tampil di layar (contoh: 00:15.342) dengan penanda personal best
  → Data tersimpan otomatis ke profil atlet
  → Klik "Atlet Berikutnya" atau "Ulang" untuk percobaan kedua
```

### Flow 2: Pelatih Mencatat Hasil Latihan per Materi
```
Pelatih membuka menu Sesi Latihan
  → Pilih sesi hari ini
  → Sistem menampilkan materi latihan yang sudah ditentukan di jadwal
  → Pelatih menandai kehadiran atlet
  → Buka tab "Penilaian Latihan"
  → Tabel tampil: baris = atlet hadir, kolom = materi terjadwal
  → Untuk tiap sel, pelatih pilih status: Belum Bisa / Dalam Proses / Cukup Baik / Mahir
  → Tambahkan skor, repetisi, dan catatan bila perlu
  → (Opsional) Tambahkan materi tambahan di luar jadwal
  → Simpan
  → Sistem memperbarui penguasaan materi dan progres level tiap atlet
  → Atlet yang sudah menguasai seluruh materi wajib level-nya ditandai "siap naik level"
```

### Flow 3: Calon Member Mendaftar dari Landing Page
```
Pengunjung membuka website klub
  → Melihat hero, profil pelatih, jadwal latihan, testimoni, galeri, dan program latihan
  → Klik "Daftar Sekarang"
  → Isi form pendaftaran online
  → Submit → status "Menunggu Konfirmasi", menerima nomor pendaftaran
  → Admin menerima notifikasi dan melakukan verifikasi
  → Admin menyetujui, menetapkan level awal, dan mencatat biaya pendaftaran
  → Sistem membuat akun login untuk atlet dan orang tua
  → Kredensial dikirim melalui email atau WhatsApp
```

### Flow 4: Orang Tua Memantau Progres Anak
```
Orang tua login
  → Pilih profil anak
  → Lihat riwayat kehadiran dan catatan waktu
  → Lihat grafik perkembangan waktu tempuh
  → Lihat progres kurikulum: materi yang sudah dikuasai dan yang sedang dipelajari
  → Baca coaching notes dari pelatih
  → Cek status iuran bulan berjalan
```

---

## 10. Halaman / Modul Aplikasi

### 10.1 Area Publik (Tanpa Login)

| Halaman | Isi |
|---------|-----|
| Beranda (Landing Page) | Hero, statistik klub, cuplikan pelatih, jadwal, testimoni, galeri, CTA |
| Tentang Kami | Sejarah klub, visi misi, prestasi |
| Pelatih | Daftar lengkap profil pelatih |
| Jadwal Latihan | Jadwal rutin yang ditandai publik |
| Program & Level | Penjelasan kurikulum dan jenjang level |
| Galeri | Foto dan video kegiatan |
| Leaderboard Publik | Papan peringkat (opsional, dapat dinonaktifkan) |
| Kontak | Alamat, peta, media sosial, formulir kontak |
| Pendaftaran | Form pendaftaran calon member |

### 10.2 Area Terproteksi (Perlu Login)

| Halaman | Akses |
|---------|-------|
| Dashboard | Semua peran (konten berbeda per peran) |
| Timing Panel | Admin, Pelatih |
| Manajemen Atlet | Admin, Pelatih (lihat) |
| Profil Atlet (detail) | Admin, Pelatih, Atlet (sendiri), Orang Tua (anaknya) |
| Master Trick & Materi Latihan | Admin, Pelatih |
| Paket Latihan | Admin, Pelatih |
| Sesi Latihan & Penjadwalan | Admin, Pelatih |
| Penilaian Latihan | Pelatih, Admin |
| Coaching Notes | Pelatih, Admin, Atlet (lihat), Orang Tua (lihat) |
| Leaderboard Internal | Semua |
| Manajemen Pembayaran | Admin |
| Laporan Keuangan | Admin |
| Manajemen Konten Landing Page | Admin |
| Pengaturan Perangkat ESP32 | Admin |
| Pengaturan Akun | Semua |

---

## 11. Batasan & Asumsi

- ESP32 Start memerlukan catu daya yang memadai karena berjalan dalam mode dual AP+STA yang lebih boros daya; disarankan menggunakan power bank atau adaptor
- Jarak antara gate start dan finish tidak melebihi jangkauan efektif Access Point ESP32 (sekitar 100 meter dengan garis pandang bebas); bila lebih jauh, pertimbangkan antena eksternal atau protokol ESP-NOW
- WiFi venue tersedia untuk ESP32 Start mengirim data ke server; bila terputus, data tetap tersimpan di buffer lokal
- Firmware ESP32 dikembangkan terpisah dari aplikasi web
- Lintasan bersifat lurus dengan satu pasang gate (start dan finish)
- Pembayaran pada versi pertama bersifat manual tanpa payment gateway
- Aplikasi di-deploy secara lokal di jaringan LAN atau pada VPS sederhana
- Penilaian materi bersifat subjektif berdasarkan pengamatan pelatih; sistem hanya menyediakan struktur pencatatan, bukan penilaian otomatis
- Tidak ada fitur live streaming video pada versi pertama

---

## 12. Scope: Versi 1.0 vs Versi Berikutnya

### Versi 1.0 (MVP)
- Landing page publik lengkap (hero, pelatih, jadwal, testimoni, galeri, prestasi, kontak, CTA)
- Manajemen konten landing page dari dashboard admin
- Manajemen member, atlet, dan akun pengguna
- Pendaftaran calon member secara online
- Master data trick dan materi latihan berjenjang dengan lima kategori (Teknik; Trik; Fisik; Pemanasan, Pendinginan & Pemulihan; Tambahan/Pengayaan)
- Paket latihan siap pakai
- Manajemen sesi latihan dengan penentuan materi, dan absensi
- Pencatatan hasil latihan per materi per atlet oleh pelatih
- Pelacakan penguasaan materi dan progres level
- Timing otomatis melalui ESP32 dengan arsitektur AP dan STA
- Coaching notes
- Grafik progres atlet (waktu tempuh dan kurikulum)
- Leaderboard internal dan publik
- Pembayaran manual untuk iuran dan pendaftaran
- Dashboard yang berbeda per peran

### Versi 2.0 (Roadmap)
- Integrasi payment gateway (QRIS atau Midtrans)
- Notifikasi otomatis melalui WhatsApp Business API
- Multi-lintasan dengan lebih dari satu pasang gate
- Mode sirkuit dengan pencatatan lap time per putaran
- Migrasi komunikasi antar-ESP32 ke ESP-NOW untuk jangkauan dan latensi lebih baik
- Aplikasi mobile (React Native)
- Modul manajemen kompetisi dan pendaftaran lomba
- Video rekaman per run yang tersinkronisasi dengan timestamp
- Sertifikat digital kelulusan level untuk atlet
- Blog dan artikel pada landing page untuk keperluan SEO

---

## 13. Metrik Keberhasilan

| Metrik | Target |
|--------|--------|
| Akurasi timing dibanding pengukuran referensi | Selisih di bawah 50ms |
| Waktu input data per percobaan | Di bawah 3 detik (otomatis) |
| Adopsi penggunaan oleh pelatih | Minimal 80% sesi latihan dicatat melalui aplikasi dalam 1 bulan |
| Kelengkapan penilaian materi | Minimal 90% sesi memiliki penilaian materi yang terisi |
| Konversi landing page | Minimal 10 pendaftaran calon member per bulan melalui website |
| Kepuasan orang tua | Dapat mengakses progres anak kapan saja tanpa perlu bertanya ke pelatih |
| Keterlambatan iuran | Penurunan 50% berkat pengingat digital |
| Kejelasan kurikulum | Setiap atlet mengetahui materi apa yang sedang dan akan dipelajari |

---

*Dokumen ini bersifat living document dan akan diperbarui seiring berjalannya diskusi teknis serta masukan dari tim.*
