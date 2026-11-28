<img width="1908" height="1076" alt="Screenshot 2026-11-29 020930" src="https://github.com/user-attachments/assets/ef95d04e-402e-4939-9566-c6defc8b87cb" /># LAPORAN PRAKTIKUM PBO - A
 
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
<img width="736" height="195" alt="composer" src="https://github.com/user-attachments/assets/c4717b0a-2726-494c-9ba5-0dbab150277e" />

 
b. PHP (8.3 – 8.5)
```bash
php -v
```
<img width="687" height="93" alt="php" src="https://github.com/user-attachments/assets/fea1edf4-2e9b-422c-bd55-e5c74bded5b8" />

 
c. Laravel 13
```bash
composer create-project laravel/laravel:^13.0 perpustakaan
cd perpustakaan
php artisan --version
```
<img width="830" height="68" alt="laravel" src="https://github.com/user-attachments/assets/bb8766b5-a0e7-4bc0-86ba-cef4d7397f2b" />

 
## 3. Panduan Menjalankan Laravel
 
```bash
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```

<img width="1908" height="1076" alt="Screenshot 2026-11-29 020930" src="https://github.com/user-attachments/assets/09efca73-800f-44c3-bb3e-44fc58b2926a" />

Hasil `http://127.0.0.1:8000/api/buku` di browser:
 
<img width="960" height="540" alt="get" src="https://github.com/user-attachments/assets/ca155396-18d1-4687-b958-d42a18333985" />

 
## 4. Route API (`routes/api.php`)
 
<img width="404" height="269" alt="routeapiphp" src="https://github.com/user-attachments/assets/35d33320-1afc-46b1-a378-00fd95f329a3" />

 
```bash
php artisan route:list --path=api
```
![Hasil route:list](IMAGES/07-route-list.png)
 
## 5. Percobaan API per Route
 
**1. GET** — menampilkan data buku
```bash
curl http://127.0.0.1:8000/api/buku
```
<img width="960" height="540" alt="get" src="https://github.com/user-attachments/assets/d74cc193-2538-4805-ab5c-9827490c9ae8" />

 
**2. POST** — menambah buku (termasuk kolom `bahasa`)
```bash
curl -X POST http://127.0.0.1:8000/api/buku -H "Content-Type: application/json" -H "Accept: application/json" -d '{"isbn":"978-602-1234-56-7","judul":"Uji","penulis":"X","tahun":2026,"jumlah_eksemplar":2,"bahasa":"id"}'
```
<img width="960" height="540" alt="post" src="https://github.com/user-attachments/assets/f4adf856-465f-4e17-900d-afd25ec4aee0" />

 
**3. PATCH** — mengubah sebagian data
```bash
curl -X PATCH http://127.0.0.1:8000/api/buku/978-602-1234-56-7 -H "Content-Type: application/json" -H "Accept: application/json" -d '{"judul":"Uji (revisi)"}'
```
<img width="960" height="540" alt="patch" src="https://github.com/user-attachments/assets/77741c6a-6b99-4230-9486-bdd0fceaae80" />

 
**4. DELETE** — menghapus buku
```bash
curl -X DELETE http://127.0.0.1:8000/api/buku/978-602-1234-56-7 -H "Accept: application/json"
```
<img width="960" height="540" alt="delete" src="https://github.com/user-attachments/assets/206da1d7-53cd-4770-8c69-e878738083b6" />

 
**5. Validasi** — POST tanpa `bahasa` ditolak
![Validasi gagal](IMAGES/12-validasi-bahasa.png)
 
## 6. Kesimpulan
 
Melalui praktikum pertemuan 13, saya belajar menjalankan proyek Laravel 13, mendaftarkan route API, dan menguji GET, POST, PATCH, dan DELETE lewat curl.
 
Saya juga memahami bahwa validasi (Form Request) dan `$fillable` pada Model menentukan data apa yang boleh masuk ke basis data.
 
