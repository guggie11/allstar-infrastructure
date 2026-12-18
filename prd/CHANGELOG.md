# Riwayat Versi PRD

PRD yang berlaku selalu [`PRD.md`](PRD.md). Setiap versi yang digantikan disimpan apa adanya di [`versions/`](versions/).

**Cara menaikkan versi:**
1. Salin `PRD.md` saat ini ke `versions/PRD_v<versi-lama>.md` (jangan diubah lagi).
2. Ubah `PRD.md`: naikkan **Versi** dan **Tanggal**, tambah blok "Perubahan di v<versi-baru>" di atas.
3. Tambah entri di bawah ini, lalu commit lewat PR ke `dev`.

Penomoran: **minor** (1.1 → 1.2) untuk penambahan/revisi fitur; **mayor** (1.x → 2.0) bila cakupan produk berubah besar.

---

## v1.4 (17 Desember 2026)
- Disiplin diganti menjadi Beginner, Classic Slalom, Speed Slalom, Battle Slide.
- Level dua lapis: tingkat kurikulum (Pemula/Menengah/Mahir) dan level kelas (Swift, Canopus 1–3, Sirius).
- Modul Pelatihan: F-31 Master data pelatihan, F-32 Kelola pelatihan, F-33 Pelatihan studio; struktur data TrainingDisciplines, TrainingTiers, ClassLevels, Venues, Programs, TrainingPlans.
- Kategori kurikulum dikelola di Master data → Kurikulum.
- Iuran program menunggu modul Keuangan.
- Diputuskan pemilik 17 Des 2026 dari desain v3 (`DESIGN.md` §5, kini di repo allstar-design).
- Arsip: [`versions/PRD_v1.3.md`](versions/PRD_v1.3.md).

## v1.3 — 16 Desember 2026
- Kartu materi dirinci (F-13): tujuan, kesalahan umum & aba-aba koreksi, alat, tingkat risiko & pelindung wajib, rubrik per tingkat penguasaan, repetisi.
- F-13b Disiplin & Level: nilai awal Speed, Slalom (tanpa disiplin = Umum); Pemula, Menengah, Mahir.
- F-13c Prasyarat ganda tanpa siklus dan peta kurikulum.
- F-13d Draft & persetujuan Head Coach; peran Head Coach ditambahkan di §3.
- Video berupa tautan dulu; unggah video menyusul.
- Struktur data: `MaterialPrerequisites` menggantikan `prerequisite_material_id`; kolom kartu materi dan status persetujuan.
- Arsip: [`versions/PRD_v1.2.md`](versions/PRD_v1.2.md).

## v1.2 — 15 Desember 2026
- Kategori kurikulum menjadi lima: **Teknik; Trik; Fisik; Pemanasan, Pendinginan & Pemulihan; Tambahan/Pengayaan**, masing-masing dengan subkategori (F-13a baru).
  - *Teknik* menggabungkan usulan Dasar & Keselamatan, Teknik, Mental, serta Taktik & Lomba (keputusan pemilik).
- Atribut materi baru: disiplin, cara ukur, wajib untuk naik level, tujuan latihan (`objective`).
- Diperjelas: materi Trik wajib hanya bagi atlet di disiplin yang sama; kategori catatan pelatih (F-24) terpisah dari kategori kurikulum; kategori maksimal 2 tingkat.
- Lingkup MVP (§12) disesuaikan dengan lima kategori.
- Struktur data: `MaterialCategories`, `Disciplines`, `MaterialDisciplines`; `TrainingMaterials.category` menjadi `category_id`, ditambah `measurement_type` dan `is_required`.
- Arsip: [`versions/PRD_v1.1.md`](versions/PRD_v1.1.md).

## v1.1 — 30 November 2026
- Versi dari pemilik: landing page publik, arsitektur ESP32 AP+STA, master data trick & materi, pencatatan hasil latihan per materi.
- Arsip: [`versions/PRD_v1.1.md`](versions/PRD_v1.1.md).
