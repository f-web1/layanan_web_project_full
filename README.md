# Portal Pendaftaran Mahasiswa

Project ini sudah disesuaikan dengan desain UI/UX pada screenshot Figma Pendaftaran Mahasiswa.

## Teknologi

- Frontend: HTML, CSS, JavaScript
- Backend: FastAPI, SQLAlchemy, Alembic
- Database: MySQL atau SQLite untuk testing
- Auth: JWT Bearer Token

## Halaman Frontend

### Publik
- `login.html`
- `register.html`

### Mahasiswa
- `mahasiswa/dashboard.html`
- `mahasiswa/pendaftaran.html`
- `mahasiswa/status.html`
- `mahasiswa/registrasi-ulang.html`
- `mahasiswa/pembayaran.html`
- `mahasiswa/profil.html`
- `mahasiswa/krs.html`
- `mahasiswa/akademik.html`

### Admin
- `admin/dashboard.html`
- `admin/pendaftaran.html`
- `admin/program-studi.html`
- `admin/pengaturan.html`

## Endpoint Backend Tambahan

- `GET /student/dashboard`
- `GET /student/billing`
- `GET /student/krs`
- `GET /student/academic`
- `GET /admin/stats`

## Cara Menjalankan Backend

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m app.seed
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

## Cara Menjalankan Frontend

Buka file `login.html` melalui browser, atau jalankan server statis:

```powershell
python -m http.server 5500
```

Lalu buka:

```text
http://127.0.0.1:5500/login.html
```

## Akun Admin Demo

```text
Email    : admin@example.com
Password : admin123
```

## Catatan

- Desain frontend dibuat mengikuti screenshot Figma: warna biru gelap, layout sidebar, card putih, stepper formulir, status pendaftaran, pembayaran, KRS, akademik, dan dashboard admin.
- Backend tetap mempertahankan test yang sudah ada. Hasil test terakhir: 16 passed.
