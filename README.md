# 🐾 Sistem Pengelolaan Hewan di Kebun Binatang – PHP OOP

Project ini merupakan implementasi **Object-Oriented Programming (OOP)** dalam bahasa PHP dengan tema **Sistem Pengelolaan Hewan di Kebun Binatang**.  
Program ini dibuat untuk menggambarkan bagaimana hewan-hewan dikelola menggunakan konsep kelas dan objek.

---

## 📘 Deskripsi Program
Program ini dibuat untuk memenuhi tugas mata kuliah **Pemrograman Berorientasi Objek (OOP)** dengan ketentuan sebagai berikut:

1. Membuat class induk (`Hewan`) yang memiliki minimal:
   - 2 properti (contoh: `id`, `nama`)
   - 1 method umum (`displayInfo()`)

2. Membuat class turunan dari `Hewan`, yaitu:
   - `Mamalia`
   - `Burung`

3. Menerapkan konsep OOP:
   - **Encapsulation:** menggunakan access modifier (`public`, `protected`, `private`) serta getter/setter.
   - **Inheritance:** class `Mamalia` dan `Burung` mewarisi class `Hewan`.
   - **Polymorphism:** method `displayInfo()` dioverride di class turunan untuk menampilkan informasi berbeda.
   - **Constructor:** digunakan untuk menginisialisasi data objek hewan.

4. Menampilkan hasil program di halaman `index.php` dengan cara memanggil beberapa objek dari class yang dibuat, lalu menampilkan hasilnya di browser menggunakan `echo`.

---

## 🧠 Konsep OOP yang Diterapkan

| Konsep | Implementasi |
|--------|---------------|
| **Encapsulation** | Properti `nama`, `jenis`, dan `asal` dibuat `private`, dengan method `get` dan `set` untuk mengaksesnya. |
| **Inheritance** | `Mamalia` dan `Burung` mewarisi class `Hewan`. |
| **Polymorphism** | Method `displayInfo()` dioverride untuk menampilkan informasi spesifik sesuai jenis hewan. |
| **Constructor** | Digunakan untuk menginisialisasi nilai properti setiap objek hewan. |

---

## 🧩 Contoh Objek yang Dibuat
```php
$hewan1 = new Mamalia("Harimau", "Sumatera");
$hewan2 = new Burung("Elang", "Kalimantan");

$hewan1->displayInfo();
$hewan2->displayInfo();
