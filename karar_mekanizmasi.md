# Görev 3: Karar Mekanizması

Bu dosyada aynı spam skorlarını farklı eşiklerle yorumlayan iki sistem tasarlanmış, sonuçları karşılaştırılmış ve üniversite için uygun olanı seçilmiştir.

**Öğrenci numarası son rakam aralığı:** 6-7

## 1. Verilen Spam Skorları

| E-posta | A | B | C | D | E | F |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Spam skoru | %98 | %85 | %67 | %52 | %29 | %8 |

## 2. Sistemlerin Tanımı

Her iki sistemde de üç karar vardır:

- **Spam:** E-posta spam klasörüne taşınır.
- **İnsan Kontrolü:** E-posta "şüpheli" olarak bekletilir, alıcıya bilgi verilir ve yetkili bir görevli inceler.
- **Normal E-posta:** E-posta gelen kutusuna ulaşır.

### Sistem 1: Daha fazla spam engellemeyi amaçlayan sistem

- **Amaç:** Kaçan spam sayısını (FN) azaltmak.
- **Eşik gerekçesi (`s`: spam skoru):** %65 ≤ s ≤ %100 aralığındaki skor, spam ihtimalinin belirgin biçimde ağır bastığı kabul edilerek doğrudan engellenir. Normal bölgesi %0 ≤ s < %25 ile dar tutulur; böylece az şüpheli e-postalar bile kontrol edilmeden gelen kutusuna geçemez.
- **Risk:** Daha çok normal e-posta yanlışlıkla engellenebilir (FP artar).

### Sistem 2: Normal e-postaların engellenmesini azaltmayı amaçlayan sistem

- **Amaç:** Yanlışlıkla engellenen normal e-posta sayısını (FP) azaltmak.
- **Eşik gerekçesi (`s`: spam skoru):** Otomatik engelleme yalnızca %90 ≤ s ≤ %100 aralığında, yani çok güçlü şüphe durumunda yapılır. %50 ≤ s < %90 aralığında model spam ihtimalini en az yarı yarıya görür, ancak otomatik engelleme için yeterince emin değildir; son kararı insan verir. %0 ≤ s < %50 aralığında normal olma ihtimali daha yüksek görüldüğünden e-posta teslim edilir.
- **Risk:** Düşük skor alan bazı spamlar gelen kutusuna ulaşabilir (FN artar).

### Karar eşikleri

`s`, e-postanın spam skorudur.

| Karar | Sistem 1 | Sistem 2 |
|---|:---:|:---:|
| **Spam** | %65 ≤ s ≤ %100 | %90 ≤ s ≤ %100 |
| **İnsan Kontrolü** | %25 ≤ s < %65 | %50 ≤ s < %90 |
| **Normal E-posta** | %0 ≤ s < %25 | %0 ≤ s < %50 |

> **Sistem 2 için ek kural:** Normal kararı verilmeden önce ek içerik kuralı uygulanır. Şifre, kimlik veya ödeme bilgisi isteyen ya da acil dille bağlantıya yönlendiren e-posta, skoru düşük olsa bile insan kontrolüne alınır (bkz. Bölüm 4). A-F e-postalarının içeriği verilmediği için aşağıdaki kararlar yalnızca skora göredir.

Eşik değerleri veriden hesaplanmamıştır; amaca göre seçilmiş başlangıç değerleridir. Gerçek kullanımdan önce skoru ve gerçek türü bilinen e-postalarla denenip ayarlanmaları gerekir.

Sınır değerleri tek bir bölgeye aittir. Örneğin Sistem 1'de %64,9 insan kontrolüne, tam %65 ise spam bölgesine girer. Sistem 2'de de %89,9 insan kontrolüne, tam %90 ise spam bölgesine girer. Böylece %0-%100 arasında boşluk veya çakışma kalmaz.

## 3. Karşılaştırmalı Karar Tablosu

| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı | Değişim / Yorum |
|:---:|:---:|---|---|---|
| A | %98 | Spam | Spam | Değişmedi. Skor iki sistemin de spam eşiğinin üzerindedir. |
| B | %85 | Spam | İnsan Kontrolü | **Değişti.** Sistem 2, %90'a ulaşmayan skorda otomatik engelleme yapmaz. |
| C | %67 | Spam | İnsan Kontrolü | **Değişti.** Sistem 1'in eşiğini yalnızca 2 puan aşmıştır; yanlış engelleme riski göz ardı edilemez. |
| D | %52 | İnsan Kontrolü | İnsan Kontrolü | Değişmedi. Skor ortadadır ve iki sistem de belirsiz kabul eder. |
| E | %29 | İnsan Kontrolü | Normal E-posta | **Değişti.** Sistem 1 düşük şüpheyi bile inceletir, Sistem 2 teslim eder. |
| F | %8 | Normal E-posta | Normal E-posta | Değişmedi. Skor iki sistemde de normal bölgesindedir. |

### Karar sayıları

| Karar | Sistem 1 | Sistem 2 |
|---|:---:|:---:|
| Spam | 3 (A, B, C) | 1 (A) |
| İnsan Kontrolü | 2 (D, E) | 3 (B, C, D) |
| Normal E-posta | 1 (F) | 2 (E, F) |
| **Toplam** | **6** | **6** |

Altı e-postanın üçünde (B, C, E) karar değişmiştir. Skorlar aynı kaldığı hâlde kararın değişmesi, sonucun yalnızca modele değil, insanın belirlediği eşiklere de bağlı olduğunu gösterir.

## 4. Hangi Sistemi Tercih Ederim ve Neden?

**Tercihim Sistem 2'dir.** Üniversitede e-posta; sınav, burs, kayıt ve ders duyurularının resmî iletişim kanalıdır. Bu nedenle bir mesajı otomatik olarak engellemek için çok güçlü bir şüphe aranmalıdır.

### Hataların maliyeti

| Hata türü | Üniversitedeki sonucu | Mevcut sistemdeki durumu |
|---|---|---|
| Yanlış Pozitif (FP) | Sınav, burs veya ders duyurusu spam klasöründe kalır; kullanıcı çoğu zaman mesajın geldiğini bile bilmez. | 32 e-posta; FPR = 32 / 240 ≈ %13,33 |
| Yanlış Negatif (FN) | Reklam veya oltalama mesajı gelen kutusuna düşer; kullanıcı kandırılırsa şifresi çalınabilir. | 12 e-posta; kaçırma oranı = 12 / 60 = %20,00 |

### Veri setime dayanan gerekçem

1. **Hataların çoğu FP'dir.** Toplam 44 hatanın 32'si yanlış pozitiftir (32 / 44 ≈ %72,73). Önce en sık görülen hatayı azaltmak mantıklıdır.
2. **Spam kararı yeterince güvenilir değildir.** Precision %60,00'tır; spam olarak işaretlenen 80 e-postanın 32'si normaldir. Böyle bir sistemin otomatik engelleme eşiğini düşürmek yerine yükseltmek gerekir.
3. **İnsan kontrolü ara çözüm sağlar.** Sistem 2, B ve C e-postalarını doğrudan gelen kutusuna bırakmaz; görevliye yönlendirir. Yani normal e-postayı korurken şüpheli olanı da tamamen serbest bırakmaz.

Karşı görüşü de dikkate aldım: Oran olarak bakıldığında kaçırılan spam oranı (%20,00), yanlış engelleme oranından (%13,33) yüksektir ve tek bir oltalama mesajı büyük zarar verebilir. Mevcut sayılarla 32 / 12 ≈ 2,67 olduğundan, bir FN'nin ortalama zararı bir FP'nin zararının yaklaşık 2,67 katını aşarsa toplam FN maliyeti öne geçer. Bu yüzden Sistem 2'yi tek başına değil, aşağıdaki önlemlerle birlikte öneriyorum.

> **Sınırlılık:** FP ve FN sayıları üniversitenin mevcut sistemine aittir. A-F e-postalarının gerçekte spam olup olmadığı verilmediği için Sistem 1 ve Sistem 2'nin gerçek FP ve FN oranları hesaplanamaz. Burada yalnızca eşik değişikliğinin beklenen yönü değerlendirilmiştir.

### Seçtiğim sistemin zayıf yönü ve önlemler

**Zayıf yön:** %50'nin altında skor alan bir oltalama e-postası kontrol edilmeden gelen kutusuna ulaşabilir. Ayrıca insan kontrolüne giden e-posta sayısı artar (altı örnekte 2 yerine 3), bu da görevlinin iş yükünü yükseltir. İncelemede bekleyen acil bir duyuru da öğrenciye geç ulaşabilir.

**Önlemler:**

1. **Ek içerik kuralı:** Skoru %50'nin altında olsa bile şifre, kimlik veya ödeme bilgisi isteyen ya da acil dille bağlantıya yönlendiren e-postalar insan kontrolüne alınır. E gibi düşük skorlu bir e-posta bu özellikleri taşısaydı doğrudan teslim edilmezdi.
2. **Günlük karantina özeti ve "spam bildir" düğmesi:** Kullanıcı, engellenen veya bekletilen mesajlarını günlük özetten görür ve yanlış engelleneni geri ister. Gelen kutusuna kaçan spamı da tek tıkla bildirir.

## 5. Sonuç

Sistem 1 "şüpheliyse engelle", Sistem 2 ise "çok eminsen engelle, emin değilsen insana sor" yaklaşımını kullanır. Mevcut sistemin %60,00 kesinliği ve 32 yanlış pozitifi düşünüldüğünde, üniversite için ek güvenlik önlemleriyle desteklenen Sistem 2 daha uygundur.
