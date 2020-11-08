## Vídeo tutorial
Caso goste de assistir vídeos tutorias, [clique aqui](https://www.youtube.com/watch?v=1jAndi6DWK8) para assistir um vídeo sobre a cifra de Substituição simples do modo apenas letras.

# Substituição simples - Apenas letras

Essa cifra consiste em trocar cada letra do alfabeto por alguma outra letra. Por exemplo, a cifra pode trocar o 'A' por 'Z', o 'B' por 'C',o 'C' por 'T', ou seja, trocar uma letra por outra qualquer que ainda não tenha sido utilizada.
Abaixo será explicado quais chaves são válidas para essa cifra e como elas funcionam.

## Chaves disponíveis
Nesse tipo de cifra, a chave é dividida em duas partes: "letras mensagem comum" e "letras mensagem encriptada". Existem dois casos de chaves aceitas por essa cifra, que serão explicados logo abaixo:

__Caso 1:__ ambas as chaves possuem todos os caracteres em comum (preferencialmente em ordem diferente). Nesse caso, todos caracteres da chave "letras mensagem comum" encontrados na mensagem, serão trocados pelos caracteres contidos na chave "letras mensagem encriptada". Para a tradução, o processo inverso acontecerá: todos caracteres da chave "letras mensagem encriptada" encontrados na mensagem, serão trocados pelos caracteres contidos na chave "letras mensagem comum".

__EX:__ Considerando os seguintes valores: "letras mensagem comum" = abc e "letras mensagem encriptada" = cab, temos que toda vez que for encontrado a letra "a" na mensagem comum, ela será trocada por "c", "b" será trocado por "a" e "c" por "b". No caso da tradução, o "a" será trocado por "b", o "b" por "c", e o "c" por "b".

__Caso 2:__ ambas as chaves possuem todos os caracteres em discordância (nenhuma possui um caractere igual a outra). Nesse caso, todos caracteres da chave "letras mensagem comum" encontrados na mensagem serão trocados pelos caracteres contidos na chave "letras mensagem encriptada", e todos os caracteres da chave "letras mensagem encriptada" encontrados na mensagem, serão trocadas pelos caracteres contidos na chave "letras mensagem comum". Para a tradução, o mesmo processo é aplicado.

__EX:__ Considerando os seguintes valores: "letras mensagem comum" = a e "letras mensagem encriptada" = b, temos que toda vez que for encontrado a letra "a", ela será trocada por "b", e todo "b" será trocado por "a".

__OBS 1:__ Caso tenha algum caractere repetido dentro de alguma das chaves, elas serão rejeitadas (ex: chave= "abcda"). Caso tenha algum caractere especial em alguma das chaves, elas também não serão aceitas (ex: chave="abcdé").

__OBS 2:__ Caracteres de caixa alta e baixa serão considerados como a mesma coisa na chave. Por exemplo, se você colocar "Aa" na chave, ela será recusada por causa da repetição. Além disso, nesse modo de criptografia se você escolher trocar uma letra por qualquer outra, ambos os tipos de caixa (caixa alta e baixa) serão trocados.

__EX:__ Se você escolher que "a" será trocado por "b", "A" será trocado por "B", e "a" será trocado por "b".

__OBS 3:__ Para a tradução dessa cifra, acontecerá um processo inverso: as "letras mensagem encriptada" que serão trocadas pelas "letras mensagem comum".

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