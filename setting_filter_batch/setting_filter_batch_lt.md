
# TTS teksto žiūrovas TTS filtro / teksto partijos modifikavimo funkcija

## Sąrašas

---

[TTS filtro funkcija](#TTS-filtro-funkcija)

[Teksto partijos modifikacija](#Teksto-partijos-modifikacija)

[TTS filtro atsisiuntimo funkcija](#TTS-filtro-atsisiuntimo-funkcija)

[Atsisiųskite paketo modifikavimo funkciją](#Atsisiųskite-paketo-modifikavimo-funkciją)

[Kaip naudoti numatytąjį](#Kaip-naudoti-numatytąjį)

[Kaip naudoti įprastus patiekalus 1](#Kaip-naudoti-įprastus-patiekalus-1)

[Kaip naudoti įprastus patiekalus 2](#Kaip-naudoti-įprastus-patiekalus-2)

[Kaip naudoti įprastus patiekalus 3](#Kaip-naudoti-įprastus-patiekalus-3)

---

## TTS filtro funkcija

	Nustatymai -TTS filtro nustatymas
	
	Ši funkcija naudojama modifikuoti specialiuosius simbolius ar erzinančias frazes TTS atkūrimo metu.
	
	Atsisiuntimo funkcija leidžia pridėti keletą modelių, kuriuos kūrėjas iš anksto padarė pagal jūsų pasirinkimą.
	
	Filtras gali būti padarytas paprasčiausiai, tačiau naudojant įprastas išraiškas gali pakeisti sudėtingą struktūrą.

[Sąrašas](#Sąrašas)

---

## Teksto partijos modifikacija

	Nustatymai -Text partijos modifikacija
	
	Ši funkcija yra savybė, pašalinanti kai kuriuos specialiuosius simbolius, erzinančias frazes ar kitų raidžių pakeitimus.
	
	Skirtingai nuo TTS filtro, paketų modifikacijos modifikuos patį originalą.
	
	Pirmiausia buvo įvestas ketinimas būti pridedamas, kad būtų galima tiesiogiai modifikuoti dažnus sąmoningumo klaidas po OCR gydymo.
	
	Jei kreipiatės, dokumente galite modifikuoti / ištrinti tam tikrus sakinius.

[Sąrašas](#Sąrašas)

---

## TTS filtro atsisiuntimo funkcija

	Tai funkcija, leidžianti atsisiųsti kūrėjo sukurtą TTS filtrą.
	
	Kūrėjas yra korėjietis.
	
	Dauguma filtrų yra parašyti korėjiečių kalba.
	
	Tačiau jei paprašysite pridėti filtrą per ataskaitų teikimo funkciją arba „Telegram“ ataskaitą, galite bet kada pridėti.
	
	Jei kalbate apie telegramos reikalavimus, galiu jums padėti neviršijant mano pažįstamų ribų.

[Sąrašas](#Sąrašas)

---

## Atsisiųskite paketo modifikavimo funkciją

	Galite gauti kūrėjo sukurtą paketo modifikavimo tekstą.
	
	Kūrėjas yra korėjietis.
	
	Siekiant pagerinti suvokimo paklaidą, kuri pakartotinai įvyksta po OCR gydymo, pridedamos paketų modifikacijos.
	
	Jis naudojamas jį modifikuoti, kai jis pripažįstamas žodžiu, kuris nėra šalyje po OCR atpažinimo.
	
	Jei naudojate ataskaitos funkciją, kiekvienai šaliai galite pateikti filtrus ir paketų modifikacijas.

[Sąrašas](#Sąrašas)

---

## Kaip naudoti numatytąjį

	TTS filtro ar paketų modifikacijos naudoja panašius mechanizmus.
	
	Numatytasis metodas yra gana paprastas.
	
	Spustelėkite filtro medieną ir mygtuką.
	
	Kai jis pasirodo pop -Ups, galite įvesti tekstą, kad pakeistumėte teksto lauką.
	
	Į „Tot Fite“ įvedė tekstą, kuris bus baigtas.
	
	Norėdami pakeisti tris šauktukus į vieną, galite įvesti taip.
	
	Nuo: !!!
	
	Į :!
	
	Kaip aprašyta aukščiau, galite pakeisti tris šauktukus į vieną.
	
	Klausant TTS gali būti užkirstas kelias skaityti šauktuką.

[Sąrašas](#Sąrašas)

---

## Kaip naudoti įprastus patiekalus 1

	Įprasta išraiška pateikia simbolių keitimo metodą naudojant konkretų modelį.
	
	Pvz., Aš imsiuosi trijų numatytuoju būdu paminėtų šauktukų.
	
	O kas, jei yra daugiau nei trys šauktukai?
	
	Jei neturite įprastų patiekalų, turite įvesti nuo dviejų iki dešimties po vieną. Tai labai erzinanti užduotis.
	
	Jei naudojate įprastus patiekalus, galite konvertuoti šauktuką, nurodydami daugiau nei N arba N.
	
	Mes pridėjome nuorodas, kad lengvai rašytume.
	
	1. Patikrinkite reguliarų naudojimą.
	
	2. Nuo! Įveskite lentelę.
	
	3. Pakartokite daugiau nei vieną kartą ankstesniame personaže. (Trumpesnis kelias)
	
	4. iki :!
	
	Jei įvesite aukščiau, tai bus rezultatas taip.
	
	Nuo :! {1,}
	
	Į :!
	
	Jei įvesite aukščiau, jei šauktuko ženklas bent kartą pakartotas, pakeisite į vieną šauktuką.

[Sąrašas](#Sąrašas)

---

## Kaip naudoti įprastus patiekalus 2

	Kai naudojate įprastus patiekalus, galbūt norėsite pakeisti kai kurias frazes ir pakeisti tik kai kurias frazes.
	
	Pavyzdžiui, tarkime, kad yra tokia frazė:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbb
	
	Kaip aukščiau, atsitiktinai egzistuoja A ir B skaičius.
	
	Jei A liko prieš skaičių, A galima naudoti taip, jei jis nori pakeisti B vėliau.
	
	+Reikšmė reiškia, kad veikėjas išeina iš eilės.
	
	Iš: (a+) b+
	
	Į: 1 USD
	
	rezultatas :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Reguliarią išraišką horizontalioje () galima išlaikyti naudojant 1 USD.
	
	Jei norite išlaikyti pirmąjį B B, galite rašyti taip.
	
	Iš: (a+) (b) b+
	
	Į: 1 USD 2 USD
	
	AAABS
	
	AAAABS
	
	Aaaaabs
	
	Reguliari išraiška pirmame horizontalioje () yra 1 USD, o įprastas valgis antrame horizontaliame - 2 USD.
	
	Tai nėra žema gramatika tiems, kurie naudoja „VCode“.
	
	Jei pritaikysite šią funkciją, tai yra galinga savybė, kurios galite klausytis kuo daugiau.

[Sąrašas](#Sąrašas)

---

## Kaip naudoti įprastus patiekalus 3

	Paaiškinau aukščiau pateiktą įprastą įprastą patiekalą, todėl paaiškinsiu įprastą nuorodos raktą.
	
	.: Pranešimas
	
	\ D: Skaičiai
	
	+: Pakartoti pakartoti
	
	Paspauskite mygtuką Tekstas. Galite pamatyti šį įvestį.
	
	+ Reiškia pasikartojimą.+ Nurodomi keli simboliai.
	
	Norėdami pakartoti skaičius, galite įvesti \ d+. Tai yra filtrų apdorojimas visus skaičius.
	
	Jei ištraukiate tekstą su OCR, galite įvesti taip, kad puslapio numeris erzina.
	
	\ d {1,3} Jei tai padarysite, visi 1 ~ 999 numeriai bus pašalinti.
	
	Jei turite papildomų užklausų apie įprastus patiekalus, susisiekite su mumis per „Telegrem“.



[Sąrašas](#Sąrašas)

---


