# Cepheus Patron Documentation

Cepheus Patron adalah alat untuk mengelola toko atau pasar yang digunakan khusus untuk anggota pribadi. Harap diingat, bagaimanapun, bahwa alat ini sepenuhnya fiktif dan saya tidak menyarankan menggunakannya untuk tujuan kehidupan nyata. Ini digunakan pada hari ini, khususnya proyek sekolah. Dokumentasi ini akan digunakan secara khusus untuk fitur-fitur yang harus dijelaskan.

Anda dapat melihat dokumentasi ini melalui situs web dengan melihat footer di dalam aplikasi. Ada tombol berjudul Dokumentasi di kanan bawah footer.

# Features

1. [Admin](https://github.com/RanaIsHere/cepheus-patron/wiki/Admin-Indonesia) =>
   * Register User
   * Report Printout
2. [EDP](https://github.com/RanaIsHere/cepheus-patron/wiki/EDP-Indonesia) =>
   * Register Patrons (members)
   * Adding Products
   * Adding Items from specific Products
   * Register Suppliers
3. [Operator](https://github.com/RanaIsHere/cepheus-patron/wiki/Operator-Indonesia) =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Installation

Proyek ini dapat diinstal dengan mudah dengan beberapa prasyarat:
   * PHP >= 8.0
   * Composer >= 2.0

Anda dapat memperoleh proyek ini dengan mengkloning repositori dari Github, atau dengan CLI pilihan Anda:
Karena saya jauh lebih akrab dengan kloning HTTPS, saya akan menunjukkannya di sini:
Pastikan Anda berada di folder yang benar dengan menavigasi dengan `cd`

```
   git clone https://github.com/RanaIsHere/cepheus-patron.git
```

Setelah berhasil mengkloning, navigasikan ke folder proyek cepheus-patron dan lakukan ini:
Ini akan secara otomatis memeriksa ulang prasyarat dalam composer.json.

```
   composer update
```

Setelah selesai, Anda akan memiliki proyek Laravel yang belum dapat berjalan, meskipun telah diinstal dengan prasyarat. Untuk menginstalnya sepenuhnya, Anda perlu menyalin .env_example dan membuat APP_KEY. Untungnya, ini dapat dilakukan dengan dua baris command.

Jalankan command ini secara terpisah.

```
   cp .env.example .env

   php artisan key:generate
```

Jika perlu, Anda harus mengedit file .env sesuai dengan kebutuhan Anda. Jika tidak, tidak ada perubahan lebih lanjut yang diperlukan untuk file konfigurasi.

Tapi tunggu! Masih ada beberapa hal yang perlu Anda lakukan, dan ketahui nanti.
Periksa bagian database di bawah untuk tambahan bagian instalasi ini!
Jika tidak, Anda dapat menjalankan aplikasi web dengan melakukan perintah ini:

Perlu diingat bahwa Anda tidak perlu melakukan ini, jika Anda menggunakan Valet.

```
   php artisan serve
```

# Databases

Perlu diingat bahwa database menggunakan MySQL.

Sebelum melanjutkan, Anda perlu membuat database dengan nilai nama yang sama di file .env Anda, sebagai contoh di sini:

```php
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=cepheus_patron
   DB_USERNAME=root
   DB_PASSWORD=
```

Melalui alat favorit Anda, buat database dengan nilai DB_DATABASE yang sama.

Karena Seeder yang ada dalam proyek, dan tabel dalam database dihasilkan melalui tabel migrasi Laravel. Hal ini diperlukan bagi pengguna untuk melakukan ini:

```php artisan migrate:fresh --seed```

Jika tidak, semua fitur tidak akan dapat diakses, dan situs web akan rusak.

# Login Interface

Karena proyek mengintegrasikan otentikasi sesuai persyaratan proyek, pengguna harus masuk ke akun tertentu di bawah hak istimewa admin. Pengguna ini akan diminta untuk membuat akun sesuai kebutuhan mereka dari ketiga hak istimewa saat memasuki Akun Admin dan membuka profil mereka untuk mendaftarkan pengguna.

Setelah membuat akun, pengguna harus keluar dari akun mereka saat ini dan masuk ke akun yang mereka buat dengan hak istimewa yang mereka butuhkan. Secara default, akun admin tersedia:

```rust
   Email Address : team_origin@protonmail.com
   Password: admin
```

Jika Anda tidak dapat login dengan akun ini, harap periksa kembali database dan tabel Anda. Silakan lihat bagian di atas untuk informasi lebih lanjut.

Untungnya, Anda dapat mengubah akun admin default dan bahkan mengubah hak istimewanya.
Dan bahkan untungnya, Anda dapat memeriksa alat pengelola basis data favorit Anda untuk memata-matai akun mana yang Anda perlukan untuk hak istimewa tertentu, jadi Anda tidak perlu membuat akun sendiri, jika mau.

Semua kata sandi akun ini adalah 'admin' untuk mempermudah. Anda dipersilakan untuk mengubahnya di folder factories di dalam folder database dengan file bernama, `UserFactory.php` yang menggunakan Faker.

```php
   public function definition()
   {
      return [
         'name' => $this->faker->name(),
         'email' => $this->faker->unique()->freeEmail(),
         'email_verified_at' => now(),
         'password' => Hash::make('admin'),
         'level' => $this->faker->randomElement(['ADMIN', 'OPERATOR', 'EDP']),
         'isDeletion' => 0,
         'remember_token' => Str::random(10),
      ];
   }
```

Di dalam folder proyek, buka folder database dan lanjutkan ke folder seeder. Di dalam folder ada file bernama `DatabaseSeeder.php`, edit:

```php
DB::table('users')->insert([
   'name' => 'admin',
   'email' => 'admin@admin.com',
   'password' => Hash::make('admin'),
   'level' => 'ADMIN'
]);
```

Setelah selesai, Anda harus memigrasi database sekali lagi dengan melakukan ini:

```php artisan migrate:fresh --seed```

Jangan ragu untuk mencoba otentikasi login setelah ini selesai.

# Account Deletion

Jika Anda ingin menghapus akun, silakan buka pengaturan di bawah ikon profil. Di tengah akan ada formulir di mana Anda harus memasukkan kata sandi Anda untuk menghapus akun Anda sendiri. Dari sana, permintaan akan dikirim dan admin harus menerima atau menolak permintaan Anda.

Masuk ke akun admin Anda dan buka halaman daftar pengguna, gulir ke bawah ke tabel untuk melihat akun yang meminta penghapusan. Menerima akan menghapus akun dari semua jejak sementara menolak akan mengembalikan akun kembali ke keadaan normal.