# Cifra de Vigenère
A cifra de Vigenère é uma cifra de criptografia que consiste em basicamente utilizar a Cifra de César trocando de chave a cada letra passada. Para fazer cada troca de letra na mensagem encriptada é feito a soma da letra atual da mensagem com a letra atual da chave (com A=0, B=1, C=2, ...), e desse valor é aplicado o módulo de 26 (pegar o resto da divisão de um número X por 26). Uma das formas de traduzir essa cifra é subtrair o valor da letra atual da mensagem atual com o valor da chave atual, e depois somar 26 e aplicar o módulo de 26. Abaixo estão representadas as formulas:

__Formula para encriptar:__   ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/39a787a0418b972925bbdd20119f0b84433a62bb)

__Formula para traduzir:__ ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1eeb58257aa814d0777ab5427e17bd29dadd0a95)

__Observação importante:__ quando a chave chega ao seu fim, ela volta para seu inicio. Por exemplo, se a chave é __"casa"__ e a mensagem a encriptar é __"mundo novo"__, a primeira letra da mensagem encriptada será formada juntando "c" e o "m" (primeira letra da chave e da mensagem) e a segunda será a junção de "a" com "u", ..., agora, na 5° iteração, a chave "casa" chegou ao fim, e voltou ao "c" e a letra que juntará com ela será o "o" (que veio da mensagem normal).

## Chaves disponíveis
As chaves disponíveis nessa cifra são qualquer texto que não tenha caracteres especiais nem números, ou seja, as chaves são palavras apenas com letras. __Exs. de chaves:__ *casa, oi, atacar, ...*

__Observação:__ o valor da chave não moverá de casa em casos de caracteres __inválidos na mensagem__ (qualquer caractere que não seja uma letra sem acento).

## Grade de Vigenère/tabula recta
A grade de Vigenère/tabula recta é uma tabela que pode ser utilizada para encriptar/traduzir uma mensagem com a cifra de Vigenère. Abaixo está representado graficamente a tabela: ![](https://upload.wikimedia.org/wikipedia/commons/9/9a/Vigen%C3%A8re_square_shading.svg)

__Usando a tabela:__ para exemplificar o uso dessa tabela, vamos utilizar alguns exemplos. __Exemplos:__ considerando que a letra da chave atual é "D" e o letra da mensagem atual é "G", para saber qual será a letra criptografada basta escolher a coluna D e a linha G e ver qual é a letra referente (nesse caso, é a letra "J"). Agora considerando a chave como "C" e a letra da mensagem "K", a letra referente é "M".

## Implementação do programa
O arquivo em que foi implementado essa cifra se chama "vigenere.py", e nesse módulo existem 4 funções que serão explicadas logo abaixo:

__1 - Testa_chave_vigenere:__ Essa função tem o objetivo de testar e adaptar a chave fornecida pelo usuário. Primeiramente, nessa função, a chave passará por uma mudança que retirará todos os espaços possíveis dela e trocando todos caracteres maiúsculos por minúsculos. Depois disso, será verificado se na chave existem apenas letras sem acentos, e caso isso seja verdadeiro a função retornará a nova chave, caso contrário será retornado o valor "False", representando que a chave é inválida.

__2 - vigenere:__ Essa função traduzirá/encriptará a mensagem fornecida pelo usuário, seguindo os passos a seguir. Primeiro, será verificado se a chave é válida (usando a função testa_chave_vigenere). Caso a chave seja válida, o segundo passo a ser tomado é verificar cada letra da mensagem e coletar seus valores ASCII, somando-os com o valor da chave (mesma formula mostrada no inicio desse tópico). O terceiro passo é mover a chave em uma casa, e caso ela chegue ao seu fim, voltar ao inicio ("index" = 0). Com o valor coletado no passo 2, o quarto passo é pegar a letra correspondente a esse valor (A=0;B=1...) e coloca-lo na mensagem final. Ao final de todo esse processo, a mensagem encriptada/traduzida estará pronta e será impressa pelo programa. __OBS:__ Caso o caractere da mensagem lido seja algo diferente que uma letra sem acento, ele será colocado na mensagem final sem nenhuma mudança e a chave não andará uma casa nessa iteração.

__3 - traduz_vigenere:__ Essa função apenas traduzirá a mensagem encriptada pela cifra de Vigenère. Essa função é muito parecida com a anterior, a única mudança é o cálculo do valor da nova letra, que nesse caso será a subtração da letra da mensagem com a letra da chave, somado de 26 (formula mostrada no inicio desse tópico).

__4 - cria_chave_traducao:__ Essa função adaptará a chave para a tradução (no caso em que o usuário escolher a tradução dessa cifra). Para calcular a nova chave, o número 26 será subtraído pelo antigo valor da letra na chave(A=0;B=1;...). Por exemplo, se uma das letras da chave era "C"(C = 2), o novo valor será "Y"(Y=24). Depois de todas as trocas, essa chave poderá ser utilizada para a tradução (já que com ela será possível fazer com que cada letra na mensagem encriptada dê "uma volta" e volte a seus valores originais). __OBS 1:__ no caso da letra "A", essa formula não é aplicada, e o valor novo será o próprio "A".  __OBS 2:__ eu criei essa função apenas para ver se erá possível criar uma chave de tradução assim como nas outras cifras. Essa função só será usada mesmo se a chave não passar de 100 letras.

### Algumas indicações
Caso tenha interesse em entender melhor sobre essa [cifra clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_Vigen%C3%A8re) e veja um pouco mais sobre a cifra de Vigenère. Caso tenha duvida na implementação do código, é interessante verificar o arquivo "vigenere.py" (arquivo que foi implementado o código), pois nele, além de ver exatamente o código que foi implementado, tem alguns comentários que podem ajudar.

__OBS:__ as imagens desse tópico e algumas informações vieram da wikipedia, [nesse link](https://pt.wikipedia.org/wiki/Cifra_de_Vigen%C3%A8re)


