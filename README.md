# PawsGang Shop (WordPress Local Project)

Repository ini berisi project WordPress untuk site **pawsgangshop** yang dijalankan di lingkungan lokal (Local by Flywheel).

## Struktur Project

Root project:

- `app/public/` → document root WordPress
- `app/public/wp-content/themes/pawsgang/` → tema utama kustom
- `app/public/wp-content/plugins/` → plugin yang digunakan
- `app/sql/` → dump database lokal (di-ignore)
- `conf/` → konfigurasi lokal service (di-ignore)
- `logs/` → log runtime lokal (di-ignore)

## Yang Di-Track di Git

Fokus repository ini adalah source code yang perlu versioning:

- Tema kustom (`app/public/wp-content/themes/pawsgang`)
- Plugin yang relevan untuk development (sesuai kebutuhan tim)
- File aplikasi yang memang diperlukan untuk deployment

## Yang Tidak Di-Track (Sensitive/Generated)

File/folder berikut **tidak di-commit** karena sensitif atau generated:

- `app/public/wp-config.php`
- `.env*`
- `app/sql/`
- `conf/`
- `logs/`
- `app/public/wp-content/uploads/`
- `app/public/wp-content/cache/`
- `app/public/wp-content/upgrade/`
- `*.log`, `*.sql`, `node_modules/`, `vendor/`

Aturan ini sudah dikonfigurasi di file `.gitignore` root.

> Catatan: menuliskan **nama/path file** sensitif di README itu aman.  
> Yang tidak boleh masuk repo adalah **isi rahasianya** (password DB, API key, salts, token, dump data).

## Prasyarat Lokal

- Local by Flywheel (atau stack yang kompatibel)
- PHP dan MySQL sesuai konfigurasi site lokal
- Node.js & npm (untuk workflow frontend tema)
- Composer (untuk tooling PHP tema)

## Menjalankan Project Secara Lokal

1. Buka site `pawsgangshop` di Local by Flywheel.
2. Pastikan document root mengarah ke `app/public`.
3. Akses site dari URL lokal yang diberikan Local.

## Development Tema `pawsgang`

Masuk ke folder tema:

```bash
cd app/public/wp-content/themes/pawsgang
```

Install dependency:

```bash
composer install
npm install
```

Script yang tersedia:

```bash
npm run watch
npm run compile:css
npm run compile:rtl
npm run lint:scss
npm run lint:js

composer lint:wpcs
composer lint:php
composer make-pot
```

## Setup GitHub (Root Repository)

Inisialisasi git dari root project:

```bash
cd "<root-project>"
git init
git add .
git commit -m "Initial commit"
```

Tambahkan remote dan push:

```bash
git branch -M main
git remote add origin <URL_REPO_GITHUB>
git push -u origin main
```

## Catatan Deployment

- Jangan deploy file lokal sensitif (`wp-config.php`, `.env`, dump DB).
- Untuk server production, gunakan konfigurasi environment server.
- `wp-config.php` production sebaiknya disiapkan di server, bukan dari repo lokal ini.
