### Tipe Data Number

1. Integer Number

| Tipe Data |Min |Max|Size|Default|
|----------------|------|------|------|-----------|
| byte|-128|127|1 bytes|0|
|short|-32,768|32,767|2 bytes|0|
|int|-2,147,483,648|2,147,483,647|4 bytes|0| 
|long|-9,223,372,036,854,775,808|9,223,372,036,854,775,807|8 bytes|0|

2. Floating Point Number 

| Tipe Data |Min |Max|Size|Default|
|----------------|------|------|------|-----------|
|float|3.4e-038|3.4e+038|4 bytes|0.0|
|double|1.7e-308|1.7e+308|8 bytes|0.0|

### Literals Number (Integer Literal)
Memberi nilai dengan tipe data bilangan bulat (Integer) seperti byte, short, int, dan long. Ada tiga bentuk bilangan bulat yaitu desimal (decimal), oktal (octal) dan heksadesimal (hexadecimal).

- Desimal adalah bilangan basis sepuluh (10), yang biasa kita gunakan sehari-hari untuk berhitung, yang terdiri dari angka 0, 1, 2, 3, 4, 5, 6, 7, 8, dan 9. Contoh, 100, 186, 999. Dalam kode program ditulis apa adanya.
- Oktal adalah bilangan basis delapan (8), yang hanya terdiri dari angka 0, 1, 2, 3, 4, 5, 6, dan 7. Contoh, 14, 77, 64. Dalam kode program ditulis dengan awalan (prefix) 0 kemudian diikuti dengan nilai. Contoh, 012, 077, 0567.
- Heksadesimal adalah bilangan berbasis enam belas (16), yang terdiri dari 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, dan F. Contoh, 9F, FF, 1D, 3E7. Dalam kode program ditulis dengan awalan (prefix) 0x atau 0X diikuti dengan nilai. Contoh, 0xFF, 0X3E7, 0x1D. Nilai heksadesimal tidak case sensitive, sehingga f dengan F dianggap sama.

>int decimalInt = 34;
>int hexaDecimal = 0xFFFFFF;
>int binaryDecimal = 0b10101010;

### Underscore

Di Java SE 7 dan yang lebih baru, sejumlah karakter garis bawah (_) dapat muncul di mana saja di antara digit dalam literal numerik. Fitur ini memungkinkan Anda, misalnya, untuk memisahkan kelompok digit dalam literal numerik, yang dapat meningkatkan keterbacaan kode Anda.

`int amount = 1_000_000_000;`

### Konversi Tipe Data Number

- Widening Casting (Otomatis) : byte -> short -> int -> long -> float -> double
- Narrowing Casting (Manual) : double -> float -> long -> int -> short -> byte

NB: Narrowing Casting (Manual) berpotensi _[number overflow](https://en.wikipedia.org/wiki/Integer_overflow)_

[Git Commit](https://github.com/KangSDhi/belajar-java-dasar/commit/e0041e396abd5371860fb4e252f7a630db5d5a93)
