
# TTS Text Viewer TTS Filter / Text -Batch -Änderungsfunktion

## Aufführen

---

[TTS -Filterfunktion](#TTS--Filterfunktion)

[Text -Batch -Änderung](#Text--Batch--Änderung)

[TTS -Filter -Download -Funktion](#TTS--Filter--Download--Funktion)

[Stapeländerungsfunktion herunterladen](#Stapeländerungsfunktion-herunterladen)

[So verwenden Sie Standardeinstellung](#So-verwenden-Sie-Standardeinstellung)

[So verwenden Sie reguläre Mahlzeiten 1](#So-verwenden-Sie-reguläre-Mahlzeiten-1)

[So verwenden Sie reguläre Mahlzeiten 2](#So-verwenden-Sie-reguläre-Mahlzeiten-2)

[So verwenden Sie reguläre Mahlzeiten 3](#So-verwenden-Sie-reguläre-Mahlzeiten-3)

---

## TTS -Filterfunktion

	Einstellungen -tts Filtereinstellungen
	
	Diese Funktion wird verwendet, um Sonderzeichen oder nervige Phrasen während der TTS -Wiedergabe zu ändern.
	
	Mit der Download -Funktion können Sie einige Muster hinzufügen, die ein Entwickler im Voraus zu Ihrer Präferenz gemacht hat.
	
	Der Filter kann einfach gemacht werden, aber die Verwendung regulärer Ausdrücke kann die komplexe Struktur verändern.

[Aufführen](#Aufführen)

---

## Text -Batch -Änderung

	Einstellungen -Text -Stapel -Modifikationen
	
	Diese Funktion ist eine Funktion, die einige Sonderzeichen, nervige Phrasen oder Änderungen an anderen Buchstaben entfernt.
	
	Im Gegensatz zum TTS -Filter ändern die Batch -Modifikationen das Original selbst.
	
	Die Absicht wurde zunächst eingeführt, um die häufigen Bewusstseinsfehler nach OCR -Behandlung direkt zu modifizieren.
	
	Wenn Sie sich bewerben, können Sie bestimmte Sätze im Dokument ändern / löschen.

[Aufführen](#Aufführen)

---

## TTS -Filter -Download -Funktion

	Dies ist eine Funktion, mit der Sie den vom Entwickler produzierten TTS -Filter herunterladen können.
	
	Der Entwickler ist Koreanisch.
	
	Die meisten Filter sind auf Koreanisch geschrieben.
	
	Wenn Sie Sie jedoch auffordern, einen Filter über die Berichtsfunktion oder einen Telegrammbericht hinzuzufügen, können Sie ihn jederzeit hinzufügen.
	
	Wenn Sie über die Anforderungen des Telegramms sprechen, kann ich Ihnen innerhalb der Grenzen helfen, die ich kenne.

[Aufführen](#Aufführen)

---

## Stapeländerungsfunktion herunterladen

	Sie können den vom Entwickler erstellten Stapelmodifikationstext empfangen.
	
	Der Entwickler ist Koreanisch.
	
	Batch -Modifikationen werden hinzugefügt, um den Wahrnehmungsfehler zu verbessern, der nach der OCR -Behandlung wiederholt auftritt.
	
	Es wird verwendet, um es zu ändern, wenn es als ein Wort erkannt wird, das nach OCR -Anerkennung nicht im Land ist.
	
	Wenn Sie die Berichtsfunktion verwenden, können Sie Filter und Stapeländerungen für jedes Land bereitstellen.

[Aufführen](#Aufführen)

---

## So verwenden Sie Standardeinstellung

	TTS -Filter- oder Batch -Modifikationen verwenden ähnliche Mechanismen.
	
	Die Standardmethode ist recht einfach.
	
	Klicken Sie auf das Filterholz und die Schaltfläche.
	
	Wenn es in POP -UPS angezeigt wird, können Sie den Text eingeben, um im Textfeld zu ändern.
	
	Zu to tot fite eingegeben den text, der abgeschlossen wird.
	
	Um die drei Ausrufezeichen in eine zu ändern, können Sie wie folgt eingeben.
	
	aus: !!!
	
	Zu:!
	
	Wie oben können Sie die drei Ausrufezeichen auf einen ändern.
	
	Dies kann verhindert werden, dass das Ausrufezeichen beim Anhören von TTs gelesen wird.

[Aufführen](#Aufführen)

---

## So verwenden Sie reguläre Mahlzeiten 1

	Der reguläre Ausdruck bietet eine Methode zum Ändern der Zeichen mithilfe eines bestimmten Musters.
	
	Zum Beispiel werde ich drei Ausrufezeichen aufnehmen, die in standardmäßiger Weise erwähnt werden.
	
	Was ist, wenn es mehr als drei Ausrufezeichen gibt?
	
	Wenn Sie keine normalen Mahlzeiten haben, müssen Sie zwei bis zehn einzeln eingeben. Dies ist eine sehr nervige Aufgabe.
	
	Wenn Sie reguläre Mahlzeiten verwenden, können Sie das Ausrufezeichen umwandeln, indem Sie mehr als N oder N angeben.
	
	Wir haben Abkürzungen für das einfache Schreiben hinzugefügt.
	
	1. Überprüfen Sie den regulären Gebrauch.
	
	2. Von! Geben Sie eine Tabelle ein.
	
	3. Wiederholen Sie im vorherigen Charakter mehr als einmal. (Abkürzung)
	
	4. an :!
	
	Wenn Sie wie oben eingeben, ist dies das Ergebnis wie folgt.
	
	aus:! {1,}
	
	Zu:!
	
	Wenn Sie wie oben eingeben, wechseln Sie zu einem Ausrufezeichen, wenn das Ausrufezeichen mindestens einmal wiederholt wird.

[Aufführen](#Aufführen)

---

## So verwenden Sie reguläre Mahlzeiten 2

	Wenn Sie reguläre Mahlzeiten verwenden, möchten Sie möglicherweise einige Sätze ändern und nur einige Sätze ändern.
	
	Angenommen, es gibt einen solchen Satz:
	
	Aaabbb
	
	Aaaabbb
	
	AAAABBBBBBBBBB
	
	Wie oben besteht die Anzahl von A und die Anzahl der B zufällig.
	
	Wenn A vor der Nummer übrig bleibt, kann A wie folgt verwendet werden, wenn er später b ändern möchte.
	
	Die Bedeutung von +bedeutet, dass der Charakter in einer Reihe herauskommt.
	
	von: (a+) b+
	
	Zu: $ 1s
	
	Ergebnis :
	
	AAAs
	
	AAAAs
	
	AAAAAs
	
	Der reguläre Ausdruck in der horizontalen () kann unter Verwendung von 1 US -Dollar beibehalten werden.
	
	Wenn Sie das erste B von B behalten möchten, können Sie wie folgt schreiben.
	
	von: (a+) (b) b+
	
	An: $ 1 $ 2s
	
	Aaabs
	
	AAAABs
	
	AAAAABS
	
	Der reguläre Ausdruck im ersten horizontalen () beträgt 1 US -Dollar und die reguläre Mahlzeit im zweiten horizontalen 2 US -Dollar.
	
	Dies ist keine niedrige Grammatik für diejenigen, die VCode verwenden.
	
	Wenn Sie diese Funktion anwenden, ist es eine leistungsstarke Funktion, die Sie so viel wie möglich anhören können.

[Aufführen](#Aufführen)

---

## So verwenden Sie reguläre Mahlzeiten 3

	Ich habe das besondere reguläre Essen oben erklärt, also werde ich den regulären Abkürzungsschlüssel erklären.
	
	.: Nachricht
	
	\ d: Zahlen
	
	+: Wiederholen Sie die Wiederholung
	
	Drücken Sie die Texttaste. Sie können diesen Eingang sehen.
	
	+ Bedeutet Wiederholung.+ Bezieht sich auf mehrere Zeichen.
	
	Für die Wiederholung von Zahlen können Sie \ d+eingeben. Dies ist die Filterverarbeitung aller Zahlen.
	
	Wenn Sie den Text mit OCR extrahieren, können Sie wie folgt eingeben, wenn die Seitennummer ärgerlich ist.
	
	\ d {1,3} Wenn Sie dies tun, werden alle 1 ~ 999 Zahlen entfernt.
	
	Wenn Sie zusätzliche Anfragen zu regulären Mahlzeiten haben, kontaktieren Sie uns bitte über Telegrem.



[Aufführen](#Aufführen)

---


