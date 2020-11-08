## Vídeo tutorial
Caso goste de assistir vídeos tutorias, [clique aqui](https://www.youtube.com/watch?v=GEuoySBo6W8) para assistir um vídeo sobre a Cifra de César do modo apenas letras.

# Wiki Cifra de César
A cifra de César é um tipo de cifra de substituição muito simples que consiste em "andar" cada letra presente na mensagem em um número dado pela chave. Para ficar mais claro como que funciona a cifra de César, abaixo estão disponíveis alguns exemplos.

__OBS:__ Para a tradução, a chave passará por uma adaptação para que as letras da mensagem encriptada voltem ao normal. Para isso, o valor da nova chave será igual a: 26 - chave_antiga (ou seja, o valor da chave de tradução é o valor que faltava para a chave antiga completar 26). Essa nova chave será capaz de traduzir a mensagem, pois isso fará com que todos caracteres deem uma "volta no alfabeto" e voltem a ser as letras que eram antes.

## Exemplos
__Ex 1:__ Se a chave selecionada pelo usuário foi "1", então a letra "A" será transformada em "B" na mensagem encriptada, e a letra "B" se transformará em "C", e assim por diante.

__Ex 2:__ Considerando a chave igual a "1", temos:

__Mensagem:__ Oi, como vai.

__Mensagem encriptada recebida:__ Pj, dpnp wbj.

__Ex 3:__ Se a chave selecionada pelo usuário foi "5", então a letra "A" será transformada em "F", "B" em "G", etc. __OBS:__ ao andar 5 casas em uma letra como o "Z", ele dará uma "Volta no alfabeto" e será definido como "E".

__Ex 4:__ Considerando a  chave "5", temos:

__Mensagem:__ Você está vendo a wiki do programa criptografia !

__Mensagem encriptada recebida:__ Athê jxyá ajsit f bnpn it uwtlwfrf hwnuytlwfknf ! __OBS:__ apenas as letras do alfabeto e sem acento serão trocadas.

__EX 5:__ Agora um exemplo de tradução. Considerando que a chave é igual a 1, a chave de tradução será igual a 25 (26 - 1 = 25). A letra "a"(valor = 1) da mensagem se transformará em "b"(valor = 2), e para traduzir "b", utilizamos a chave 25, que transformará "b" em "a" (2 + 25 = 27 -> 27 - 26 = 1). __OBS:__ "b" deu uma volta no alfabeto e se transformou em "a".

## Chaves aceitas pela cifra
As chaves aceitas por essa cifra são __números inteiros e positivos.__

### Algumas indicações
Caso não tenha entendido muito bem como funciona a cifra, [clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_C%C3%A9sar) e veja um pouco mais sobre a cifra. Caso queira saber como que essa cifra foi implementada em código Python, acesse o arquivo ["cifra_de_cesar.py"](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/cifra_de_cesar.py).