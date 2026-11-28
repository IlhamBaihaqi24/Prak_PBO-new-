# LAPORAN PRAKTIKUM PBO - A
 
NAMA        : Ilham Baihaqi
 
NPM         : 4525210029
 
MATA KULIAH : Pemrograman Berbasis Objek
 
KELAS       : A
 
MATERI      : Pertemuan 13 — Menelusuri dan Memodifikasi Aplikasi Laravel 13
 
DOSEN       : Adi Wahyu Pribadi, S.Si., M.Kom.
 
---
 
## 1. Deskripsi Praktikum
 
Praktikum pertemuan 13 membahas cara menjalankan aplikasi Laravel 13, membuat REST API untuk data buku, dan menguji setiap route (GET, POST, PATCH, DELETE).
 
Tujuannya adalah memahami alur satu permintaan HTTP di Laravel dan letak konsep OOP (pewarisan, enkapsulasi, dependency injection) di dalam kode framework.
 
## 2. Panduan Instalasi
 
a. Composer
```bash
composer --version
```
![Versi Composer](IMAGES/01-composer-version.png)
 
b. PHP (8.3 – 8.5)
```bash
php -v
```
![Versi PHP](IMAGES/02-php-version.png)
 
c. Laravel 13
```bash
composer create-project laravel/laravel:^13.0 perpustakaan
cd perpustakaan
php artisan --version
```
![Versi Laravel](IMAGES/03-laravel-version.png)
 
## 3. Panduan Menjalankan Laravel
 
```bash
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```
![Laravel berjalan](IMAGES/04-artisan-serve.png)
 
Hasil `http://127.0.0.1:8000/api/buku` di browser:
 
![Hasil GET di browser](IMAGES/05-browser-api-buku.png)
 
## 4. Route API (`routes/api.php`)
 
![Isi routes/api.php](IMAGES/06-routes-api-php.png)
 
```bash
php artisan route:list --path=api
```
![Hasil route:list](IMAGES/07-route-list.png)
 
## 5. Percobaan API per Route
 
**1. GET** — menampilkan data buku
```bash
curl http://127.0.0.1:8000/api/buku
```
![GET](IMAGES/08-get.png)
 
**2. POST** — menambah buku (termasuk kolom `bahasa`)
```bash
curl -X POST http://127.0.0.1:8000/api/buku -H "Content-Type: application/json" -H "Accept: application/json" -d '{"isbn":"978-602-1234-56-7","judul":"Uji","penulis":"X","tahun":2026,"jumlah_eksemplar":2,"bahasa":"id"}'
```
![POST](IMAGES/09-post.png)
 
**3. PATCH** — mengubah sebagian data
```bash
curl -X PATCH http://127.0.0.1:8000/api/buku/978-602-1234-56-7 -H "Content-Type: application/json" -H "Accept: application/json" -d '{"judul":"Uji (revisi)"}'
```
![PATCH](IMAGES/10-patch.png)
 
**4. DELETE** — menghapus buku
```bash
curl -X DELETE http://127.0.0.1:8000/api/buku/978-602-1234-56-7 -H "Accept: application/json"
```
![DELETE](IMAGES/11-delete.png)
 
**5. Validasi** — POST tanpa `bahasa` ditolak
![Validasi gagal](IMAGES/12-validasi-bahasa.png)
 
## 6. Kesimpulan
 
Melalui praktikum pertemuan 13, saya belajar menjalankan proyek Laravel 13, mendaftarkan route API, dan menguji GET, POST, PATCH, dan DELETE lewat curl.
 
Saya juga memahami bahwa validasi (Form Request) dan `$fillable` pada Model menentukan data apa yang boleh masuk ke basis data.
 