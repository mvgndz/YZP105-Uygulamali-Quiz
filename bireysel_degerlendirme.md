# Görev 5: Bireysel Değerlendirme

**Öğrenci numarası son rakam aralığı:** 6-7

## 1. Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?

Ben en çok Precision değerinin %60,00 çıkmasına şaşırdım. Accuracy %85,33 olduğu için sistemin genel olarak iyi çalıştığını düşünmüştüm. Fakat spam olarak işaretlenen 80 e-postanın yalnızca 48'i gerçekten spamdı (TP = 48), 32'si ise normal e-postaydı (FP = 32). Yani spam klasöründeki her 10 mesajdan 4'ü aslında orada olmamalıydı.

İkinci olarak, hiçbir şey yakalamayan bir sistemin bile yüksek doğruluk alabilmesi dikkatimi çekti. 300 e-postanın 240'ı normal olduğundan, her mesaja "normal" diyen bir sistem %80,00 doğruluk alırdı. Bizim sistemimiz bundan yalnızca 5,33 puan daha iyi. Bu yüzden artık tek bir orana bakmanın yetmediğini düşünüyorum. FPR'nin %13,33 olması da ilk bakışta küçük görünüyor, ama 240 normal e-postada 32 hata demek.

## 2. Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?

Ben en çok Prompt 1'in E-posta 3 (zirve daveti) için yazdığı şu cümleyi yetersiz buldum: "İlginizi çekmiyorsa spam olarak işaretleyebilirsiniz." Bir e-postanın ilgimi çekmemesi onu spam yapmaz. Herkes böyle davranırsa gerçek duyurular da spam olarak bildirilir. Zaten 32 olan yanlış pozitif sayısını düşürmek isterken bu öneri ters yönde çalışır.

Prompt 2 daha düzenliydi, ancak aynı e-postaya "%55" verip bu sayıyı açıklamadı. Benim seçtiğim Sistem 2'de insan kontrolü %50'den başlıyor. Yalnızca eşiğe bakılsaydı, skorun 5 puandan biraz fazla düşmesi bu e-postayı Normal bölgesine geçirirdi. Ayrıca iki yanıt da 75 TL'nin kime ve nasıl ödeneceğinin yazmadığını fark etmedi. Claude Code'un bu eksiklere göre hazırladığı Prompt 3'te tek sayı yerine gerekçeli aralık istendi. Bu kez %45-%65 aralığı geldi ve ödeme bilgisindeki eksik de belirtildi.

## 3. İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.

Benim seçtiğim durum, Görev 4'teki E-posta 3. Gönderici adresi etkinliğin adıyla uyumlu ve şifre istenmiyor. Öte yandan form başka bir alan adında ve telefon bilgisi isteniyor. Üç prompt da bu mesaja kesin olarak spam veya normal demedi. Formun gerçekten düzenleyiciye ait olup olmadığı metinden anlaşılamaz; birinin ilgili öğrenci topluluğuna sorması veya alan adını incelemesi gerekir.

Görev 3'te aynı durum B (%85), C (%67) ve D (%52) için geçerli. Sistem 2'de bu üç e-posta insan kontrolüne gidiyor. Özellikle C, Sistem 1'de eşiği 2 puan geçtiği için doğrudan engelleniyordu. Bu mesaj bir burs duyurusuysa öğrenci başvuruyu kaçırabilir. A (%98) için ise otomatik engellemeyi, F (%8) için de doğrudan teslimi yeterli buluyorum. Yani insan her mesaja değil, sistemin emin olamadığı mesajlara bakmalı.

## 4. Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?

Ben ilk olarak otomatik engelleme eşiğini Sistem 2'deki gibi %90'a çıkarır, %50 ≤ skor < %90 aralığını insan kontrolüne ayırırdım. Çünkü toplam 44 hatanın 32'si yanlış pozitif. Örneğin TP = 48 aynı kalırken FP 32'den 16'ya inseydi, Precision 48 / 64 = %75,00 olurdu. Bu yalnızca bir örnek hesap; gerçek sonucu görmek için yeni eşiklerin aynı e-postalarda denenmesi gerekir.

Bu değişikliğin kötü yanı, düşük skorlu spamların kaçabilmesi. Recall şu anda %80,00 ve 12 spam zaten gelen kutusuna ulaşıyor. Bu nedenle şifre, kimlik veya ödeme bilgisi isteyen ya da acil dille bağlantıya yönlendiren mesajları skoru düşük olsa bile insan kontrolüne gönderen kuralı da eklerdim. E (%29) bu özelliklerden birini taşısaydı doğrudan teslim edilmezdi. Şu anda doğru teslim edilen 208 normal e-postayı korurken 12 kaçan spamı da azaltmaya çalışırdım.
