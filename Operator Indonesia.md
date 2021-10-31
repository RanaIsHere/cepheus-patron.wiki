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

3. Operator =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Description

Pengguna dengan hak operator hanya dapat digunakan untuk memproses informasi selama transaksi baik dari pelanggan atau dari membeli persediaan untuk item tertentu. Operator diizinkan untuk mencetak faktur transaksi mereka, meskipun operator tidak perlu mencetak faktur untuk pemasok.

Oleh karena itu, diperlukan adanya Operator untuk menjalankan toko. Ada sedikit kemungkinan terjadi kesalahan dalam transaksi karena informasi dipilih sepenuhnya oleh tombol dan angka.

# Usages

Operator adalah karyawan berbasis sipil, sehingga tingkat hak istimewa mereka dalam sistem sangat minimal, meskipun mereka sangat diperlukan dan diperlukan untuk menjalankan seluruh sistem melalui penjualan dan penyediaan stok.

Jika Operator mengklik ikon profil mereka, mereka hanya akan melihat dua opsi, yaitu pengaturan dan keluar. Semua hak istimewa Operator hanya terbatas pada navbar di bawah header, di mana mereka adalah:

```Home, Transactions, Supply, Reports```

Pastikan data yang Anda isikan sudah persis benar.

## Transactions

Ada dua jenis transaksi yang berbeda dalam aplikasi ini, tetapi yang pertama dan terpenting adalah transaksi antara pasar dan pelanggan, dan ini disorot di sini. Untuk menjual barang, stok harus di atas nol dan terlihat di tabel toko di bawah.

Untuk menjual suatu barang, Operator diharuskan memilih patron yang saat ini mereka layani sebagai bagian dari pos mereka. Karena kemungkinan besar ada banyak pelanggan di toko anda, Anda dapat mencari pelanggan dengan nama mereka.

Saat memilih patron, Anda diminta untuk memilih barang yang ingin dibeli pelanggan dari toko Anda. Cukup mengklik tombol 'Add to Cart' akan menambahkannya ke tabel di paling kanan, di mana Anda dapat mengontrol jumlah item. Pastikan jumlah ini sama dengan keranjang di sisi patron.

Setelah Anda mengubah jumlahnya, Anda dapat melihat total harga dan jumlah barang di keranjang di panel formulir kiri. Harga total dihitung dengan sub-total item berdasarkan kuantitas, dan jumlah item tidak termasuk kuantitas item.

Setelah semua informasi dari pihak patron telah ditambahkan ke transaksi, jangan ragu untuk di submit dan itu akan mengarahkan Anda secara otomatis ke faktur transaksi. Untuk informasi lebih lanjut tentang faktur (Invoices), jangan ragu untuk memeriksa bagian di paling bawah.

## Supply

Secara default, menambahkan item dari sisi EDP tidak akan memiliki nilai stok item. Dengan demikian, permintaan pemasok diperlukan agar pelanggan dapat membeli barang dari toko Anda. Permintaan pemasok membutuhkan pemasok (Supplier) agar transaksi dapat bekerja, dan ini berasal dari hak istimewa EDP.

Konsultasikan dengan pengguna EDP, atau masuk ke akun EDP untuk menambahkan detail yang diperlukan ini.

Untuk memasukan suatu barang, agak mirip dengan formulir transaksi dengan beberapa perbedaan. Hal pertama yang perlu dilakukan Operator adalah memilih pemasok dari panel meja yang terletak di kanan. Anda dapat mencari pemasok di tabel ini mirip dengan tabel patron di bagian sebelumnya.

Setelah Anda memilih pemasok, Anda harus memilih item yang membutuhkan stok baru. Cukup klik tombol Resupply, dan ini akan langsung memilih item tersebut. Anda dapat melihat bahwa itu telah dipilih dari panel formulir kiri, namun, sebelum Anda dapat meminta stok baru.

Anda perlu menentukan jumlah stok yang ingin Anda minta, karena ada kesalahan teknis, Anda harus menggunakan panah atas dan bawah di sebelah kanan input setelah Anda mengarahkan kursor di atasnya. Sebagai default, permintaan harus memiliki minimal 5 kuantitas.

Total harga akan dihitung secara otomatis di bawah input. Setelah Anda puas dengan informasi permintaan stok, cukup klik tombol 'Add Supply' untuk mengirimkan permintaan. Ini akan secara otomatis menambahkan stok ke item, dan itu terlihat pada tabel di bawah ini.

## Invoices

Dengan hak Operator, pengguna dibolehkan untuk mencetak rincian transaksi baik dalam bentuk transaksi patron atau transaksi permintaan stok. Seperti biasa, laporan ini dapat diakses dari tombol Reports dari navbar dengan dua opsi yang tersedia untuk Operator.

```Invoices, Stock Details```

Invoices akan memungkinkan operator untuk memeriksa dan mencetak transaksi yang telah dilakukan lembur dengan banyak pelanggan. Anda dapat menemukan faktur tertentu dengan mencari ID Faktur tertentu, dan biasanya, pelanggan akan diberikan faktur di akhir transaksi mereka, sehingga, jika diperlukan, pelindung dapat menghubungi operator untuk memeriksa faktur mereka.

Stock Details akan memungkinkan operator untuk memeriksa dan mencetak transaksi yang telah dilakukan lembur dengan banyak pemasok, dan banyak item. Anda juga dapat menemukan detail faktur tertentu dengan kode koleksi, dan di dalam detail stok ini berisi informasi tentang item dan stok yang ditambahkan.