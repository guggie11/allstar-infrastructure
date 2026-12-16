# Rencana Fase — Allstar Inline Skate Management System

Turunan dari [`PRD.md`](PRD.md) (v1.4, 17 Des 2026).
Status: **Draft untuk disetujui pemilik.** Urutan fase mengikuti ketergantungan data:
sebuah fase hanya memakai tabel yang sudah dibuat fase sebelumnya.

## Titik awal (sudah ada per 14 Des 2026)

Aplikasi dibangun dari template Appbase v1.4.2 (FastAPI + PostgreSQL + React). Yang sudah jalan:

- Login, logout dengan konfirmasi, lupa/reset password, undangan akun oleh admin, pendaftaran mandiri **ditutup**.
- Role & permission (RBAC), menu per permission, manajemen user, kategori, notifikasi, audit log, pengaturan.
- Landing page statis dengan isi **contoh** (`allstar-frontend/src/pages/landing/content.ts`).
- Dashboard atlet statis dengan data **contoh** (`allstar-frontend/src/pages/dashboard/athleteData.ts`), responsif HP/iPad.
- Produksi HTTPS: `allstarinlineskate.com` = Coming Soon (hitung mundur ke 1 Jan 2027), aplikasi di `dev.allstarinlineskate.com` (Basic Auth).

Belum ada sama sekali: data atlet, kurikulum, sesi, penilaian, timing, pembayaran, CMS landing.

## Fokus saat ini: Pelatihan (disetujui 17 Des 2026)

| Fase | Isi | PRD |
|---|---|---|
| **P1** | Master data pelatihan: tab Kurikulum (kategori A1 dipindah), Program + slot jadwal, Level (tingkat & level kelas), Disiplin, Tempat | F-31, F-13b |
| **P2** | Kelola pelatihan: tangga level, program & jadwal per level, syarat naik level | F-32 |
| **P3** | Katalog materi (inti A3): materi dengan subkategori, tingkat, disiplin, durasi, wajib, aktif | F-13 |
| **P4** | Pelatihan studio: wizard 3 langkah, sesi otomatis dari slot, susun materi, coach bertugas, draft → terbit | F-33 |

Fase A2 (disiplin & level) digantikan P1. A4–A5 (prasyarat, persetujuan) menyusul setelah P4.

## Kurikulum (domain Coach)

Disetujui pemilik 16 Des 2026. Tiap fase: test → reviewer independen → PR → deploy ke `dev` → dicoba pemilik → fase berikutnya.

| Fase | Isi | PRD |
|---|---|---|
| **A1** | Kategori & subkategori: data awal 5 kategori / 28 subkategori, kelola dari aplikasi (maks. 2 tingkat, nonaktifkan bila sudah dipakai), menu Kurikulum, hak akses, peran Head Coach & Pelatih | F-13a |
| **A2** | Disiplin (Speed, Slalom) & level (Pemula, Menengah, Mahir), kelola dari aplikasi | F-13b |
| **A3** | Katalog & kartu materi lengkap + cara ukur (bawaan dari subkategori, dapat diubah per materi); cari & filter, nyaman di iPad | F-13 |
| **A4** | Prasyarat ganda tanpa siklus + peta kurikulum per level & disiplin | F-13c |
| **A5** | Draft & persetujuan Head Coach, notifikasi | F-13d |

Di luar fase A (menyusul): unggah video, paket & program latihan (F-15), penguasaan & naik level (butuh sesi dan penilaian).

## Ringkasan fase

| Fase | Nama | Fitur PRD | Bergantung pada |
|---|---|---|---|
| 0 | Fondasi peran & keamanan | F-12 (sebagian), NFR keamanan | — |
| 1 | Atlet, orang tua & akun | F-11, F-12 | 0 |
| 2 | Kurikulum: level, materi, paket | F-13, F-14, F-15 | 0 |
| 3 | Sesi latihan & absensi | F-16, F-17 | 1, 2 |
| 4 | Penilaian, penguasaan & coaching notes | F-18, F-19, F-20, F-24 | 3 |
| 5 | Dashboard per peran (data asli) | F-25, F-26 (bagian kurikulum & kehadiran) | 4 |
| 6 | Pendaftaran online & pembayaran | F-10, F-28, F-29, F-30 | 1 |
| 7 | Landing page berbasis konten (CMS) | F-01 s.d. F-09 | 1, 2, 3 |
| 8 | Timing otomatis ESP32 | F-21, F-22, F-23 | 3; firmware ESP32 (di luar repo ini) |
| 9 | Leaderboard & analitik waktu | F-27, F-25/F-26 (bagian waktu tempuh) | 8 |
| R | Rilis & peluncuran | NFR SEO, responsif, ketersediaan | sesuai target peluncuran |

Fase 6 dan 7 tidak bergantung pada fase 3–5, jadi bisa dikerjakan lebih awal bila peluncuran membutuhkannya.
Fase 8 bisa dimulai paralel (sisi server) begitu fase 3 selesai, tetapi uji nyata butuh perangkat ESP32.

---

## Fase 0 — Fondasi peran & keamanan

**Tujuan:** setiap orang masuk dengan peran yang benar dan hanya melihat yang boleh dilihatnya.

- Peran sesuai PRD §3: **Admin/Pengurus, Pelatih, Atlet, Orang Tua** (Calon Member dan Pengunjung Publik tidak punya akun).
- Permission per modul baru (dibuat bertahap per fase) dan menu per peran.
- Tutup celah akun nonaktif masih bisa login (issue [backend #4](https://github.com/guggie11/allstar-backend/issues/4)).
- Kerangka "dashboard berbeda per peran" (isi diisi di fase 5).
- Pengiriman email produksi (SMTP) untuk undangan dan reset password — saat ini belum dikonfigurasi.

**Selesai bila:** keempat peran bisa login di `dev` dengan menu berbeda; akun nonaktif ditolak (password & SSO); email undangan sampai.

## Fase 1 — Atlet, orang tua & akun

**Tujuan:** klub punya data atlet yang rapi dan orang tua terhubung ke anaknya.

- Tabel `members`: nama, foto, tanggal lahir, jenis kelamin, kategori usia (dihitung), nomor anggota, status aktif/nonaktif/alumni, tanggal bergabung.
- Relasi orang tua ↔ atlet (satu orang tua bisa punya beberapa anak; satu anak bisa punya dua wali).
- Atlet dan orang tua punya akun login yang terhubung ke profil (`linked_member_id`).
- Halaman Manajemen Atlet (admin kelola, pelatih lihat) dan Profil Atlet (atlet: dirinya; orang tua: anaknya).
- Admin: buat akun, reset password.

**Selesai bila:** admin membuat atlet + akun orang tua, orang tua login dan hanya melihat anaknya.

## Fase 2 — Kurikulum: level, materi, paket

**Tujuan:** materi latihan terstandar dan berjenjang.

- `material_levels` (Pemula/Menengah/Mahir, bisa diperluas ke Level 1–5).
- Kategori & subkategori kurikulum sesuai PRD F-13a (Teknik; Trik; Fisik; Pemanasan, Pendinginan & Pemulihan; Tambahan/Pengayaan) dan daftar disiplin.
- `training_materials`: subkategori, disiplin, level, cara ukur, deskripsi, instruksi langkah, media (foto/tautan video), kriteria keberhasilan, estimasi durasi, prasyarat, penanda **wajib** untuk naik level.
- `training_packages` + urutan item.
- Level kurikulum saat ini di profil atlet.
- Unggah media (foto) ke penyimpanan lokal server.

**Selesai bila:** admin/pelatih menyusun katalog per level dan paket "Pemula Minggu 1", lengkap dengan prasyarat.

## Fase 3 — Sesi latihan & absensi

**Tujuan:** setiap sesi punya jadwal, peserta, dan materi yang jelas.

- `training_sessions`: tanggal, jam, lokasi, kelompok/level, pelatih, catatan, tampil publik ya/tidak.
- Jadwal berulang mingguan.
- Materi sesi **wajib** dipilih dari katalog atau paket (`session_materials`).
- Peserta dan absensi Hadir/Izin/Sakit/Alpa; riwayat per atlet dan per periode.
- Tampilan kalender/agenda yang nyaman di tablet.

**Selesai bila:** pelatih membuat sesi mingguan dengan paket materi dan mengisi absensi dari iPad.

## Fase 4 — Penilaian, penguasaan & coaching notes

**Tujuan:** perkembangan teknik terukur per materi.

- Lembar penilaian: baris = atlet hadir, kolom = materi sesi; status Belum Bisa / Dalam Proses / Cukup Baik / Mahir, skor, repetisi/durasi, catatan. Isi massal lalu sesuaikan per atlet. Target: satu sesi terisi < 5 menit di tablet.
- Materi tambahan saat sesi, ditandai berbeda.
- Penguasaan materi otomatis saat "Mahir"; persentase per level; notifikasi **siap naik level** (keputusan tetap di pelatih/admin).
- Coaching notes per atlet per sesi: kategori teknis/fisik/mental/umum, privat atau terlihat atlet & orang tua.

**Selesai bila:** penilaian satu sesi tersimpan, penguasaan dan "siap naik level" muncul di profil atlet.

## Fase 5 — Dashboard per peran (data asli)

**Tujuan:** mengganti dashboard contoh dengan data nyata.

- **Atlet/Orang tua:** kehadiran, jadwal minggu ini, progres kurikulum per level & kategori, coaching notes, status iuran (setelah fase 6).
- **Pelatih:** ringkasan atlet binaan, yang progresnya baik vs stagnan, perbandingan dalam kelompok, rekap materi tersulit.
- **Admin:** ringkasan klub (atlet aktif, sesi minggu ini, pendaftar baru, tunggakan).
- Grafik (Recharts). Penanda "DATA CONTOH" dihapus.

**Selesai bila:** tidak ada lagi angka contoh di dashboard; tiap peran melihat datanya sendiri.

## Fase 6 — Pendaftaran online & pembayaran

**Tujuan:** calon member mendaftar tanpa akun; iuran tercatat digital.

- Form pendaftaran publik (tanpa login) dengan nomor pendaftaran dan pelacakan status Pending → Diverifikasi → Aktif; perlindungan spam (rate limit, honeypot).
- Admin menyetujui/menolak, menetapkan level awal, mencatat biaya pendaftaran; sistem membuat akun atlet & orang tua dan mengirim kredensial.
- Iuran bulanan: tarif, status Belum Bayar / Sudah Bayar / Dispensasi, unggah bukti transfer, pengingat, riwayat.
- Laporan pemasukan bulanan/tahunan, ekspor PDF & Excel.

> Pendaftaran mandiri yang ditutup tetap ditutup: form ini membuat **permohonan**, bukan akun. Akun hanya dibuat saat admin menyetujui.

**Selesai bila:** satu pendaftar dari form publik disetujui sampai punya akun dan tagihan pertama.

## Fase 7 — Landing page berbasis konten (CMS)

**Tujuan:** pengurus mengubah isi website tanpa menyentuh kode.

- `site_content` per seksi (aktif/nonaktif), profil pelatih publik (urutan, tampil/sembunyi), testimoni (persetujuan), galeri foto/video, prestasi, kontak + peta + form kontak, info biaya (opsional).
- Jadwal publik ditarik dari sesi bertanda publik (fase 3); program & level dari kurikulum (fase 2).
- Halaman publik PRD §10.1: Tentang, Pelatih, Jadwal, Program & Level, Galeri, Kontak, Pendaftaran.
- SEO & pratinjau berbagi (meta, Open Graph, sitemap).

**Selesai bila:** semua isi `// CONTOH` di landing hilang dan dikelola dari dashboard admin.

## Fase 8 — Timing otomatis ESP32

**Tujuan:** waktu tempuh tercatat otomatis dan akurat.

- Registrasi perangkat (`esp32_devices`), status online, sinyal, baterai, offset latensi, SSID AP.
- Endpoint hasil dari ESP32 Start (HTTP dulu; MQTT/Mosquitto bila dipilih), otentikasi perangkat, buffer kirim-ulang, anti-duplikat (sequence).
- Perintah ARM ke perangkat, timeout, debounce.
- WebSocket ke browser: timer berjalan dan hasil < 500 ms.
- Timing Panel untuk tablet: pilih sesi & atlet, antrian "Berikutnya", Siapkan Gate, indikator perangkat, koreksi/hapus manual, uji sensor.
- `lap_records`: percobaan ke-n, ms, PB otomatis, kondisi lintasan, tautan ke materi.
- Simulator perangkat untuk pengujian sebelum hardware siap.

**Selesai bila:** dengan simulator, satu lari tercatat dari ARM sampai tampil di panel; lalu diuji dengan perangkat asli di lintasan (akurasi < 50 ms terhadap referensi).

## Fase 9 — Leaderboard & analitik waktu

- Peringkat best time per kategori usia & jenis kelamin; filter minggu/bulan/sepanjang waktu, per materi/jarak.
- Leaderboard internal dan publik (bisa dimatikan).
- Grafik perkembangan waktu tempuh, PB vs rata-rata di dashboard atlet & pelatih.

## Fase R — Rilis & peluncuran

- Rilis `dev` → `main` per tonggak, verifikasi dari clone setelah tag.
- Pada peluncuran: domain utama kembali ke aplikasi, `FRONTEND_URL`/`CORS_ORIGINS` ke domain utama (langkah di README infrastructure).
- Cek NFR: responsif tablet/desktop/HP, SEO landing, cadangan database.

---

## Keputusan yang dibutuhkan dari pemilik

1. **Isi peluncuran 1 Januari 2027.** Fase mana yang harus sudah live saat Coming Soon berakhir?
2. **Jenjang level:** 3 level (Pemula/Menengah/Mahir) atau Level 1–5?
3. **Kategori usia** untuk leaderboard: batas umurnya apa saja?
4. **ESP32:** siapa yang membuat firmware, kapan perangkat siap, dan HTTP atau MQTT?
5. **Pengiriman kredensial & pengingat:** email (perlu akun SMTP) atau WhatsApp manual dulu?
6. **Skor penilaian:** skala 1–5 atau 1–100?

## Peta fitur → fase

| Fitur | Fase | Fitur | Fase | Fitur | Fase |
|---|---|---|---|---|---|
| F-01 | 7 | F-11 | 1 | F-21 | 8 |
| F-02 | 7 | F-12 | 0, 1 | F-22 | 8 |
| F-03 | 7 | F-13 | 2 | F-23 | 8 |
| F-04 | 7 | F-14 | 2 | F-24 | 4 |
| F-05 | 7 | F-15 | 2 | F-25 | 5, 9 |
| F-06 | 7 | F-16 | 3 | F-26 | 5, 9 |
| F-07 | 7 | F-17 | 3 | F-27 | 9 |
| F-08 | 7 | F-18 | 4 | F-28 | 6 |
| F-09 | 7 | F-19 | 4 | F-29 | 6 |
| F-10 | 6 | F-20 | 4 | F-30 | 6 |
