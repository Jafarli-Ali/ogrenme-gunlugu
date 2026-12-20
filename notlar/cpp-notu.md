# C++ İşaretçiler ve Bellek Yönetimi

## Nerede karşılaştım?
C++ dersinde dinamik bellek yönetimi ve değişkenlerin bellekte tutulma şeklini çalışırken karşılaştım.

## Ne öğrendim?
Bir işaretçinin başka bir değişkenin bellek adresini tuttuğunu, adres operatörü (&) ile bir değişkenin adresine ulaşıldığını ve dereference operatörü (*) ile o adresteki değere erişilip değiştirilebildiğini öğrendim.

## Örnek
```cpp
int sayi = 42;
int* ptr = &sayi;

// ptr değişkeni sayi değişkeninin adresini tutar
// *ptr ifadesi sayi'nin değerini (42) verir
