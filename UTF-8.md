## Vídeo tutorial
Caso goste de assistir vídeos tutorias, [clique aqui](https://youtu.be/lBAB0jwQO20) para assistir um vídeo sobre a Cifra de César do modo apenas letras.

# UTF-8

![Imagem menu UTF-8](https://raw.githubusercontent.com/GregorioFornetti/Cripythongrafia/master/Screenshots/Com%20modifica%C3%A7%C3%A3o/UTF-8_modificado.png)

Na imagem acima, há algumas áreas demarcadas com retângulos vermelhos enumerados, que serão explicados logo abaixo:

1-__Mensagem__: Caso esteja no modo encriptação, digite uma mensagem qualquer nessa região para criar um texto binário codificado em UTF-8. Caso esteja no modo tradução, digite um código binário UTF-8 nessa área para decodificar esse código para um texto comum.

2-__Output:__ Ao clicar em "encriptar" ou "traduzir", a mensagem codificada ou decodificada aparecerá nessa região.

## Funcionamento

Para codificar um texto em base64, primeiro, é preciso coletar os valores binários equivalente a cada caractere da mensagem(valor UNICODE transformado em binário). Depois que transformar em binário, dependendo do tamanho desse código, ele terá algumas transformações diferentes:

__Códigos até 7 bits:__ __0__ XXXXXXX

__Códigos até 11 bits:__ __110__ XXXXX __10__ XXXXXX

__Códigos até 16 bits:__ __1110__ XXXX __10__ XXXXXX __10__ XXXXXX

__Códigos até 21 bits:__ __11110__ XXX __10__ XXXXXX __10__ XXXXXX __10__ XXXXXX

Logo acima, está mostrado como funciona a representação binária do UTF-8. X representa um bit qualquer do código binário, e os outros digitos marcados são fixos. Para explicar melhor, abaixo estão alguns exemplos:

__Exemplo 1:__ convertendo o texto "abc" para binário, temos: 1100001 1100010 1100011. Cada letra possui 7 bits, portanto eles entrarão no primeiro caso.
Passando pelo codificação UTF-8, temos: __0__ 1100001 __0__ 1100010 __0__ 1100011.

__Exemplo 2:__ convertendo o texto "Éa" para binário, temos: 11001001 1100001. O primeiro caractere possui 8 bits portanto ele entra no segundo caso, e o 2° caractere possui 7 bits. Para completar os 11 bits do 2° caso, teremos que completar com 0's a esquerda: 11001001 -> 00011001001. Finalizando, passando pela codificação UTF-8, temos: __110__ 00011 __10__ 001001 __0__ 1100001.

## Recomendações

Para melhores explicações sobre o assunto, recomendo o seguinte [vídeo](https://www.youtube.com/watch?v=RNL8m2voKbI)

Caso tenha interesse em ver como foi implementado o código UTF-8 nesse programa, [clique aqui](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/utf8.py)