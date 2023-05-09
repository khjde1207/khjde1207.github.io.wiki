
# TTS Textvisare TTS -filter / textbatchmodifieringsfunktion

## Lista

---

[TTS -filterfunktion](#TTS--filterfunktion)

[Textbatchmodifiering](#Textbatchmodifiering)

[TTS -filternedladdningsfunktion](#TTS--filternedladdningsfunktion)

[Ladda ner batchmodifieringsfunktion](#Ladda-ner-batchmodifieringsfunktion)

[Hur man använder standard](#Hur-man-använder-standard)

[Hur man använder vanliga måltider 1](#Hur-man-använder-vanliga-måltider-1)

[Hur man använder vanliga måltider 2](#Hur-man-använder-vanliga-måltider-2)

[Hur man använder vanliga måltider 3](#Hur-man-använder-vanliga-måltider-3)

---

## TTS -filterfunktion

	Inställningar -TTS -filterinställning
	
	Denna funktion används för att modifiera specialtecken eller irriterande fraser under TTS -uppspelning.
	
	Nedladdningsfunktionen låter dig lägga till några mönster som en utvecklare har gjort i förväg till din preferens.
	
	Filtret kan göras enkelt, men att använda regelbundna uttryck kan ändra den komplexa strukturen.

[Lista](#Lista)

---

## Textbatchmodifiering

	Inställningar -text batchmodifiering
	
	Denna funktion är en funktion som tar bort vissa specialtecken, irriterande fraser eller ändringar av andra bokstäver.
	
	Till skillnad från TTS -filtret kommer batchmodifieringar att ändra själva originalet.
	
	Avsikten introducerades först för att direkt ändras för att direkt ändra de ofta medvetenhetsfelen efter OCR -behandling.
	
	Om du ansöker kan du ändra / ta bort vissa meningar i dokumentet.

[Lista](#Lista)

---

## TTS -filternedladdningsfunktion

	Detta är en funktion som gör att du kan ladda ner TTS -filtret som produceras av utvecklaren.
	
	Utvecklaren är koreansk.
	
	De flesta filter är skrivna på koreanska.
	
	Men om du ber dig lägga till ett filter genom rapporteringsfunktion eller telegramrapport kan du lägga till det när som helst.
	
	Om du pratar om kraven på telegramet kan jag hjälpa dig inom de gränser jag känner.

[Lista](#Lista)

---

## Ladda ner batchmodifieringsfunktion

	Du kan ta emot batchmodifieringstexten som produceras av utvecklaren.
	
	Utvecklaren är koreansk.
	
	Batchmodifieringar läggs till för att förbättra uppfattningsfelet som upprepas upprepade gånger efter OCR -behandling.
	
	Det används för att modifiera det när det erkänns som ett ord som inte är i landet efter OCR -erkännande.
	
	Om du använder rapportfunktionen kan du tillhandahålla filter och batchändringar för varje land.

[Lista](#Lista)

---

## Hur man använder standard

	TTS -filter eller batchmodifieringar använder liknande mekanismer.
	
	Standardmetoden är ganska enkel.
	
	Klicka på filter trä och knapp.
	
	När det visas i pop -ups kan du ange texten för att ändra i textfältet.
	
	Till till Tot Fite gick in i texten som kommer att avslutas.
	
	För att ändra de tre utropstecken till ett kan du ange enligt följande.
	
	från: !!!
	
	Till:!
	
	Som ovan kan du ändra de tre utropstecken till en.
	
	Detta kan förhindras från att läsa utropstecken när man lyssnar på TTS.

[Lista](#Lista)

---

## Hur man använder vanliga måltider 1

	Det regelbundna uttrycket ger en metod för att ändra karaktärerna med ett specifikt mönster.
	
	Till exempel tar jag tre utropstecken som nämns på standardvägen.
	
	Tänk om det finns mer än tre utropstecken?
	
	Om du inte har regelbundna måltider måste du mata in två till tio en efter en. Detta är en mycket irriterande uppgift.
	
	Om du använder regelbundna måltider kan du konvertera utropstecken genom att specificera mer än N eller N.
	
	Vi har lagt till genvägar för enkel skrivning.
	
	1. Kontrollera regelbunden användning.
	
	2. Från! Ange en tabell.
	
	3. Upprepa mer än en gång i föregående karaktär. (Genväg)
	
	4. Till:!
	
	Om du anger som ovan kommer det att vara resultatet enligt följande.
	
	från:! {1,}
	
	Till:!
	
	Om du anger som ovan, om utropstecken upprepas minst en gång, kommer du att byta till ett utropstecken.

[Lista](#Lista)

---

## Hur man använder vanliga måltider 2

	När du använder regelbundna måltider kanske du vill ändra några fraser och bara ändra några fraser.
	
	Anta till exempel att det finns en fras som denna:
	
	Aaabb
	
	Aaaabb
	
	AAAABBBBBBBBB
	
	Som ovan finns antalet A och antalet B slumpmässigt.
	
	Om A är kvar före numret kan A användas enligt följande om han vill ändra B senare.
	
	Betydelsen av +betyder att karaktären kommer ut i rad.
	
	Från: (a+) b+
	
	Till: $ 1s
	
	resultat :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Det regelbundna uttrycket i det horisontella () kan upprätthållas med $ 1.
	
	Om du vill behålla den första B i B kan du skriva enligt följande.
	
	Från: (a+) (b) b+
	
	Till: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Det regelbundna uttrycket i det första horisontella () är $ 1 och den vanliga måltiden i den andra horisontella är $ 2.
	
	Detta är inte en låg grammatik för dem som använder vcode.
	
	Om du tillämpar den här funktionen är det en kraftfull funktion som du kan lyssna på så mycket som möjligt.

[Lista](#Lista)

---

## Hur man använder vanliga måltider 3

	Jag förklarade den speciella regelbundna måltiden ovan, så jag kommer att förklara den vanliga genvägsnyckeln.
	
	.: Meddelande
	
	\ D: siffror
	
	+: Upprepa upprepningen
	
	Tryck på textknappen. Du kan se den här ingången.
	
	+ Betyder repetition.+ Avser flera tecken.
	
	För upprepning av siffror kan du ange \ D+. Detta är filterbehandlingen av alla siffror.
	
	Om du extraherar texten med OCR kan du ange enligt följande om sidnumret är irriterande.
	
	\ D {1,3} Om du gör detta kommer alla 1 ~ 999 -nummer att tas bort.
	
	Om du har ytterligare förfrågningar om vanliga måltider, vänligen kontakta oss via Telegrem.



[Lista](#Lista)

---


