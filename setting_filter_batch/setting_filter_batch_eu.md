
# TTS testu-ikuslea TTS iragazkia / testu batch aldatzeko funtzioa

## Zerrenda

---

[TTS iragazkiaren funtzioa](#TTS-iragazkiaren-funtzioa)

[Testu sorta aldaketa](#Testu-sorta-aldaketa)

[TTS iragazkia deskargatzeko funtzioa](#TTS-iragazkia-deskargatzeko-funtzioa)

[Deskargatu Batch aldatzeko funtzioa](#Deskargatu-Batch-aldatzeko-funtzioa)

[Lehenetsia nola erabili](#Lehenetsia-nola-erabili)

[Nola erabili ohiko otorduak 1](#Nola-erabili-ohiko-otorduak-1)

[Nola erabili ohiko otorduak 2](#Nola-erabili-ohiko-otorduak-2)

[Nola erabili ohiko otorduak 3](#Nola-erabili-ohiko-otorduak-3)

---

## TTS iragazkiaren funtzioa

	Ezarpenak -TTS iragazkiaren ezarpena
	
	Funtzio hau TTS erreprodukzioan karaktere bereziak edo esaldi gogaikarriak aldatzeko erabiltzen da.
	
	Deskarga funtzioak garatzaileek aldez aurretik zure lehentasunera egin dituen eredu batzuk gehitzeko aukera ematen du.
	
	Iragazkia besterik gabe egin daiteke, baina ohiko adierazpenek egitura konplexua alda dezakete.

[Zerrenda](#Zerrenda)

---

## Testu sorta aldaketa

	Ezarpenak -Text Lote aldaketa
	
	Funtzio hau karaktere berezi batzuk, esaldi gogaikarriak edo beste gutun batzuen aldaketak kentzen dituen funtzioa da.
	
	TTS iragazkia ez bezala, sorta aldaketek jatorrizkoa berak aldatuko dute.
	
	OCR tratamenduaren ondoren maiz sentsibilizatzeko akatsak zuzenean aldatzeko sartu zen asmoa.
	
	Aplikatuz gero, dokumentuan zenbait esaldi aldatu / ezabatu ditzakezu.

[Zerrenda](#Zerrenda)

---

## TTS iragazkia deskargatzeko funtzioa

	Garatzaileak sortutako TTS iragazkia deskargatzeko aukera ematen duen funtzioa da.
	
	Garatzailea korearra da.
	
	Iragazki gehienak koreera idatzita daude.
	
	Hala ere, iragazkia gehitzeko eskatzen baduzu, txostenaren funtzioaren edo telegrama txostenaren bidez, edozein unetan gehitu dezakezu.
	
	Telegramaren eskakizunei buruz hitz egiten baduzu, ezagutzen ditudan mugen barruan lagunduko dizut.

[Zerrenda](#Zerrenda)

---

## Deskargatu Batch aldatzeko funtzioa

	Garatzaileak sortutako lote aldatzeko testua jaso dezakezu.
	
	Garatzailea korearra da.
	
	Batch aldaketak gehitzen dira OCR tratamenduaren ondoren behin eta berriz gertatzen den pertzepzio errorea hobetzeko.
	
	OCR aitorpena egin ondoren herrialdean ez dagoen hitz gisa aitortzen denean aldatzeko erabiltzen da.
	
	Txostenaren funtzioa erabiltzen baduzu, herrialde bakoitzeko iragazkiak eta lote aldaketak eman ditzakezu.

[Zerrenda](#Zerrenda)

---

## Lehenetsia nola erabili

	TTS iragazki edo sorta aldaketek antzeko mekanismoak erabiltzen dituzte.
	
	Metodo lehenetsia nahiko erraza da.
	
	Egin klik iragazkiaren zura eta botoian.
	
	Pop -upetan agertzen denean, testua testu eremuan aldatzeko aukera dezakezu.
	
	Tot Fite-ra sartuko den testuan sartuko da.
	
	Hiru harridura markak batetara aldatzeko, honela sar zaitezke.
	
	Noiztik: !!!
	
	To :!
	
	Goian bezala, hiru harridura markak alda ditzakezu.
	
	TTS entzutean harridura-marka irakurtzea eragotzi daiteke.

[Zerrenda](#Zerrenda)

---

## Nola erabili ohiko otorduak 1

	Ohiko adierazpenak pertsonaiak eredu zehatz bat erabiliz aldatzeko metodoa eskaintzen du.
	
	Adibidez, modu lehenetsian aipatutako hiru harridura-marka hartuko ditut.
	
	Zer gertatzen da hiru harridura-marka baino gehiago badaude?
	
	Ohiko otorduak ez badituzu, bi eta hamar bat sartu behar dituzu banan-banan. Oso zeregin gogaikarria da.
	
	Ohiko otorduak erabiltzen badituzu, harridura marka bihur dezakezu n edo n baino gehiago zehaztuz.
	
	Lasterbideak gehitu ditugu idazteko erraza lortzeko.
	
	1. Egiaztatu erabilera erregularra.
	
	2. From! Sartu taula batean.
	
	3. Errepikatu behin baino gehiagotan aurreko pertsonaian. (Lasterbidea)
	
	4. honakoa :!
	
	Goian bezala sartzen bazara, honela izango da emaitza.
	
	Noiztik :! {1,}
	
	To :!
	
	Goian bezala sartzen bazara, harridura-marka gutxienez behin behin errepikatzen bada, harridura-marka batera aldatuko zara.

[Zerrenda](#Zerrenda)

---

## Nola erabili ohiko otorduak 2

	Ohiko otorduak erabiltzen dituzunean, baliteke esaldi batzuk aldatu eta esaldi batzuk bakarrik aldatzea.
	
	Adibidez, demagun horrelako esaldia dagoela:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbb
	
	Goian bezala, b eta b kopuruaren kopurua ausaz existitzen da.
	
	Zenbakia baino lehen geratzen bada, a honela erabil daiteke B geroago aldatu nahi badu.
	
	+ Esanahia esan nahi du pertsonaia errenkadan ateratzen dela.
	
	From: (a +) b +
	
	To: $ 1s
	
	emaitza :
	
	Atea
	
	Aaaas
	
	Aaaaas
	
	Horizontalean () adierazpen erregularra 1 $ erabiliz mantendu daiteke.
	
	B-ren lehenengo b mantendu nahi baduzu, honela idatzi dezakezu.
	
	From: (a +) (b) b +
	
	To: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Lehen horizontalaren () lehen horizontalaren adierazpena $ 1 da eta bigarren horizontaleko ohiko bazkaria 2 $ da.
	
	Hau ez da vcode erabiltzen dutenentzako gramatika txikia.
	
	Funtzio hau aplikatzen baduzu, ahalik eta gehien entzuten duen funtzio indartsua da.

[Zerrenda](#Zerrenda)

---

## Nola erabili ohiko otorduak 3

	Goiko ohiko bazkari berezia azaldu nuen, beraz, lasterbide tekla erregularra azalduko dut.
	
	.: mezua
	
	\ d: zenbakiak
	
	+: Errepikatu errepikatu
	
	Sakatu Testu botoia. Sarrera hau ikus dezakezu.
	
	+ Errepikapena esan nahi du. + Hainbat karaktere aipatzen dira.
	
	Zenbakiak errepikatzeko, \ d + sartu dezakezu. Hau da zenbaki guztiak prozesatzeko iragazkia.
	
	Testua OCR-rekin ateratzen baduzu, honela sartu zaitezke orrialdearen zenbakia gogaikarria bada.
	
	\ d {1,3} Hau egiten baduzu, 1 ~ 999 zenbaki guztiak kenduko dira.
	
	Ohiko otorduei buruzko kontsulta gehigarririk baduzu, jar zaitez gurekin harremanetan telegurmen bidez.



[Zerrenda](#Zerrenda)

---


