
# Función de modificación de lotes de filtro / lote de filtro / texto TTS TTS

## Lista

---

[Función de filtro TTS](#Función-de-filtro-TTS)

[Modificación de lotes de texto](#Modificación-de-lotes-de-texto)

[Función de descarga de filtro TTS](#Función-de-descarga-de-filtro-TTS)

[Descargar la función de modificación por lotes](#Descargar-la-función-de-modificación-por-lotes)

[Cómo usar el valor predeterminado](#Cómo-usar-el-valor-predeterminado)

[Cómo usar comidas regulares 1](#Cómo-usar-comidas-regulares-1)

[Cómo usar comidas regulares 2](#Cómo-usar-comidas-regulares-2)

[Cómo usar comidas regulares 3](#Cómo-usar-comidas-regulares-3)

---

## Función de filtro TTS

	Configuración -tts configuración de filtro
	
	Esta función se utiliza para modificar caracteres especiales o frases molestas durante la reproducción de TTS.
	
	La función de descarga le permite agregar algunos patrones que un desarrollador ha hecho de antemano a su preferencia.
	
	El filtro se puede hacer simplemente, pero el uso de expresiones regulares puede cambiar la estructura compleja.

[Lista](#Lista)

---

## Modificación de lotes de texto

	Configuración -Modificación de lotes de texto
	
	Esta función es una característica que elimina algunos caracteres especiales, frases molestas o cambia a otras letras.
	
	A diferencia del filtro TTS, las modificaciones por lotes modificarán el original en sí.
	
	La intención se introdujo primero para modificar directamente los errores de conciencia frecuentes después del tratamiento con OCR.
	
	Si solicita, puede modificar / eliminar ciertas oraciones en el documento.

[Lista](#Lista)

---

## Función de descarga de filtro TTS

	Esta es una característica que le permite descargar el filtro TTS producido por el desarrollador.
	
	El desarrollador es coreano.
	
	La mayoría de los filtros están escritos en coreano.
	
	Sin embargo, si le pide que agregue un filtro a través de la función de informe o el informe de telegrama, puede agregarlo en cualquier momento.
	
	Si habla sobre los requisitos en el telegrama, puedo ayudarlo dentro de los límites que conozco.

[Lista](#Lista)

---

## Descargar la función de modificación por lotes

	Puede recibir el texto de modificación por lotes producido por el desarrollador.
	
	El desarrollador es coreano.
	
	Se agregan modificaciones por lotes para mejorar el error de percepción que ocurre repetidamente después del tratamiento con OCR.
	
	Se usa para modificarlo cuando se reconoce como una palabra que no está en el país después del reconocimiento de OCR.
	
	Si utiliza la función de informe, puede proporcionar modificaciones y modificaciones por lotes para cada país.

[Lista](#Lista)

---

## Cómo usar el valor predeterminado

	Las modificaciones de filtro o lote TTS utilizan mecanismos similares.
	
	El método predeterminado es bastante simple.
	
	Haga clic en la madera y el botón del filtro.
	
	Cuando aparece en pop -ups, puede ingresar el texto para cambiar en el campo de texto.
	
	A To Tot Fite ingresó el texto que se concluirá.
	
	Para cambiar los tres marcos de exclamación en uno, puede ingresar de la siguiente manera.
	
	de: !!!
	
	A:!
	
	Como se indicó anteriormente, puede cambiar los tres marcos de exclamación a uno.
	
	Esto se puede evitar que lea el signo de exclamación al escuchar TTS.

[Lista](#Lista)

---

## Cómo usar comidas regulares 1

	La expresión regular proporciona un método para cambiar los caracteres utilizando un patrón específico.
	
	Por ejemplo, tomaré tres marcos de exclamación mencionados de la manera predeterminada.
	
	¿Qué pasa si hay más de tres marcos de exclamación?
	
	Si no tiene comidas regulares, debe ingresar dos a diez una por una. Esta es una tarea muy molesta.
	
	Si usa comidas regulares, puede convertir el signo de exclamación especificando más de N o N.
	
	Hemos agregado atajos para escribir fácilmente.
	
	1. Verifique el uso regular.
	
	2. ¡De! Ingrese una tabla.
	
	3. Repita más de una vez en el personaje anterior. (Atajo)
	
	4. A:!
	
	Si ingresa como se indicó anteriormente, será el resultado de la siguiente manera.
	
	de:! {1,}
	
	A:!
	
	Si ingresa como se indicó anteriormente, si la marca de exclamación se repite al menos una vez, cambiará a una marca de exclamación.

[Lista](#Lista)

---

## Cómo usar comidas regulares 2

	Cuando usa comidas regulares, es posible que desee cambiar algunas frases y cambiar solo algunas frases.
	
	Por ejemplo, supongamos que hay una frase como esta:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbb
	
	Como se indicó anteriormente, el número de A y el número de B existe al azar.
	
	Si se deja A antes del número, se puede usar de la siguiente manera si quiere cambiar B más tarde.
	
	El significado de +significa que el personaje sale en fila.
	
	De: (a+) b+
	
	A: $ 1S
	
	resultado :
	
	AAAS
	
	Aaaas
	
	Aaaaas
	
	La expresión regular en horizontal () se puede mantener utilizando $ 1.
	
	Si desea mantener la primera B de B, puede escribir de la siguiente manera.
	
	De: (a+) (b) b+
	
	A: $ 1 $ 2s
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	La expresión regular en el primer horizontal () es de $ 1 y la comida regular en el segundo horizontal es de $ 2.
	
	Esta no es una gramática baja para aquellos que usan Vcode.
	
	Si aplica esta función, es una característica poderosa que puede escuchar tanto como sea posible.

[Lista](#Lista)

---

## Cómo usar comidas regulares 3

	Le expliqué la comida regular especial de arriba, así que explicaré la llave de acceso directo regular.
	
	.: mensaje
	
	\ D: números
	
	+: Repita repetir
	
	Presione el botón de texto. Puedes ver esta entrada.
	
	+ Significa repetición.+ Se refiere a varios caracteres.
	
	Para la repetición de números, puede ingresar \ d+. Este es el filtro que procesa todos los números.
	
	Si extrae el texto con OCR, puede ingresar de la siguiente manera si el número de página es molesto.
	
	\ D {1,3} Si hace esto, se eliminarán todos los números 1 ~ 999.
	
	Si tiene alguna consulta adicional sobre comidas regulares, contáctenos a través de Telegrem.



[Lista](#Lista)

---


