# Kampus

Aplikasi web kampus berbasis **Laravel 8** dengan panel admin untuk mengelola konten (berita/artikel), menu, pengguna, dan pengaturan situs.

## Fitur

- Halaman publik: beranda, halaman statis, kategori, dan detail artikel.
- Panel admin (`/admin`) untuk CRUD artikel, menu, pengguna, dan pengaturan.
- Autentikasi login admin.
- Manajer file/upload gambar (CKFinder) dan resizing gambar on-the-fly (`/rimg/{w}/{h}/{url}`).

## Kebutuhan

- PHP >= 7.3 (proyek ini berjalan dengan PHP 8.1)
- Composer
- MySQL
- Node.js & NPM (opsional, untuk build aset frontend)

## Instalasi

```bash
# 1. Dependency PHP
composer install

# 2. Konfigurasi environment
cp .env.example .env
php artisan key:generate

# 3. Atur koneksi database di .env (DB_CONNECTION, DB_HOST, DB_DATABASE, ...)

# 4. Migrasi & seeder database
php artisan migrate --seed

# 5. Symlink storage publik
php artisan storage:link

# 6. Aset frontend (opsional)
npm install
npm run dev        # atau: npm run watch
```

## Menjalankan

```bash
php artisan serve
```

Atau, jika memakai Laragon, arahkan virtual host ke folder `public/` proyek ini.

## Testing

```bash
php artisan test
# atau
vendor/bin/phpunit
```

## Struktur Penting

| Path | Keterangan |
|---|---|
| `app/Http/Controllers` | Controller publik (`PostController`, `MenuController`) dan admin (`LoginController`, `UserController`, `SettingController`) |
| `app/Models` | Model `Post`, `Menu`, `Setting`, `User` |
| `resources/views` | Blade views (halaman publik, `admin/`, `layouts/`) |
| `routes/web.php` | Seluruh route aplikasi |
| `public/` | Aset tema (Porto) dan file hasil upload |

## Gaya Kode

Proyek mengikuti preset PHP **Laravel** (lihat `.styleci.yml`) dengan indentasi 4 spasi sesuai `.editorconfig`.

## Lisensi

Dibangun di atas framework [Laravel](https://laravel.com), berlisensi MIT.
