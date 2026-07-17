# SIMRS Rawat Jalan - RS Sehat Sentosa

Aplikasi web fullstack Laravel API + Tailwind CSS untuk Sistem Informasi Manajemen Rumah Sakit Rawat Jalan.

## Fitur

- Login JWT, logout, middleware role.
- Dashboard medis realtime dengan statistik pasien, antrean, pembayaran, poli, penyakit, dan grafik kunjungan.
- Pendaftaran pasien baru/lama, auto nomor rekam medis, auto nomor registrasi, auto nomor antrean.
- Antrean pasien dan pemanggilan pasien.
- Pemeriksaan dokter: SOAP, vital sign, diagnosis ICD, tindakan medis, resep obat, permintaan lab.
- Rekam medis elektronik dan riwayat kunjungan pasien.
- Farmasi: master obat, resep, mutasi stok, pengurangan stok otomatis, alert stok menipis.
- Laboratorium: input hasil melalui endpoint master `pemeriksaan_lab`.
- Kasir: tagihan otomatis, pembayaran, invoice, riwayat transaksi.
- Laporan export CSV untuk kunjungan dan pendapatan.
- Search realtime, pagination API, filter tanggal API, toast notification, loading-ready UI, audit log aktivitas CRUD.

## Instalasi Lokal

1. Salin konfigurasi environment.

```bash
cp .env.example .env
php artisan key:generate
```

2. Atur database MySQL di `.env`.

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=simrs_rawat_jalan
DB_USERNAME=root
DB_PASSWORD=
```

3. Buat database MySQL.

```sql
CREATE DATABASE simrs_rawat_jalan CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

4. Jalankan migration dan seeder.

```bash
php artisan migrate:fresh --seed
```

5. Jalankan server.

```bash
php artisan serve
```

Buka `http://127.0.0.1:8000`.

## Akun Demo

Semua password: `password`.

- `admin` role Admin
- `pendaftaran` role Pendaftaran
- `dokter` role Dokter
- `farmasi` role Farmasi
- `kasir` role Kasir
- `lab` role Laboratorium

## Struktur Penting

- `database/migrations/2026_07_02_000000_create_simrs_rawat_jalan_tables.php`
- `database/seeders/DatabaseSeeder.php`
- `app/Http/Controllers/Api`
- `app/Http/Middleware/JwtAuth.php`
- `app/Http/Middleware/RoleMiddleware.php`
- `routes/api.php`
- `resources/views/app.blade.php`
- `docs/API_ENDPOINTS.md`

## Catatan Frontend

Frontend memakai Tailwind CSS dan Vue dari CDN agar bisa berjalan tanpa Node/NPM. Backend tetap Laravel API dan database MySQL sesuai permintaan.
