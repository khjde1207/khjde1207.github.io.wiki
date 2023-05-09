
# TTS text viewer TTS filter / text batch modification function

## List

---

[TTS filter function](#TTS-filter-function)

[Text batch modification](#Text-batch-modification)

[TTS filter download function](#TTS-filter-download-function)

[Download batch modification function](#Download-batch-modification-function)

[How to use default](#How-to-use-default)

[How to use regular meals 1](#How-to-use-regular-meals-1)

[How to use regular meals 2](#How-to-use-regular-meals-2)

[How to use regular meals 3](#How-to-use-regular-meals-3)

---

## TTS filter function

	Settings -TTS filter setting
	
	This function is used to modify special characters or annoying phrases during TTS playback.
	
	The download feature allows you to add some patterns that a developer has made in advance to your preference.
	
	The filter can be made simply, but using regular expressions can change the complex structure.

[List](#List)

---

## Text batch modification

	Settings -Text batch modification
	
	This function is a feature that removes some special characters, annoying phrases, or changes to other letters.
	
	Unlike the TTS filter, batch modifications will modify the original itself.
	
	The intention was first introduced to be added to directly modify the frequent awareness errors after OCR treatment.
	
	If you apply, you can modify / delete certain sentences in the document.

[List](#List)

---

## TTS filter download function

	This is a feature that allows you to download the TTS filter produced by the developer.
	
	The developer is Korean.
	
	Most filters are written in Korean.
	
	However, if you ask you to add a filter through reporting function or telegram report, you can add it at any time.
	
	If you talk about the requirements on the telegram, I can help you within the limits I know.

[List](#List)

---

## Download batch modification function

	You can receive the batch modification text produced by the developer.
	
	The developer is Korean.
	
	Batch modifications are added to improve the perception error that occurs repeatedly after OCR treatment.
	
	It is used to modify it when it is recognized as a word that is not in the country after OCR recognition.
	
	If you use the report function, you can provide filters and batch modifications for each country.

[List](#List)

---

## How to use default

	TTS Filter or batch modifications use similar mechanisms.
	
	The default method is quite simple.
	
	Click the Filter Wood and button.
	
	When it appears in pop -ups, you can enter the text to change in the text field.
	
	TO TO TO TOT FITE entered the text that will be concluded.
	
	To change the three exclamation marks into one, you can enter as follows.
	
	from: !!!
	
	To:!
	
	As above, you can change the three exclamation marks to one.
	
	This can be prevented from reading the exclamation mark when listening to TTS.

[List](#List)

---

## How to use regular meals 1

	The regular expression provides a method of changing the characters using a specific pattern.
	
	For example, I will take three exclamation marks mentioned in the default way.
	
	What if there are more than three exclamation marks?
	
	If you don't have regular meals, you need to input two to ten one by one. This is a very annoying task.
	
	If you use regular meals, you can convert the exclamation mark by specifying more than n or n.
	
	We have added shortcuts for easy writing.
	
	1. Check regular use.
	
	2. From! Enter a table.
	
	3. Repeat more than once in the previous character. (Shortcut)
	
	4. To:!
	
	If you enter as above, it will be the result as follows.
	
	from:! {1,}
	
	To:!
	
	If you enter as above, if the exclamation mark is repeated at least once, you will change to one exclamation mark.

[List](#List)

---

## How to use regular meals 2

	When you use regular meals, you may want to change some phrases and change only some phrases.
	
	For example, suppose there is a phrase like this:
	
	Aaabbb
	
	AAAABBB
	
	AAAABBBBBBBBBB
	
	As above, the number of A and the number of B are randomly exists.
	
	If A is left before the number, A can be used as follows if he wants to change B later.
	
	The meaning of +means that the character comes out in a row.
	
	from: (A+) B+
	
	TO: $ 1S
	
	result :
	
	AAAS
	
	AAAAS
	
	Aaaaas
	
	The regular expression in the horizontal () can be maintained using $ 1.
	
	If you want to keep the first B of B, you can write as follows.
	
	from: (A+) (b) b+
	
	TO: $ 1 $ 2S
	
	Aaabs
	
	AAAABS
	
	AaaaAbs
	
	The regular expression in the first horizontal () is $ 1 and the regular meal in the second horizontal is $ 2.
	
	This is not a low grammar for those using VCODE.
	
	If you apply this function, it is a powerful feature that you can listen to as much as possible.

[List](#List)

---

## How to use regular meals 3

	I explained the special regular meal above, so I will explain the regular shortcut key.
	
	.: message
	
	\ d: numbers
	
	+: Repeat repeat
	
	Press the text button. You can see this input.
	
	+ Means repetition.+ Refers to several characters.
	
	For repetition of numbers, you can enter \ d+. This is the filter processing all numbers.
	
	If you extract the text with OCR, you can enter as follows if the page number is annoying.
	
	\ d {1,3} If you do this, all 1 ~ 999 numbers will be removed.
	
	If you have any additional inquiries about regular meals, please contact us through Telegrem.



[List](#List)

---


