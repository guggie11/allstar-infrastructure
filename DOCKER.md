# Docker Compose — ALLSTAR Local Dev

Menjalankan stack lengkap secara lokal:

| Service  | URL / Port | Keterangan |
|----------|-----------|------------|
| **app** (FastAPI) | http://localhost:8000 | Backend API |
| **db** (PostgreSQL) | localhost:5432 | DB: allstar / user: allstar |
| **redis** | localhost:6379 | Cache + rate limit + token store |
| **mailpit** | http://localhost:8025 | Email UI dev |
| **mailpit SMTP** | localhost:1025 | SMTP untuk dev |

## Cara Pakai

```bash
# Jalankan semua service (kecuali app — untuk dev lokal biasanya run manual)
docker compose up db redis mailpit -d

# Atau jalankan semua termasuk app
docker compose up -d

# Stop semua
docker compose down

# Reset data (hapus volume)
docker compose down -v
```

## Prasyarat

- Docker & Docker Compose v2 terinstall
- File `.env` di `../allstar-backend/` sudah diisi (lihat `.env.example`)

## Koneksi dari Host

```
DATABASE_URL=postgresql+psycopg://allstar:allstar@localhost:5432/allstar
REDIS_URL=redis://localhost:6379/0
SMTP_HOST=localhost
SMTP_PORT=1025
```

## Production

```bash
docker compose -f docker-compose.prod.yml up -d
```

## Backup

Dua hal yang perlu dibackup sebelum deploy yang menyentuh data:

- **Database:**
  `docker compose -p allstar -f docker-compose.prod.yml exec -T db sh -c 'pg_dump -Fc -U "$POSTGRES_USER" "$POSTGRES_DB"' > ~/allstar-backups/db-<waktu>.dump`
- **Dokumen & foto anak** (volume `uploads_data`, di container app `/app/var/private`; tidak ikut `pg_dump`):
  `docker run --rm -v allstar_uploads_data:/data:ro alpine tar czf - -C /data . > ~/allstar-backups/uploads-<waktu>.tgz`

Lalu `chmod 600` kedua file. Volume ini berisi data pribadi anak: jangan dipasang ke container lain, jangan disajikan sebagai file statis.
