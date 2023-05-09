
# TTS Testo Visualizzatore TTS Filtro / Testo Funzione di modifica del batch

## Elenco

---

[Funzione filtro TTS](#Funzione-filtro-TTS)

[Modifica batch di testo](#Modifica-batch-di-testo)

[Funzione di download del filtro TTS](#Funzione-di-download-del-filtro-TTS)

[Scarica la funzione di modifica batch](#Scarica-la-funzione-di-modifica-batch)

[Come usare il valore predefinito](#Come-usare-il-valore-predefinito)

[Come usare i pasti regolari 1](#Come-usare-i-pasti-regolari-1)

[Come usare i pasti regolari 2](#Come-usare-i-pasti-regolari-2)

[Come usare i pasti regolari 3](#Come-usare-i-pasti-regolari-3)

---

## Funzione filtro TTS

	Impostazioni -TTS Impostazione del filtro
	
	Questa funzione viene utilizzata per modificare caratteri speciali o frasi fastidiose durante la riproduzione di TTS.
	
	La funzione di download consente di aggiungere alcuni schemi che uno sviluppatore ha realizzato in anticipo alla tua preferenza.
	
	Il filtro può essere realizzato semplicemente, ma l'uso di espressioni regolari può cambiare la struttura complessa.

[Elenco](#Elenco)

---

## Modifica batch di testo

	Impostazioni -Tettere Modifica batch
	
	Questa funzione è una caratteristica che rimuove alcuni caratteri speciali, frasi fastidiose o modifiche ad altre lettere.
	
	A differenza del filtro TTS, le modifiche batch modificheranno l'originale stesso.
	
	L'intenzione è stata introdotta per la prima volta per essere aggiunta per modificare direttamente gli errori di sensibilizzazione frequenti dopo il trattamento OCR.
	
	Se si applica, è possibile modificare / eliminare determinate frasi nel documento.

[Elenco](#Elenco)

---

## Funzione di download del filtro TTS

	Questa è una funzionalità che consente di scaricare il filtro TTS prodotto dallo sviluppatore.
	
	Lo sviluppatore è coreano.
	
	La maggior parte dei filtri sono scritti in coreano.
	
	Tuttavia, se ti chiedi di aggiungere un filtro tramite la funzione di reporting o il rapporto Telegram, è possibile aggiungerlo in qualsiasi momento.
	
	Se parli dei requisiti sul telegramma, posso aiutarti nei limiti che conosco.

[Elenco](#Elenco)

---

## Scarica la funzione di modifica batch

	È possibile ricevere il testo di modifica batch prodotto dallo sviluppatore.
	
	Lo sviluppatore è coreano.
	
	Le modifiche batch vengono aggiunte per migliorare l'errore di percezione che si verifica ripetutamente dopo il trattamento OCR.
	
	Viene utilizzato per modificarlo quando viene riconosciuto come una parola che non si trova nel paese dopo il riconoscimento dell'OCR.
	
	Se si utilizza la funzione di report, è possibile fornire filtri e modifiche batch per ciascun paese.

[Elenco](#Elenco)

---

## Come usare il valore predefinito

	Le modifiche al filtro o batch TTS utilizzano meccanismi simili.
	
	Il metodo predefinito è abbastanza semplice.
	
	Fai clic sul legno filtrante e il pulsante.
	
	Quando appare in pop -up, è possibile inserire il testo per cambiare nel campo di testo.
	
	A tot fite è entrato nel testo che verrà concluso.
	
	Per modificare i tre segni esclamativi in ​​uno, è possibile inserire come segue.
	
	da: !!!
	
	A:!
	
	Come sopra, puoi cambiare i tre segni esclamativi in ​​uno.
	
	Ciò può essere impedito di leggere il marchio esclamativo quando si ascolta TTS.

[Elenco](#Elenco)

---

## Come usare i pasti regolari 1

	L'espressione regolare fornisce un metodo per modificare i caratteri usando uno schema specifico.
	
	Ad esempio, prenderò tre segni esclamativi menzionati nel modo predefinito.
	
	E se ci fossero più di tre segni esclamativi?
	
	Se non hai pasti regolari, devi inserire da due a dieci per uno. Questo è un compito molto fastidioso.
	
	Se si utilizzano pasti regolari, è possibile convertire il segno esclamativo specificando più di n o n.
	
	Abbiamo aggiunto scorciatoie per una facile scrittura.
	
	1. Controllare l'uso regolare.
	
	2. Da! Inserisci una tabella.
	
	3. Ripeti più di una volta nel personaggio precedente. (Scorciatoia)
	
	4. a:!
	
	Se si entra come sopra, sarà il risultato come segue.
	
	da:! {1,}
	
	A:!
	
	Se si entra come sopra, se il marchio esclamativo viene ripetuto almeno una volta, cambierai in un segno esclamativo.

[Elenco](#Elenco)

---

## Come usare i pasti regolari 2

	Quando usi pasti regolari, potresti voler cambiare alcune frasi e cambiare solo alcune frasi.
	
	Ad esempio, supponiamo che ci sia una frase come questa:
	
	Aaabbb
	
	Aaabbb
	
	Aaaabbbbbbbbbbbbb
	
	Come sopra, il numero di A e il numero di B sono esiste casualmente.
	
	Se A viene lasciato prima del numero, A può essere usato come segue se vuole cambiare b in seguito.
	
	Il significato di +significa che il personaggio esce di seguito.
	
	da: (a+) b+
	
	A: $ 1s
	
	Risultato:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	L'espressione regolare nell'orizzontale () può essere mantenuta usando $ 1.
	
	Se vuoi mantenere il primo B di B, puoi scrivere come segue.
	
	da: (a+) (b) b+
	
	A: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaabs
	
	L'espressione regolare nel primo orizzontale () è di $ 1 e il pasto normale nel secondo orizzontale è di $ 2.
	
	Questa non è una grammatica bassa per coloro che utilizzano VCode.
	
	Se si applica questa funzione, è una caratteristica potente che puoi ascoltare il più possibile.

[Elenco](#Elenco)

---

## Come usare i pasti regolari 3

	Ho spiegato lo speciale pasto regolare sopra, quindi spiegherò la chiave di scelta rapida.
	
	.: Messaggio
	
	\ D: numeri
	
	+: Ripeti ripeti
	
	Premere il pulsante di testo. Puoi vedere questo input.
	
	+ Significa ripetizione.+ Si riferisce a più caratteri.
	
	Per la ripetizione dei numeri, è possibile inserire \ d+. Questo è il filtro che elabora tutti i numeri.
	
	Se si estrae il testo con OCR, è possibile inserire come segue se il numero di pagina è fastidioso.
	
	\ d {1,3} Se lo fai, tutti i numeri 1 ~ 999 verranno rimossi.
	
	In caso di ulteriori richieste sui pasti regolari, ti preghiamo di contattarci tramite Telegrem.



[Elenco](#Elenco)

---


