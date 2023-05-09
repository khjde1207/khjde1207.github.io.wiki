
# TTS Visualizador de texto TTS Filtro / Função de modificação em lote de texto

## Lista

---

[Função do filtro TTS](#Função-do-filtro-TTS)

[Modificação em lote de texto](#Modificação-em-lote-de-texto)

[Função de download do filtro TTS](#Função-de-download-do-filtro-TTS)

[Baixar função de modificação em lote](#Baixar-função-de-modificação-em-lote)

[Como usar o padrão](#Como-usar-o-padrão)

[Como usar refeições regulares 1](#Como-usar-refeições-regulares-1)

[Como usar refeições regulares 2](#Como-usar-refeições-regulares-2)

[Como usar refeições regulares 3](#Como-usar-refeições-regulares-3)

---

## Função do filtro TTS

	Configurações -tts Filtro Configuração
	
	Esta função é usada para modificar caracteres especiais ou frases irritantes durante a reprodução do TTS.
	
	O recurso de download permite adicionar alguns padrões que um desenvolvedor fez com antecedência à sua preferência.
	
	O filtro pode ser feito simplesmente, mas o uso de expressões regulares pode alterar a estrutura complexa.

[Lista](#Lista)

---

## Modificação em lote de texto

	Configurações -Modificação em lote de texto
	
	Esta função é um recurso que remove alguns caracteres especiais, frases irritantes ou alterações em outras letras.
	
	Ao contrário do filtro TTS, as modificações em lote modificarão o próprio original.
	
	A intenção foi introduzida pela primeira vez para ser adicionada para modificar diretamente os erros de conscientização frequentes após o tratamento com OCR.
	
	Se você se inscrever, poderá modificar / excluir determinadas frases no documento.

[Lista](#Lista)

---

## Função de download do filtro TTS

	Este é um recurso que permite baixar o filtro TTS produzido pelo desenvolvedor.
	
	O desenvolvedor é coreano.
	
	A maioria dos filtros é escrita em coreano.
	
	No entanto, se você solicitar que você adicione um filtro através da função de relatório ou relatório do Telegram, poderá adicioná -lo a qualquer momento.
	
	Se você falar sobre os requisitos do telegrama, posso ajudá -lo dentro dos limites que conheço.

[Lista](#Lista)

---

## Baixar função de modificação em lote

	Você pode receber o texto de modificação do lote produzido pelo desenvolvedor.
	
	O desenvolvedor é coreano.
	
	Modificações em lote são adicionadas para melhorar o erro de percepção que ocorre repetidamente após o tratamento com OCR.
	
	É usado para modificá -lo quando é reconhecido como uma palavra que não está no país após o reconhecimento do OCR.
	
	Se você usar a função de relatório, poderá fornecer filtros e modificações em lote para cada país.

[Lista](#Lista)

---

## Como usar o padrão

	O filtro TTS ou as modificações em lote usam mecanismos semelhantes.
	
	O método padrão é bastante simples.
	
	Clique na madeira e no botão filtro.
	
	Quando aparece no pop -up, você pode inserir o texto para alterar no campo de texto.
	
	Para Tot Fite entrou no texto que será concluído.
	
	Para mudar as três marcas de exclamação em uma, você pode entrar da seguinte maneira.
	
	de: !!!
	
	Para:!
	
	Como acima, você pode alterar os três marcos de exclamação para um.
	
	Isso pode ser impedido de ler o ponto de exclamação ao ouvir TTS.

[Lista](#Lista)

---

## Como usar refeições regulares 1

	A expressão regular fornece um método para alterar os caracteres usando um padrão específico.
	
	Por exemplo, levarei três marcas de exclamação mencionadas da maneira padrão.
	
	E se houver mais de três marcas de exclamação?
	
	Se você não tiver refeições regulares, precisa inserir duas a dez uma a uma. Esta é uma tarefa muito irritante.
	
	Se você usar refeições regulares, poderá converter o ponto de exclamação especificando mais de n ou n.
	
	Adicionamos atalhos para facilitar a escrita.
	
	1. Verifique o uso regular.
	
	2. De! Digite uma tabela.
	
	3. Repita mais de uma vez no caractere anterior. (Atalho)
	
	4. Para:!
	
	Se você entrar como acima, será o resultado da seguinte maneira.
	
	de:! {1,}
	
	Para:!
	
	Se você entrar como acima, se o ponto de exclamação for repetido pelo menos uma vez, você mudará para um ponto de exclamação.

[Lista](#Lista)

---

## Como usar refeições regulares 2

	Quando você usa refeições regulares, você pode alterar algumas frases e alterar apenas algumas frases.
	
	Por exemplo, suponha que haja uma frase como esta:
	
	AAABBB
	
	AAAABBB
	
	Aaaabbbbbbbbbb
	
	Como acima, o número de A e o número de B existe aleatoriamente.
	
	Se A for deixado antes do número, A poderá ser usado da seguinte forma se ele quiser mudar B mais tarde.
	
	O significado de +significa que o personagem sai em uma fileira.
	
	De: (a+) B+
	
	Para: $ 1s
	
	resultado:
	
	AAAS
	
	AAAAS
	
	AAAAAS
	
	A expressão regular no horizontal () pode ser mantida usando US $ 1.
	
	Se você deseja manter o primeiro B de B, pode escrever o seguinte.
	
	De: (a+) (b) B+
	
	Para: $ 1 $ 2s
	
	AAABS
	
	AAAABS
	
	Aaaaabs
	
	A expressão regular no primeiro horizontal () é de US $ 1 e a refeição regular no segundo horizontal é de US $ 2.
	
	Esta não é uma gramática baixa para aqueles que usam vcode.
	
	Se você aplicar esta função, é um recurso poderoso que você pode ouvir o máximo possível.

[Lista](#Lista)

---

## Como usar refeições regulares 3

	Expliquei a refeição regular especial acima, então explicarei a chave de atalho regular.
	
	.: mensagem
	
	\ D: Números
	
	+: Repita repetir
	
	Pressione o botão de texto. Você pode ver essa entrada.
	
	+ Significa repetição.+ Refere -se a vários caracteres.
	
	Para repetição de números, você pode inserir \ d+. Este é o processamento de filtro todos os números.
	
	Se você extrair o texto com OCR, poderá inserir o seguinte se o número da página for irritante.
	
	\ d {1,3} Se você fizer isso, todos os números 1 ~ 999 serão removidos.
	
	Se você tiver alguma pergunta adicional sobre refeições regulares, entre em contato conosco através do Telegrem.



[Lista](#Lista)

---


