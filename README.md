# YZM101 - Ödev: Algoritma ve Dokümantasyon


Öğrenci Adı Soyadı:Kaan Ahmet YILMAZ


Seçilen Senaryo: Senaryo B (Öğrenci Not Değerlendirme): Vize ve final notlarını alıp ağırlıklı
ortalamayı hesaplayan, 40 altı ise "Kaldı", üstü ise harf notu aralığını belirten
sistem.



## 1. Problem Tanımı ve Süreç

Bu sistem, bir öğrencinin dönem içi vize ve dönem sonu final sınavı notlarını girdi olarak alarak ağırlıklı başarı ortalamasını (%40 vize, %60 final) hesaplar. Hesaplanan ortalama 40 puanın altındaysa doğrudan "Kaldı (FF)" sonucunu üretir; 40 ve üzerindeyse ortalamanın bulunduğu puan dilimine göre karşılık gelen harf notu aralığını çıktı olarak verir.

## 2. Sözde Kod (Pseudocode)

```text
BAŞLA
  GİRDİ: vize_notu, final_notu
  ortalama = (vize_notu * 0.40) + (final_notu * 0.60)
  EĞER (ortalama < 40) İSE: ÇIKTI: "Kaldı (FF)"
  DEĞİLSE EĞER (ortalama >= 85) İSE: ÇIKTI: "AA / BA"
  DEĞİLSE EĞER (ortalama >= 70) İSE: ÇIKTI: "BB / CB / CC"
  DEĞİLSE EĞER (ortalama >= 50) İSE: ÇIKTI: "DC / DD"
  DEĞİLSE: ÇIKTI: "FD (40–49 Aralığı)"
BİTİR
```

## 3. Akış Şeması (Flowchart)

https://github.com/kaanylm07/yzm101-odev/blob/main/ak%C4%B1%C5%9F%20%C5%9Femas%C4%B1.png


## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

- **Akış Şeması Aracı:** draw.io
- **Kısa Değerlendirme:** 40 puan alt sınırını ayrı bir karar bloğu olarak ayırıp kalan harf notu aralıklarını akış şemasında çakışmasız şekilde hizalamak en çok dikkat gerektiren aşamaydı. Doğru karar sırasını kurduktan sonra sözde kod ile şema birebir örtüştü.


## 5. GitHub Depo Bağlantısı

https://github.com/kaanylm07/yzm101-odev
