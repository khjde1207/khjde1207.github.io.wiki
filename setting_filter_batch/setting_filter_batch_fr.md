
# Visionneuse de texte TTS Fonction de modification du filtre TTS / Text

## Liste

---

[Fonction de filtre TTS](#Fonction-de-filtre-TTS)

[Modification par lot de texte](#Modification-par-lot-de-texte)

[Fonction de téléchargement du filtre TTS](#Fonction-de-téléchargement-du-filtre-TTS)

[Télécharger la fonction de modification par lots](#Télécharger-la-fonction-de-modification-par-lots)

[Comment utiliser la valeur par défaut](#Comment-utiliser-la-valeur-par-défaut)

[Comment utiliser les repas réguliers 1](#Comment-utiliser-les-repas-réguliers-1)

[Comment utiliser les repas réguliers 2](#Comment-utiliser-les-repas-réguliers-2)

[Comment utiliser les repas réguliers 3](#Comment-utiliser-les-repas-réguliers-3)

---

## Fonction de filtre TTS

	Paramètres -TTS Réglage du filtre
	
	Cette fonction est utilisée pour modifier des caractères spéciaux ou des phrases ennuyeuses pendant la lecture TTS.
	
	La fonction de téléchargement vous permet d'ajouter quelques modèles qu'un développeur a faits à l'avance à votre préférence.
	
	Le filtre peut être réalisé simplement, mais l'utilisation d'expressions régulières peut modifier la structure complexe.

[Liste](#Liste)

---

## Modification par lot de texte

	Paramètres - Modification par lots de texte
	
	Cette fonction est une fonctionnalité qui supprime certains caractères spéciaux, des phrases ennuyeuses ou des modifications d'autres lettres.
	
	Contrairement au filtre TTS, les modifications par lots modifieront l'original lui-même.
	
	L'intention a d'abord été introduite pour être ajoutée pour modifier directement les erreurs de sensibilisation fréquentes après le traitement de l'OCR.
	
	Si vous postulez, vous pouvez modifier / supprimer certaines phrases dans le document.

[Liste](#Liste)

---

## Fonction de téléchargement du filtre TTS

	Il s'agit d'une fonctionnalité qui vous permet de télécharger le filtre TTS produit par le développeur.
	
	Le développeur est coréen.
	
	La plupart des filtres sont écrits en coréen.
	
	Cependant, si vous vous demandez d'ajouter un filtre via la fonction de rapport ou le rapport Telegram, vous pouvez l'ajouter à tout moment.
	
	Si vous parlez des exigences sur le télégramme, je peux vous aider dans les limites que je connais.

[Liste](#Liste)

---

## Télécharger la fonction de modification par lots

	Vous pouvez recevoir le texte de modification par lots produit par le développeur.
	
	Le développeur est coréen.
	
	Des modifications par lots sont ajoutées pour améliorer l'erreur de perception qui se produit à plusieurs reprises après le traitement OCR.
	
	Il est utilisé pour le modifier lorsqu'il est reconnu comme un mot qui n'est pas dans le pays après la reconnaissance de l'OCR.
	
	Si vous utilisez la fonction de rapport, vous pouvez fournir des filtres et des modifications par lots pour chaque pays.

[Liste](#Liste)

---

## Comment utiliser la valeur par défaut

	Le filtre TTS ou les modifications par lots utilisent des mécanismes similaires.
	
	La méthode par défaut est assez simple.
	
	Cliquez sur le bois de filtre et le bouton.
	
	Lorsqu'il apparaît dans POP -Ups, vous pouvez entrer le texte pour changer dans le champ de texte.
	
	To to tot fite entrée le texte qui sera conclu.
	
	Pour changer les trois notes d'exclamation en une seule, vous pouvez entrer comme suit.
	
	depuis: !!!
	
	Pour:!
	
	Comme ci-dessus, vous pouvez changer les trois notes d'exclamation en une seule.
	
	Cela peut être empêché de lire la marque d'exclamation lors de l'écoute de TTS.

[Liste](#Liste)

---

## Comment utiliser les repas réguliers 1

	L'expression régulière fournit une méthode pour modifier les caractères en utilisant un modèle spécifique.
	
	Par exemple, je prendrai trois notes d'exclamation mentionnées de la manière par défaut.
	
	Et s'il y a plus de trois notes d'exclamation?
	
	Si vous n'avez pas de repas réguliers, vous devez saisir deux à dix un par un. C'est une tâche très ennuyeuse.
	
	Si vous utilisez des repas réguliers, vous pouvez convertir la marque d'exclamation en spécifiant plus que n ou n.
	
	Nous avons ajouté des raccourcis pour une écriture facile.
	
	1. Vérifiez l'utilisation régulière.
	
	2. De! Entrez un tableau.
	
	3. Répétez plus d'une fois dans le caractère précédent. (Raccourci)
	
	4. À :!
	
	Si vous entrez comme ci-dessus, ce sera le résultat comme suit.
	
	depuis:! {1,}
	
	Pour:!
	
	Si vous entrez comme ci-dessus, si la marque d'exclamation est répétée au moins une fois, vous changerez en une seule marque d'exclamation.

[Liste](#Liste)

---

## Comment utiliser les repas réguliers 2

	Lorsque vous utilisez des repas réguliers, vous voudrez peut-être changer certaines phrases et ne changer que certaines phrases.
	
	Par exemple, supposons qu'il y ait une phrase comme ceci:
	
	Aaabbb
	
	Aaaabbb
	
	Aaaabbbbbbbbbb
	
	Comme ci-dessus, le nombre de A et le nombre de B existent au hasard.
	
	Si A est laissé avant le numéro, A peut être utilisé comme suit s'il veut changer B plus tard.
	
	La signification de + signifie que le personnage sort dans une rangée.
	
	de: (a +) b +
	
	À: 1 $
	
	résultat :
	
	Aaas
	
	Aaaas
	
	Aaaaas
	
	L'expression régulière dans l'horizontal () peut être maintenue en utilisant 1 $.
	
	Si vous souhaitez conserver le premier B de B, vous pouvez écrire comme suit.
	
	de: (a +) (b) b +
	
	À: 1 $ 2 $
	
	Aaabs
	
	Aaaabs
	
	Aaaaabs
	
	L'expression régulière dans le premier horizontal () est de 1 $ et le repas régulier dans le deuxième horizontal est de 2 $.
	
	Ce n'est pas une grammaire faible pour ceux qui utilisent du VCODE.
	
	Si vous appliquez cette fonction, c'est une fonctionnalité puissante que vous pouvez écouter autant que possible.

[Liste](#Liste)

---

## Comment utiliser les repas réguliers 3

	J'ai expliqué le repas régulier spécial ci-dessus, donc je vais expliquer la clé de raccourci ordinaire.
	
	.: message
	
	\ d: nombres
	
	+: Répéter répéter
	
	Appuyez sur le bouton de texte. Vous pouvez voir cette entrée.
	
	+ Signifie répétition. + Fait référence à plusieurs caractères.
	
	Pour la répétition des nombres, vous pouvez saisir \ d +. Ceci est le traitement du filtre tous les chiffres.
	
	Si vous extraire le texte avec OCR, vous pouvez entrer comme suit si le numéro de page est ennuyeux.
	
	\ D {1,3} Si vous faites cela, tous les numéros 1 ~ 999 seront supprimés.
	
	Si vous avez des demandes de renseignements supplémentaires sur les repas réguliers, veuillez nous contacter via Telegrem.



[Liste](#Liste)

---


