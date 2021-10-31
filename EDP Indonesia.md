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

# Features Highlighted

2. EDP (Electronic Data Processing) =>
   * Register Patrons (members)
   * Adding Products
   * Adding Items from specific Products
   * Register Suppliers

# Description

Sebagai EDP, Anda memiliki kemampuan untuk mendaftarkan produk dan barang ke pasar dan mendaftarkan pemasok setelah mereka dipekerjakan di dalam perusahaan. Namun, sebagai EDP, Anda hanya dapat mendaftarkan produk atau barang yang berada dalam jangkauan gudang Anda.

Sebagai bonus, EDP dapat mendaftarkan patron atau pelanggan dengan informasi yang sesuai. Harap diingat bahwa alamat dibangun ke dalam sistem untuk tujuan keamanan.

# Usages

Tidak seperti administrator, EDP tidak dapat mendaftarkan akun karyawan. Jika EDP mengklik ikon profil mereka, mereka hanya akan melihat dua opsi, yaitu settings dan signout. Semua hak istimewa EDP hanya terbatas pada navbar di bawah header.

Pastikan data yang Anda isikan sudah persis benar.

### Patrons

Patron adalah pelanggan Cepheus Patron, mereka tidak dapat berinteraksi dengan sistem dengan cara apa pun kecuali melalui operator selama transaksi. Karena Cepheus Patron adalah toko khusus untuk yang sudah registrasi membership, formulir memerlukan alamat dan email mereka untuk tujuan masa depan dan keamanan.

Membuat patron hanya membutuhkan 4 input, dan tidak memerlukan input khusus lainnya.

### Products (and Items)

Dalam hal ini, produk adalah kategori yang terkait dengan item. Misalnya, produk yang disebut `PASTA` ditautkan ke item di dalam gudang bernama `PASTA MAX` dengan informasi yang ditentukan, seperti stok dan harga. Anda dapat melihat semua item jika Anda scroll ke bawah halaman ini.

Untungnya, untuk membuat produk, cukup sederhana. Cukup isi satu input dan buat.

Untuk membuat item di dalam gudang Anda, Anda harus memilih salah satu produk di sebelah kiri formulir pembuatan item. Setelah dipilih, Anda harus mengisi tiga input yang berkaitan dengan status item seperti nama, kuantitas, dan harga.

Dalam hal ini, kuantitas tidak berarti jumlah barang yang ada di gudang. Ini berarti jumlah item dalam satuan (pcs), misalnya, produk mie mungkin berisi 4 bungkus item yang terhubung.

Setelah Anda selesai membuat item, item tersebut tidak dapat dibeli oleh pelindung melalui operator sampai operator tersebut diberi instruksi untuk mengisi ulang stok.

### Suppliers

Tidak sama dengan Supply, halaman yang hanya diakses oleh operator untuk isi ulang stok. Pemasok adalah karyawan khusus yang disewa untuk mengirimkan stok antara pabrik dan gudang, dan pemasok secara inheren diperlukan agar transaksi dapat berjalan dengan baik.

Untuk mendaftarkan pemasok, untungnya cukup sederhana. Cukup mengisi empat input dalam formulir yang berhubungan dengan informasi pemasok, seperti alamat, kota, dan nomor telepon mereka.

Setelah mendaftar, operator dapat menggunakan pemasok baru dengan hak istimewa mereka.