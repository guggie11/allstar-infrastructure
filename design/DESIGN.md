# Desain Allstar: acuan yang berlaku

**Versi desain:** v4
**Diterima:** 18 Desember 2026, dari pemilik (nama file asli: *Allstar Akademi Inline Skate v2.html*)
**Sumber:** [`versions/v4/Allstar-Design-v4.html`](versions/v4/Allstar-Design-v4.html). File ini disimpan apa adanya dan bisa dibuka langsung di browser.
**Tangkapan layar:** [`versions/v4/screens/`](versions/v4/screens/)
**Riwayat:** [`CHANGELOG.md`](CHANGELOG.md)

Dokumen ini adalah catatan hasil membaca desain. Kalau isinya berbeda dengan file sumber, **file sumber yang berlaku**. Kalau desain berbeda dengan [PRD](../prd/PRD.md), perbedaannya dicatat di bagian **Selisih dengan PRD & aplikasi**. Pemilik yang memutuskan mana yang diikuti.

---

## 1. Isi file (17 papan)

Nomor mengikuti urutan di file v4. Nama berkas tangkapan layar memakai nomor ini.

| # | Papan | Ukuran | Gaya | Peran |
|---|---|---|---|---|
| 01 | Landing page | 1440 × 4880 | Publik (brand) | Pengunjung |
| 02 | Coming soon | 1440 × 900 | Publik (brand) | Pengunjung |
| 03 | Beranda atlet | 1440 × 980 | Aplikasi | Atlet |
| 04 | Dashboard coach | 1440 × 1200 | Aplikasi | Pelatih / Head Coach |
| 05 | Dashboard manajemen | 1440 × 1360 | Aplikasi | Owner / pengurus |
| 06 | Manajemen aset | 1440 × 1340 | Aplikasi | Owner / pengurus |
| 07 | Kurikulum | 1440 × 1200 | Aplikasi | Head Coach |
| 08 | **Masuk** (baru) | 1440 × 900 | Aplikasi | Semua pengguna |
| 09 | **Daftar** (baru) | 1440 × 1000 | Aplikasi | Calon anggota / orang tua |
| 10 | Komponen: panel kurikulum | 1100 × 1100 | Aplikasi | Komponen, dipakai di 07 |
| 11 | **Kebijakan privasi** (baru) | 1440 × 8000 | Publik (brand) | Pengunjung |
| 12 | **Ketentuan layanan** (baru) | 1440 × 8000 | Publik (brand) | Pengunjung |
| 13 | Manajemen kelas (Kelola pelatihan) | 1440 × 1940 | Aplikasi | Owner / pengurus |
| 14 | Manajemen coach | 1440 × 1340 | Aplikasi | Owner / pengurus |
| 15 | Master data | 1440 × 1240 | Aplikasi | Owner / pengurus |
| 16 | Pelatihan studio | 1440 × 1000 | Aplikasi | Head Coach |
| 17 | **Kelola iuran** (baru) | 1440 × 1560 | Aplikasi | Owner / pengurus |

Dibanding v3: lima papan baru (08, 09, 11, 12, 17). Dari 12 papan lama, teksnya hanya berubah di Landing page, Beranda atlet, dan Manajemen kelas (rinciannya di §4). Perubahan visual tanpa perubahan teks tidak dibandingkan piksel per piksel; bandingkan tangkapan layar v3 dan v4 bila perlu.

Semua papan dibuat untuk desktop 1440 px. **Tidak ada papan untuk HP atau iPad.** Tampilan responsif mengikuti pola yang sudah berjalan di aplikasi: sidebar jadi laci di bawah 1024 px, dan target sentuh 40 px.

## 2. Dua sistem gaya

### 2a. Publik: landing, coming soon, kebijakan privasi, ketentuan layanan

Sama dengan `brand.css` yang sudah dipakai di landing, login, dan coming soon. Di v4, halaman **Masuk** dan **Daftar** pindah ke gaya aplikasi (§2b); login yang sekarang tayang masih bergaya publik.

| Token | Nilai |
|---|---|
| `--paper` / `--paper-200` | `#ebe8e2` / `#dedad3` |
| `--ink` | `#0e0e0e` |
| `--grey-700` / `--grey-500` / `--rule` | `#55524c` / `#86827a` / `#c9c4bb` |
| `--allstar-red` / `--red-dark` | `#d4221a` / `#a3141a` |
| Font | **Anton** (display, huruf besar), **Archivo** (teks), Mrs Saint Delafield (script) |
| Skala teks | display-xl 128/0.88, display 72/0.9, title 32/1 (Anton); heading 800 16/20, body 400 15/24 (Archivo) |
| Spasi | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 96 |
| Sudut | 0 (tegas) dan pill 999 px |

### 2b. Aplikasi: papan 03–10 dan 13–17 (Archie v4)

| Peran warna | Nilai |
|---|---|
| Utama (tombol, aktif, penanda) | `#d8452a`, hover `#c0402a`, latar lembut `#fdece8` |
| Teks utama / teks meta | `#1b1c1e` / `#6c6e70`, sekunder `#4a4c4e` |
| Latar kanvas / kartu / garis | `#e9eaea` · `#f4f4f4` · putih; garis `#dcdddd` / `#e2e3e3` |
| Status **baik / aktif / hadir** | teks `#1f7d52` di atas `#e8f4ed` |
| Status **perlu cek / perawatan / izin** | teks `#96731a` di atas krem |
| Status **terlambat / rusak / menunggu** | teks `#c0402a` di atas `#fdece8` |
| Aksen data (grafik, progres) | biru abu `#7ba7c9`, hitam `#1b1c1e`, merah utama |
| Font | **Geist** (teks), **Geist Mono** (label kecil berhuruf besar, angka tabel, tanggal) |
| Sudut | kartu 14–20 px, kontrol 12 px, chip 999 px |

Pola yang berulang:
- **Label atas halaman**: Geist Mono kecil berhuruf besar (mis. `KATEGORI → SUBKATEGORI → MATERI`), di atasnya judul besar Geist semibold.
- **Kartu KPI** sebaris di atas halaman: label, angka besar, delta hijau/merah, catatan mono.
- **Kontrol segmen** (Semua / Umum / Speed / Slalom): pill dengan item aktif hitam.
- **Badge status**: teks mono kecil berhuruf besar di atas latar lembut (HADIR, IZIN, BELUM, TERSEDIA, DIPINJAM, MENUNGGU REVIEW).
- **Tabel**: kepala kolom mono kecil, baris tinggi sekitar 52 px, inisial atlet dalam lingkaran abu.
- **Panel detail kanan**: daftar di kiri, detail item terpilih di kanan (Kurikulum, Aset, Coach).
- **Sidebar**: logo + nama panel (`PANEL COACH` / `MANAJEMEN` / `ATLET`), **tombol aksi utama merah** di paling atas, menu dengan angka badge di kanan, kartu info di bawah, lalu kartu pengguna.

## 3. Navigasi per peran (dari sidebar)

- **Akademi atlet** (03): Beranda, Jadwal latihan, Progres, Kelas saya, Lomba, Pembayaran, Pesan, Profil; kartu *Pelatih kamu* di bawah. Tombol utama: *Booking Sesi Latihan*.
- **Panel coach** (04, 07, 16): Beranda, Pelatihan studio, Jadwal & sesi, Atlet, Absensi, Kurikulum, Penilaian, Timing panel, Lomba, Leaderboard, Pesan, Laporan. Tombol utama: *Buat Sesi Latihan*.
- **Manajemen** (05, 06, 13–15, 17): Ringkasan, Keuangan, Anggota, Kelas & jadwal, Coach, Aset, Kurikulum, Master data, Pendaftaran, Lomba & event, Laporan. Tombol utama sesuai halaman (*Unduh laporan*, *Tambah aset*, *Tambah coach*, *Kelola data master*).

Susunan menu sedikit berbeda antarpapan. Itu wajar untuk desain dan perlu dikunci saat implementasi.

## 4. Ringkasan per layar

- **01 Landing**: (v4: footer menambah tautan *Kebijakan privasi* dan *Ketentuan layanan*.) Hero foto hitam-putih dengan judul Anton "ALLSTAR AKADEMI INLINE SKATE TERBAIK" (kata terakhir merah), dua CTA (*Daftar sekarang*, *Lihat program*), angka statistik, baris logo mitra, lalu "Melatih nyali lewat setiap luncuran", Progres murid, Program, Pelatih, Jadwal, Testimoni, dan Kontak.
- **02 Coming soon**: hitung mundur hari/jam/menit/detik, form email *Kabari saya*, tautan Instagram.
- **03 Beranda atlet**: sapaan, komposisi latihan (Speed / Slalom / Teknik dasar / Istirahat), KPI (Sesi bulan ini, Lomba diikuti, Kehadiran), kartu atlet + poin, Jam latihan per hari, kartu **Kurikulum dicapai** (v4, menggantikan timer *Latihan hari ini*: materi dikuasai per level, misalnya 20/29, dipecah per kategori Teknik/Trik/Fisik/Pemanasan & pemulihan/Tambahan dengan status Tuntas/Berjalan), *Menuju Level 5* (persen per aspek + tanggal uji level), *Tugas latihan* (checklist), Perlengkapan/Pembayaran/Sertifikat level/Data kesehatan (akordeon), jadwal kalender bulanan.
- **04 Dashboard coach**: KPI (Atlet aktif, Kehadiran minggu ini, Sesi minggu ini, Siap uji level); kartu *Sesi hari ini* (Mulai absensi, Kirim pengingat, Rencana latihan); kartu Kelas (Swift, Canopus, Sirius) dengan kehadiran; *Absensi malam ini* dengan status per atlet; Jadwal minggu ini; Perlu perhatian; Uji level.
- **05 Dashboard manajemen**: KPI (Pendapatan, Atlet aktif, Retensi, Daftar trial); grafik pendapatan bulanan; Atlet per kelas (donat); funnel Pendaftaran baru; Pembayaran (lunas, jatuh tempo, terlambat); Kapasitas lokasi; Kinerja coach; Agenda.
- **06 Aset**: KPI (Total, Tersedia, Dipinjam, Perawatan/rusak, Nilai aset); tabel dengan kode SK/PL/SC/AL/EV, lokasi/pemegang, kondisi, dan status; detail item dengan foto, riwayat, dan tombol *Tandai sudah kembali*; Jadwal perawatan; Stok menipis; Ekspor CSV; Pindai QR.
- **07 Kurikulum**: filter disiplin (Semua/Umum/Speed/Slalom), level (Semua/Pemula/Menengah/Mahir), dan status (Semua/Perlu review/Belum aktif). Di kiri ada **pohon** Kategori → Subkategori → Materi dengan jumlah materi, titik status (aktif/menunggu/draft), dan ★ wajib. Di kanan ada **kartu materi**: kotak *Persetujuan Head Coach* (catatan wajib bila dikembalikan, *Setujui & aktifkan* / *Kembalikan ke pengaju*), Level/Disiplin/Cara ukur/Wajib naik level, Tujuan, Langkah, Kesalahan umum → aba-aba, rubrik 4 tingkat berwarna, Risiko & pelindung, Alat, Durasi·repetisi, Video referensi, dan rantai Prasyarat → materi ini → materi yang dibuka.
- **08 Masuk** (baru): panel foto gelap di kiri (*Latihan terukur, progres terlihat.* dan chip jadwal), kartu di kanan dengan tab Masuk/Daftar, isian **Email atau nomor WhatsApp**, kata sandi dengan *Lihat*, *Ingat saya di perangkat ini*, tombol merah *Masuk*, *Masuk dengan Google*, dan tautan *Daftar sekarang*.
- **09 Daftar** (baru): pilihan *Saya orang tua, ingin mendaftarkan anak* (satu akun untuk semua anak) atau *Saya mendaftar untuk diri sendiri* (dewasa 18+). Level tidak dipilih; coach menentukannya setelah sesi coba. Isian tersimpan otomatis sebagai draft.
- **10 Panel kurikulum**: komponen 07 tanpa bingkai halaman.
- **11 Kebijakan privasi** dan **12 Ketentuan layanan** (baru): satu pola halaman. Header hitam (logo, Beranda/Program/Jadwal, tombol *Masuk*), tab dua dokumen, judul Anton 104 px, metadata (Versi, Tanggal berlaku, Penyelenggara, Alamat halaman), kotak **DRAFT** merah, daftar isi lengket di kiri, ringkasan **INTINYA** (4 kartu hitam), lalu bagian bernomor merah. Isi berstatus *1.0 (Draft untuk ditinjau)*; isian bertanda kuning (nama legal, alamat, tanggal) masih kosong. Alamat: `/privacy-policy` dan `/terms-of-service`.
- **13 Kelola pelatihan** (v4: kartu level menampilkan tingkat sebagai badge dan rincian atlet, sesi, harga, coach, program, kategori, dan syarat lulus sebagai baris berlabel): KPI (Total atlet, Kapasitas terisi, Siap naik level, Program aktif, Hampir penuh). *Jenjang leveling* **L1 Swift → L2 Canopus 1 → L3 Canopus 2 → L4 Canopus 3 → L5 Sirius**, dikelompokkan Beginner/Elite/Pro, dengan syarat naik level (kehadiran %, materi wajib Mahir 100%, masa minimal, lulus uji). Ada juga program per level dan *Kelola master data* (Level, Program, Kategori, Tempat, Kurikulum).
- **14 Manajemen coach**: KPI (Coach aktif, Jam melatih/minggu, Rasio atlet:coach, Level tanpa coach, Sertifikat segera habis); profil, level yang dipegang (satu level satu coach utama), keahlian disiplin, program, beban jadwal mingguan, sertifikasi dengan masa berlaku, kinerja 3 bulan; **Tampilkan di landing page** dan urutan tampil.
- **15 Master data**: tab **1. Kurikulum** (5 kategori · 28 subkategori), **2. Program**, **3. Level** (3 tingkat · 5 kelompok), **4. Kategori**. Tabel Kategori/Subkategori berisi Cara ukur ("Ikuti kategori"), Wajib naik level, sakelar Status, dan aksi ↑ ↓ ubah hapus. Aturan: *data yang masih dipakai tidak bisa dihapus, hanya dinonaktifkan*.
- **16 Pelatihan studio**: wizard 3 langkah (Kategori, level & program → Sesi & kurikulum → Review & simpan). Ada daftar 8 sesi per bulan, susunan materi per sesi dengan durasi (160/240 mnt), coach bertugas, **Pustaka kurikulum** (hanya materi aktif yang sesuai disiplin dan level), *Simpan draft*, dan *Review rencana*.

- **17 Kelola iuran** (baru): pilih bulan, *Ekspor PDF / Excel*; kartu *Terkumpul* (nominal, % target, jatuh tempo), Sudah bayar / Belum bayar / Dispensasi / Tunggakan bulan lalu; grafik tingkat pelunasan per bulan; lunas per level; tabel status atlet dengan tombol *Belum / Lunas / Dispensasi* dan pengingat; panel detail atlet (riwayat pembayaran, tempat bukti transfer). Aturan: jatuh tempo tanggal 10, transfer bank, ditandai lunas manual oleh admin.

## 5. Selisih dengan PRD & aplikasi (perlu keputusan pemilik)

1. **Model level dan disiplin.**
   - PRD v1.3 F-13b menetapkan disiplin *Speed, Slalom* dan level *Pemula/Menengah/Mahir*. Papan 07 memakai filter itu.
   - Papan 09–11 memakai **level kelas L1–L5** (Swift, Canopus 1–3, Sirius) dalam kelompok **Beginner/Elite/Pro**, ditambah master **Kategori** (Beginner, Classic Slalom, Speed Slalom, Battle Slide) dan **Program** (Reguler Weekday, Reguler Weekend, Privat, Street Rolling, Fun Holiday).
   - Keputusan ini harus ada sebelum fase **A2 (Disiplin & Level)**.
2. **Letak pengelolaan kategori kurikulum.**
   - A1 (sudah live) mengelolanya di *Kurikulum → Kategori* dalam bentuk kartu.
   - Desain menaruhnya di **Master data → 1. Kurikulum** dalam bentuk tabel dengan sakelar status dan aksi sebaris. Halaman *Kurikulum* di desain dipakai untuk materi (pohon dan kartu materi, fase A3–A5).
3. **Modul baru yang belum ada di PRD:**
   - Manajemen aset (pinjam, perawatan, stok, QR)
   - Manajemen kelas & program (kapasitas, syarat naik level per level)
   - Manajemen coach (sertifikasi, beban jadwal, tampil di landing)
   - Pelatihan studio (rencana latihan bulanan)
   - Lomba & event
   - Pesan
   - Keuangan dengan funnel pendaftaran
4. **Sidebar per peran** dengan tombol aksi utama merah dan label panel. Aplikasi sekarang masih memakai sidebar template: satu menu untuk semua peran, tanpa tombol aksi utama.
5. **Baru di v4:**
   - **Masuk** menerima *email atau nomor WhatsApp*; aplikasi dan PRD baru mendukung email.
   - **Daftar** mengikuti alur pendaftaran orang tua (satu akun untuk semua anak). PRD F-10 masih berupa formulir per anak tanpa akun.
   - **Kebijakan privasi** dan **Ketentuan layanan** memakai alamat **privacy@** dan **support@allstarinlineskate.com**, yang belum ada. Nama legal penyelenggara, alamat resmi, dan tanggal berlaku masih kosong. Isi dokumen menyebut fitur AI, pembayaran, dan akses anak yang belum dibangun, dengan kata *apabila tersedia*.
   - **Kelola iuran** sesuai PRD F-28 (Belum Bayar / Sudah Bayar / Dispensasi), ditambah target, tunggakan, dan ekspor.
6. **Data contoh di desain:** lokasi *Lucky Square Lt. 5* dan *Parkir P2 Trans Studio Mall*; kelas Swift/Canopus/Sirius; 48 atlet. Nama orang berupa placeholder (`[Nama Coach]`) dan tidak boleh dipakai sebagai data asli.

## 6. Cara memakai desain saat implementasi

- Ukur warna dan jarak dari file sumber atau dengan `getComputedStyle`, jangan dari tangkapan layar.
- Komponen baru di area aplikasi mengikuti §2b. Halaman publik mengikuti §2a.
- Setiap layar yang diimplementasikan diverifikasi dengan screenshot di 1440, 820 (iPad), dan 390 (HP).
