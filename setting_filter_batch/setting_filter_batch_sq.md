
# TTS Viewer TTS TTS Filtri / Funksioni i Modifikimit të Tekstit

## Listë

---

[Funksioni i filtrit TTS](#Funksioni-i-filtrit-TTS)

[Modifikimi i grupeve të tekstit](#Modifikimi-i-grupeve-të-tekstit)

[Funksioni i shkarkimit të filtrit TTS](#Funksioni-i-shkarkimit-të-filtrit-TTS)

[Shkarkoni funksionin e modifikimit të serisë](#Shkarkoni-funksionin-e-modifikimit-të-serisë)

[Si të përdorni parazgjedhur](#Si-të-përdorni-parazgjedhur)

[Si të përdorni vaktet e rregullta 1](#Si-të-përdorni-vaktet-e-rregullta-1)

[Si të përdorni vaktet e rregullta 2](#Si-të-përdorni-vaktet-e-rregullta-2)

[Si të përdorni ushqime të rregullta 3](#Si-të-përdorni-ushqime-të-rregullta-3)

---

## Funksioni i filtrit TTS

	Cilësimet -Vendosja e filtrit TTTS
	
	Ky funksion përdoret për të modifikuar karaktere speciale ose fraza të bezdisshme gjatë riprodhimit të TTS.
	
	Karakteristika e shkarkimit ju lejon të shtoni disa modele që një zhvillues ka bërë paraprakisht në preferencën tuaj.
	
	Filtri mund të bëhet thjesht, por përdorimi i shprehjeve të rregullta mund të ndryshojë strukturën komplekse.

[Listë](#Listë)

---

## Modifikimi i grupeve të tekstit

	Cilësimet -Modifikimi i grupit të tekstit
	
	Ky funksion është një veçori që heq disa karaktere të veçanta, fraza të bezdisshme ose ndryshime në shkronjat e tjera.
	
	Për dallim nga filtri TTS, modifikimet e grupeve do të modifikojnë vetë origjinalin.
	
	Synimi u prezantua për herë të parë që u shtua për të modifikuar drejtpërdrejt gabimet e shpeshta të ndërgjegjësimit pas trajtimit OCR.
	
	Nëse aplikoni, mund të modifikoni / fshini fjali të caktuara në dokument.

[Listë](#Listë)

---

## Funksioni i shkarkimit të filtrit TTS

	Kjo është një veçori që ju lejon të shkarkoni filtrin TTS të prodhuar nga zhvilluesi.
	
	Zhvilluesi është Koreane.
	
	Shumica e filtrave janë shkruar në Koreane.
	
	Sidoqoftë, nëse ju kërkoni të shtoni një filtër përmes funksionit të raportimit ose raportit të telegramit, mund ta shtoni në çdo kohë.
	
	Nëse flisni për kërkesat në telegram, unë mund t'ju ndihmoj brenda kufijve që njoh.

[Listë](#Listë)

---

## Shkarkoni funksionin e modifikimit të serisë

	Ju mund të merrni tekstin e modifikimit të serisë të prodhuar nga zhvilluesi.
	
	Zhvilluesi është Koreane.
	
	Modifikimet e grupeve janë shtuar për të përmirësuar gabimin e perceptimit që ndodh në mënyrë të përsëritur pas trajtimit OCR.
	
	Përdoret për ta modifikuar atë kur njihet si një fjalë që nuk është në vend pas njohjes së OCR.
	
	Nëse përdorni funksionin e raportit, mund të siguroni filtra dhe modifikime të grupeve për secilin vend.

[Listë](#Listë)

---

## Si të përdorni parazgjedhur

	Modifikimet e filtrit TTS ose grupet përdorin mekanizma të ngjashëm.
	
	Metoda e paracaktuar është mjaft e thjeshtë.
	
	Klikoni në drurin e filtrit dhe butonin.
	
	Kur të shfaqet në pop -ups, mund të futni tekstin për të ndryshuar në fushën e tekstit.
	
	Për të total Fite hyri në tekstin që do të përfundojë.
	
	Për të ndryshuar tre shenjat e thirrjeve në një, mund të futni si më poshtë.
	
	Nga: !!!
	
	Te:!
	
	Si më lart, ju mund të ndryshoni tre shenjat e thirrjeve në një.
	
	Kjo mund të parandalohet nga leximi i shenjës së thirrjes kur dëgjoni TTS.

[Listë](#Listë)

---

## Si të përdorni vaktet e rregullta 1

	Shprehja e rregullt siguron një metodë të ndryshimit të karaktereve duke përdorur një model specifik.
	
	Për shembull, unë do të marr tre shenja thirrjeje të përmendura në mënyrën e paracaktuar.
	
	Po sikur të ketë më shumë se tre shenja thirrje?
	
	Nëse nuk keni ushqime të rregullta, duhet të futni dy deri në dhjetë një nga një. Kjo është një detyrë shumë e bezdisshme.
	
	Nëse përdorni ushqime të rregullta, mund të shndërroni shenjën e thirrjeve duke specifikuar më shumë se n ose n.
	
	Ne kemi shtuar shkurtore për shkrim të lehtë.
	
	1. Kontrolloni përdorimin e rregullt.
	
	2. Nga! Futni një tabelë.
	
	3. Përsëriteni më shumë se një herë në karakterin e mëparshëm. (Shkurtore)
	
	4. Për:!
	
	Nëse hyni si më lart, do të jetë rezultati si më poshtë.
	
	Nga:! {1,}
	
	Te:!
	
	Nëse hyni si më lart, nëse shenja e thirrjes përsëritet të paktën një herë, do të ndryshoni në një shenjë thirrjeje.

[Listë](#Listë)

---

## Si të përdorni vaktet e rregullta 2

	Kur përdorni ushqime të rregullta, mund të dëshironi të ndryshoni disa fraza dhe të ndryshoni vetëm disa fraza.
	
	Për shembull, supozoni se ekziston një frazë si kjo:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbbb
	
	Si më lart, numri i A dhe numri i B ekziston rastësisht.
	
	Nëse A ka mbetur para numrit, A mund të përdoret si më poshtë nëse dëshiron të ndryshojë B më vonë.
	
	Kuptimi i +do të thotë që personazhi del me radhë.
	
	Nga: (a+) b+
	
	Për: 1 $
	
	rezultati:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Shprehja e rregullt në horizontale () mund të mbahet duke përdorur 1 $.
	
	Nëse doni të mbani B -në e parë të B, mund të shkruani si më poshtë.
	
	Nga: (a+) (b) b+
	
	Te: 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Shprehja e rregullt në horizontale të parë () është 1 $ dhe vakti i rregullt në horizontale të dytë është 2 dollarë.
	
	Ky nuk është një gramatikë e ulët për ata që përdorin VCode.
	
	Nëse e aplikoni këtë funksion, është një veçori e fuqishme që mund të dëgjoni sa më shumë që të jetë e mundur.

[Listë](#Listë)

---

## Si të përdorni ushqime të rregullta 3

	Unë shpjegova vaktin e veçantë të rregullt më lart, kështu që unë do të shpjegoj çelësin e rregullt të shkurtoreve.
	
	.: Mesazh
	
	\ D: Numrat
	
	+: Përsërite
	
	Shtypni butonin e tekstit. Ju mund ta shihni këtë input.
	
	+ Do të thotë përsëritje.+ I referohet disa personazheve.
	
	Për përsëritjen e numrave, mund të futni \ d+. Ky është filtri që përpunon të gjithë numrat.
	
	Nëse nxirrni tekstin me OCR, mund të futni si më poshtë nëse numri i faqes është i bezdisshëm.
	
	\ D {1,3} Nëse e bëni këtë, të gjithë numrat 1 ~ 999 do të hiqen.
	
	Nëse keni ndonjë pyetje shtesë për ushqimet e rregullta, ju lutemi na kontaktoni përmes Telegremit.



[Listë](#Listë)

---


