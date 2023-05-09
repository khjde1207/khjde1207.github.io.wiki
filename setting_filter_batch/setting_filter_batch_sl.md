
# TTS pregledovalnik besedila TTS filter / Funkcija spreminjanja serije besedila

## Seznam

---

[Funkcija filtra TTS](#Funkcija-filtra-TTS)

[Sprememba serije besedila](#Sprememba-serije-besedila)

[Funkcija prenosa filtra TTS](#Funkcija-prenosa-filtra-TTS)

[Prenesite funkcijo spreminjanja šarže](#Prenesite-funkcijo-spreminjanja-šarže)

[Kako uporabiti privzeto](#Kako-uporabiti-privzeto)

[Kako uporabljati navadne obroke 1](#Kako-uporabljati-navadne-obroke-1)

[Kako uporabljati navadne obroke 2](#Kako-uporabljati-navadne-obroke-2)

[Kako uporabljati navadne obroke 3](#Kako-uporabljati-navadne-obroke-3)

---

## Funkcija filtra TTS

	Nastavitve -TTS nastavitev filtra
	
	Ta funkcija se uporablja za spreminjanje posebnih znakov ali nadležnih stavkov med predvajanjem TTS.
	
	Funkcija za prenos vam omogoča, da dodate nekaj vzorcev, ki jih je razvijalec vnaprej podal na vaše želje.
	
	Filter je mogoče narediti preprosto, vendar lahko uporaba rednih izrazov spremeni kompleksno strukturo.

[Seznam](#Seznam)

---

## Sprememba serije besedila

	Nastavitve -Tektna sprememba serije
	
	Ta funkcija je funkcija, ki odstrani nekatere posebne znake, nadležne stavke ali spremembe drugih črk.
	
	Za razliko od filtra TTS bodo spreminjanja šarže spremenili sam original.
	
	Prvič je bil uveden namen, da se po zdravljenju z OCR neposredno doda za neposredno spreminjanje pogostih napak v ozaveščanju.
	
	Če se prijavite, lahko v dokumentu spremenite / izbrišete določene stavke.

[Seznam](#Seznam)

---

## Funkcija prenosa filtra TTS

	To je funkcija, ki omogoča prenos filtra TTS, ki ga je ustvaril razvijalec.
	
	Razvijalec je korejski.
	
	Večina filtrov je napisanih v korejščini.
	
	Če pa vas prosite, da dodate filter prek funkcije poročanja ali poročila o telegramu, ga lahko dodate kadar koli.
	
	Če govorite o zahtevah na Telegramu, vam lahko pomagam v mejah, ki jih poznam.

[Seznam](#Seznam)

---

## Prenesite funkcijo spreminjanja šarže

	Lahko prejmete besedilo za spreminjanje šarže, ki ga je ustvaril razvijalec.
	
	Razvijalec je korejski.
	
	Za izboljšanje napake dojemanja se dodajo spreminjanja šarže, ki se večkrat pojavi po zdravljenju z OCR.
	
	Uporablja se za spreminjanje, ko je prepoznana kot beseda, ki ni v državi po prepoznavanju OCR.
	
	Če uporabljate funkcijo poročila, lahko za vsako državo navedete filtre in spreminjanje paketov.

[Seznam](#Seznam)

---

## Kako uporabiti privzeto

	TTS filter ali spreminjanje šarž uporablja podobne mehanizme.
	
	Privzeta metoda je povsem preprosta.
	
	Kliknite filtrirni les in gumb.
	
	Ko se prikaže v Pop -pis, lahko vnesete besedilo, da spremenite besedilno polje.
	
	To do tot fite je vstopil v besedilo, ki bo zaključeno.
	
	Če želite spremeniti tri klicaje v eno, lahko vstopite na naslednji način.
	
	Od: !!!
	
	Do:!
	
	Kot zgoraj, lahko tri klicaje spremenite v eno.
	
	To lahko preprečimo branje klicaje, ko poslušate TTS.

[Seznam](#Seznam)

---

## Kako uporabljati navadne obroke 1

	Redni izraz zagotavlja način spreminjanja znakov z določenim vzorcem.
	
	Na primer, vzel bom tri klicaje, omenjene na privzeti način.
	
	Kaj pa, če obstaja več kot tri klicaje?
	
	Če nimate rednih obrokov, morate vnesti dva do deset za drugo. To je zelo nadležna naloga.
	
	Če uporabljate navadne obroke, lahko klicaj pretvorite tako, da določite več kot N ali N.
	
	Za enostavno pisanje smo dodali bližnjice.
	
	1. Preverite redno uporabo.
	
	2. od! Vnesite tabelo.
	
	3. V prejšnjem znaku ponovite več kot enkrat. (Bližnjica)
	
	4. do :!
	
	Če vstopite kot zgoraj, bo rezultat na naslednji način.
	
	Od:! {1,}
	
	Do:!
	
	Če vstopite kot zgoraj, če se klicaj ponovi vsaj enkrat, se spremenite v eno klicajsko oznako.

[Seznam](#Seznam)

---

## Kako uporabljati navadne obroke 2

	Ko uporabljate navadne obroke, boste morda želeli spremeniti nekaj stavkov in spremeniti le nekaj stavkov.
	
	Recimo, da obstaja takšna fraza:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbb
	
	Kot zgoraj, obstajata število A in število B naključno.
	
	Če je A ostal pred številko, se lahko uporabi A na naslednji način, če želi kasneje spremeniti B.
	
	Pomen +pomeni, da lik izide po vrsti.
	
	od: (a+) b+
	
	Na: 1 $
	
	rezultat:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Redni izraz v horizontalnem () je mogoče vzdrževati z uporabo 1 USD.
	
	Če želite obdržati prvi B B, lahko pišete na naslednji način.
	
	od: (a+) (b) b+
	
	Do: 1 $ $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Redni izraz v prvem horizontalnem () znaša 1 USD, redni obrok v drugem vodoraku pa 2 USD.
	
	To ni nizka slovnica za tiste, ki uporabljajo vCode.
	
	Če uporabite to funkcijo, je to močna funkcija, ki jo lahko poslušate čim več.

[Seznam](#Seznam)

---

## Kako uporabljati navadne obroke 3

	Zgoraj sem razložil poseben redni obrok, zato bom razložil redni ključ bližnjice.
	
	.: sporočilo
	
	\ d: številke
	
	+: Ponovite ponovitev
	
	Pritisnite gumb besedila. Lahko vidite ta vnos.
	
	+ Pomeni ponavljanje.+ Se nanaša na več znakov.
	
	Za ponavljanje številk lahko vnesete \ d+. To je filter, ki obdela vse številke.
	
	Če besedilo izvlečete z OCR, lahko vnesete na naslednji način, če je številka strani moteča.
	
	\ d {1,3} Če to storite, bodo odstranjene vse 1 ~ 999 številk.
	
	Če imate dodatna vprašanja o rednih obrokih, nas kontaktirajte prek Telegrema.



[Seznam](#Seznam)

---


