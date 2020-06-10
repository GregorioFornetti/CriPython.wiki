# Cifra de César (vários caracteres).
Esse tipo de cifra de césar utilizará outros caracteres além de letras para a encriptação. Será utilizado, nesse tipo de criptografia, 702 caracteres que estão representado na [tabela unicode](https://unicode-table.com/pt/) dos valores 32 a 126 e 161 a 767. Para encriptar uma mensagem, o caractere encriptado terá o valor unicode igual a soma do valor da chave com o valor do caractere atual da mensagem.

__OBS:__ A criptografia passará por alguns filtros para resolver alguns possíveis erros. Abaixo, serão explicados os funcionamentos dos filtros.

## Filtros
Como pode ser visto na [tabela unicode](https://unicode-table.com/pt/) existem alguns valores que não são imprimíveis, portanto é importante filtra-los. No caso, esses valores estão entre: 0 a 31 e 127 a 160. Esses filtros farão o seguinte: a contagem não leva em conta o inicio da tabela como sendo o valor 0, e sim o valor 32 (toda vez que um valor der uma "volta", ou seja, passar do valor máximo, ele voltará para o valor 32). Caso valor atual calculado seja maior que 127, será somado 34 a ele (garantindo que ele não irá entrar na "área vazia" (área não imprimível).

## Chaves disponíveis
As chaves disponíveis nesse modo são números inteiros positivos (igual á chave da cifra de césar apenas letras).

## Exemplos de funcionalidade
Alguns exemplos serão dados logo abaixo para deixar mais claro como que essa opção de cifra funciona.

__Ex 1:__ Considerando a chave atual como sendo "33" e a letra da mensagem como "A" (valor = 65), teremos "b"(valor = 98 = 33 + 65) como caractere encriptado.

__Ex 2:__ Considerando a chave atual como sendo "99" e a letra da mensagem como "m" (valor = 109), teremos "ò" (valor = 242 = 34 + 99 + 109) como caractere encriptado.

__Ex 3:__ Considerando a chave atual como sendo "502" e a letra da mensagem como "é" (valor = 233), teremos "!" (valor = 33 = 34 + 233 + 502 - 736) como caractere encriptado. Houve a subtração de 736 no valor final para que o valor atual desse uma "volta" na tabela, voltando para o inicio que é 32. ( como ele passou o valor final por 2 pontos, ele anda mais um depois que der uma "volta").

## Implementação
Essa cifra foi escrita em um arquivo chamado "cesar.py" em 3 funções diferentes, que serão explicadas logo abaixo:

1-__cesar_todos_caracteres:__ Essa função tem o objetivo de encriptar uma mensagem com a cifra de césar vários caracteres. Recebe como parâmetros chave(int), mensagem(string) e modo_tradução(bool). Caso "modo_tradução" seja verdadeiro, a função irá encaminhar os dados para outra função que traduzirá a mensagem. Caso contrário, a função continuará a execução e encriptará a mensagem passando pelos seguintes passos: verificará se a chave e a mensagem são válidas, depois irá somar o valor unicode do caractere atual com o valor da chave e filtrará o valor obtido, e por fim converterá o valor obtido para um caractere da tabela unicode colocando na mensagem final. Depois de passar por todo esse processo, a mensagem encriptada será retornada.

2-__traduz_cesar:__  função que recebe uma chave como parâmetro e retorna uma chave adaptada para a tradução. Para fazer essa adaptação, é preciso pegar o valor da chave antiga e utilizar a seguinte formula: tamanho_da_tabela - valor_antigo_da_chave. Com isso, a nova chave será o que falta para completar uma "volta", fazendo com que a tradução seja possível. (o tamanho da tabela é 702, ou seja, é a contagem de todos os caracteres válidos de 0 até 767).

3-__traduz_todos_caracteres__: função que traduzirá a mensagem encriptada pela cifra de vigenère vários caracteres. Recebe como parâmetros: chave_antiga (string, valor antigo da chave), mensagem, chave_traduc(chave adaptada para a tradução). Para traduzir terá um "loop" aplicando a nova chave a todos os caracteres da mensagem. Além disso, haverá alguns filtros corretores para a tradução (aumentar 34 casas caso o valor encriptado não tenha ultrapassado 127 e nem dado uma "volta" e diminuir 34 casas caso o valor encriptado tenha dado uma "volta" e ainda assim passou de 127).

## Algumas indicações
Para entender melhor essa opção de cifra, é interessante ler mais sobre a [cifra de cesár(apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-cesar-(apenas-letras).) para entender sobre o funcionamento geral da cifra. Além disso, é interessante olhar o código de implementação da cifra que está disponível no arquivo "cesar.py" nesse repositório.