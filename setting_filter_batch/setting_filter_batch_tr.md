
# TTS Metin Görüntüleyicisi TTS Filtresi / Metin Toplu Değişiklik İşlevi

## Liste

---

[TTS filtre işlevi](#TTS-filtre-işlevi)

[Metin Toplu Modifikasyonu](#Metin-Toplu-Modifikasyonu)

[TTS filtresi indirme işlevi](#TTS-filtresi-indirme-işlevi)

[Toplu Modifikasyon İşlevini İndirin](#Toplu-Modifikasyon-İşlevini-İndirin)

[Varsayılan nasıl kullanılır](#Varsayılan-nasıl-kullanılır)

[Normal Yemekler Nasıl Kullanılır 1](#Normal-Yemekler-Nasıl-Kullanılır-1)

[Normal Yemekler Nasıl Kullanılır 2](#Normal-Yemekler-Nasıl-Kullanılır-2)

[Normal Yemekler Nasıl Kullanılır 3](#Normal-Yemekler-Nasıl-Kullanılır-3)

---

## TTS filtre işlevi

	Ayarlar -TTS Filtre Ayarı
	
	Bu işlev, TTS oynatma sırasında özel karakterleri veya sinir bozucu ifadeleri değiştirmek için kullanılır.
	
	İndirme özelliği, bir geliştiricinin tercihinize önceden yaptığı bazı desenler eklemenizi sağlar.
	
	Filtre basitçe yapılabilir, ancak normal ifadeler kullanmak karmaşık yapıyı değiştirebilir.

[Liste](#Liste)

---

## Metin Toplu Modifikasyonu

	Ayarlar -Text Toplu Değişiklik
	
	Bu işlev, bazı özel karakterleri, can sıkıcı ifadeleri veya diğer harfleri değiştiren bir özelliktir.
	
	TTS filtresinin aksine, toplu değişiklikler orijinali değiştirecektir.
	
	Niyet ilk olarak OCR tedavisinden sonra sık görülen farkındalık hatalarını doğrudan değiştirmek için eklenmiştir.
	
	Başvurursanız, belgedeki belirli cümleleri değiştirebilir / silebilirsiniz.

[Liste](#Liste)

---

## TTS filtresi indirme işlevi

	Bu, geliştirici tarafından üretilen TTS filtresini indirmenizi sağlayan bir özelliktir.
	
	Geliştirici Koreli.
	
	Çoğu filtre Korece yazılmıştır.
	
	Ancak, sizden raporlama işlevi veya Telegram raporu aracılığıyla bir filtre eklemenizi isterseniz, istediğiniz zaman ekleyebilirsiniz.
	
	Telgraftaki gereksinimler hakkında konuşursanız, bildiğim sınırlar içinde size yardımcı olabilirim.

[Liste](#Liste)

---

## Toplu Modifikasyon İşlevini İndirin

	Geliştirici tarafından üretilen toplu değiştirme metnini alabilirsiniz.
	
	Geliştirici Koreli.
	
	OCR tedavisinden sonra tekrar tekrar meydana gelen algılama hatasını iyileştirmek için toplu değişiklikler eklenir.
	
	OCR tanımadan sonra ülkede olmayan bir kelime olarak tanındığında değiştirmek için kullanılır.
	
	Rapor işlevini kullanırsanız, her ülke için filtreler ve toplu değişiklikler sağlayabilirsiniz.

[Liste](#Liste)

---

## Varsayılan nasıl kullanılır

	TTS filtresi veya parti modifikasyonları benzer mekanizmalar kullanır.
	
	Varsayılan yöntem oldukça basittir.
	
	Filtre Ahşabı ve düğmesini tıklayın.
	
	Pop -ups'ta göründüğünde, metin alanında değiştirmek için metni girebilirsiniz.
	
	Fit için sonuçlandırılacak metne girdi.
	
	Üç ünlem işaretini bir olarak değiştirmek için aşağıdaki gibi girebilirsiniz.
	
	itibaren: !!!
	
	İle:!
	
	Yukarıdaki gibi, üç ünlem işaretini bir olarak değiştirebilirsiniz.
	
	Bu, TTS dinlerken ünlem işaretini okuması engellenebilir.

[Liste](#Liste)

---

## Normal Yemekler Nasıl Kullanılır 1

	Normal ifade, belirli bir desen kullanarak karakterleri değiştirme yöntemi sağlar.
	
	Örneğin, varsayılan şekilde belirtilen üç ünlem işareti alacağım.
	
	Ya üçten fazla ünlem işareti varsa?
	
	Düzenli yemekleriniz yoksa, tek tek iki ila on girmeniz gerekir. Bu çok can sıkıcı bir görev.
	
	Normal yemekler kullanıyorsanız, ünlem işaretini n veya n'den daha fazlasını belirterek dönüştürebilirsiniz.
	
	Kolay yazı için kısayollar ekledik.
	
	1. Düzenli kullanımı kontrol edin.
	
	2.! Bir masa girin.
	
	3. Önceki karakterde bir kereden fazla tekrarlayın. (Kısayol)
	
	4. to:!
	
	Yukarıdaki gibi girerseniz, sonuç aşağıdaki gibi olacaktır.
	
	itibaren:! {1,}
	
	İle:!
	
	Yukarıdaki gibi girerseniz, ünlem işareti en az bir kez tekrarlanırsa, bir ünlem işaretine geçeceksiniz.

[Liste](#Liste)

---

## Normal Yemekler Nasıl Kullanılır 2

	Normal yemekler kullandığınızda, bazı ifadeleri değiştirmek ve sadece bazı ifadeleri değiştirmek isteyebilirsiniz.
	
	Örneğin, şöyle bir cümle olduğunu varsayalım:
	
	AAABBB
	
	Aaaabbb
	
	AAAABBBBBBBBBB
	
	Yukarıdaki gibi, A sayısı ve B sayısı rastgele vardır.
	
	A sayıdan önce bırakılırsa, A daha sonra B'yi değiştirmek istiyorsa A aşağıdaki gibi kullanılabilir.
	
	+Anlamı, karakterin arka arkaya çıktığı anlamına gelir.
	
	Kimden: (A+) B+
	
	TO: 1 $
	
	sonuç :
	
	AAA'lar
	
	AAAAS
	
	Aaaaas
	
	Yatay () 'daki normal ifade 1 $ kullanılarak korunabilir.
	
	B'nin ilk B'sini tutmak istiyorsanız, aşağıdaki gibi yazabilirsiniz.
	
	Kimden: (a+) (b) b+
	
	TO: 1 $ 2S
	
	AAABS
	
	AAAABS
	
	AAAAABS
	
	İlk yatay () 'deki normal ifade 1 $ ve ikinci yataydaki normal yemek 2 $' dır.
	
	Bu, VCODE kullananlar için düşük bir dilbilgisi değildir.
	
	Bu işlevi uygularsanız, mümkün olduğunca çok dinleyebileceğiniz güçlü bir özelliktir.

[Liste](#Liste)

---

## Normal Yemekler Nasıl Kullanılır 3

	Yukarıdaki özel düzenli yemeği açıkladım, bu yüzden normal kısayol anahtarını açıklayacağım.
	
	.: İleti
	
	\ d: sayılar
	
	+: Tekrarlayın
	
	Metin düğmesine basın. Bu girişi görebilirsiniz.
	
	+ Tekrarlama anlamına gelir.+ Birkaç karakter anlamına gelir.
	
	Numaraların tekrarlanması için \ d+girebilirsiniz. Bu, tüm sayıları işleyen filtre.
	
	Metni OCR ile çıkarırsanız, sayfa numarası sinir bozucu ise aşağıdaki gibi girebilirsiniz.
	
	\ d {1,3} Bunu yaparsanız, 1 ~ 999 sayının tümü kaldırılır.
	
	Düzenli yemekler hakkında ek sorularınız varsa, lütfen Telegrem üzerinden bizimle iletişime geçin.



[Liste](#Liste)

---


