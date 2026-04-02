# Implementasi-Stateful-dan-Stateles-Widget_p4_2306003

# Flutter Stateful & Stateless Widget

##  Deskripsi
Project Flutter sederhana untuk memahami penggunaan **Stateless Widget** dan **Stateful Widget**.  
Aplikasi menampilkan produk dengan fitur **tambah/kurang jumlah** serta menghitung total harga secara otomatis.


##  Fitur
- Menampilkan nama & gambar produk
- Counter (+ / -) untuk jumlah barang
- Total harga otomatis (`qty × price`)


##  Penjelasan

###  Stateless Widget (MyApp)
- Digunakan sebagai root aplikasi
- Tidak memiliki perubahan data (statis)
- Menerima parameter melalui constructor

###  Stateful Widget (NumberScreen)
- Digunakan untuk data yang bisa berubah
- Menyimpan state:
  - `qty` (jumlah barang)
  - `price` (harga satuan)

###  setState()
Digunakan untuk memperbarui UI saat data berubah.

Contoh:
```dart
setState(() {
  qty++;
});
