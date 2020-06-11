# Introdução
Nessa página terão guias rápidos sobre cada cifra. Nesse guia rápido haverão as __chaves disponíveis__ para cada cifra, uma __breve explicação__ e __alguns exemplos__ sobre cada cifra.

__Cifras disponíveis:__

[__Cifra de César__](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-r%C3%A1pido-das-cifras.#cifra-de-c%C3%A9sar)

[__Cifra de Substituição simples__](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-r%C3%A1pido-das-cifras.#substitui%C3%A7%C3%A3o-simples)

[__Cifra de Vigenère__](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-r%C3%A1pido-das-cifras.#cifra-de-vigen%C3%A8re)

## Cifra de César
A cifra de césar nos dois modos disponíveis atualmente (vários caracteres e apenas letras) __aceita como chave números inteiros e positivos__. A chave representará em quanto que deve ser movido a letra atual, voltando para o inicio se passar do último valor (que depende do modo da cifra).

__Exemplos:__ se a chave for "1" e a mensagem for "abcdefg", a nova mensagem será "bcdefgh". Se a chave for 2 e a mensagem "abczy", a mensagem encriptada será "cdeba" no modo apenas letras e "cde|{" no modo várias letras.

## Substituição simples
A cifra de substituição simples __aceita como chave um texto com 26 letras diferentes sem acentos__. Cada letra da chave representará por qual letra será trocado cada caractere da mensagem.

__Exemplo:__ se a chave for "fhizdlmnavgewptubxjrqocsky" e aparecer a letra "a" na mensagem, ela será substituída por "f". Se aparecer "b", será substituído por "h". Se aparecer "c" será substituído por "i"...

## Cifra de Vigenère
A cifra de Vigenère apresenta dois modos diferentes, e cada um com chaves possíveis diferente. A chave da Cifra de Vienère __apenas letras é um texto sem caracteres especias__. A chave da Cifra de Vigenère __vários caracteres é um texto com qualquer caracteres__. As duas apresentam formas diferentes de calcular o novo caractere da mensagem encriptada. Na "apenas letras" os valores trocados serão apenas letra sem acentos, com base nos valores alfabéticos(a=0,b=1,c=2...). No caso "vários caracteres", os valores serão baseados na [tabela unicode](https://unicode-table.com/pt/).

__Exemplo "apenas letras":__ considerando a chave igual a "ola" e a mensagem "casa", a mensagem encriptada ficará da seguinte forma "qlso", pois o(14) + c(2) = q(16), l + a = l, a + s = s, o + a = o. Para fazer essas conversões facilmente, olhar a ["grade de Vigenère"](https://pt.wikipedia.org/wiki/Cifra_de_Vigen%C3%A8re#/media/Ficheiro:Vigen%C3%A8re_square_shading.svg)

__Exemplo "várias letras":__ considerando a chave igual a "ola" e a mensagem "casa", a mensagem encriptada ficará da seguinte forma "ôïöò", pois o(111) + c(99) = ô (210 +34), l + a = ï, s + a= ö, o + a = ò. O número 34 tem a função de filtrar alguns valores, para que eles não entrem na área não imprimível. Para verificar os caracteres disponíveis, olhar a [tabela unicode](https://unicode-table.com/pt/) (de 32 a 126 e 161 a 767).

## Links para os guias mais completos

[Cifra de César (apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-cesar-(apenas-letras).)

[Cifra de César (vários caracteres)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-C%C3%A9sar-(v%C3%A1rios-caracteres))

[Cifra de substituição simples](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-substitui%C3%A7%C3%A3o-simples.)

[Cifra de Vigenère (apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-Vigen%C3%A8re-(apenas-letras))

[Cifra de Vigenère (vários caracteres)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-Vigen%C3%A8re-(v%C3%A1rios-caracteres).)
