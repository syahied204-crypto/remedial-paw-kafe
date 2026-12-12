# Remedial PAW 2026: Full-Stack Manajemen Menu & Stok Kafe

| | |
|---|---|
| **Nama** | Ash Syahied Shiddiq |
| **NBI** | 1462200054 |
| **Mata Kuliah** | Remedial Praktikum Pengembangan Aplikasi Web |

Aplikasi katalog menu dan manajemen stok kafe berbasis REST API dengan autentikasi JWT,
dibangun sebagai SPA (Single Page Application).

## Teknologi

| Bagian | Teknologi |
|---|---|
| Backend | Node.js 22, Express 5, TypeORM, PostgreSQL 16, JWT, bcryptjs |
| Frontend | SvelteKit 3, Svelte 5 (Runes), TypeScript, adapter-static (SPA) |

## Struktur Folder

```
remedial-paw-kafe/
├── remedial-api-kafe/   → Backend REST API (port 4000)
└── remedial-web-kafe/   → Frontend SvelteKit (port 5173)
```

## Fitur

- Katalog menu publik dengan pencarian & filter kategori (reaktif dengan `$derived`)
- Penanda stok Tersedia / Habis melalui class kondisional
- Mode offline dengan data cadangan saat backend tidak aktif
- Login admin dengan JWT dan route guard pada halaman `/admin`
- CRUD menu (tambah, lihat, edit, hapus) dengan validasi per field dari server

## Endpoint API

| Method | Endpoint | Akses |
|---|---|---|
| GET | `/api/health` | Publik |
| POST | `/api/auth/register` | Publik |
| POST | `/api/auth/login` | Publik |
| GET | `/api/menu` | Publik |
| POST | `/api/menu` | Wajib token JWT |
| PUT | `/api/menu/:id` | Wajib token JWT |
| DELETE | `/api/menu/:id` | Wajib token JWT |

## Cara Menjalankan

### 1. Database
```sql
CREATE DATABASE kafe_db;
```
Tabel `user` dan `menu` dibuat otomatis oleh TypeORM (`synchronize: true`).

### 2. Backend (Terminal 1)
```bash
cd remedial-api-kafe
npm install
copy .env.example .env      # lalu isi DB_PASSWORD dan JWT_SECRET
npm run dev                 # http://localhost:4000
```

Daftarkan akun admin pertama (PowerShell):
```powershell
Invoke-RestMethod -Uri http://localhost:4000/api/auth/register -Method Post -ContentType "application/json" -Body '{"email":"admin@kafe.com","password":"rahasia123"}'
```

### 3. Frontend (Terminal 2)
```bash
cd remedial-web-kafe
npm install
copy .env.example .env
npm run dev                 # http://localhost:5173
```

### 4. Build Produksi
```bash
npm run check
npm run build               # menghasilkan folder build/
npm run preview
```
