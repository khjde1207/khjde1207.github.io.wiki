
# TTS textový prohlížeč TTS Filtr / text dávkové modifikace funkce

## Seznam

---

[Funkce filtru TTS](#Funkce-filtru-TTS)

[Textová modifikace dávek](#Textová-modifikace-dávek)

[Funkce stahování filtru TTS](#Funkce-stahování-filtru-TTS)

[Stáhněte si funkci modifikace dávek](#Stáhněte-si-funkci-modifikace-dávek)

[Jak používat výchozí](#Jak-používat-výchozí)

[Jak používat běžná jídla 1](#Jak-používat-běžná-jídla-1)

[Jak používat běžná jídla 2](#Jak-používat-běžná-jídla-2)

[Jak používat běžná jídla 3](#Jak-používat-běžná-jídla-3)

---

## Funkce filtru TTS

	Nastavení -Nastavení filtru
	
	Tato funkce se používá k úpravě speciálních znaků nebo nepříjemných frází během přehrávání TTS.
	
	Funkce stahování umožňuje přidat některé vzory, které vývojář vytvořil předem k vaší preferenci.
	
	Filtr lze jednoduše provést, ale pomocí regulárních výrazů může změnit komplexní strukturu.

[Seznam](#Seznam)

---

## Textová modifikace dávek

	Nastavení -Text Batch Modification
	
	Tato funkce je funkcí, která odstraňuje některé speciální znaky, otravné fráze nebo změny jiných písmen.
	
	Na rozdíl od filtru TTS, dávkové úpravy upraví samotný originál.
	
	Záměr byl poprvé zaveden, aby byl přidán k přímému úpravě chyb častého povědomí po ošetření OCR.
	
	Pokud se přihlásíte, můžete určité věty upravit / odstranit v dokumentu.

[Seznam](#Seznam)

---

## Funkce stahování filtru TTS

	Toto je funkce, která vám umožní stáhnout filtr TTS vytvořený vývojářem.
	
	Vývojář je korejský.
	
	Většina filtrů je psána v korejštině.
	
	Pokud však požádáte, abyste přidali filtr prostřednictvím funkce hlášení nebo telegramu, můžete jej kdykoli přidat.
	
	Pokud mluvíte o požadavcích na telegramu, mohu vám pomoci v mezích, které znám.

[Seznam](#Seznam)

---

## Stáhněte si funkci modifikace dávek

	Můžete obdržet text dávkové úpravy vytvořený vývojářem.
	
	Vývojář je korejský.
	
	Přidávají se modifikace šarží pro zlepšení chyby vnímání, ke kterému se opakovaně vyskytuje po ošetření OCR.
	
	Používá se k jeho úpravě, když je uznáno jako slovo, které není v zemi po uznání OCR.
	
	Pokud používáte funkci sestavy, můžete pro každou zemi poskytnout filtry a dávkové úpravy.

[Seznam](#Seznam)

---

## Jak používat výchozí

	TTS filtr nebo dávkové úpravy používají podobné mechanismy.
	
	Výchozí metoda je poměrně jednoduchá.
	
	Klikněte na filtrační dřevo a tlačítko.
	
	Když se objeví v Pop -ups, můžete zadat text a změnit v textovém poli.
	
	K tot fite zadat text, který bude uzavřen.
	
	Chcete -li změnit tři vykřičníky na jeden, můžete zadat následovně.
	
	z: !!!
	
	Na:!
	
	Jak je uvedeno výše, můžete změnit tři vykřičníky na jeden.
	
	Tomu lze zabránit ve čtení značky vykřičník při poslechu TTS.

[Seznam](#Seznam)

---

## Jak používat běžná jídla 1

	Regulární výraz poskytuje metodu změny znaků pomocí konkrétního vzoru.
	
	Například vezmu tři vykřičníky uvedené ve výchozím způsobu.
	
	Co když existují více než tři vykřičníky?
	
	Pokud nemáte pravidelná jídla, musíte zadat dva až deset po druhém. To je velmi nepříjemný úkol.
	
	Pokud používáte běžná jídla, můžete převést vykřičník zadáním více než n nebo n.
	
	Přidali jsme zkratky pro snadné psaní.
	
	1. Pravidelné používání zkontrolujte.
	
	2. Od! Zadejte tabulku.
	
	3. Opakujte více než jednou v předchozím znaku. (Zkratka)
	
	4. TO :!
	
	Pokud zadáte výše, bude to výsledek následujícím způsobem.
	
	z:! {1,}
	
	Na:!
	
	Pokud zadáte výše uvedené, pokud se vykřičník opakuje alespoň jednou, změníte se na jednu vykřičníku.

[Seznam](#Seznam)

---

## Jak používat běžná jídla 2

	Když používáte pravidelná jídla, možná budete chtít změnit některé fráze a změnit pouze některé fráze.
	
	Předpokládejme například, že existuje taková fráze:
	
	AAABBB
	
	AAAABBB
	
	AAAABBBBBBBBBB
	
	Jak je uvedeno výše, počet a a počet B je náhodně.
	
	Pokud A ponechá před číslem, lze A použít následovně, pokud chce změnit B později.
	
	Význam +znamená, že postava vychází v řadě.
	
	Od: (a+) b+
	
	Do: $ 1s
	
	výsledek :
	
	AAAS
	
	Aaaas
	
	Aaaaas
	
	Regulární výraz v horizontálním () lze udržovat pomocí 1 $.
	
	Pokud si chcete ponechat první B B, můžete psát následovně.
	
	Od: (a+) (b) b+
	
	To: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	Regulární výraz v prvním horizontálním () je $ 1 a běžné jídlo ve druhé horizontální je $ 2.
	
	Toto není nízká gramatika pro ty, kteří používají Vcode.
	
	Pokud použijete tuto funkci, je to výkonná funkce, kterou můžete poslouchat co nejvíce.

[Seznam](#Seznam)

---

## Jak používat běžná jídla 3

	Vysvětlil jsem výše uvedené speciální pravidelné jídlo, takže vysvětlím pravidelný klíč zkratky.
	
	.: Zpráva
	
	\ D: čísla
	
	+: Opakujte opakování
	
	Stiskněte tlačítko textu. Můžete vidět tento vstup.
	
	+ Znamená opakování.+ Odkazuje na několik znaků.
	
	Pro opakování čísel můžete zadat \ d+. Toto je zpracování filtrů všechna čísla.
	
	Pokud text extrahujete s OCR, můžete zadat následující, pokud je číslo stránky nepříjemné.
	
	\ D {1,3} Pokud to uděláte, všechna 1 ~ 999 čísla budou odstraněna.
	
	Pokud máte nějaké další dotazy týkající se běžných jídel, kontaktujte nás prostřednictvím Telegrem.



[Seznam](#Seznam)

---


