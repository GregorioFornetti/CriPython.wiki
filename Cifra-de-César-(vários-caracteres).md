
Esse tipo de cifra de césar utilizará outros caracteres além de letras para a encriptação/tradução. Será utilizado, nesse tipo de criptografia, 668 caracteres que estão representado na [tabela unicode](https://unicode-table.com/pt/) dos valores 32 a 126 e 161 a 734. Para encriptar uma mensagem o valor do caractere encriptado será igual a soma da chave com o valor do caractere atual da mensagem.

__OBS:__ Os valores que serão utilizados não serão exatamente iguais ao do unicode, já que existem alguns caracteres não imprimíveis. Esses valores passarão por um filtro que será explicado logo abaixo.

## Filtro
Como pode ser visto na [tabela unicode](https://unicode-table.com/pt/) existem alguns caracteres que não podem ser imprimidos na tela (como por exemplo os valores de 0 a 31 do unicode), o que resultaria em um problema na encriptação/tradução, já que alguns caracteres poderiam ser perdidos. Para resolver isso, eles são ignorados como valores possíveis, portanto, a contagem começa pelo espaço (primeiro caractere imprimível) que tem valor unicode igual a 32, porém, por ser o primeiro imprimível, terá o valor igual a 0 no programa. Ou seja, para saber qual é o valor atual da letra que está sendo lida, basta pegar o seu valor unicode e subtrair pelo número de caracteres não imprimíveis antes dela. __EX:__ A letra "a" tem valor unicode igual a 97, porém, existem 32 caracteres não imprimíveis antes dele, portanto ele vale 65 nesse programa (97 - 32).


## Exemplos de funcionalidade
__EX 1:__ Considerando a letra "a" que tem valor igual a 65 e a chave igual a 1, o valor encriptado será "b" que vale 66.

__EX 2:__ Considerando a letra "a" e a chave igual a 30, o novo valor será igual a 95 que equivale ao caractere "¡" (161 - 34 - 32 = 95). 

## Chaves disponíveis
As chaves disponíveis nesse modo são números inteiros positivos (igual á chave da cifra de césar apenas letras).

## Algumas indicações
Para entender melhor essa opção de cifra, é interessante ler mais sobre a [cifra de cesár(apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-C%C3%A9sar-(apenas-letras).) para entender sobre o funcionamento geral da cifra. Além disso, é interessante olhar o código de implementação da cifra que está disponível no arquivo "cifra_de_cesar.py", na pasta "Cifras".