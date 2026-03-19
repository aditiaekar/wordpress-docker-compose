# WordPress + MySQL + Redis dengan Docker Compose

## Deskripsi

Project ini merupakan implementasi WordPress CMS menggunakan Docker Compose dengan tiga service utama, yaitu WordPress sebagai aplikasi utama, MySQL sebagai database, dan Redis sebagai object cache. Project ini dibuat untuk mempelajari konsep multi-container orchestration, service dependency, docker networking, volume persistence, dan environment variables configuration.

## Learning Objectives

Melalui project ini, mahasiswa diharapkan dapat memahami:

- Multi-container setup dengan Docker Compose
- Konfigurasi service dependency menggunakan `depends_on`
- Docker networking antar container
- Penggunaan volume untuk data persistence
- Konfigurasi environment variables pada setiap service

## Service yang Digunakan

Project ini terdiri dari tiga service:

- **wordpress**: aplikasi CMS WordPress
- **mysql**: database server MySQL
- **redis**: object cache Redis

## Struktur File

Project ini memiliki file utama sebagai berikut:

- `docker-compose.yml`
- `screenshots/`

## Langkah-Langkah Menjalankan Stack

1. Masuk ke folder project
   Buka terminal, lalu masuk ke folder project:
   cd wordpress-docker

2. Jalankan semua container
   Jalankan Docker Compose dengan perintah:
   docker compose up -d

Perintah ini akan menjalankan seluruh service:
WordPress
MySQL
Redis

3. Cek status container
   Pastikan semua container berjalan dengan perintah:
   docker compose ps

Jika berhasil, akan terlihat tiga service aktif:
wordpress
mysql
redis

4. Akses WordPress
   Buka browser dan akses:
   http://localhost:8000

Jika berhasil, halaman instalasi WordPress akan muncul.

5. Selesaikan instalasi WordPress
   Isi data instalasi seperti:
   Bahasa
   Site Title
   Username admin
   Password admin
   Email admin

Setelah instalasi selesai, login ke dashboard WordPress.

6. Install plugin Redis Object Cache
   Masuk ke dashboard WordPress, lalu:
   buka menu Plugins
   klik Add New Plugin
   cari Redis Object Cache
   klik Install Now
   klik Activate

7. Aktifkan Redis Object Cache
   Setelah plugin aktif:
   buka Settings > Redis
   klik Enable Object Cache

Jika berhasil, status Redis akan menjadi:
Connected
Reachable

8. Test Redis CLI
   Untuk memastikan Redis berjalan dengan baik, jalankan:
   docker compose exec redis redis-cli ping
   Output yang diharapkan:
   PONG

Untuk melihat jumlah key pada Redis, jalankan:
docker compose exec redis redis-cli DBSIZE

9. Test data persistence
   Untuk menguji apakah data tetap tersimpan setelah container di-restart, jalankan:
   docker compose restart

Setelah itu:
buka kembali WordPress
login ke dashboard
pastikan post atau page yang sudah dibuat masih ada
Jika data masih ada, maka volume persistence berhasil.

#####

Penjelasan Konfigurasi

1. Environment Variables
   Environment variables digunakan untuk menghubungkan WordPress dengan MySQL dan Redis.

Contoh konfigurasi:
WORDPRESS_DB_HOST
WORDPRESS_DB_NAME
WORDPRESS_DB_USER
WORDPRESS_DB_PASSWORD
MYSQL_ROOT_PASSWORD
MYSQL_DATABASE
MYSQL_USER
MYSQL_PASSWORD

2. Volume Mapping
   Volume digunakan agar data tetap tersimpan walaupun container di-restart.

Mapping volume yang digunakan:
WordPress files ke /var/www/html
MySQL data ke /var/lib/mysql

3. Network Configuration
   Semua service berada dalam network yang sama sehingga dapat saling berkomunikasi menggunakan nama service:
   WordPress ke MySQL melalui host mysql
   WordPress ke Redis melalui host redis

4. Dependency Configuration
   WordPress menggunakan depends_on agar menunggu MySQL dan Redis dijalankan terlebih dahulu sebelum service WordPress aktif sepenuhnya.

#####

1. Kenapa perlu volume untuk MySQL?
   Volume diperlukan untuk MySQL agar data database tetap tersimpan secara permanen. Tanpa volume, data di dalam container bisa hilang saat container dihapus atau dibuat ulang. Dengan volume, data tetap aman meskipun container di-restart.

2. Apa fungsi depends_on?
   depends_on berfungsi untuk mengatur urutan startup antar service. Dalam project ini, WordPress bergantung pada MySQL dan Redis, sehingga service pendukung dijalankan lebih dahulu sebelum WordPress.

3. Bagaimana cara WordPress container connect ke MySQL?
   WordPress container terhubung ke MySQL menggunakan hostname mysql, yaitu nama service pada Docker Compose. Karena semua service berada pada network yang sama, WordPress dapat mengakses MySQL melalui mysql:3306.

4. Apa keuntungan pakai Redis untuk WordPress?
   Redis digunakan sebagai object cache untuk mempercepat akses data yang sering digunakan. Dengan Redis, beban query ke database MySQL dapat berkurang dan performa WordPress menjadi lebih cepat.

##### Screenshot dan Keterangan File

Berikut adalah file screenshot yang digunakan sebagai dokumentasi hasil pengerjaan:

WordPress_Installation_Page.png
Menunjukkan halaman instalasi awal WordPress saat pertama kali diakses melalui browser.

WordPress_Accessible.png
Menunjukkan WordPress berhasil diakses dan halaman website tampil dengan baik di browser.

3_Service_Running.png
Menunjukkan bahwa tiga service utama, yaitu WordPress, MySQL, dan Redis, berhasil berjalan pada Docker Desktop.

Redis_Cache_1.png
Menunjukkan halaman Redis Object Cache pada dashboard WordPress dengan status Connected, Reachable, dan konfigurasi Redis yang aktif.

Redis_Cache_2.png
Menunjukkan hasil pengujian Redis melalui terminal menggunakan redis-cli ping dengan output PONG, serta hasil DBSIZE.

Data_Persistence_1.png
Menunjukkan proses restart seluruh container menggunakan docker compose restart sebagai bagian dari pengujian data persistence.

Data_Persistence_2.png
Menunjukkan stack wordpress-docker tetap berjalan setelah proses restart dilakukan.

Data_Persistence_3.png
Menunjukkan data atau halaman WordPress tetap ada setelah restart, sehingga membuktikan bahwa persistence data berjalan dengan baik.

##### Kesimpulan

Project ini berhasil menjalankan WordPress CMS menggunakan Docker Compose dengan MySQL sebagai database dan Redis sebagai object cache. Ketiga service dapat berjalan dengan baik, WordPress dapat diakses melalui browser, Redis berhasil digunakan sebagai object cache, dan data tetap tersimpan setelah restart berkat penggunaan volume persistence.
