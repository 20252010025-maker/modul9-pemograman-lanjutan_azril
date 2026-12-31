# Modul 9 - Operator Overloading dengan Python

Repository ini berisi kumpulan contoh dan latihan Python untuk mempelajari **operator overloading**. Operator overloading adalah cara membuat objek buatan sendiri dapat menggunakan operator seperti `+`, `-`, `*`, dan `/`.

Project ini dibuat untuk memudahkan pemula memahami:
- magic methods atau dunder methods;
- penggunaan operator pada objek;
- penjumlahan, pengurangan, perkalian, dan pembagian objek;
- penyederhanaan bilangan rasional.

## Daftar File

| File | Pembahasan |
| --- | --- |
| `Latihan_OperatorOverloadingVektor3D.py` | Operasi penjumlahan, pengurangan, dan perkalian pada vektor tiga dimensi |
| `MagicMethodsOverloadOperator.py` | Contoh operator overloading pada kelas `Vector` dua dimensi |
| `ObjekMenggunakanOperator.py` | Perkalian dan pembagian objek `Matrix` dengan pengecekan pembagian nol |
| `StudiKasus.py` | Penjumlahan, pengurangan, dan perkalian bilangan kompleks |
| `Tugas_KelasBilanganRasional.py` | Operasi aritmetika pada bilangan rasional beserta penyederhanaan pecahan |

## Konsep Magic Method

Magic method adalah metode khusus dengan nama diawali dan diakhiri dua garis bawah (`__`). Contoh:

| Operator | Magic Method | Contoh |
| --- | --- | --- |
| `+` | `__add__()` | Menjumlahkan dua objek |
| `-` | `__sub__()` | Mengurangkan dua objek |
| `*` | `__mul__()` | Mengalikan dua objek |
| `/` | `__truediv__()` | Membagi dua objek |
| Menampilkan teks | `__str__()` | Mengatur hasil yang tampil saat `print()` |

## Persyaratan

- Python versi 3
- Terminal atau Command Prompt
- Tidak memerlukan library tambahan

Periksa apakah Python sudah terpasang:

```bash
python --version
```

## Cara Menjalankan

1. Buka terminal atau Command Prompt.
2. Masuk ke folder project:

```bash
cd "Modul9_Azril"
```

3. Jalankan salah satu file yang ingin dipelajari:

```bash
python Latihan_OperatorOverloadingVektor3D.py
python MagicMethodsOverloadOperator.py
python ObjekMenggunakanOperator.py
python StudiKasus.py
python Tugas_KelasBilanganRasional.py
```

Kamu juga dapat menjalankan file satu per satu untuk melihat perbedaan hasil dari setiap contoh.

## Contoh Hasil

Contoh pada `MagicMethodsOverloadOperator.py` akan membuat dua objek vektor, kemudian menjumlahkan dan mengurangkannya:

```python
v1 = Vector(2, 3)
v2 = Vector(1, 5)

print(v1 + v2)  # Vector(3, 8)
print(v1 - v2)  # Vector(1, -2)
```

Pada contoh ini, Python menjalankan method `__add__()` dan `__sub__()` yang sudah dibuat di dalam kelas `Vector`.

## Pembahasan Singkat

### Vektor
Vektor dijumlahkan atau dikurangkan berdasarkan komponen pada posisi yang sama. Pada vektor tiga dimensi, setiap objek memiliki nilai `x`, `y`, dan `z`.

### Matriks
Pada contoh sederhana ini, kelas `Matrix` menyimpan satu nilai. Program menghitung perkalian dan pembagian dua nilai objek. Pembagian oleh nol akan menghasilkan pesan error.

### Bilangan Kompleks
Bilangan kompleks terdiri dari bagian real dan bagian imajiner. Contoh operasi pada kode menggunakan rumus perkalian:

```text
(a + bi) * (c + di) = (ac - bd) + (ad + bc)i
```

### Bilangan Rasional
Bilangan rasional disimpan sebagai pembilang dan penyebut. Contohnya, `1/2` mempunyai pembilang `1` dan penyebut `2`. Hasil operasi langsung disederhanakan menggunakan fungsi `gcd`.

## Alur Belajar yang Disarankan

1. Pelajari `MagicMethodsOverloadOperator.py`.
2. Lanjutkan ke `Latihan_OperatorOverloadingVektor3D.py`.
3. Lihat contoh penggunaan operator perkalian dan pembagian pada `ObjekMenggunakanOperator.py`.
4. Pelajari studi kasus bilangan kompleks pada `StudiKasus.py`.
5. Kerjakan ulang `Tugas_KelasBilanganRasional.py`.

## Catatan

- Jalankan file dari terminal supaya hasil `print()` mudah dilihat.
- Jika muncul `ModuleNotFoundError`, pastikan tidak ada library yang harus diinstal untuk contoh ini.
- Pastikan nama file dan nama folder ditulis dengan benar agar Python dapat menemukan file yang dijalankan.
