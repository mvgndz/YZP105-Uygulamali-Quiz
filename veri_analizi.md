# Görev 1: Veri Analizi

Bu dosyada üniversitenin spam tespit sisteminin verdiği kararlar sayılara dökülmüş, ardından sistemin ne kadar güvenilir olduğu dört olasılık üzerinden incelenmiştir.

## 1. Seçilen Veri Seti

**Öğrenci numarası son rakam aralığı:** 6-7

| Veri | Değer |
|---|---:|
| Toplam e-posta | 300 |
| Gerçek spam | 60 |
| Spam olarak işaretlenen | 80 |
| Tespit edilemeyen gerçek spam (FN) | 12 |

## 2. Adım Adım Hesaplamalar

Kullanılan kısaltmalar ("pozitif" burada "spam" demektir):

| Kısaltma | Türkçe karşılığı | Bu problemdeki anlamı |
|---|---|---|
| TP (True Positive) | Doğru Pozitif | Spam olan ve spam olarak işaretlenen e-posta |
| FP (False Positive) | Yanlış Pozitif | Normal olduğu hâlde spam olarak işaretlenen e-posta |
| TN (True Negative) | Doğru Negatif | Normal olan ve normal kabul edilen e-posta |
| FN (False Negative) | Yanlış Negatif | Spam olduğu hâlde normal kabul edilen e-posta |

### 2.1. Doğru tespit edilen spam e-posta (TP, Doğru Pozitif)

60 gerçek spamın 12'si kaçırıldığına göre kalanı yakalanmıştır.

```text
TP = Gerçek spam − Tespit edilemeyen spam (FN)
TP = 60 − 12
TP = 48
```

### 2.2. Gerçek normal e-posta sayısı (TN + FP)

```text
Gerçek normal = Toplam e-posta − Gerçek spam
Gerçek normal = 300 − 60
Gerçek normal = 240
```

### 2.3. Yanlışlıkla spam olarak işaretlenen normal e-posta (FP, Yanlış Pozitif)

Sistem 80 e-postayı spam olarak işaretlemiştir. Bunların 48'i gerçekten spamdır, kalanı normal e-postadır.

```text
FP = Spam olarak işaretlenen − TP
FP = 80 − 48
FP = 32
```

### 2.4. Doğru sınıflandırılan normal e-posta (TN, Doğru Negatif)

```text
TN = Gerçek normal − FP
TN = 240 − 32
TN = 208
```

### 2.5. Sağlama

| Kontrol | İşlem | Beklenen | Sonuç |
|---|---|---:|:---:|
| TP + FP + TN + FN = Toplam e-posta | 48 + 32 + 208 + 12 = 300 | 300 | ✅ |
| TP + FN = Gerçek spam | 48 + 12 = 60 | 60 | ✅ |
| TP + FP = Spam olarak işaretlenen | 48 + 32 = 80 | 80 | ✅ |

## 3. Sınıflandırma Sonuçları

### 3.1. Özet tablo

| Sonuç | Adet | Sistemin kararı doğru mu? |
|---|---:|:---:|
| Doğru tespit edilen spam (TP) | 48 | Evet |
| Yanlışlıkla spam olarak işaretlenen normal e-posta (FP) | 32 | Hayır |
| Doğru sınıflandırılan normal e-posta (TN) | 208 | Evet |
| Tespit edilemeyen spam (FN) | 12 | Hayır |
| **Toplam** | **300** | **256 doğru, 44 hatalı** |

### 3.2. Karışıklık Matrisi (Confusion Matrix)

| | Tahmin: Spam | Tahmin: Normal | Satır toplamı |
|---|:---:|:---:|:---:|
| **Gerçek: Spam** | **TP = 48** | **FN = 12** | 60 |
| **Gerçek: Normal** | **FP = 32** | **TN = 208** | 240 |
| **Sütun toplamı** | 80 | 220 | **300** |

Satırlar e-postanın gerçekte ne olduğunu, sütunlar sistemin ne dediğini gösterir. Doğru kararlar TP ve TN hücrelerinde, hatalar FN ve FP hücrelerindedir.

## 4. Olasılık Hesaplamaları

### 4.1. Bir e-postanın gerçekten spam olma olasılığı (Önsel Olasılık / Prevalence)

```text
P(Spam) = Gerçek spam / Toplam e-posta
        = 60 / 300
        = 0,2000
        = %20,00
```

**Yorum:** Üniversiteye gelen her 5 e-postadan 1'i spamdır. Bu oran, sistem devreye girmeden önce rastgele seçilen bir e-posta için bildiğimiz başlangıç olasılığıdır.

### 4.2. Gerçek bir spamın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall)

```text
P(İşaretlendi | Spam) = TP / (TP + FN)
                      = 48 / 60
                      = 0,8000
                      = %80,00
```

**Yorum:** Sistem her 10 spamdan 8'ini yakalamaktadır. Kalan 12 spam (%20,00), öğrenci veya personelin gelen kutusuna ulaşmıştır; bunların arasında sahte şifre yenileme mesajları da bulunabilir.

### 4.3. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision)

```text
P(Spam | İşaretlendi) = TP / (TP + FP)
                      = 48 / 80
                      = 0,6000
                      = %60,00
```

**Yorum:** Spam klasöründeki her 10 e-postadan yalnızca 6'sı gerçekten spamdır, 4'ü normaldir. Bu nedenle spam klasörü kontrol edilmeden silinirse sınav veya burs duyurusu gibi önemli mesajlar kaybolabilir.

### 4.4. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (Yanlış Pozitif Oranı / FPR)

```text
P(İşaretlendi | Normal) = FP / (FP + TN)
                        = 32 / 240
                        = 0,1333...
                        ≈ %13,33
```

**Yorum:** Yaklaşık her 7-8 normal e-postadan 1'i yanlışlıkla spam klasörüne gitmektedir. Bir öğretim elemanının ders duyurusu 240 öğrenciye ayrı ayrı gönderilse ve hata oranı aynı kalsa, yaklaşık 32 öğrenci duyuruyu gelen kutusunda göremezdi.

### 4.5. Sonuçların özeti

| Olasılık | Teknik ad | Kesir | Ondalık | Yüzde |
|---|---|:---:|:---:|:---:|
| Bir e-postanın spam olması | Prevalence | 60 / 300 | 0,2000 | %20,00 |
| Spamın yakalanması | Recall | 48 / 60 | 0,8000 | %80,00 |
| İşaretlenen e-postanın gerçekten spam olması | Precision | 48 / 80 | 0,6000 | %60,00 |
| Normal e-postanın yanlışlıkla işaretlenmesi | FPR | 32 / 240 | 0,1333 | %13,33 |

## 5. Sözlü Savunma Notu

> [!NOTE]
> **Recall ve Precision farkı:** İki oranın payı aynıdır (TP = 48), paydaları farklıdır. Recall "60 gerçek spamın kaçını yakaladım?" diye sorar (%80,00); Precision "spam dediğim 80 e-postanın kaçında haklıydım?" diye sorar (%60,00).
>
> **Accuracy neden tek başına yanıltıcıdır?** Doğruluk (48 + 208) / 300 = 256 / 300 ≈ %85,33'tür ve ilk bakışta iyi görünür. Ancak e-postaların %80,00'i zaten normal olduğundan, hiçbir spamı yakalamayıp her e-postaya "normal" diyen bir sistem bile 240 / 300 = %80,00 doğruluk alırdı. Yani %85,33, hem 12 spamın kaçtığını hem de spam klasörünün %40,00'ının normal e-postalardan oluştuğunu gizler.
