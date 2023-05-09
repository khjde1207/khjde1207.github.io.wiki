
# TTS teksta skatītājs TTS filtrs / teksta partijas modifikācijas funkcija

## Saraksts

---

[TTS filtra funkcija](#TTS-filtra-funkcija)

[Teksta partijas modifikācija](#Teksta-partijas-modifikācija)

[TTS filtra lejupielādes funkcija](#TTS-filtra-lejupielādes-funkcija)

[Lejupielādējiet partijas modifikācijas funkciju](#Lejupielādējiet-partijas-modifikācijas-funkciju)

[Kā izmantot noklusējuma](#Kā-izmantot-noklusējuma)

[Kā lietot regulāras maltītes 1](#Kā-lietot-regulāras-maltītes-1)

[Kā lietot regulāras maltītes 2](#Kā-lietot-regulāras-maltītes-2)

[Kā lietot regulāras maltītes 3](#Kā-lietot-regulāras-maltītes-3)

---

## TTS filtra funkcija

	Iestatījumi -TTS filtra iestatīšana
	
	Šī funkcija tiek izmantota, lai modificētu īpašās rakstzīmes vai kaitinošas frāzes TTS atskaņošanas laikā.
	
	Lejupielādes funkcija ļauj jūsu izvēlei pievienot dažus modeļus, kurus izstrādātājs ir izveidojis iepriekš.
	
	Filtru var izgatavot vienkārši, bet regulāru izteiksmju izmantošana var mainīt sarežģīto struktūru.

[Saraksts](#Saraksts)

---

## Teksta partijas modifikācija

	Iestatījumi -teksta partijas modifikācija
	
	Šī funkcija ir funkcija, kas noņem dažas īpašas rakstzīmes, kaitinošas frāzes vai izmaiņas citos burtos.
	
	Atšķirībā no TTS filtra, partijas modifikācijas modificēs pašu oriģinālu.
	
	Pirmoreiz tika ieviests nodoms, lai tieši modificētu biežās izpratnes kļūdas pēc OCR apstrādes.
	
	Ja piesakāties, dokumentā varat modificēt / izdzēst noteiktus teikumus.

[Saraksts](#Saraksts)

---

## TTS filtra lejupielādes funkcija

	Šī ir funkcija, kas ļauj lejupielādēt izstrādātāja ražoto TTS filtru.
	
	Izstrādātājs ir korejietis.
	
	Lielākā daļa filtru ir rakstīti korejiešu valodā.
	
	Tomēr, ja jūs lūdzat pievienot filtru, izmantojot ziņošanas funkciju vai telegrammas pārskatu, varat to pievienot jebkurā laikā.
	
	Ja jūs runājat par prasībām uz telegrammu, es varu jums palīdzēt zināmajās robežās.

[Saraksts](#Saraksts)

---

## Lejupielādējiet partijas modifikācijas funkciju

	Jūs varat saņemt izstrādātāja sagatavoto partijas modifikācijas tekstu.
	
	Izstrādātājs ir korejietis.
	
	Tiek pievienotas partijas modifikācijas, lai uzlabotu uztveres kļūdu, kas atkārtoti rodas pēc OCR apstrādes.
	
	To izmanto, lai to modificētu, kad tas tiek atzīts par vārdu, kas nav valstī pēc OCR atpazīšanas.
	
	Ja izmantojat pārskata funkciju, katrai valstij varat nodrošināt filtrus un partijas modifikācijas.

[Saraksts](#Saraksts)

---

## Kā izmantot noklusējuma

	TTS filtra vai partijas modifikācijās tiek izmantoti līdzīgi mehānismi.
	
	Noklusējuma metode ir diezgan vienkārša.
	
	Noklikšķiniet uz pogas Filtra koks un pogas.
	
	Kad tas parādās pop -ups, jūs varat ievadīt tekstu, lai mainītu teksta laukā.
	
	Uz to, lai Tot Fite ievadītu tekstu, kas tiks noslēgts.
	
	Lai mainītu trīs izsaukuma zīmes uz vienu, varat ievadīt šādi.
	
	no: !!!
	
	Uz:!
	
	Kā minēts iepriekš, jūs varat mainīt trīs izsaukuma zīmes uz vienu.
	
	Klausoties TTS, to var neļaut nolasīt izsaukuma zīmi.

[Saraksts](#Saraksts)

---

## Kā lietot regulāras maltītes 1

	Regulārā izteiksme nodrošina rakstzīmju maiņas metodi, izmantojot noteiktu modeli.
	
	Piemēram, es ņemšu trīs izsaukumu zīmes, kas minētas noklusējuma veidā.
	
	Ko darīt, ja ir vairāk nekā trīs izsaukumu zīmes?
	
	Ja jums nav regulāru ēdienu, jums jāievada divi līdz desmit pa vienam. Tas ir ļoti kaitinošs uzdevums.
	
	Ja lietojat regulāras maltītes, varat pārveidot izsaukuma zīmi, norādot vairāk nekā n vai n.
	
	Mēs esam pievienojuši saīsnes, lai to būtu ērti rakstīt.
	
	1. Pārbaudiet regulāru lietošanu.
	
	2. No! Ievadiet tabulu.
	
	3. Atkārtojiet vairāk nekā vienu reizi iepriekšējā rakstzīmē. (Saīsne)
	
	4. TO:!
	
	Ja jūs ievadīsities, kā minēts iepriekš, rezultāts būs šāds.
	
	no:! {1,}
	
	Uz:!
	
	Ja ievadāt iepriekš minēto, ja izsaukuma zīme tiek atkārtota vismaz vienu reizi, jūs mainīsities uz vienu izsaukuma zīmi.

[Saraksts](#Saraksts)

---

## Kā lietot regulāras maltītes 2

	Lietojot regulāras maltītes, ieteicams mainīt dažas frāzes un mainīt tikai dažas frāzes.
	
	Piemēram, pieņemsim, ka ir tāda frāze kā šī:
	
	Aaabbb
	
	Aaaabbb
	
	AaaabbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbB
	
	Kā minēts iepriekš, A skaits un B skaits ir nejauši.
	
	Ja A tiek atstāts pirms numura, A var izmantot šādi, ja viņš vēlas mainīt B vēlāk.
	
	+Nozīme nozīmē, ka varonis iznāk pēc kārtas.
	
	no: (a+) b+
	
	Uz: 1 USD
	
	Rezultāts:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Regulāru izteiksmi horizontālā () var uzturēt, izmantojot 1 USD.
	
	Ja vēlaties saglabāt pirmo B B, varat rakstīt šādi.
	
	no: (a+) (b) b+
	
	Uz: USD 1 USD 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Regulārā izteiksme pirmajā horizontālā () ir USD 1, bet parastā maltīte otrajā horizontālā ir 2 USD.
	
	Tā nav zema gramatika tiem, kas izmanto vcode.
	
	Ja jūs izmantojat šo funkciju, tā ir jaudīga funkcija, kuru varat klausīties, cik vien iespējams.

[Saraksts](#Saraksts)

---

## Kā lietot regulāras maltītes 3

	Es paskaidroju iepriekš minēto parasto maltīti, tāpēc paskaidrošu parasto saīsnes atslēgu.
	
	.: Ziņojums
	
	\ D: Skaitļi
	
	+: Atkārtojiet atkārtot
	
	Nospiediet teksta pogu. Jūs varat redzēt šo ievadi.
	
	+ Nozīmē atkārtošanos.+ Attiecas uz vairākām rakstzīmēm.
	
	Skaitļu atkārtošanai varat ievadīt \ d+. Tas ir filtra apstrāde visus skaitļus.
	
	Ja jūs iegūstat tekstu ar OCR, varat ievadīt šādi, ja lapas numurs ir kaitinošs.
	
	\ D {1,3} Ja jūs to darāt, visi 1 ~ 999 skaitļi tiks noņemti.
	
	Ja jums ir kādi papildu jautājumi par regulārām maltītēm, lūdzu, sazinieties ar mums, izmantojot Telegrem.



[Saraksts](#Saraksts)

---


