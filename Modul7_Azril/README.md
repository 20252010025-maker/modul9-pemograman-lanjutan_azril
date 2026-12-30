# Modul 7 - Inheritance dan Overriding pada Python

Repositori ini berisi contoh program Python untuk mempelajari **inheritance** (pewarisan) dan **overriding** (penimpaan metode) dalam konsep Object-Oriented Programming (OOP).

Materi ini cocok untuk pemula karena setiap file dibuat dengan contoh yang sederhana dan mudah dipahami.

## Materi yang Dipelajari

- Membuat *class* induk (superclass) dan *class* turunan (subclass)
- Pewarisan tunggal
- Pewarisan bertingkat
- Menggunakan metode dari *class* induk
- Menggunakan `super()` untuk memanggil konstruktor atau metode induk
- Mengubah perilaku metode pada subclass melalui overriding
- Perbedaan inheritance dan overriding
- Contoh kasus toko online dan rekening bank

## Struktur File

| File | Pembahasan |
| --- | --- |
| `KonsepInheritance.py` | Contoh dasar inheritance |
| `SingleInheritance.py` | Contoh pewarisan tunggal |
| `PewarisanBertingkat.py` | Contoh pewarisan dari beberapa tingkat |
| `SubclassdariSuperclass.py` | Cara membuat subclass dari superclass |
| `MetodeSuper().py` | Penggunaan metode `super()` |
| `KonsepOverriding.py` | Contoh dasar overriding |
| `OverridingMetode.py` | Cara menimpa metode pada subclass |
| `LatihanInheritance.py` | Latihan penggunaan inheritance |
| `LatihanOverriding.py` | Latihan penggunaan overriding |
| `OverloadingTidakDidukungPython.py` | Penjelasan bahwa Python tidak mendukung method overloading seperti beberapa bahasa lain |
| `StudiKasusOverriding.py` | Studi kasus perhitungan bunga rekening bank |
| `TokoOnlineInheritance.py` | Studi kasus produk elektronik dan pakaian |
| `TugasInheritance.py` | Tugas inheritance dengan class produk, buku, dan laptop |
| `TugasBankAccountOverriding.py` | Tugas overriding untuk menghitung bunga rekening bank |

## Persyaratan

- Python versi 3
- Tidak memerlukan instalasi library tambahan

Untuk mengecek apakah Python sudah terpasang, buka terminal atau Command Prompt lalu jalankan:

```bash
python --version
```

## Cara Menjalankan Program

1. Download atau clone repositori ini.
2. Buka folder `Modul7_Azril`.
3. Jalankan salah satu file menggunakan Python.

Contoh:

```bash
cd Modul7_Azril
python KonsepInheritance.py
```

Untuk mencoba file lain, ganti nama filenya:

```bash
python TugasInheritance.py
```

## Penjelasan Singkat

### Inheritance

Inheritance memungkinkan sebuah class mengambil sifat dan metode dari class lain.

```python
class Animal:
    def speak(self):
        print("Animal is speaking")

class Dog(Animal):
    pass

dog = Dog()
dog.speak()
```

Pada contoh di atas, `Dog` adalah subclass dari `Animal`. Karena `Dog` mewarisi `Animal`, objek `Dog` dapat menggunakan metode `speak()`.

### Overriding

Overriding digunakan jika subclass ingin membuat versi metode yang berbeda dari superclass.

```python
class BankAccount:
    def get_interest_rate(self):
        return 0.02

class SavingsAccount(BankAccount):
    def get_interest_rate(self):
        return 0.03
```

Metode `get_interest_rate()` pada `SavingsAccount` menggantikan metode dengan nama yang sama pada `BankAccount`.

## Catatan

- Jalankan file satu per satu untuk melihat hasilnya.
- Perhatikan isi dan nama class pada setiap file.
- Cobalah mengubah nilai atau menambahkan class baru untuk latihan.
