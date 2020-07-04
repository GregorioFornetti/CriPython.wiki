# Cifra de César (vários caracteres).
Esse tipo de cifra de césar utilizará outros caracteres além de letras para a encriptação/tradução. Será utilizado, nesse tipo de criptografia, 702 caracteres que estão representado na [tabela unicode](https://unicode-table.com/pt/) dos valores 32 a 126 e 161 a 767. Para encriptar uma mensagem o caractere encriptado terá o valor unicode igual a soma do valor da chave com o valor do caractere atual da mensagem.

__OBS:__ A criptografia passará por alguns filtros para resolver alguns possíveis erros. Abaixo serão explicados os funcionamentos dos filtros.

## Filtros
Como pode ser visto na [tabela unicode](https://unicode-table.com/pt/) existem alguns valores que não são imprimíveis, portanto é importante filtra-los. No caso, eles estão presentes na tabela unicode variando de  __0 a 31__ e __127 a 160__. Esses filtros farão o seguinte: a contagem não leva em conta o inicio da tabela como sendo o valor 0, e sim o valor 32 (toda vez que um valor der uma "volta", ou seja, passar do valor máximo, ele voltará para o valor 32). Caso valor atual calculado seja maior que 127, será somado 34 a ele (garantindo que ele não irá entrar na "área vazia" (área não imprimível de 127 a 160).

## Exemplos de funcionalidade
Alguns exemplos serão dados logo abaixo para deixar mais claro como que essa opção de cifra funciona.

__Ex 1:__ Considerando a chave atual como sendo "33" e a letra da mensagem como "A" (valor = 65), teremos "b"(valor = 98 = 33 + 65) como caractere encriptado.

__Ex 2:__ Considerando a chave atual como sendo "99" e a letra da mensagem como "m" (valor = 109), teremos "ò" (valor = 242 = 34(filtro) + 99 + 109) como caractere encriptado.

__Ex 3:__ Considerando a chave atual como sendo "502" e a letra da mensagem como "é" (valor = 233), teremos "!" (valor = 33 = 34 + 233 + 502 - 736) como caractere encriptado. Houve a subtração de 736 no valor final para que o valor atual desse uma "volta" na tabela, voltando para o inicio que é 32. ( como ele passou o valor final por 2 pontos, ele anda mais um depois que der uma "volta").

## Chaves disponíveis
As chaves disponíveis nesse modo são números inteiros positivos (igual á chave da cifra de césar apenas letras).

## Algumas indicações
Para entender melhor essa opção de cifra, é interessante ler mais sobre a [cifra de cesár(apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-C%C3%A9sar-(apenas-letras)..) para entender sobre o funcionamento geral da cifra. Além disso, é interessante olhar o código de implementação da cifra que está disponível no arquivo "cifra_de_cesar.py", na pasta "Cifras".