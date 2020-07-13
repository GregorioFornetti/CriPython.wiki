
A cifra de César é um tipo de cifra de substituição muito simples que consiste em "andar" cada letra presente na mensagem em um número dado pela chave. Para ficar mais claro como que funciona a cifra de César, abaixo estão disponíveis alguns exemplos.

## Exemplos
__Ex 1:__ Se a chave selecionada pelo usuário foi "1", então a letra "A" será transformada em "B" na mensagem encriptada, e a letra "B" se transformará em "C", e assim por diante.

__Ex 2:__ Considerando a chave igual a "1", temos:

__Mensagem:__ Oi, como vai.

__Mensagem encriptada recebida:__ Pj, dpnp wbj.

__Ex 3:__ Se a chave selecionada pelo usuário foi "5", então a letra "A" será transformada em "F", "B" em "G", etc. __OBS:__ ao andar 5 casas em uma letra como o "Z", ele dará uma "Volta no alfabeto" e será definido como "E".

__Ex 4:__ Considerando a  chave "5", temos:

__Mensagem:__ Você está vendo a wiki do programa criptografia !

__Mensagem encriptada recebida:__ Athê jxyá ajsit f bnpn it uwtlwfrf hwnuytlwfknf ! __OBS:__ apenas as letras do alfabeto e sem acento serão trocadas.

## Chaves aceitas pela cifra
As chaves aceitas por essa cifra são __números inteiros e positivos.__

### Algumas indicações
Caso não tenha entendido muito bem como funciona a cifra, [clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_C%C3%A9sar) e veja um pouco mais sobre a cifra. Caso queira saber como que essa cifra foi implementada em código Python, acesse o arquivo ["cifra_de_cesar.py"](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/cifra_de_cesar.py).