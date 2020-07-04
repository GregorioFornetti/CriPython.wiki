# Substituição simples
Essa cifra consiste em trocar cada letra do alfabeto por alguma outra letra. Por exemplo, a cifra pode trocar o 'A' por 'Z', o 'B' por 'C',o 'C' por 'T', até trocar todas as letras do alfabeto. Abaixo vai ser explicado quais chaves são válidas para essa cifra e como elas funcionam.

## Chaves disponíveis
As chaves disponíveis nesse programa são textos com 26 letras, cada letra não podendo ser repetida, sendo o primeiro caractere a letra que substituirá o 'A', o segundo caractere a letra que substituirá o 'B', etc. Abaixo estão alguns exemplos para que fique mais claro a funcionalidade dessa cifra.

## Exemplos
__Ex 1:__ Usando a chave "fhizdlmnavgewptubxjrqocsky" como exemplo, temos a primeira letra da chave valendo "f", então o "a" será substituído por "f", o "b" será substituído por "h", já que a segunda letra da chave é "h", o "c" se transformará em "i"...

__Ex 2:__ __Mensagem:__ Tudo bem com voce ? Eu estou bem, obrigado !

__Chave:__ "fhizdlmnavgewptubxjrqocsky"

__Mensagem encriptada recebida:__ Rqzt hdw itw otid ? Dq djrtq hdw, thxamfzt !

## Implementação do programa
O código para o funcionamento dessa cifra está escrito em um arquivo chamado "subst_simples.py". Nesse arquivo existem 3 funções que serão explicadas logo abaixo:

1- __teste_chave_substSimples:__ essa função verifica se a chave digitada pelo usuário é válida. Para isso, a chave passará por uma verificação que consiste em observar se não tem nenhum caractere especial e nenhuma letra repetida.

2- __subst_simples:__ essa função traduzirá ou encriptará uma mensagem. Essa função tem um "loop" que verifica cada letra presente na mensagem e caso ela seja uma letra normal(não um caractere especial) ela será trocada na mensagem final. Para fazer essa troca o ASCII da letra atual da mensagem é calculado e subtraído por `valores.MIN_MINUSCULA` (caso a letra atual seja minuscula) ou `valores.MIN_MAIUSCULA` (caso a letra seja minúscula). Com esse novo valor calculado, basta adicionar ao texto final a letra que está guardada na chave com esse valor (como a chave é uma "string", é possível utilizar index para pegar uma letra, como em `chave[1]` que pegará a segunda letra da chave). Depois de fazer isso com todas as letras, a mensagem encriptada ou traduzida estará completa.

3- __traduz_subst_simples:__ essa função receberá uma chave e retornará uma chave de tradução, sendo utilizada apenas se o usuário escolheu o modo de tradução. Para explicar melhor como funciona essa chave de tradução, abaixo há um exemplo. 

__exemplo:__ no caso em que a chave é "fhizdlmnavgewptubxjrqocsky", para que a chave sirva para a tradução, toda vez que aparecer um "f" na mensagem encriptada ele deverá ser trocado por 'a' (já que todo 'a' foi trocado por 'f' ao encriptar), todo 'h' terá que ser trocado por 'b', etc. Então, a chave de tradução seria: "iqwelakbcsyfghvnutxopjmrzd".

Para fazer o que foi mostrado no exemplo, o programa cria uma lista com 26 espaços (para poder modificar cada espaço em uma ordem não especifica). Depois um "loop" verificará cada letra na chave e seu valor no alfabeto ('a' vale 0, 'b' vale 1, etc) e a jogará em seu lugar correto na chave de tradução. Por exemplo, se a primeira letra da chave é 'z', toda vez que aparecer 'z' na mensagem encriptada é preciso troca-la por 'a' para traduzir, então, através do valor alfabético de 'z', o 'a' deverá ser colocado na posição 26 da lista (já que 'z' é a ultima letra do alfabeto). __OBS:__ a cada iteração do "loop", a letra a ser colocada anda em uma casa, ou seja, começa pelo 'a', e na ultima iteração, o 'z' é colocado na nova chave.

### Algumas indicações
Caso tenha interesse em entender melhor sobre essa cifra [clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_substitui%C3%A7%C3%A3o) e veja um pouco mais sobre a cifra de substituição simples. Caso tenha duvida na implementação do código, é interessante verificar o arquivo "subst_simples.py" (arquivo que foi implementado o código), pois nele, além de ver exatamente o código que foi implementado, tem alguns comentários que podem ajudar.