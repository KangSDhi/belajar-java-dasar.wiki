## Tipe Data Number

### Integer Number

| Tipe Data |Min |Max|Size|Default|
|----------------|------|------|------|-----------|
| byte|-128|127|1 bytes|0|
|short|-32,768|32,767|2 bytes|0|
|int|-2,147,483,648|2,147,483,647|4 bytes|0| 
|long|-9,223,372,036,854,775,808|9,223,372,036,854,775,807|8 bytes|0|

### Kode : Integer Number

```java
byte iniByte = 100;
short iniShort = 1000;
int iniInt = 1000000;
long iniLong = 1000000;
long iniLong2 = 1000000;
```

### Floating Point Number 

| Tipe Data |Min |Max|Size|Default|
|----------------|------|------|------|-----------|
|float|3.4e-038|3.4e+038|4 bytes|0.0|
|double|1.7e-308|1.7e+308|8 bytes|0.0|

### Kode : Floating Point Number

```java
float iniFloat = 10.12F;
double iniDouble = 12.2424;
```

### Kode : Literals

```java
int decimalInt = 25;
int hexInt = 0xA132B;
int binInt = 0b01010101;
```

### Kode : Underscore
```java
long balance = 1_000_000_000_000L;
int sum = 60_000_000;
```
### Konversi Tipe Data Number
* Widening Casting (Otomatis) : byte->short->int->long->float->double
* Narrowing Casting (Manual) : double->float->long->int->char->short->byte

### Kode : Konversi Tipe Data Number

```java
byte iniByte = 10;
short iniShort = iniByte;
int iniInt = iniShort;
long iniLong = iniInt;
float iniFloat = iniLong;
double iniDouble = iniFloat;

float iniFloat2 = (float) iniDouble;
long iniLong2 = (long) iniFloat2;
int iniInt2 = (int) iniLong2;
short iniShort2 = (short) iniInt2;
```




[Git Commit Reference](https://github.com/KangSDhi/belajar-java-dasar/commit/e0041e396abd5371860fb4e252f7a630db5d5a93)
