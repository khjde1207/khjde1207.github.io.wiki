
# TTS -tekstviewer TTS -filter / tekstbatch -modificatiefunctie

## Lijst

---

[TTS -filterfunctie](#TTS--filterfunctie)

[Tekstbatchaanpassing](#Tekstbatchaanpassing)

[TTS -filter downloadfunctie](#TTS--filter-downloadfunctie)

[Download batch -modificatiefunctie](#Download-batch--modificatiefunctie)

[Hoe standaard te gebruiken](#Hoe-standaard-te-gebruiken)

[Hoe reguliere maaltijden te gebruiken 1](#Hoe-reguliere-maaltijden-te-gebruiken-1)

[Hoe reguliere maaltijden te gebruiken 2](#Hoe-reguliere-maaltijden-te-gebruiken-2)

[Hoe reguliere maaltijden te gebruiken 3](#Hoe-reguliere-maaltijden-te-gebruiken-3)

---

## TTS -filterfunctie

	Instellingen -TTS -filterinstelling
	
	Deze functie wordt gebruikt om speciale tekens of irritante zinnen te wijzigen tijdens het afspelen van TTS.
	
	Met de downloadfunctie kunt u enkele patronen toevoegen die een ontwikkelaar vooraf naar uw voorkeur heeft gemaakt.
	
	Het filter kan eenvoudig worden gemaakt, maar het gebruik van reguliere uitdrukkingen kan de complexe structuur veranderen.

[Lijst](#Lijst)

---

## Tekstbatchaanpassing

	Instellingen -Tekst Batch -aanpassing
	
	Deze functie is een functie die enkele speciale tekens, irritante zinnen of wijzigingen in andere letters verwijdert.
	
	In tegenstelling tot het TTS -filter, zullen batchmodificaties het origineel zelf wijzigen.
	
	De bedoeling werd voor het eerst geïntroduceerd om te worden toegevoegd om de frequente bewustmakingsfouten na de OCR -behandeling direct te wijzigen.
	
	Als u solliciteert, kunt u bepaalde zinnen in het document wijzigen / verwijderen.

[Lijst](#Lijst)

---

## TTS -filter downloadfunctie

	Dit is een functie waarmee u het door de ontwikkelaar geproduceerde TTS -filter kunt downloaden.
	
	De ontwikkelaar is Koreaans.
	
	De meeste filters zijn geschreven in het Koreaans.
	
	Als u u echter vraagt ​​om een ​​filter toe te voegen via rapportagefunctie of telegramrapport, kunt u dit op elk gewenst moment toevoegen.
	
	Als u het heeft over de vereisten op het telegram, kan ik u helpen binnen de grenzen die ik weet.

[Lijst](#Lijst)

---

## Download batch -modificatiefunctie

	U kunt de batch -modificatietekst ontvangen die door de ontwikkelaar is geproduceerd.
	
	De ontwikkelaar is Koreaans.
	
	Batchaanpassingen worden toegevoegd om de perceptiefout te verbeteren die herhaaldelijk optreedt na OCR -behandeling.
	
	Het wordt gebruikt om het te wijzigen wanneer het wordt herkend als een woord dat niet in het land is na OCR -herkenning.
	
	Als u de rapportfunctie gebruikt, kunt u filters en batchaanpassingen voor elk land verstrekken.

[Lijst](#Lijst)

---

## Hoe standaard te gebruiken

	TTS -filter- of batch -modificaties gebruiken vergelijkbare mechanismen.
	
	De standaardmethode is vrij eenvoudig.
	
	Klik op het filterhout en de knop.
	
	Wanneer het in pop -ups verschijnt, kunt u de tekst invoeren om te wijzigen in het tekstveld.
	
	Tot tot tot fite heeft de tekst ingevoerd die wordt afgesloten.
	
	Om de drie uitroeptekeningen in één te veranderen, kunt u als volgt invoeren.
	
	van: !!!
	
	Naar:!
	
	Zoals hierboven kunt u de drie uitroeptekeningen wijzigen in één.
	
	Dit kan worden verhinderd het uitroepteken te lezen bij het luisteren naar TTS.

[Lijst](#Lijst)

---

## Hoe reguliere maaltijden te gebruiken 1

	De reguliere expressie biedt een methode om de tekens te veranderen met behulp van een specifiek patroon.
	
	Ik zal bijvoorbeeld drie uitroeptekeningen nemen die op de standaard manier worden genoemd.
	
	Wat als er meer dan drie uitroeptekeningen zijn?
	
	Als u geen regelmatige maaltijden heeft, moet u twee tot tien één voor één invoeren. Dit is een erg vervelende taak.
	
	Als u regelmatig maaltijden gebruikt, kunt u het uitroepteken converteren door meer dan n of n op te geven.
	
	We hebben snelkoppelingen toegevoegd voor eenvoudig schrijven.
	
	1. Controleer regelmatig gebruik.
	
	2. Van! Voer een tabel in.
	
	3. Herhaal meer dan eens in het vorige personage. (Snelkoppeling)
	
	4. Naar:!
	
	Als u invoert zoals hierboven, is dit het resultaat als volgt.
	
	van:! {1,}
	
	Naar:!
	
	Als u zoals hierboven invoert, als het uitroepteken minstens eenmaal wordt herhaald, verandert u in één uitroepteken.

[Lijst](#Lijst)

---

## Hoe reguliere maaltijden te gebruiken 2

	Wanneer u regelmatig maaltijden gebruikt, wilt u misschien enkele zinnen veranderen en alleen enkele zinnen wijzigen.
	
	Stel bijvoorbeeld dat er een zin als deze is:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbb
	
	Zoals hierboven bestaat het aantal A en het aantal B willekeurig.
	
	Als A voor het nummer wordt achtergelaten, kan A als volgt worden gebruikt als hij later wil veranderen.
	
	De betekenis van +betekent dat het personage op een rij uitkomt.
	
	Van: (A+) B+
	
	TO: $ 1s
	
	resultaat :
	
	AAAS
	
	Aaaas
	
	AaaaaS
	
	De reguliere expressie in de horizontale () kan worden gehandhaafd met behulp van $ 1.
	
	Als u de eerste b van B wilt behouden, kunt u als volgt schrijven.
	
	Van: (a+) (b) b+
	
	Tot: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	De reguliere expressie in de eerste horizontale () is $ 1 en de reguliere maaltijd in de tweede horizontale is $ 2.
	
	Dit is geen lage grammatica voor degenen die Vcode gebruiken.
	
	Als u deze functie toepast, is dit een krachtige functie waar u zoveel mogelijk naar kunt luisteren.

[Lijst](#Lijst)

---

## Hoe reguliere maaltijden te gebruiken 3

	Ik heb de speciale reguliere maaltijd hierboven uitgelegd, dus ik zal de reguliere sneltoets uitleggen.
	
	.: bericht
	
	\ d: cijfers
	
	+: Herhaal herhalen
	
	Druk op de tekstknop. U kunt deze invoer zien.
	
	+ Betekent herhaling.+ Verwijst naar verschillende tekens.
	
	Voor herhaling van getallen kunt u \ d+invoeren. Dit is het filterverwerking van alle getallen.
	
	Als u de tekst met OCR uithaalt, kunt u als volgt invoeren als het paginanummer vervelend is.
	
	\ d {1,3} Als u dit doet, worden alle 1 ~ 999 -nummers verwijderd.
	
	Als u aanvullende vragen heeft over reguliere maaltijden, neem dan contact met ons op via Telegrem.



[Lijst](#Lijst)

---


