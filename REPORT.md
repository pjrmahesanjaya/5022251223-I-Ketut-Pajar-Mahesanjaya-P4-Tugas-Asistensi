### Deskripsi Program

Program ini digunakan untuk menghitung bunga dalam bank. Pada program awal terdapat beberapa kesalahan pada penggunaan `typedef`, `struct`, dan pointer yang menyebabkan hasil perhitungan tidak sesuai atau bahkan tidak bisa dikompilasi. Setelah dilakukan perbaikan, program dapat berjalan dengan baik untuk menghitung bunga sederhana maupun bunga majemuk.

### Kesalahan Awal

* Variabel struct didefinisikan dengan nama `Rekenin` (typo), sedangkan di bagian lain program digunakan `Rekening`.
  → Mengakibatkan error "unknown type name ‘Rekening’" saat kompilasi.
* Typo pada enum assignment: kode menggunakan `SIMPL` padahal enum didefinisikan `SIMPLE`.
* Fungsi `pow()` digunakan tanpa menambahkan library `<math.h>`.
* Parameter struct tidak dipanggil secara konsisten dengan pointer.
* Output bunga tidak ditampilkan dengan format yang benar.

### Perbaikan yang Dilakukan

* Mengganti nama struct dari `Rekenin` → `Rekening` agar konsisten.
* Memperbaiki assignment enum dari `SIMPL` → `SIMPLE`.
* Menambahkan `#include <math.h>` agar fungsi `pow()` dikenali saat kompilasi.
* Mengubah pemanggilan fungsi agar berbasis pointer (`const Rekening *r`) sehingga lebih efisien.
* Memperbaiki format output agar hasil bunga dan saldo akhir tampil sesuai harapan.

### Hasil Akhir

Setelah perbaikan, program berhasil menghitung bunga bank (baik sederhana maupun majemuk) dengan benar, mengalokasikan memori dinamis untuk data nasabah, dan menampilkan ringkasan perhitungan secara rapi.

### Cara Kerja Program

1. Program meminta jumlah nasabah dari pengguna.
2. Data tiap nasabah (nama, saldo awal, bunga, tahun, tipe bunga, dan kapitalisasi) dimasukkan.
3. Jika bunga sederhana → dihitung dengan rumus **A = P + P * r * t**.
   Jika bunga majemuk → dihitung dengan rumus **A = P * (1 + r/n)^(n*t)**.
4. Ringkasan hasil ditampilkan untuk setiap nasabah.
5. Program menghapus alokasi memori dengan `free()` sebelum selesai.

### Konsep Typedef, Struct, dan Pointer

* **typedef** digunakan untuk membuat nama tipe baru yang lebih ringkas dan mudah digunakan.
* **struct** dipakai untuk mengelompokkan data nasabah seperti nama, saldo, bunga, dan tipe bunga ke dalam satu kesatuan.
* **pointer** digunakan agar fungsi tidak perlu menerima salinan seluruh struct, melainkan hanya alamat memori, sehingga lebih efisien dan memudahkan manipulasi data.

### Alasan Perubahan

* Nama struct (`Rekenin` → `Rekening`) diperbaiki agar sesuai dengan pemanggilan fungsi.
* Enum assignment (`SIMPL` → `SIMPLE`) disesuaikan agar sesuai definisi awal.
* `#include <math.h>` ditambahkan agar fungsi `pow()` tidak error saat compile.
* Pemanggilan struct menggunakan pointer dipilih untuk mengurangi overhead dan memudahkan akses data.
* Format output diperbaiki agar hasil bunga dan saldo akhir jelas terbaca.

### Contoh Input/Output

Input:

Saldo awal: 1000000
Bunga: 5
Tahun: 1
Tipe bunga: sederhana

Output:

Bunga yang diperoleh: 50000
Saldo akhir: 1050000