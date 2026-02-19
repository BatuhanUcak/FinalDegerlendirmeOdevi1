# # 🧠 TinyML Dinamik Tensor Uygulaması

![C](https://img.shields.io/badge/Language-C-blue.svg)
![Standard](https://img.shields.io/badge/Standard-C89-green.svg)

Bu proje, bellek kısıtlı cihazlarda (mikrodenetleyiciler, IoT cihazları vb.) makine öğrenmesi modellerini çalıştırmak için kullanılan **Quantization (Kuantizasyon/Sıkıştırma)** işlemini C dilinde temel düzeyde simüle eder. Ağır ve çok yer kaplayan `Float32` tensör verilerini, veri yapısını bozmadan `Int8` formatına dönüştürerek RAM üzerinde **%75 tasarruf** sağlar.

Özellikle akademik gereksinimler göz önüne alınarak tamamen **C89 (ANSI C)** standartlarında yazılmıştır. Tüm değişken tanımlamaları blok başlarında yapılmış ve dinamik bellek yönetimi güvenli bir şekilde ele alınmıştır.

## ✨ Özellikler

* **%75 Bellek Tasarrufu:** 32-bit kayan noktalı sayıları, 8-bit tam sayılara çevirerek aynı veriyi 4 kat daha az yer kaplayarak tutar.
* **C89 Standartlarına Tam Uyum:** Eski derleyiciler ve katı akademik kurallarla %100 uyumlu kodlama yapısı.
* **Dinamik Bellek Yönetimi (Heap):** `malloc` ile dinamik oluşturulan tensörler, `free` ile işletim sistemine temiz bir şekilde iade edilir (Memory-leak koruması).
* **Taşma Koruması (Overflow Protection):** Dönüştürülen değerlerin -128 ile +127 sınırlarının dışına çıkmasını engelleyen özel `clamp` mekanizması.

## ⚙️ Nasıl Çalışır?



Kuantizasyon algoritması temelde şu adımları izler:
1. Tensör içindeki **Minimum** ve **Maksimum** değerler bulunur.
2. Bu aralık, 8-bitin sınırlarına (-128 ile 127) bölünerek bir **Scale (Ölçek/Çarpan)** değeri hesaplanır.
3. Orijinal verideki sıfır noktasının, yeni Int8 dünyasında nereye denk geldiği **Zero Point** formülüyle bulunur.
4. Tüm elemanlar `(Gerçek Değer / Ölçek) + Sıfır Noktası` formülünden geçirilerek yuvarlanır ve yeni tensöre atanır.

## 🚀 Kurulum ve Kullanım

Projeyi derlemek için sisteminizde GCC (veya benzeri bir C derleyicisi) yüklü olmalıdır. Kod içerisinde `math.h` kütüphanesi kullanıldığı için derlerken `-lm` (matematik) parametresi eklenmelidir.

**Terminali açın ve şu komutları sırasıyla çalıştırın:**

```bash
# Kodu derlemek için (Linux/macOS):
gcc main.c -o tinyml_tensor -lm

# Windows (MinGW) kullanıyorsanız:
gcc main.c -o tinyml_tensor.exe

# Programı çalıştırmak için:
./tinyml_tensor







=== TinyML Dinamik Tensor Demo ===

[1] Float Tensor rastgele sayilarla dolduruluyor...
[2] Donusum Basliyor (32-bit Float -> 8-bit Int)...

--- Sikistirma (Quantization) Raporu ---
Bulunan Min: -49.1234, Max: 48.5678
Kullanilan Carpan (Scale): 0.383103, Sifir Noktasi: 0
Indeks [0] | Orijinal (Float):  12.3456  -->  Sikismis (Int8):   32
... (geri kalani da benzer sekilde donusturuldu)
----------------------------------------

[3] SONUC VE BELLEK KARSILASTIRMASI:
Normal Boyut (Float32) : 256 byte
Sikismis Boyut (Int8)  : 64 byte
Tasarruf Orani         : %75 (Ayni veriyi 4 kat daha az yer kaplayarak tuttuk!)
