# Görev 2: Hata Tespiti

Bu dosyada yapay zekâ ve spam tespiti hakkındaki beş ifade değerlendirilmiş, hatalı olanlar düzeltilmiştir.

**Öğrenci numarası son rakam aralığı:** 6-7

**Kullanılan değerler** (hesaplamalar: [veri_analizi.md](veri_analizi.md)):

| TP | FP | TN | FN | Recall | Precision | FPR | Toplam hata (FP + FN) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 48 | 32 | 208 | 12 | %80,00 | %60,00 | %13,33 | 44 |

## Özet Tablo

| İfade No | Değerlendirme | Kısa Gerekçe |
|:---:|:---:|---|
| 1 | Yanlış | 300 e-postanın 256'sı doğru, 44'ü hatalı sınıflandırılmıştır. |
| 2 | Yanlış | Recall %80,00, Precision %60,00'tır; paydaları farklıdır. |
| 3 | Yanlış | Güven skoru bir tahmindir, kesinlik garantisi değildir. |
| 4 | Yanlış | 32 normal e-posta spam klasörüne gitmiştir; aralarında kritik duyurular olabilir. |
| 5 | Yanlış | Sistem 44 hata yapmıştır; belirsiz ve riskli kararlarda insan kontrolü gerekir. |

---

## İfade 1

> "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."

**Değerlendirme:** Yanlış

**Neden / Açıklama:** Tüm e-postaların doğru sınıflandırılması için hem FP hem de FN değerinin sıfır olması gerekirdi. Oysa sistem iki yönde de hata yapmıştır: Bazı spamlar gelen kutusuna ulaşmış, bazı normal üniversite e-postaları da spam klasörüne gitmiştir.

**Düzeltilmiş İfade:** "Toplam 300 e-postanın 256'sı doğru, 44'ü yanlış sınıflandırılmıştır; sistemin doğruluk oranı yaklaşık %85,33'tür."

**Veri Setiyle Sayısal Doğrulama:**

```text
Doğru karar = TP + TN = 48 + 208 = 256
Hatalı karar = FP + FN = 32 + 12 = 44
Sağlama      = 256 + 44 = 300

Doğruluk (Accuracy) = 256 / 300 ≈ 0,8533 = %85,33
Hata oranı          =  44 / 300 ≈ 0,1467 = %14,67
```

---

## İfade 2

> "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."

**Değerlendirme:** Yanlış

**Neden / Açıklama:** Birincisi Recall, ikincisi Precision değeridir ve farklı gruplara bakarlar. Recall gerçek spamların tamamından, Precision ise sistemin spam dediği e-postaların tamamından yola çıkar. Koşullu olasılıkta koşulun yeri değişince sonuç da genellikle değişir: P(İşaretlendi | Spam) ile P(Spam | İşaretlendi) aynı şey değildir. TP sıfırdan büyükken bu iki oran yalnızca FP = FN olduğunda eşit çıkar.

**Düzeltilmiş İfade:** "Gerçek spamların tespit edilme olasılığı (Recall) ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Precision) farklı ölçütlerdir; yalnızca özel durumlarda eşit olabilirler."

**Veri Setiyle Sayısal Doğrulama:**

```text
Recall    = TP / (TP + FN) = 48 / (48 + 12) = 48 / 60 = 0,80 = %80,00
Precision = TP / (TP + FP) = 48 / (48 + 32) = 48 / 80 = 0,60 = %60,00
Fark      = 80,00 − 60,00 = 20 yüzde puanı
```

FP (32) ile FN (12) eşit olmadığı için iki oran da eşit değildir. Tek bir karşı örnek, "her zaman aynıdır" iddiasını çürütmeye yeter.

---

## İfade 3

> "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."

**Değerlendirme:** Yanlış

**Neden / Açıklama:** Güven skoru, modelin kendi kararına ilişkin tahminidir; kararın doğru olduğunun kanıtı değildir. Skorlar gerçeği iyi yansıtsa (iyi kalibre edilmiş olsa) bile %95 güven, benzer 100 karardan yaklaşık 5'inin yanlış çıkabileceği anlamına gelir. Skorlar iyi kalibre edilmemişse hata daha da fazla olabilir. Örneğin "Acil: Şifrenizin süresi doluyor" konulu gerçek bir Bilgi İşlem duyurusu, oltalama mesajlarına benzediği için yüksek spam skoru alabilir.

**Düzeltilmiş İfade:** "Bir modelin %95 güven skoru vermesi, kararına çok güvendiğini gösterir; ancak yanlış karar verme ihtimalini ortadan kaldırmaz."

**Veri Setiyle Sayısal Doğrulama:** Veri setinde e-postaların güven skorları verilmediği için bu ifade doğrudan test edilemez. Yine de sistemin "spam" kararlarının ne kadar yanılabildiği görülebilir:

```text
Spam kararlarındaki hata   = FP / (TP + FP) = 32 / 80  = 0,40    = %40,00
Normal kararlarındaki hata = FN / (TN + FN) = 12 / 220 ≈ 0,0545 = %5,45
```

Varsayımsal bir örnek: 80 e-postanın hepsi %95 güvenle spam olarak işaretlenmiş ve skorlar iyi kalibre edilmiş olsaydı bile yaklaşık 80 × 0,05 = 4 hata beklenirdi. Yani beklenen hata yine sıfır olmazdı.

---

## İfade 4

> "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."

**Değerlendirme:** Yanlış

**Neden / Açıklama:** Kullanıcılar spam klasörüne seyrek bakar ve bu klasördeki mesajlar birçok e-posta sisteminde belirli bir süre sonra otomatik silinir. Üniversitede böyle bir hatanın sonucu ağır olabilir:

- **Sınav:** Sınav yeri veya saati değişikliğini görmeyen öğrenci sınavı kaçırabilir.
- **Burs:** Eksik belge uyarısını görmeyen öğrenci başvuru hakkını kaybedebilir.
- **Ders:** Ödev teslim tarihi veya ders iptali duyurusu zamanında öğrenilemeyebilir.

**Düzeltilmiş İfade:** "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi (yanlış pozitif), önemli bilgilerin kaçırılmasına yol açabilen ciddi bir hatadır ve oranı mümkün olduğunca düşürülmelidir."

**Veri Setiyle Sayısal Doğrulama:**

```text
FP  = 32 normal e-posta
FPR = FP / (FP + TN) = 32 / (32 + 208) = 32 / 240 ≈ 0,1333 = %13,33

Spam klasöründeki normal e-posta payı = 32 / 80 = 0,40    = %40,00
Tüm hatalar içindeki FP payı          = 32 / 44 ≈ 0,7273 = %72,73
```

Veri seti bu 32 e-postanın içeriğini vermemektedir. Ancak aralarında tek bir sınav salonu değişikliği veya burs belgesi uyarısı bulunması bile bir öğrenci için ciddi kayıp demektir. Ayrıca sistemin yaptığı hataların çoğu (%72,73) bu türdendir.

---

## İfade 5

> "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."

**Değerlendirme:** Yanlış

**Neden / Açıklama:** Model, e-postadaki kalıplara bakarak tahmin yapar; mesajın üniversitedeki bağlamını her zaman bilemez. Örneğin dış bir kurumdan gelen burs duyurusunun gerçek olup olmadığını ilgili birime soran bir görevli anlayabilir. İnsan kontrolü ayrıca hataların düzeltilmesini, sistemin iyileştirilmesini ve verilen kararın sorumluluğunun üstlenilmesini sağlar. Bu, her e-postanın elle okunması demek değildir; belirsiz ve etkisi yüksek kararlar insana yönlendirilmelidir.

**Düzeltilmiş İfade:** "Yapay zekâ sistemleri karar sürecini hızlandırır; ancak özellikle belirsiz ve yüksek riskli durumlarda insan kontrolüne ihtiyaç vardır."

**Veri Setiyle Sayısal Doğrulama:**

```text
Toplam hata = FP + FN = 32 + 12 = 44  →  44 / 300 ≈ %14,67

Spam olarak işaretlenen 80 e-posta bir görevli tarafından
hatasız incelenseydi, 32 FP düzeltilirdi:
Yeni doğru karar = 256 + 32 = 288
Yeni doğruluk    = 288 / 300 = 0,96 = %96,00
```

Bu hesap, görevlinin hiç hata yapmadığı ideal durumu gösterir. Kaçan 12 spam ise "normal" kabul edilen 220 e-postanın içinde kalırdı. Bu nedenle yalnızca spam klasörünü kontrol etmek yetmez; kullanıcıların "spam bildir" seçeneğiyle sürece katılması da gerekir.

---

## Genel Sonuç

Beş ifadenin beşi de yanlıştır. Ortak hataları "tamamı", "her zaman", "bulunmaz", "önemsizdir" ve "yoktur" gibi kesin yargılar içermeleridir. Yapay zekâ kararları ise olasılığa dayanır; veri setindeki 44 hatalı karar da bunu göstermektedir.
