# Cifra de César
A cifra de César é um tipo de cifra de substituição muito simples, que consiste em "andar" cada letra presente na mensagem em um número dado pela chave. Para ficar mais claro como que funciona a cifra de César, abaixo estão disponíveis alguns exemplos.

## Exemplos
__Ex 1:__ Se a chave selecionada pelo usuário foi 1, então a letra 'A' será transformada em 'B' na mensagem encriptada, e a letra 'B' se transformará em 'C', e assim por diante.

__Ex 2:__ Considerando a chave 1, temos:

__Mensagem:__ Oi, como vai.

__Mensagem encriptada recebida:__ Pj, dpnp wbj.

__Ex 3:__ Se a chave selecionada pelo usuário foi 5, então a letra 'A' será transformada em 'F', 'B' em 'G', etc. __OBS:__ ao andar 5 casas em uma letra como o 'Z', ele dará uma "Volta no alfabeto" e será definido como 'E'.

__Ex 4:__ Considerando a chave 5, temos:

__Mensagem:__ Você está vendo a wiki do programa criptografia !

__Mensagem encriptada recebida:__ Athê jxyá ajsit f bnpn it uwtlwfrf hwnuytlwfknf ! __OBS:__ apenas as letras do alfabeto e sem acento serão trocadas.

## Chaves aceitas pela cifra
As chaves aceitas por essa cifra são números inteiros e positivos.

## Implementação do programa
Nesse tópico, irei falar sobre como foi implementado a __cifra de César__, ou seja, falarei um pouco de como está organizado o código fonte dessa cifra.

No repositório desse programa, a implementação dessa cifra está em um arquivo chamado "cesar.py", e nesse documento existem 3 funções, que explicarei a seguir:

1- __testa_chave_cesar__: Essa função recebe uma chave (a mesma digitada pelo usuário) e verificará se a chave é valida. No programa, para verificar isso, é utilizado um método de "strings" chamado "isnumeric", retornando verdadeiro se a "string" tem apenas letras em sua composição (situação de chave válida).

2- __cifra_de_cesar__: Essa função recebe uma chave e uma mensagem (ambas fornecidas pelo usuário), e retornará a mensagem encriptada (ou traduzida, caso a chave passe pelo processo que será mostrado na função 3). Antes de começar a trocar as letras, é feito uma "filtragem" na chave pegando o resto da divisão da própria chave por 26 (já que 26 seria uma volta inteira no alfabeto, não faria sentido o programa ficar fazendo várias voltas até chegar no número desejado). Depois de passar pela "filtragem" da chave, o programa começará a trocar as palavras, e para isso é utilizado a função `ord()`, que transforma qualquer caractere em um codigo ASCII. Depois de pegar o código ASCII da letra atual, soma-se a ele o valor da chave, e com esse novo valor fornecido pela soma, é utilizado a função `chr()` para transformar esse novo valor ASCII em letra novamente (__OBS__: todos valores ASCII que foram somados passam por uma verificação para verificar se já é hora de "dar uma volta no alfabeto"). Depois de fazer isso com cada letra, a mensagem encriptada (ou traduzida) será retornada.

3- __traduz_cesar__: Essa função recebe uma chave, e transforma ela em outra chave, útil para a tradução. Essa função é chamada apenas quando o usuário quiser traduzir uma mensagem. Para transformar a chave em uma __chave de tradução__ é utilizado a seguinte formula: `chave = valores.TAMANHO_ALFABETO - (int(chave) % valores.TAMANHO_ALFABETO)`.

Essa formula consiste em "completar uma volta" com a antiga chave, por exemplo, se a antiga chave era 5, para completar a volta faltam 21, então a nova chave será 21 (ao completar uma volta, todas letras voltam ao normal, por isso essa chave é útil para a tradução da mensagem), __OBS:__a para dar uma "volta completa" no alfabeto é preciso andar 26 casas.

### Algumas indicações
Caso não tenha entendido muito bem como funciona a cifra, [clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_C%C3%A9sar) e veja um pouco mais sobre a cifra. Caso não tenha entendido muito bem a implementação do código, tente ler o arquivo "cesar.py" e ver o código em si, que tem alguns comentários que talvez possam ajudar.