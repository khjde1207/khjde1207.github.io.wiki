
# TTS Text Viewer TTS filter / funkcia modifikácie dávky textu

## Zoznam

---

[Funkcia filtra TTS](#Funkcia-filtra-TTS)

[Modifikácia textovej šarže](#Modifikácia-textovej-šarže)

[Funkcia sťahovania filtra TTS](#Funkcia-sťahovania-filtra-TTS)

[Stiahnite si funkciu modifikácie dávky](#Stiahnite-si-funkciu-modifikácie-dávky)

[Ako používať predvolené nastavenie](#Ako-používať-predvolené-nastavenie)

[Ako používať bežné jedlá 1](#Ako-používať-bežné-jedlá-1)

[Ako používať bežné jedlá 2](#Ako-používať-bežné-jedlá-2)

[Ako používať pravidelné jedlá 3](#Ako-používať-pravidelné-jedlá-3)

---

## Funkcia filtra TTS

	Nastavenia -TTS Filter Nastavenie
	
	Táto funkcia sa používa na úpravu špeciálnych znakov alebo nepríjemných fráz počas prehrávania TTS.
	
	Funkcia sťahovania vám umožňuje pridať niektoré vzory, ktoré vývojár vopred urobil pred vašimi preferenciami.
	
	Filter je možné vyrobiť jednoducho, ale pomocou regulárnych výrazov môže zmeniť zložitú štruktúru.

[Zoznam](#Zoznam)

---

## Modifikácia textovej šarže

	Nastavenia -text Modifikácia šarže
	
	Táto funkcia je funkciou, ktorá odstraňuje niektoré špeciálne znaky, nepríjemné frázy alebo zmeny iných písmen.
	
	Na rozdiel od filtra TTS, modifikácie dávok upravia samotný originál.
	
	Zámer sa prvýkrát zaviedol, aby sa priamy modifikoval časté chyby povedomia po liečbe OCR.
	
	Ak sa prihlásite, môžete v dokumente upraviť / odstrániť určité vety.

[Zoznam](#Zoznam)

---

## Funkcia sťahovania filtra TTS

	Toto je funkcia, ktorá vám umožňuje sťahovať filter TTS vyrobený vývojárom.
	
	Vývojár je kórejský.
	
	Väčšina filtrov je napísaná v kórejčine.
	
	Ak vás však požiadate o pridanie filtra prostredníctvom funkcie vykazovania alebo správy telegramov, môžete ho kedykoľvek pridať.
	
	Ak hovoríte o požiadavkách na telegram, môžem vám pomôcť v rámci limitov, ktoré poznám.

[Zoznam](#Zoznam)

---

## Stiahnite si funkciu modifikácie dávky

	Môžete dostať text modifikácie dávky vytvoreného vývojárom.
	
	Vývojár je kórejský.
	
	Pridajú sa modifikácie šarže na zlepšenie chyby vnímania, ktorá sa vyskytuje opakovane po liečbe OCR.
	
	Používa sa na jeho zmenu, keď sa rozpoznáva ako slovo, ktoré nie je v krajine po uznaní OCR.
	
	Ak používate funkciu prehľadu, môžete pre každú krajinu poskytnúť filtre a dávkové úpravy.

[Zoznam](#Zoznam)

---

## Ako používať predvolené nastavenie

	Modifikácie filtra TTS alebo dávky používajú podobné mechanizmy.
	
	Predvolená metóda je pomerne jednoduchá.
	
	Kliknite na drevo a tlačidlo filtra.
	
	Ak sa objaví v Pop -Ups, môžete zadať text, aby ste sa zmenili v textovom poli.
	
	To TOT FITE vstúpilo do textu, ktorý bude uzavretý.
	
	Ak chcete zmeniť tri výkričníky na jeden, môžete zadať nasledovne.
	
	Od: !!!
	
	TO:!
	
	Ako je uvedené vyššie, môžete zmeniť tri výkričnice na jeden.
	
	Pri počúvaní TTS je možné zabrániť čítaniu výkričníkov.

[Zoznam](#Zoznam)

---

## Ako používať bežné jedlá 1

	Regulárny výraz poskytuje metódu zmeny znakov pomocou špecifického vzoru.
	
	Napríklad vezmem tri výkričnice uvedené predvoleným spôsobom.
	
	Čo ak existujú viac ako tri výkričníky?
	
	Ak nemáte pravidelné jedlá, musíte zadať dva až desať po druhom. Toto je veľmi nepríjemná úloha.
	
	Ak používate pravidelné jedlá, môžete previesť výkričnú značku zadaním viac ako n alebo n.
	
	Pridali sme skratky pre ľahké písanie.
	
	1. Skontrolujte pravidelné použitie.
	
	2. Od! Zadajte tabuľku.
	
	3. V predchádzajúcom charaktere opakujte viackrát. (Skratka)
	
	4. TO:!
	
	Ak zadáte vyššie uvedené, bude to výsledok nasledovne.
	
	Od:! {1,}
	
	TO:!
	
	Ak zadáte vyššie uvedené, ak sa výkričník opakuje aspoň raz, zmeníte sa na jednu výkričnú značku.

[Zoznam](#Zoznam)

---

## Ako používať bežné jedlá 2

	Keď používate pravidelné jedlá, možno budete chcieť zmeniť niektoré frázy a zmeniť iba niektoré frázy.
	
	Predpokladajme napríklad, že existuje fráza, ako je táto:
	
	Aaabbb
	
	Aaaabbb
	
	AaaAbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
	
	Ako je uvedené vyššie, existuje počet A a počet B náhodne existuje.
	
	Ak A zostane pred číslom, A je možné použiť takto, ak chce zmeniť B neskôr.
	
	Význam +znamená, že postava vyjde v rade.
	
	od: (a+) b+
	
	TO: $ 1s
	
	výsledok:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Regulárny výraz v horizontálnom () je možné udržiavať pomocou $ 1.
	
	Ak si chcete ponechať prvý B z B, môžete písať takto.
	
	od: (a+) (b) b+
	
	TO: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Regulárny výraz v prvom horizontálnom () je 1 USD a pravidelné jedlo v druhom horizontálnom je 2 doláre.
	
	Toto nie je nízka gramatika pre tých, ktorí používajú vcode.
	
	Ak použijete túto funkciu, je to výkonná funkcia, ktorú môžete počúvať čo najviac.

[Zoznam](#Zoznam)

---

## Ako používať pravidelné jedlá 3

	Vysvetlil som špeciálne pravidelné jedlo vyššie, takže vysvetlím pravidelný kľúč skratky.
	
	.: Správa
	
	\ d: čísla
	
	+: Opakujte opakovanie
	
	Stlačte tlačidlo textu. Môžete vidieť tento vstup.
	
	+ Znamená opakovanie.+ Sa vzťahuje na niekoľko znakov.
	
	Na opakovanie čísel môžete zadať \ d+. Toto je spracovanie filtra všetkých čísel.
	
	Ak extrahujete text pomocou OCR, môžete zadať nasledovne, ak je číslo strany nepríjemné.
	
	\ d {1,3} Ak to urobíte, všetky čísla 1 ~ 999 sa odstránia.
	
	Ak máte akékoľvek ďalšie otázky týkajúce sa pravidelných jedál, kontaktujte nás prostredníctvom Telegrem.



[Zoznam](#Zoznam)

---


