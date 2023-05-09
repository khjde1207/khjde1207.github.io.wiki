
# Visor de texto TTS Visor TTS Filtro / función de modificación por lotes de texto

## Lista

---

[Función do filtro TTS](#Función-do-filtro-TTS)

[Modificación por lotes de texto](#Modificación-por-lotes-de-texto)

[Función de descarga do filtro TTS](#Función-de-descarga-do-filtro-TTS)

[Descarga a función de modificación por lotes](#Descarga-a-función-de-modificación-por-lotes)

[Como usar predeterminado](#Como-usar-predeterminado)

[Como usar as comidas regulares 1](#Como-usar-as-comidas-regulares-1)

[Como usar as comidas regulares 2](#Como-usar-as-comidas-regulares-2)

[Como usar as comidas regulares 3](#Como-usar-as-comidas-regulares-3)

---

## Función do filtro TTS

	Configuración -tts Configuración do filtro
	
	Esta función úsase para modificar caracteres especiais ou frases molestas durante a reprodución de TTS.
	
	A función de descarga permítelle engadir algúns patróns que un desenvolvedor fixo con antelación á súa preferencia.
	
	O filtro pódese facer simplemente, pero usar expresións regulares pode cambiar a estrutura complexa.

[Lista](#Lista)

---

## Modificación por lotes de texto

	Configuración: modificación por lotes de textos
	
	Esta función é unha característica que elimina algúns caracteres especiais, frases molestas ou cambios noutras letras.
	
	A diferenza do filtro TTS, as modificacións por lotes modificarán o propio orixinal.
	
	A intención introduciuse por primeira vez para engadirse para modificar directamente os erros de conciencia frecuentes despois do tratamento con OCR.
	
	Se solicitas, pode modificar / eliminar certas frases no documento.

[Lista](#Lista)

---

## Función de descarga do filtro TTS

	Esta é unha característica que che permite descargar o filtro TTS producido polo desenvolvedor.
	
	O desenvolvedor é coreano.
	
	A maioría dos filtros están escritos en coreano.
	
	Non obstante, se che pides que engades un filtro mediante a función de informe ou o informe de telegrama, podes engadilo en calquera momento.
	
	Se falas dos requisitos no telegrama, podo axudarche dentro dos límites que coñezo.

[Lista](#Lista)

---

## Descarga a función de modificación por lotes

	Podes recibir o texto de modificación por lotes producido polo desenvolvedor.
	
	O desenvolvedor é coreano.
	
	Engádense modificacións por lotes para mellorar o erro de percepción que se produce repetidamente despois do tratamento con OCR.
	
	Úsase para modificalo cando se recoñece como unha palabra que non está no país despois do recoñecemento de OCR.
	
	Se usa a función do informe, pode fornecer filtros e modificacións por lotes para cada país.

[Lista](#Lista)

---

## Como usar predeterminado

	As modificacións de filtros TTS ou por lotes usan mecanismos similares.
	
	O método predeterminado é bastante sinxelo.
	
	Fai clic no botón Filtrar a madeira e o botón.
	
	Cando aparece en Pop -UPS, pode introducir o texto para cambiar no campo de texto.
	
	Para que Fite entrou no texto que se concluírá.
	
	Para cambiar as tres marcas de exclamación nunha, pode introducir o seguinte.
	
	De: !!!
	
	A :!
	
	Como anteriormente, pode cambiar as tres marcas de exclamación a unha.
	
	Pódese evitar que lea o signo de exclamación ao escoitar TTS.

[Lista](#Lista)

---

## Como usar as comidas regulares 1

	A expresión regular proporciona un método para cambiar os caracteres usando un patrón específico.
	
	Por exemplo, tomarei tres marcas de exclamación mencionadas do xeito predeterminado.
	
	E se hai máis de tres marcas de exclamación?
	
	Se non tes comidas regulares, necesitas introducir entre dous e dez por un. Esta é unha tarefa moi molesta.
	
	Se empregas comidas regulares, podes converter a marca de exclamación especificando máis de N ou N.
	
	Engadimos atallos para escribir fácilmente.
	
	1. Comprobe o uso regular.
	
	2. De! Introduza unha táboa.
	
	3. Repita máis dunha vez no personaxe anterior. (Atallo)
	
	4. A :!
	
	Se entras como anteriormente, será o resultado do seguinte xeito.
	
	De :! {1,}
	
	A :!
	
	Se entras como anteriormente, se a marca de exclamación repítese polo menos unha vez, cambiarás a un signo de exclamación.

[Lista](#Lista)

---

## Como usar as comidas regulares 2

	Cando use comidas regulares, pode que queiras cambiar algunhas frases e cambiar só algunhas frases.
	
	Por exemplo, supoña que hai unha frase coma esta:
	
	AAABBB
	
	AAAABBB
	
	AAAABBBBBBBBBB
	
	Como anteriormente, existe o número de A e o número de B de xeito aleatorio.
	
	Se A queda antes do número, A pódese usar do seguinte xeito se quere cambiar B máis tarde.
	
	O significado de +significa que o personaxe sae seguido.
	
	De: (a+) b+
	
	A: $ 1s
	
	resultado:
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	A expresión regular no horizontal () pódese manter usando $ 1.
	
	Se queres manter o primeiro B de B, podes escribir do seguinte xeito.
	
	De: (A+) (B) B+
	
	A: $ 1 $ 2s
	
	AAABS
	
	AAAABS
	
	AAAAABS
	
	A expresión regular no primeiro horizontal () é de $ 1 e a comida regular na segunda horizontal é de 2 dólares.
	
	Esta non é unha gramática baixa para os que usan VCode.
	
	Se aplicas esta función, é unha característica potente que podes escoitar o máximo posible.

[Lista](#Lista)

---

## Como usar as comidas regulares 3

	Expliquei a comida regular especial anterior, polo que explicarei a tecla de atallo regular.
	
	.: mensaxe
	
	\ D: números
	
	+: Repetir repetir
	
	Prema o botón de texto. Podes ver esta entrada.
	
	+ Significa repetición.+ Refírese a varios personaxes.
	
	Para a repetición de números, pode introducir \ d+. Este é o procesamento do filtro todos os números.
	
	Se extrae o texto con OCR, pode introducir o seguinte xeito se o número de páxina é molesto.
	
	\ D {1,3} Se fas isto, eliminaranse os 1 ~ 999 números.
	
	Se tes algunha consulta adicional sobre comidas regulares, póñase en contacto connosco a través de Telegrem.



[Lista](#Lista)

---


