Berlian Kusumayuda
A11.2023.15247
A11.4602

# Simple LMS - Django Docker Setup

Project Django untuk Simple Learning Management System menggunakan Docker dan PostgreSQL.

## Cara Menjalankan Project

### 1. Clone repository
```bash
git clone <https://github.com/berlliankusumayuda/Simple-LMS-Docker-Django-Foundation.git>
cd simple-lms
```

### 2. Buat file .env
```bash
cp .env.example .env
```
Edit file `.env` sesuai kebutuhan (lihat bagian Environment Variables di bawah).

### 3. Jalankan Docker Compose
```bash
docker compose up -d
```

### 4. Akses aplikasi
Buka browser dan akses: **http://localhost:8000/admin**

### Perintah berguna lainnya
```bash
# Lihat status container
docker ps

# Lihat logs
docker compose logs -f web

# Stop semua container
docker compose down

# Masuk ke shell Django
docker compose exec web python manage.py shell

# Buat superuser admin
docker compose exec web python manage.py createsuperuser
```

---

## Environment Variables

| Variable | Keterangan | Contoh |
|---|---|---|
| `SECRET_KEY` | Kunci rahasia Django untuk keamanan session & CSRF | `django-insecure-...` |
| `DEBUG` | Mode debug (`True` untuk development, `False` untuk production) | `True` |
| `ALLOWED_HOSTS` | Host yang diizinkan mengakses aplikasi | `localhost,127.0.0.1` |
| `DB_NAME` | Nama database PostgreSQL | `lms_db` |
| `DB_USER` | Username database PostgreSQL | `lms_user` |
| `DB_PASSWORD` | Password database PostgreSQL | `lms_password123` |
| `DB_HOST` | Hostname database (nama service di docker-compose) | `db` |
| `DB_PORT` | Port PostgreSQL | `5432` |

---

## Project Structure

```
simple-lms/
├── docker-compose.yml    # Konfigurasi multi-container Docker
├── Dockerfile            # Image build instructions untuk Django
├── .env                  # Environment variables (tidak di-commit ke Git)
├── .env.example          # Template environment variables
├── .gitignore            # File yang diabaikan Git
├── requirements.txt      # Python dependencies
├── manage.py             # Django management script
├── config/
│   ├── __init__.py
│   ├── settings.py       # Konfigurasi Django (DB, static files, dll)
│   ├── urls.py           # URL routing utama
│   └── wsgi.py           # WSGI entry point
└── README.md
```

---

## Screenshots

### Django Login
![Django Login](screenshots/djangoLogin.png)
### Django Welcome Page
![Django Welcome Page](screenshots/djangoLoginPage.png)
### Docker ps
![Docker PS Output](screenshots/dockerPs.png)

---

## Penjelasan Teknis

**Mengapa PostgreSQL di Docker?**
PostgreSQL berjalan di container terpisah (`db`) dan terhubung ke container Django (`web`) melalui network `lms_network`. Nama service `db` otomatis menjadi hostname berkat Docker networking.

**Mengapa ada healthcheck?**
Container `web` menunggu sampai PostgreSQL benar-benar siap menerima koneksi sebelum menjalankan `migrate`, mencegah error koneksi saat startup.

**Mengapa pakai volume?**
Volume `postgres_data` menyimpan data database di host machine sehingga data tidak hilang meskipun container di-restart atau dihapus.
