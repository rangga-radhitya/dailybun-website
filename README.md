# Daily Bun - Sistem Informasi Manajemen Toko Roti

Aplikasi web untuk mengelola operasional toko roti: data master, pengadaan, penerimaan barang, penjualan, retur, kartu stok, dan laporan. Dibuat untuk memenuhi tugas mata kuliah Perancangan Basis Data (Proyek PBD 094).

Data disimpan di MySQL. Aplikasi memakai tabel, view, function, stored procedure, dan trigger yang dibuat lewat skrip SQL di `database/sql`, tanpa Eloquent ORM.

## Teknologi

| Bagian | Keterangan |
|---|---|
| Framework | Laravel 13 |
| PHP | 8.3 atau lebih baru |
| Database | MySQL 8 |
| Tampilan | Blade + CSS dan JavaScript statis di `public/` (tanpa build npm) |
| Autentikasi | Session Laravel, hak akses per role lewat middleware `akses` |

## Akun demo

Semua akun sudah di-seed oleh `database/sql/dml_ddl.sql`.

| Username | Password | Role |
|---|---|---|
| `manajer` | `manajer123` | Manajer (akses penuh) |
| `admin01` | `admin123` | Admin (master data, kartu stok, laporan) |
| `kasir01` | `kasir123` | Kasir (penjualan) |
| `staffgudang01` | `gudang123` | Staff Gudang (barang, penerimaan, kartu stok) |
| `staffpembelian01` | `pembelian123` | Staff Pembelian (vendor, barang, pengadaan, kartu stok, laporan) |

Matriks akses lengkap ada di `config/akses.php`.

## Cara menjalankan

1. Pastikan PHP 8.3+, MySQL 8, dan Composer tersedia. Folder `vendor/` sudah disertakan, jadi `composer install` hanya perlu dijalankan bila folder itu tidak ada.

2. Siapkan database. Buka HeidiSQL atau phpMyAdmin, lalu jalankan skrip berikut **sesuai urutan**:

   ```
   database/sql/dml_ddl.sql     -- membuat database projek_pbd_094, 15 tabel, dan data awal
   database/sql/views.sql       -- 6 view (v_role, v_user, v_satuan, v_vendor, v_margin_penjualan, v_barang)
   database/sql/routines.sql    -- 3 function, 2 stored procedure, 2 trigger
   ```

   `dml_ddl.sql` berisi `CREATE DATABASE IF NOT EXISTS`, jadi jalankan pada database kosong. Bila database lama sudah ada dan ingin dibuat ulang, hapus dulu:

   ```sql
   DROP DATABASE projek_pbd_094;
   ```

   File `routines_test.sql` **bukan** bagian instalasi. Isinya uji otomatis untuk 7 objek database dan hanya boleh dijalankan di database uji terpisah.

3. Salin konfigurasi lingkungan:

   ```sh
   copy .env.example .env      # Windows
   cp .env.example .env        # macOS / Linux
   php artisan key:generate
   ```

   Sesuaikan `DB_USERNAME` dan `DB_PASSWORD` di `.env` bila MySQL kamu memakai password.

4. Jalankan aplikasi:

   ```sh
   php artisan serve
   ```

5. Buka `http://localhost:8000`, lalu login dengan salah satu akun demo di atas.

## Menjalankan pengujian

Test memakai database MySQL yang sama dengan aplikasi, sehingga data seed dari `dml_ddl.sql` harus sudah di-import.

```sh
php artisan test
```

Cakupan test: redirect tamu ke halaman login, login dan logout semua role, matriks hak akses per role, penyaringan menu sidebar, serta pencatatan user pada transaksi.

## Struktur singkat

```
app/Http/Controllers      controller per modul (query SQL langsung)
app/Http/Middleware       PastikanAkses, pengecekan hak akses per modul
app/Support/Akses.php     pemetaan role ke modul
config/akses.php          matriks hak akses
config/menu.php           definisi menu sidebar
database/sql              skrip DDL, DML, view, function, procedure, trigger
resources/views           tampilan Blade per modul
public/css, public/js     aset tampilan
routes/web.php            seluruh route aplikasi
```

## Alur transaksi

1. **Pengadaan** dibuat oleh Staff Pembelian atau Manajer, lalu disimpan berstatus draft.
2. **Penerimaan** mencatat barang yang datang dari pengadaan, lalu dikonfirmasi. Trigger `trg_detail_penerimaan_after_insert` menambah stok masuk.
3. **Penjualan** dicatat oleh Kasir. Harga jual memakai margin aktif, PPN 11% dihitung lewat function `fn_hitung_ppn`. Trigger `trg_detail_penjualan_after_insert` mengurangi stok.
4. **Retur** mengembalikan barang dari penjualan dan menyesuaikan stok.
5. **Kartu stok** dan **laporan** membaca hasil akhir mutasi stok.
