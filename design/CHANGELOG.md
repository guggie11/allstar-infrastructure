# Riwayat Versi Desain

Desain yang berlaku selalu dirangkum di [`DESIGN.md`](DESIGN.md). Setiap versi disimpan **apa adanya** di `versions/v<N>/`, bersama tangkapan layarnya.

**Cara menambah versi:**
1. Buat `versions/v<N+1>/`. Salin file dari pemilik tanpa diubah ke `versions/v<N+1>/Allstar-Design-v<N+1>.html`.
2. Ambil tangkapan layar setiap papan, simpan ke `versions/v<N+1>/screens/` (WebP).
3. Perbarui `DESIGN.md` ke versi baru. Catat perubahan dan selisihnya dengan PRD.
4. Tambah entri di bawah ini, lalu commit lewat PR ke `dev`.

File versi lama tidak pernah diubah atau dihapus.

---

## v3 (16 Desember 2026)
- File desain lengkap dari pemilik, berisi 12 papan: Landing page, Coming soon, Beranda atlet, Dashboard coach, Dashboard manajemen, Manajemen aset, Kurikulum, Komponen panel kurikulum, Manajemen kelas, Manajemen coach, Master data, Pelatihan studio.
- Pertama kali disimpan di repo. Arsip: [`versions/v3/`](versions/v3/).
- Selisih dengan PRD v1.3 dicatat di `DESIGN.md` §5: model level/disiplin, letak pengelolaan kategori, modul baru, dan sidebar per peran.

## v1–v2 (Desember 2026, tidak diarsipkan)
- Hanya landing page. *Landing page Allstar Akademi Inline Skate – V2* menjadi dasar landing yang sudah tayang (`allstar-frontend/src/pages/landing/`). File aslinya tidak lagi tersedia, jadi tidak diarsipkan di sini.
