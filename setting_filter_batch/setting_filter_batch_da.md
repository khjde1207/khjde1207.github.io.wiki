
# TTS TEXT VISER TTS FILTER / TEXT BATCH -modifikationsfunktion

## Liste

---

[TTS -filterfunktion](#TTS--filterfunktion)

[Tekstbatchmodifikation](#Tekstbatchmodifikation)

[TTS -filter downloadfunktion](#TTS--filter-downloadfunktion)

[Download batchmodifikationsfunktion](#Download-batchmodifikationsfunktion)

[Sådan bruges standard](#Sådan-bruges-standard)

[Hvordan man bruger almindelige måltider 1](#Hvordan-man-bruger-almindelige-måltider-1)

[Hvordan man bruger almindelige måltider 2](#Hvordan-man-bruger-almindelige-måltider-2)

[Hvordan man bruger almindelige måltider 3](#Hvordan-man-bruger-almindelige-måltider-3)

---

## TTS -filterfunktion

	Indstillinger -TTS Filterindstilling
	
	Denne funktion bruges til at ændre specialtegn eller irriterende sætninger under TTS -afspilning.
	
	Downloadfunktionen giver dig mulighed for at tilføje nogle mønstre, som en udvikler har gjort på forhånd til din præference.
	
	Filteret kan laves simpelthen, men ved hjælp af regelmæssige udtryk kan ændre den komplekse struktur.

[Liste](#Liste)

---

## Tekstbatchmodifikation

	Indstillinger -Text Batch Modifikation
	
	Denne funktion er en funktion, der fjerner nogle specialtegn, irriterende sætninger eller ændringer i andre bogstaver.
	
	I modsætning til TTS -filteret vil batchmodifikationer ændre selve originalen.
	
	Hensigten blev først introduceret for at blive tilføjet for direkte at ændre de hyppige bevidsthedsfejl efter OCR -behandling.
	
	Hvis du anvender, kan du ændre / slette visse sætninger i dokumentet.

[Liste](#Liste)

---

## TTS -filter downloadfunktion

	Dette er en funktion, der giver dig mulighed for at downloade TTS -filteret produceret af udvikleren.
	
	Udvikleren er koreansk.
	
	De fleste filtre er skrevet på koreansk.
	
	Hvis du imidlertid beder dig om at tilføje et filter gennem rapporteringsfunktion eller telegramrapport, kan du tilføje det når som helst.
	
	Hvis du taler om kravene på telegrammet, kan jeg hjælpe dig inden for de grænser, jeg kender.

[Liste](#Liste)

---

## Download batchmodifikationsfunktion

	Du kan modtage batchmodifikationsteksten produceret af udvikleren.
	
	Udvikleren er koreansk.
	
	Batchmodifikationer tilføjes for at forbedre opfattelsesfejlen, der forekommer gentagne gange efter OCR -behandling.
	
	Det bruges til at ændre det, når det anerkendes som et ord, der ikke er i landet efter OCR -anerkendelse.
	
	Hvis du bruger rapportfunktionen, kan du levere filtre og batchmodifikationer for hvert land.

[Liste](#Liste)

---

## Sådan bruges standard

	TTS -filter- eller batch -ændringer bruger lignende mekanismer.
	
	Standardmetoden er ganske enkel.
	
	Klik på filteret træ og knappen.
	
	Når det vises i pop -ups, kan du indtaste teksten for at ændre i tekstfeltet.
	
	At til at tote fite kom ind i teksten, der vil blive afsluttet.
	
	For at ændre de tre udråbstegn til en, kan du indtaste som følger.
	
	fra: !!!
	
	Til:!
	
	Som ovenfor kan du ændre de tre udråbstegn til en.
	
	Dette kan forhindres i at læse udråbstegn, når man lytter til TTS.

[Liste](#Liste)

---

## Hvordan man bruger almindelige måltider 1

	Det almindelige udtryk tilvejebringer en metode til ændring af tegnene ved hjælp af et specifikt mønster.
	
	For eksempel vil jeg tage tre udråbstegn, der er nævnt på standard måde.
	
	Hvad hvis der er mere end tre udråbstegn?
	
	Hvis du ikke har regelmæssige måltider, skal du indtaste to til ti efter en. Dette er en meget irriterende opgave.
	
	Hvis du bruger regelmæssige måltider, kan du konvertere udråbstegn ved at specificere mere end N eller N.
	
	Vi har tilføjet genveje til nem skrivning.
	
	1. Kontroller regelmæssig brug.
	
	2. Fra! Indtast en tabel.
	
	3. Gentag mere end én gang i den forrige karakter. (Genvej)
	
	4. Til :!
	
	Hvis du kommer ind som ovenfor, vil det være resultatet som følger.
	
	fra:! {1,}
	
	Til:!
	
	Hvis du kommer ind som ovenfor, hvis udråbstegn gentages mindst én gang, vil du ændre sig til et udråbstegn.

[Liste](#Liste)

---

## Hvordan man bruger almindelige måltider 2

	Når du bruger regelmæssige måltider, kan du muligvis kun ændre nogle sætninger og ændre nogle sætninger.
	
	Antag for eksempel, at der er en sætning som denne:
	
	Aaabbb
	
	Aaaabbb
	
	AaaAbbbbbbbbbb
	
	Som ovenfor eksisterer antallet af A og antallet af B tilfældigt.
	
	Hvis A er tilbage før nummeret, kan A bruges som følger, hvis han vil ændre B senere.
	
	Betydningen af ​​+betyder, at karakteren kommer ud i træk.
	
	Fra: (A+) B+
	
	Til: $ 1s
	
	resultat :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Det almindelige udtryk i vandret () kan opretholdes ved hjælp af $ 1.
	
	Hvis du vil beholde den første B i B, kan du skrive som følger.
	
	Fra: (a+) (b) b+
	
	Til: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Det almindelige udtryk i den første vandrette () er $ 1, og det almindelige måltid i den anden vandret er $ 2.
	
	Dette er ikke en lav grammatik for dem, der bruger VCode.
	
	Hvis du anvender denne funktion, er det en kraftfuld funktion, som du kan lytte til så meget som muligt.

[Liste](#Liste)

---

## Hvordan man bruger almindelige måltider 3

	Jeg forklarede det specielle almindelige måltid ovenfor, så jeg vil forklare den almindelige genvejstast.
	
	.: Besked
	
	\ D: tal
	
	+: Gentag gentag
	
	Tryk på tekstknappen. Du kan se dette input.
	
	+ Betyder gentagelse.+ Henviser til flere tegn.
	
	Til gentagelse af tal kan du indtaste \ d+. Dette er filterbehandlingen af ​​alle numre.
	
	Hvis du udtrækker teksten med OCR, kan du indtaste som følger, hvis sidetalet er irriterende.
	
	\ D {1,3} Hvis du gør dette, fjernes alle 1 ~ 999 numre.
	
	Hvis du har yderligere forespørgsler om regelmæssige måltider, bedes du kontakte os via Telegrem.



[Liste](#Liste)

---


