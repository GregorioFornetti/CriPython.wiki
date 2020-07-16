
Essa cifra consiste em trocar cada letra do alfabeto por alguma outra letra. Por exemplo, a cifra pode trocar o 'A' por 'Z', o 'B' por 'C',o 'C' por 'T', ou seja, trocar uma letra por outra qualquer que ainda não tenha sido utilizada.
Abaixo será explicado quais chaves são válidas para essa cifra e como elas funcionam.

## Chaves disponíveis
Nesse tipo de cifra, a chave é dividida em duas partes: "letras mensagem comum" e "letras mensagem encriptada". Na primeira parte, você deve colocar as letras da mensagem comum que você deseja trocar (apenas letras sem acentos serão válidas). Na segunda parte, você deve colocar as letras que serão colocadas no lugar dos caracteres inseridos na primeira parte. Ambas as chaves não aceitam caracteres repetidos. Caso as chaves tenham tamanhos diferentes, elas serão recusadas.

__OBS:__ Caracteres de caixa alta e baixa serão considerados como a mesma coisa na chave. Por exemplo, se você colocar "Aa" na chave, ela será recusada por causa da repetição. Além disso, nesse modo de criptografia se você escolher trocar uma letra por qualquer outra, ambos os tipos de caixa (caixa alta e baixa) serão trocados.

__EX:__ Se você escolher que "a" será trocado por "b", "A" será trocado por "B", e "a" será trocado por "b".

__OBS2:__ Para a tradução dessa cifra, acontecerá um processo inverso: as "letras mensagem encriptada" que serão trocadas pelas "letras mensagem comum".

__EX:__ Se "a" for trocado por "b" para a encriptação, para a tradução "b" será trocado por "a".

## Exemplos
__EX 1:__ Considerando "abc" como valor de "Letras mensagem comum" e "def" como valor de "Letras mensagem encriptada", temos que a letra "a" se transformará em "d" na mensagem encriptada, o "b" em "e", e por fim o "c" em "f". __OBS:__ não é preciso que você preencha a troca de todas as letras do alfabeto, você pode trocar apenas as letras que você quiser.

__Ex 2:__ Utilizando a parte da chave "Letras mensagem comum" como "abcdefghijklmnopqrstuvwxyz" e "Letras mensagem encriptada" como "fhizdlmnavgewptubxjrqocsky", então o "a" será substituído por "f", o "b" será substituído por "h", o "c" se transformará em "i"...

__Ex 3:__ __Mensagem:__ Tudo bem com voce ? Eu estou bem, obrigado !

__Letras mensagem comum:__"abcdefghijklmnopqrstuvwxyz"

__Letras mensagem encriptada:__ "fhizdlmnavgewptubxjrqocsky"

__Mensagem encriptada recebida:__ Rqzt hdw itw otid ? Dq djrtq hdw, thxamfzt !

__EX 4:__ Utilizando os mesmos valores dos dois exemplos anteriores como chave, temos que para a tradução o "f" será trocado por "a", o "h" será trocado por "b", o "i" se transformará em "c"... Ou seja, será feito um processo inverso de troca para que a mensagem seja traduzida.

### Algumas indicações
Caso tenha interesse em entender melhor sobre essa cifra [clique aqui](https://pt.wikipedia.org/wiki/Cifra_de_substitui%C3%A7%C3%A3o) e veja um pouco mais sobre a cifra de substituição simples. Caso tenha interesse em ver como esse código foi implementado em Python nesse programa, você pode acessar o arquivo ["subst_simples.py"](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/subst_simples.py) na pasta "Cifras".