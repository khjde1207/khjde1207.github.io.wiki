
# TTS Visualitzador de text TTS Filtre / Text Modificació de la modificació

## Inscriure

---

[Funció del filtre TTS](#Funció-del-filtre-TTS)

[Modificació de lots de text](#Modificació-de-lots-de-text)

[Funció de descàrrega del filtre TTS](#Funció-de-descàrrega-del-filtre-TTS)

[Descarregueu la funció de modificació de lots](#Descarregueu-la-funció-de-modificació-de-lots)

[Com utilitzar el valor per defecte](#Com-utilitzar-el-valor-per-defecte)

[Com utilitzar els àpats regulars 1](#Com-utilitzar-els-àpats-regulars-1)

[Com utilitzar els àpats regulars 2](#Com-utilitzar-els-àpats-regulars-2)

[Com utilitzar els àpats habituals 3](#Com-utilitzar-els-àpats-habituals-3)

---

## Funció del filtre TTS

	Configuració -TTS Configuració del filtre
	
	Aquesta funció s'utilitza per modificar caràcters especials o frases molestes durant la reproducció TTS.
	
	La funció de descàrrega us permet afegir alguns patrons que un desenvolupador ha fet amb antelació a les vostres preferències.
	
	El filtre es pot fer simplement, però l'ús d'expressions regulars pot canviar l'estructura complexa.

[Inscriure](#Inscriure)

---

## Modificació de lots de text

	Configuració -Text Modificació de lots
	
	Aquesta funció és una característica que elimina alguns caràcters especials, frases molestes o canvis a altres lletres.
	
	A diferència del filtre TTS, les modificacions per lots modificaran l'original.
	
	Es va introduir per primera vegada la intenció per modificar directament els errors de consciència freqüents després del tractament amb OCR.
	
	Si ho sol·liciteu, podeu modificar / eliminar determinades frases al document.

[Inscriure](#Inscriure)

---

## Funció de descàrrega del filtre TTS

	Aquesta és una característica que us permet descarregar el filtre TTS produït pel desenvolupador.
	
	El desenvolupador és coreà.
	
	La majoria dels filtres estan escrits en coreà.
	
	Tanmateix, si us demaneu que afegiu un filtre mitjançant la funció d’informació o l’informe Telegram, podeu afegir -lo en qualsevol moment.
	
	Si parleu dels requisits del telegrama, us puc ajudar dins dels límits que conec.

[Inscriure](#Inscriure)

---

## Descarregueu la funció de modificació de lots

	Podeu rebre el text de modificació per lots produït pel desenvolupador.
	
	El desenvolupador és coreà.
	
	S’afegeixen modificacions per lots per millorar l’error de percepció que es produeix repetidament després del tractament amb OCR.
	
	S'utilitza per modificar -lo quan es reconeix com una paraula que no es troba al país després del reconeixement de l'OCR.
	
	Si utilitzeu la funció d’informe, podeu proporcionar modificacions de filtres i lots per a cada país.

[Inscriure](#Inscriure)

---

## Com utilitzar el valor per defecte

	Les modificacions del filtre o per lots TTS utilitzen mecanismes similars.
	
	El mètode per defecte és força senzill.
	
	Feu clic a la fusta del filtre i al botó.
	
	Quan apareix a Pop -Ups, podeu introduir el text per canviar al camp de text.
	
	Per a tot Fite introduït el text que es conclourà.
	
	Per canviar les tres marques d'exclamació en una, podeu entrar de la manera següent.
	
	De: !!!
	
	A:!
	
	Com anteriorment, podeu canviar les tres marques d’exclamació a una.
	
	Es pot evitar que llegeixi el signe d’exclamació quan escolteu TTS.

[Inscriure](#Inscriure)

---

## Com utilitzar els àpats regulars 1

	L’expressió regular proporciona un mètode per canviar els caràcters mitjançant un patró específic.
	
	Per exemple, faré tres marques d’exclamació esmentades de manera predeterminada.
	
	Què passa si hi ha més de tres marques d’exclamació?
	
	Si no teniu menjars habituals, heu d’introduir de dos a deu un per un. Aquesta és una tasca molt molesta.
	
	Si utilitzeu menjars regulars, podeu convertir la marca d’exclamació especificant més de N o N.
	
	Hem afegit dreceres per a una escriptura fàcil.
	
	1. Comproveu l’ús regular.
	
	2. de! Introduïu una taula.
	
	3. Repetiu més d'una vegada al personatge anterior. (Drecera)
	
	4. A:!
	
	Si introduïu com anteriorment, serà el resultat de la manera següent.
	
	de:! {1,}
	
	A:!
	
	Si introduïu com anteriorment, si la marca d’exclamació es repeteix almenys una vegada, canviareu a un marc d’exclamació.

[Inscriure](#Inscriure)

---

## Com utilitzar els àpats regulars 2

	Quan utilitzeu menjars regulars, potser voldreu canviar algunes frases i canviar només algunes frases.
	
	Per exemple, suposem que hi ha una frase com aquesta:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbbbbbb
	
	Com anteriorment, el nombre de A i el nombre de B existeix aleatòriament.
	
	Si es deixa A abans del número, es pot utilitzar A de la manera següent si vol canviar B més endavant.
	
	El significat de +significa que el personatge surt segura.
	
	de: (a+) b+
	
	A: $ 1s
	
	resultat:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	L'expressió regular de l'horitzontal () es pot mantenir amb 1 $.
	
	Si voleu mantenir el primer B de B, podeu escriure de la manera següent.
	
	de: (a+) (b) b+
	
	A: 1 $ 2S
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	L’expressió regular del primer horitzontal () és d’1 $ i l’àpat regular a la segona horitzontal és de 2 dòlars.
	
	Aquesta no és una gramàtica baixa per als que utilitzen VCode.
	
	Si apliqueu aquesta funció, és una característica potent que podeu escoltar el màxim possible.

[Inscriure](#Inscriure)

---

## Com utilitzar els àpats habituals 3

	Vaig explicar el menjar especial especial anterior, així que explicaré la clau de drecera regular.
	
	.: Missatge
	
	\ d: números
	
	+: Repetir repetir
	
	Premeu el botó de text. Podeu veure aquesta entrada.
	
	+ Significa repetició.+ Es refereix a diversos caràcters.
	
	Per a la repetició de números, podeu introduir \ d+. Aquest és el processament del filtre Tots els números.
	
	Si extreu el text amb OCR, podeu introduir de la manera següent si el número de pàgina és molest.
	
	\ d {1,3} Si ho feu, s'eliminaran tots els números 1 ~ 999.
	
	Si teniu alguna consulta addicional sobre els àpats habituals, poseu -vos en contacte amb nosaltres a través de Telegrem.



[Inscriure](#Inscriure)

---


