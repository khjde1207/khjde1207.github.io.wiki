
# TTS Text Viewer TTS Filter / Text Batch Modification Function

## Ilista

---

[Function ng filter ng TTS](#Function-ng-filter-ng-TTS)

[Pagbabago ng Text Batch](#Pagbabago-ng-Text-Batch)

[TTS Filter Download Function](#TTS-Filter-Download-Function)

[I -download ang pagpapaandar ng pagbabago ng batch](#I--download-ang-pagpapaandar-ng-pagbabago-ng-batch)

[Paano gamitin ang default](#Paano-gamitin-ang-default)

[Kung paano gamitin ang mga regular na pagkain 1](#Kung-paano-gamitin-ang-mga-regular-na-pagkain-1)

[Paano Gumamit ng Regular na Pagkain 2](#Paano-Gumamit-ng-Regular-na-Pagkain-2)

[Paano Gumamit ng Regular na Pagkain 3](#Paano-Gumamit-ng-Regular-na-Pagkain-3)

---

## Function ng filter ng TTS

	Mga setting -TTS setting ng filter
	
	Ang pagpapaandar na ito ay ginagamit upang baguhin ang mga espesyal na character o nakakainis na mga parirala sa pag -playback ng TTS.
	
	Ang tampok na pag -download ay nagbibigay -daan sa iyo upang magdagdag ng ilang mga pattern na ginawa ng isang developer nang maaga sa iyong kagustuhan.
	
	Ang filter ay maaaring gawin nang simple, ngunit ang paggamit ng mga regular na expression ay maaaring baguhin ang kumplikadong istraktura.

[Ilista](#Ilista)

---

## Pagbabago ng Text Batch

	Mga Setting -Text Modification ng Batch
	
	Ang pagpapaandar na ito ay isang tampok na nag -aalis ng ilang mga espesyal na character, nakakainis na mga parirala, o mga pagbabago sa iba pang mga titik.
	
	Hindi tulad ng filter ng TTS, ang mga pagbabago sa batch ay magbabago sa orihinal mismo.
	
	Ang hangarin ay unang ipinakilala upang maidagdag upang direktang baguhin ang madalas na mga pagkakamali sa kamalayan pagkatapos ng paggamot sa OCR.
	
	Kung nag -aaplay ka, maaari mong baguhin / tanggalin ang ilang mga pangungusap sa dokumento.

[Ilista](#Ilista)

---

## TTS Filter Download Function

	Ito ay isang tampok na nagbibigay -daan sa iyo upang i -download ang TTS filter na ginawa ng developer.
	
	Ang developer ay Korean.
	
	Karamihan sa mga filter ay nakasulat sa Korean.
	
	Gayunpaman, kung hihilingin mo sa iyo na magdagdag ng isang filter sa pamamagitan ng pag -uulat ng pag -uulat o ulat ng Telegram, maaari mo itong idagdag sa anumang oras.
	
	Kung pinag -uusapan mo ang mga kinakailangan sa telegrama, makakatulong ako sa iyo sa loob ng mga limitasyong alam ko.

[Ilista](#Ilista)

---

## I -download ang pagpapaandar ng pagbabago ng batch

	Maaari kang makatanggap ng teksto ng pagbabago ng batch na ginawa ng developer.
	
	Ang developer ay Korean.
	
	Ang mga pagbabago sa batch ay idinagdag upang mapagbuti ang error sa pang -unawa na nangyayari nang paulit -ulit pagkatapos ng paggamot sa OCR.
	
	Ginagamit ito upang baguhin ito kapag ito ay kinikilala bilang isang salita na wala sa bansa pagkatapos ng pagkilala sa OCR.
	
	Kung gagamitin mo ang pag -andar ng ulat, maaari kang magbigay ng mga filter at pagbabago ng batch para sa bawat bansa.

[Ilista](#Ilista)

---

## Paano gamitin ang default

	Ang mga pagbabago sa filter o batch ay gumagamit ng mga katulad na mekanismo.
	
	Ang default na pamamaraan ay medyo simple.
	
	I -click ang kahoy na filter at pindutan.
	
	Kapag lumilitaw ito sa mga pop -ups, maaari mong ipasok ang teksto upang magbago sa larangan ng teksto.
	
	Upang sa tot fite ay pumasok sa teksto na tatapusin.
	
	Upang mabago ang tatlong mga marka ng exclaim sa isa, maaari kang magpasok ng mga sumusunod.
	
	mula sa: !!!
	
	Sa:!
	
	Tulad ng nasa itaas, maaari mong baguhin ang tatlong mga marka ng exclaim sa isa.
	
	Maaari itong mapigilan mula sa pagbabasa ng marka ng bulalas kapag nakikinig sa TTS.

[Ilista](#Ilista)

---

## Kung paano gamitin ang mga regular na pagkain 1

	Ang regular na expression ay nagbibigay ng isang paraan ng pagbabago ng mga character gamit ang isang tukoy na pattern.
	
	Halimbawa, kukuha ako ng tatlong mga marka ng bulalas na nabanggit sa default na paraan.
	
	Paano kung mayroong higit sa tatlong mga marka ng exclaim?
	
	Kung wala kang regular na pagkain, kailangan mong mag -input ng dalawa hanggang sampung isa -isa. Ito ay isang nakakainis na gawain.
	
	Kung gumagamit ka ng mga regular na pagkain, maaari mong i -convert ang marka ng exclaim sa pamamagitan ng pagtukoy ng higit sa n o n.
	
	Nagdagdag kami ng mga shortcut para sa madaling pagsulat.
	
	1. Suriin ang regular na paggamit.
	
	2. Mula! Ipasok ang isang mesa.
	
	3. Ulitin ang higit sa isang beses sa nakaraang karakter. (Shortcut)
	
	4. TO :!
	
	Kung pumapasok ka tulad ng nasa itaas, ito ang magiging resulta tulad ng sumusunod.
	
	mula sa:! {1,}
	
	Sa:!
	
	Kung pumapasok ka tulad ng nasa itaas, kung ang marka ng exclaim ay paulit -ulit nang hindi bababa sa isang beses, magbabago ka sa isang marka ng exclaim.

[Ilista](#Ilista)

---

## Paano Gumamit ng Regular na Pagkain 2

	Kapag gumagamit ka ng mga regular na pagkain, maaaring gusto mong baguhin ang ilang mga parirala at baguhin lamang ang ilang mga parirala.
	
	Halimbawa, ipagpalagay na mayroong isang pariralang tulad nito:
	
	Aaabbb
	
	Aaaabbb
	
	AaaabbBBBBBBBB
	
	Tulad ng nasa itaas, ang bilang ng A at ang bilang ng B ay random na umiiral.
	
	Kung ang A ay naiwan bago ang numero, maaaring magamit ang A tulad ng sumusunod kung nais niyang baguhin ang B mamaya.
	
	Ang kahulugan ng +ay nangangahulugang ang character ay lumabas nang sunud -sunod.
	
	Mula sa: (A+) B+
	
	Sa: $ 1s
	
	Resulta:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	Ang regular na expression sa pahalang () ay maaaring mapanatili gamit ang $ 1.
	
	Kung nais mong panatilihin ang unang B ng B, maaari kang sumulat ng mga sumusunod.
	
	Mula sa: (a+) (b) B+
	
	Sa: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Ang regular na expression sa unang pahalang () ay $ 1 at ang regular na pagkain sa pangalawang pahalang ay $ 2.
	
	Hindi ito isang mababang grammar para sa mga gumagamit ng vcode.
	
	Kung inilalapat mo ang pagpapaandar na ito, ito ay isang malakas na tampok na maaari mong pakinggan hangga't maaari.

[Ilista](#Ilista)

---

## Paano Gumamit ng Regular na Pagkain 3

	Ipinaliwanag ko ang espesyal na regular na pagkain sa itaas, kaya ipapaliwanag ko ang regular na shortcut key.
	
	.: Mensahe
	
	\ D: Mga numero
	
	+: Ulitin ulitin
	
	Pindutin ang pindutan ng teksto. Maaari mong makita ang input na ito.
	
	+ Nangangahulugang pag -uulit.+ Tumutukoy sa maraming mga character.
	
	Para sa pag -uulit ng mga numero, maaari kang magpasok ng \ d+. Ito ang pagproseso ng filter sa lahat ng mga numero.
	
	Kung kinuha mo ang teksto gamit ang OCR, maaari kang magpasok ng mga sumusunod kung nakakainis ang numero ng pahina.
	
	\ d {1,3} Kung gagawin mo ito, ang lahat ng 1 ~ 999 na numero ay aalisin.
	
	Kung mayroon kang anumang karagdagang mga katanungan tungkol sa mga regular na pagkain, mangyaring makipag -ugnay sa amin sa pamamagitan ng Telegrem.



[Ilista](#Ilista)

---


