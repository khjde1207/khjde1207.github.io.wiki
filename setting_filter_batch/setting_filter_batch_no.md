
# TTS Text Viewer TTS Filter / Text Batch Modification Function

## Liste

---

[TTS filterfunksjon](#TTS-filterfunksjon)

[Modifisering av tekstbatch](#Modifisering-av-tekstbatch)

[Tts filter nedlastingsfunksjon](#Tts-filter-nedlastingsfunksjon)

[Last ned Batch Modification Function](#Last-ned-Batch-Modification-Function)

[Hvordan bruke standard](#Hvordan-bruke-standard)

[Hvordan bruke vanlige måltider 1](#Hvordan-bruke-vanlige-måltider-1)

[Hvordan bruke vanlige måltider 2](#Hvordan-bruke-vanlige-måltider-2)

[Hvordan bruke vanlige måltider 3](#Hvordan-bruke-vanlige-måltider-3)

---

## TTS filterfunksjon

	Innstillinger -TTS filterinnstilling
	
	Denne funksjonen brukes til å endre spesialtegn eller irriterende setninger under TTS -avspilling.
	
	Nedlastingsfunksjonen lar deg legge til noen mønstre som en utvikler har gjort på forhånd til din preferanse.
	
	Filteret kan lages enkelt, men ved bruk av vanlige uttrykk kan endre den komplekse strukturen.

[Liste](#Liste)

---

## Modifisering av tekstbatch

	Innstillinger -Tekst batchmodifisering
	
	Denne funksjonen er en funksjon som fjerner noen spesialtegn, irriterende setninger eller endringer i andre bokstaver.
	
	I motsetning til TTS -filteret, vil batchmodifikasjoner endre selve originalen.
	
	Intensjonen ble først introdusert for å bli lagt til for å direkte endre de hyppige bevissthetsfeilene etter OCR -behandling.
	
	Hvis du søker, kan du endre / slette visse setninger i dokumentet.

[Liste](#Liste)

---

## Tts filter nedlastingsfunksjon

	Dette er en funksjon som lar deg laste ned TTS -filteret produsert av utvikleren.
	
	Utvikleren er koreansk.
	
	De fleste filtre er skrevet på koreansk.
	
	Imidlertid, hvis du ber deg legge til et filter gjennom rapporteringsfunksjon eller Telegram -rapport, kan du når som helst legge til det.
	
	Hvis du snakker om kravene på telegrammet, kan jeg hjelpe deg innenfor de grensene jeg kjenner.

[Liste](#Liste)

---

## Last ned Batch Modification Function

	Du kan motta batch -modifiseringsteksten produsert av utvikleren.
	
	Utvikleren er koreansk.
	
	Batchmodifikasjoner legges til for å forbedre persepsjonsfeilen som oppstår gjentatte ganger etter OCR -behandling.
	
	Det brukes til å endre det når det anerkjennes som et ord som ikke er i landet etter OCR -anerkjennelse.
	
	Hvis du bruker rapportfunksjonen, kan du tilby filtre og batchendringer for hvert land.

[Liste](#Liste)

---

## Hvordan bruke standard

	TTS -filter- eller batchmodifikasjoner bruker lignende mekanismer.
	
	Standardmetoden er ganske enkel.
	
	Klikk på filteret og knappen.
	
	Når det vises i pop -ups, kan du legge inn teksten for å endre i tekstfeltet.
	
	Til å til å fite skrev inn teksten som vil bli avsluttet.
	
	For å endre de tre utropstegnene til en, kan du legge inn som følger.
	
	fra: !!!
	
	Til:!
	
	Som ovenfor kan du endre de tre utropstegnene til en.
	
	Dette kan forhindres fra å lese utropstegn når du lytter til TTS.

[Liste](#Liste)

---

## Hvordan bruke vanlige måltider 1

	Det vanlige uttrykket gir en metode for å endre tegnene ved hjelp av et spesifikt mønster.
	
	For eksempel vil jeg ta tre utropstegn som er nevnt på standard måte.
	
	Hva om det er mer enn tre utropstegn?
	
	Hvis du ikke har vanlige måltider, må du legge inn to til ti en etter en. Dette er en veldig irriterende oppgave.
	
	Hvis du bruker vanlige måltider, kan du konvertere utropstegn ved å spesifisere mer enn n eller n.
	
	Vi har lagt til snarveier for enkel skriving.
	
	1. Kontroller regelmessig bruk.
	
	2. Fra! Skriv inn en tabell.
	
	3. Gjenta mer enn en gang i forrige karakter. (Snarvei)
	
	4. Til :!
	
	Hvis du kommer inn som ovenfor, vil det være resultatet som følger.
	
	fra:! {1,}
	
	Til:!
	
	Hvis du skriver inn som ovenfor, hvis utropstegn blir gjentatt minst en gang, vil du endre til ett utropstegn.

[Liste](#Liste)

---

## Hvordan bruke vanlige måltider 2

	Når du bruker vanlige måltider, kan det være lurt å endre noen setninger og bare endre noen setninger.
	
	Anta for eksempel at det er en setning som dette:
	
	AAABBB
	
	Aaaabbb
	
	Aaaabbbbbbbbbb
	
	Som ovenfor eksisterer antallet A og antall B tilfeldig.
	
	Hvis A blir stående før tallet, kan A brukes som følger hvis han vil endre B senere.
	
	Betydningen av +betyr at karakteren kommer ut på rad.
	
	Fra: (A+) B+
	
	Til: $ 1s
	
	resultat :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Det vanlige uttrykket i horisontalt () kan opprettholdes ved å bruke $ 1.
	
	Hvis du vil beholde den første B av B, kan du skrive som følger.
	
	Fra: (a+) (b) b+
	
	Til: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Det vanlige uttrykket i det første horisontale () er $ 1 og det vanlige måltidet i det andre horisontale er $ 2.
	
	Dette er ikke en lav grammatikk for de som bruker VCode.
	
	Hvis du bruker denne funksjonen, er det en kraftig funksjon som du kan lytte til så mye som mulig.

[Liste](#Liste)

---

## Hvordan bruke vanlige måltider 3

	Jeg forklarte det spesielle vanlige måltidet ovenfor, så jeg vil forklare den vanlige snarveisnøkkelen.
	
	.: beskjed
	
	\ d: tall
	
	+: Gjenta gjenta
	
	Trykk på tekstknappen. Du kan se denne inngangen.
	
	+ Betyr repetisjon.+ Refererer til flere tegn.
	
	For repetisjon av tall kan du legge inn \ D+. Dette er filterbehandlingen alle tall.
	
	Hvis du trekker ut teksten med OCR, kan du legge inn som følger hvis sidetallet er irriterende.
	
	\ d {1,3} Hvis du gjør dette, blir alle 1 ~ 999 -tallene fjernet.
	
	Hvis du har noen ekstra henvendelser om vanlige måltider, kan du kontakte oss gjennom Telegrem.



[Liste](#Liste)

---


