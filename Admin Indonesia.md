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

1. Admin =>
   * Register User
   * Report Printout

# Description

Sebagai Admin, Anda dapat mendaftarkan pengguna dengan tiga hak istimewa tertentu dan menghapusnya sesuai dengan itu jika pengguna ini meminta penghapusan dalam pengaturan mereka. Secara default, seorang Administrator tidak memiliki banyak hak istimewa dibandingkan dengan hak istimewa lainnya.

Namun, Administrator dapat mencetak laporan keuntungan atau pendapatan, dan bahkan faktur baik dari transaksi pelanggan atau transaksi tambahan stok.

# Usages

Setiap pengguna dapat mengakses dropdown profil mereka dengan mengklik gambar profil mereka atau atas kanan layar. Ini akan menampilkan tiga atau dua opsi tergantung pada hak istimewanya, dan sebagai administrator Anda dapat mengakses salah satunya.

### Register User

Mendaftarkan akun pengguna sangat mudah. Mereka dirancang untuk dilakukan setelah seseorang dipekerjakan ke dalam hierarki, dan admin harus menambahkan karyawan secara manual melalui formulir ini di akun mereka. Tentu saja, ada banyak admin yang menggunakan alat ini secara bersamaan.

Untuk menyelesaikan pendaftaran, administrator harus memilih salah satu dari tiga hak istimewa, salah satunya adalah:

```OPERATOR, EDP, ADMIN```

### Deleting An User

Jika Anda scroll ke bawah di dalam Halaman Daftar Pengguna, Anda dapat melihat daftar panjang di dalam tabel untuk setiap karyawan yang aktif. Jika salah satu karyawan meminta penghapusan akun mereka, sebagai administrator, Anda memiliki hak istimewa untuk menerima atau menolak permintaan tersebut.

Harap dicatat bahwa untuk alasan keamanan, kata sandi ditampilkan sebagai hash, bukan teks biasa.

### Reports

Pada navbar yang dapat diakses tepat di bawah header adalah dua tautan yang tersedia untuk administrator. Setelah mengklik tombol laporan, itu akan mengungkapkan dropdown laporan yang dapat dilihat dan dapat dipilih sesuai kebutuhan mereka:

``` Invoices, Stock Details, Profit Details ```

Invoices akan mengungkapkan detail pelanggan yang membeli produk di toko Anda. Ini juga akan menunjukkan operator yang telah melakukan transaksi, dan informasi lain yang tersedia dan berguna kepada administrator.

Stock Details akan mengungkapkan rincian toko yang membeli stok dari pabrik. Seperti sebelumnya, ini juga akan menampilkan operator yang telah melakukan transaksi, dan informasi lain yang tersedia dan berguna kepada administrator.

Profit Details hanya dapat diakses oleh administrator dan mereka dapat mengungkapkan banyak informasi tentang roda penggerak yang menjalankan toko atau perusahaan Anda, termasuk keuntungan atau kerugian dalam penjualan dan berbagai informasi lain yang tersedia. Chart permintaan produk juga tersedia dalam laporan ini.

Semua detail ini dapat dicetak dengan satu klik tombol di kanan atas layar.

