
# TTS Funkcja modyfikacji filtra / tekstu TTS TTS TTS

## Lista

---

[Funkcja filtru TTS](#Funkcja-filtru-TTS)

[Modyfikacja partii tekstu](#Modyfikacja-partii-tekstu)

[Funkcja pobierania filtru TTS](#Funkcja-pobierania-filtru-TTS)

[Pobierz funkcję modyfikacji partii](#Pobierz-funkcję-modyfikacji-partii)

[Jak używać domyślnych](#Jak-używać-domyślnych)

[Jak używać zwykłych posiłków 1](#Jak-używać-zwykłych-posiłków-1)

[Jak używać zwykłych posiłków 2](#Jak-używać-zwykłych-posiłków-2)

[Jak używać zwykłych posiłków 3](#Jak-używać-zwykłych-posiłków-3)

---

## Funkcja filtru TTS

	Ustawienia -tts Ustawienie filtru
	
	Ta funkcja służy do modyfikowania znaków specjalnych lub irytujących fraz podczas odtwarzania TTS.
	
	Funkcja pobierania umożliwia dodanie niektórych wzorów, które programista dokonał wcześniej do twoich preferencji.
	
	Filtr można wykonać prosto, ale za pomocą wyrażeń regularnych może zmienić złożoną strukturę.

[Lista](#Lista)

---

## Modyfikacja partii tekstu

	Ustawienia -Text Modyfikacja partii
	
	Ta funkcja jest funkcją, która usuwa niektóre znaki specjalne, irytujące frazy lub zmiany w innych literach.
	
	W przeciwieństwie do filtra TTS, modyfikacje wsadowe zmodyfikują sam oryginał.
	
	Po raz pierwszy wprowadzono intencję, która została dodana w celu bezpośredniej modyfikacji częstych błędów świadomości po leczeniu OCR.
	
	Jeśli złożysz wniosek, możesz zmodyfikować / usunąć niektóre zdania w dokumencie.

[Lista](#Lista)

---

## Funkcja pobierania filtru TTS

	Jest to funkcja, która pozwala pobrać filtr TTS produkowany przez programistę.
	
	Deweloper jest koreański.
	
	Większość filtrów jest napisana w języku koreańskim.
	
	Jeśli jednak poprosisz o dodanie filtra za pomocą funkcji raportowania lub raportu telegramu, możesz go dodać w dowolnym momencie.
	
	Jeśli mówisz o wymaganiach dotyczących telegramu, mogę ci pomóc w granicach, które znam.

[Lista](#Lista)

---

## Pobierz funkcję modyfikacji partii

	Możesz otrzymać tekst modyfikacji partii wyprodukowany przez programistę.
	
	Deweloper jest koreański.
	
	Dodano modyfikacje partii w celu poprawy błędu percepcji, który występuje wielokrotnie po leczeniu OCR.
	
	Służy do modyfikacji go, gdy jest rozpoznawany jako słowo, które nie ma w kraju po rozpoznawaniu OCR.
	
	Jeśli korzystasz z funkcji raportu, możesz podać filtry i modyfikacje partii dla każdego kraju.

[Lista](#Lista)

---

## Jak używać domyślnych

	Modyfikacje filtra lub partii TTS wykorzystują podobne mechanizmy.
	
	Domyślna metoda jest dość prosta.
	
	Kliknij przycisk filtra i przycisk.
	
	Gdy pojawi się w pop -ups, możesz wprowadzić tekst, aby zmienić w polu tekstowym.
	
	Aby to tot Fite wprowadził tekst, który zostanie zakończony.
	
	Aby zmienić trzy wykrzykniki na jedno, możesz wejść w następujący sposób.
	
	z: !!!
	
	Do:!
	
	Jak wyżej, możesz zmienić trzy wykrzykniki na jedno.
	
	Można temu zapobiec przeczytaniu wykrzyknika podczas słuchania TTS.

[Lista](#Lista)

---

## Jak używać zwykłych posiłków 1

	Wyrażenie regularne zapewnia metodę zmiany znaków za pomocą określonego wzorca.
	
	Na przykład wezmę trzy wykrzykniki wymienione w sposób domyślny.
	
	Co się stanie, jeśli są więcej niż trzy wykrzykniki?
	
	Jeśli nie masz zwykłych posiłków, musisz wprowadzić od dwóch do dziesięciu jeden po drugim. To bardzo irytujące zadanie.
	
	Jeśli używasz zwykłych posiłków, możesz przekonwertować wykrzyknik, określając więcej niż N lub N.
	
	Dodaliśmy skróty do łatwego pisania.
	
	1. Sprawdź regularne użytkowanie.
	
	2. Od! Wprowadź tabelę.
	
	3. Powtórz więcej niż raz w poprzedniej postaci. (Skrót)
	
	4. Do:!
	
	Jeśli wejdziesz jak wyżej, będzie to wynik w następujący sposób.
	
	z:! {1,}
	
	Do:!
	
	Jeśli wpiszesz jak wyżej, jeśli wykrzyknik zostanie powtórzony przynajmniej raz, zmieni się na jeden znak wykrzykników.

[Lista](#Lista)

---

## Jak używać zwykłych posiłków 2

	Kiedy używasz zwykłych posiłków, możesz chcieć zmienić niektóre frazy i zmienić tylko niektóre frazy.
	
	Załóżmy na przykład, że istnieje taka fraza:
	
	AAABBB
	
	Aaaabbb
	
	AAAABBBBBBBBBB
	
	Jak wyżej, liczba A i liczba B są losowo.
	
	Jeśli A pozostanie przed liczbą, A można użyć w następujący sposób, jeśli chce zmienić B później.
	
	Znaczenie +oznacza, że ​​postać wychodzi z rzędu.
	
	Z: (a+) b+
	
	Do: 1 $
	
	wynik :
	
	AAAS
	
	Aaaas
	
	Aaaaas
	
	Wyrażenie regularne w horyzontalnym () można zachować za pomocą 1 USD.
	
	Jeśli chcesz zachować pierwszy B B, możesz napisać w następujący sposób.
	
	Od: (a+) (b) b+
	
	Do: 1 $ 2s
	
	AAABS
	
	Aaaabs
	
	Aaaaabs
	
	Wyrażenie regularne w pierwszym poziomie () wynosi 1 USD, a zwykły posiłek w drugim poziomie wynosi 2 USD.
	
	To nie jest niski gramatyka dla osób korzystających z VCode.
	
	Jeśli zastosujesz tę funkcję, jest to potężna funkcja, której możesz słuchać jak najwięcej.

[Lista](#Lista)

---

## Jak używać zwykłych posiłków 3

	Wyjaśniłem specjalny zwykły posiłek powyżej, więc wyjaśnię zwykły klucz do skrótu.
	
	.: wiadomość
	
	\ D: Liczby
	
	+: Powtórz powtórzenie
	
	Naciśnij przycisk tekstowy. Możesz zobaczyć to wejście.
	
	+ Oznacza powtórzenie.+ Odnosi się do kilku znaków.
	
	W celu powtórzenia liczb możesz wprowadzić \ d+. To jest przetwarzanie filtra wszystkie liczby.
	
	Jeśli wyodrębniesz tekst za pomocą OCR, możesz wprowadzić następujący sposób, jeśli numer strony jest denerwujący.
	
	\ D {1,3} Jeśli to zrobisz, wszystkie 1 ~ 999 liczby zostaną usunięte.
	
	Jeśli masz jakieś dodatkowe zapytania dotyczące zwykłych posiłków, skontaktuj się z nami za pośrednictwem Telegrem.



[Lista](#Lista)

---


