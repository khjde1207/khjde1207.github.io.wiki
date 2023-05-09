
# TTS -tekstin katseluohjelma TTS -suodatin / tekstin erän muokkaustoiminto

## Lista

---

[TTS -suodatintoiminto](#TTS--suodatintoiminto)

[Tekstinmuutos](#Tekstinmuutos)

[TTS -suodattimen lataustoiminto](#TTS--suodattimen-lataustoiminto)

[Lataa erän muokkaustoiminto](#Lataa-erän-muokkaustoiminto)

[Kuinka käyttää oletusarvoa](#Kuinka-käyttää-oletusarvoa)

[Kuinka käyttää säännöllisiä aterioita 1](#Kuinka-käyttää-säännöllisiä-aterioita-1)

[Kuinka käyttää säännöllisiä aterioita 2](#Kuinka-käyttää-säännöllisiä-aterioita-2)

[Kuinka käyttää säännöllisiä aterioita 3](#Kuinka-käyttää-säännöllisiä-aterioita-3)

---

## TTS -suodatintoiminto

	Asetukset -Tts -suodatinasetus
	
	Tätä toimintoa käytetään erikoismerkkien tai ärsyttävien lauseiden muokkaamiseen TTS -toiston aikana.
	
	Latausominaisuuden avulla voit lisätä joitain kuvioita, jotka kehittäjä on tehnyt etukäteen mieltymyksesi.
	
	Suodatin voidaan tehdä yksinkertaisesti, mutta säännöllisten lausekkeiden käyttäminen voi muuttaa kompleksin rakennetta.

[Lista](#Lista)

---

## Tekstinmuutos

	Asetukset -Text erän muokkaus
	
	Tämä toiminto on ominaisuus, joka poistaa joitain erikoismerkkejä, ärsyttäviä lauseita tai muutoksia muihin kirjaimiin.
	
	Toisin kuin TTS -suodatin, erämuutokset muokkaavat alkuperäistä itse.
	
	Tarkoituksena otettiin ensin lisätty muuttamaan usein tietoisuusvirheitä suoraan OCR -hoidon jälkeen.
	
	Jos käytät, voit muokata / poistaa tietyt lauseet asiakirjassa.

[Lista](#Lista)

---

## TTS -suodattimen lataustoiminto

	Tämä on ominaisuus, jonka avulla voit ladata kehittäjän tuottaman TTS -suodattimen.
	
	Kehittäjä on korea.
	
	Suurin osa suodattimista on kirjoitettu koreaksi.
	
	Jos kuitenkin pyydät sinua lisäämään suodattimen raportointitoiminnon tai puhelinraportin avulla, voit lisätä sen milloin tahansa.
	
	Jos puhut sähkeen vaatimuksista, voin auttaa sinua tiedän rajojen sisällä.

[Lista](#Lista)

---

## Lataa erän muokkaustoiminto

	Voit vastaanottaa kehittäjän tuottaman erän muokkausteksti.
	
	Kehittäjä on korea.
	
	Erämuutoksia lisätään havaintovirheen parantamiseksi, joka tapahtuu toistuvasti OCR -käsittelyn jälkeen.
	
	Sitä käytetään sen muokkaamiseen, kun se tunnistetaan sanaksi, joka ei ole maassa OCR: n tunnustamisen jälkeen.
	
	Jos käytät raporttitoimintoa, voit antaa suodattimia ja erämuutoksia jokaiselle maalle.

[Lista](#Lista)

---

## Kuinka käyttää oletusarvoa

	TTS -suodatin- tai erämuutokset käyttävät samanlaisia ​​mekanismeja.
	
	Oletusmenetelmä on melko yksinkertainen.
	
	Napsauta suodatinpuu ja -painiketta.
	
	Kun se näkyy pop -UPS: ssä, voit kirjoittaa tekstin muuttaaksesi tekstikenttään.
	
	TOT: lle fite kirjoitti tekstin, joka saadaan päätökseen.
	
	Voit muuttaa kolmen huutomerkin yhdeksi, voit kirjoittaa seuraavasti.
	
	Lähettäjä: !!!
	
	TO :!
	
	Kuten yllä, voit vaihtaa kolme huutomerkkiä yhdeksi.
	
	Tämä voidaan estää lukemasta huutomerkkiä kuunnellessasi TTS: tä.

[Lista](#Lista)

---

## Kuinka käyttää säännöllisiä aterioita 1

	Säännöllinen lauseke tarjoaa menetelmän merkit muuttamaan tiettyä mallia käyttämällä.
	
	Esimerkiksi otan oletusmallissa mainitut kolme huutomerkkiä.
	
	Entä jos huutomerkkejä on enemmän kuin kolme?
	
	Jos sinulla ei ole säännöllisiä aterioita, sinun on syötettävä kaksi tai kymmenen yksi kerrallaan. Tämä on erittäin ärsyttävä tehtävä.
	
	Jos käytät säännöllisiä aterioita, voit muuntaa huutomerkin määrittämällä enemmän kuin n tai n.
	
	Olemme lisänneet pikakuvakkeita helppoa kirjoittamista varten.
	
	1. Tarkista säännöllinen käyttö.
	
	2. Kirjoita taulukko.
	
	3. Toista useammin kuin kerran edellisessä merkissä. (Pikakuvake)
	
	4. TO :!
	
	Jos kirjoitat kuten yllä, se on tulos seuraavasti.
	
	Lähettäjä :! {1,}
	
	TO :!
	
	Jos kirjoitat kuten yllä, jos huutomerkki toistetaan ainakin kerran, vaihdat yhdeksi huutomerkiksi.

[Lista](#Lista)

---

## Kuinka käyttää säännöllisiä aterioita 2

	Kun käytät säännöllisiä aterioita, kannattaa ehkä muuttaa joitain lauseita ja muuttaa vain joitain lauseita.
	
	Oletetaan esimerkiksi, että on olemassa tällainen lause:
	
	Aaabbb
	
	Aaabbbbb
	
	AAAABBBBBBBBBBB
	
	Kuten yllä, A: n lukumäärä ja B: n lukumäärä on satunnaisesti olemassa.
	
	Jos A on jäljellä ennen numeroa, A voidaan käyttää seuraavasti, jos hän haluaa muuttaa B myöhemmin.
	
	+ +Tarkoittaa, että merkki tulee ulos peräkkäin.
	
	Lähettäjä: (a+) b+
	
	To: 1 dollaria
	
	Tulos:
	
	AAAS
	
	Aaaas
	
	Aaaaaas
	
	Tavallinen lauseke vaakatasossa () voidaan ylläpitää 1 dollaria käyttämällä.
	
	Jos haluat pitää ensimmäisen B: n B: n, voit kirjoittaa seuraavasti.
	
	Lähettäjä: (a+) (b) b+
	
	To: $ 2s
	
	Aabs
	
	Aaabs
	
	Aaaaabs
	
	Säännöllinen lauseke ensimmäisessä vaakasuorassa () on 1 dollari ja säännöllinen ateria toisessa vaakasuorassa on 2 dollaria.
	
	Tämä ei ole alhainen kielioppi VCODE -käyttäjille.
	
	Jos käytät tätä toimintoa, se on tehokas ominaisuus, jota voit kuunnella niin paljon kuin mahdollista.

[Lista](#Lista)

---

## Kuinka käyttää säännöllisiä aterioita 3

	Selitin yllä olevan erityisen säännöllisen aterian, joten selitän säännöllisen pikakuvauksen.
	
	.: Viesti
	
	\ D: Numerot
	
	+: Toista toista
	
	Paina tekstipainiketta. Voit nähdä tämän syötteen.
	
	+ Tarkoittaa toistoa.+ Viittaa useisiin merkkeihin.
	
	Numeroiden toistamiseksi voit syöttää \ d+. Tämä on suodatin, joka käsittelee kaikkia numeroita.
	
	Jos puret tekstin OCR: llä, voit syöttää seuraavasti, jos sivunumero on ärsyttävää.
	
	\ D {1,3} Jos teet tämän, kaikki 1 ~ 999 numeroa poistetaan.
	
	Jos sinulla on lisäkyselyjä tavallisista aterioista, ota meihin yhteyttä Telegremin kautta.



[Lista](#Lista)

---


