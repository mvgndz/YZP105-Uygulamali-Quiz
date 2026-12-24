# Akıllı E-Posta Filtreleme ve Karar Analizi

| | |
|---|---|
| **Ders** | YZP105 - Yapay Zekâya Giriş |
| **Kurum** | Bartın Üniversitesi, Bartın Meslek Yüksekokulu |
| **Öğretim elemanı** | Öğr. Gör. Esin Oruç |
| **Çalışma** | Uygulamalı Quiz (100 puan) |
| **Tarih** | 24 Aralık 2026 |
| **Veri seti aralığı** | 6-7 |

> Gizlilik nedeniyle bu depoda tam öğrenci numarası yer almaz; yalnızca kullanılan veri seti aralığı belirtilmiştir.

Bu çalışmada bir üniversitenin spam tespit sistemi incelenmiştir. Sistemin hataları sayılarla gösterilmiş, daha güvenilir bir karar mekanizması tasarlanmış ve üç farklı prompt gerçek yapay zekâ yanıtlarıyla karşılaştırılmıştır.

## Dosyalar

| Dosya | Görev | İçerik |
|---|:---:|---|
| [README.md](README.md) | - | Çalışmanın tanıtımı ve özeti |
| [veri_analizi.md](veri_analizi.md) | 1 | TP, FP, TN, FN hesapları, karışıklık matrisi ve dört olasılık |
| [hata_tespiti.md](hata_tespiti.md) | 2 | Beş ifadenin değerlendirilmesi, düzeltilmesi ve sayısal kontrolü |
| [karar_mekanizmasi.md](karar_mekanizmasi.md) | 3 | İki karar sistemi, A-F e-postalarının kararları ve sistem tercihi |
| [prompt_deneyleri.md](prompt_deneyleri.md) | 4 | Üç prompt, orijinal yanıtlar ve karşılaştırmalar |
| [bireysel_degerlendirme.md](bireysel_degerlendirme.md) | 5 | Dört değerlendirme sorusunun yanıtları |

## Temel Bulgular

**Veri:** 300 e-posta, 60 gerçek spam, 80 spam işareti, 12 tespit edilemeyen spam

| Ölçüt | İşlem | Sonuç |
|---|:---:|:---:|
| Doğru tespit edilen spam (TP) | 60 − 12 | 48 |
| Yanlışlıkla spam işaretlenen normal e-posta (FP) | 80 − 48 | 32 |
| Doğru sınıflandırılan normal e-posta (TN) | 240 − 32 | 208 |
| Tespit edilemeyen spam (FN) | Verilen değer | 12 |
| Toplam hata | 32 + 12 | 44 |
| Spam olma olasılığı (Prevalence) | 60 / 300 | %20,00 |
| Duyarlılık (Recall) | 48 / 60 | %80,00 |
| Kesinlik (Precision) | 48 / 80 | %60,00 |
| Yanlış Pozitif Oranı (FPR) | 32 / 240 | %13,33 |
| Doğruluk (Accuracy) | 256 / 300 | %85,33 |

Doğruluk %85,33 olsa da spam olarak işaretlenen her 10 e-postadan 4'ü normaldir.

## Karar Özeti: Sistem 2

Otomatik engellemeyi yalnızca çok yüksek skorlarda yapan Sistem 2 tercih edilmiştir. Hataların çoğu yanlış pozitif olduğundan (44 hatanın 32'si) öncelik, normal e-postaları korumaktır.

| Karar | Skor aralığı | E-postalar |
|---|:---:|---|
| Spam | %90 ≤ skor ≤ %100 | A (%98) |
| İnsan Kontrolü | %50 ≤ skor < %90 | B (%85), C (%67), D (%52) |
| Normal E-posta | %0 ≤ skor < %50 | E (%29), F (%8) |

Şifre, kimlik veya ödeme bilgisi isteyen ya da acil dille bağlantıya yönlendiren e-postalar, skoru düşük olsa bile insan kontrolüne alınır.

## Yapay Zekâ Kullanım Beyanı

- **Kullanım:** Depodaki dosyaların taslakları Claude Code yapay zekâ aracıyla hazırlanmıştır. [bireysel_degerlendirme.md](bireysel_degerlendirme.md) de bu taslaklara dâhildir ve öğrenci tarafından kendi görüşlerine uygunluğu açısından gözden geçirilmiştir.
- **Deneyler:** Görev 4'teki testleri Claude Code çalıştırmıştır. Yanıtlar 24 Aralık 2026'da Claude Opus 5.6 modelinden gerçekten alınmış ve değiştirilmeden eklenmiştir. Yöntem [prompt_deneyleri.md](prompt_deneyleri.md) dosyasında açıklanmıştır.
- **Doğrulama ve sorumluluk:** Hesaplar, dosyalar arası sayı tutarlılığı ve orijinal yanıtların çalıştırma kayıtlarıyla aynı olduğu Python betikleriyle kontrol edilmiştir. Betikleri Claude Code yazıp çalıştırmıştır; betikler ve çalıştırma kayıtları depoya eklenmemiştir. Teslim edilen içeriğin sorumluluğu öğrenciye aittir.
