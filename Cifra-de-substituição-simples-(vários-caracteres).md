O modo vários caracteres da cifra de substituição simples consiste em trocar qualquer caractere da mensagem por algum outro a sua escolha. Por exemplo, você pode trocar o "A" por "!", o "t" por "L", o "k" por ".", etc. Agora, para fazer a tradução, basta fazer o processo inverso de trocas. Por exemplo, se você trocar o "a" por "b", para traduzir a mensagem você deve trocar o "b" por "a".

## Chaves disponíveis
A chave nesse modo, assim como na opção "apenas letras", está dividida em 2 partes: "Letras mensagem comum" e "Letras mensagem encriptada". Na primeira parte, você deve colocar os caracteres da mensagem comum que você deseja trocar. Na segunda parte, você deve colocar os caracteres que serão colocados no lugar dos caracteres inseridos na primeira parte. Ambas as chaves não aceitam caracteres repetidos. Caso as chaves tenham tamanhos diferentes elas serão recusadas.

__OBS 1:__ Caracteres de caixa baixa e alta são considerados diferentes nesse modo. Por exemplo, se você colocar "Aa" na chave, ela poderá ser aceita.

__OBS 2:__ Se você escolher que "a" será trocado por "b", "A" não será trocado por "B" (se você não definir essa troca). Para que "A" seja trocado por "B" nesse modo, você precisa defini-lo em sua chave.

## Exemplos

__EX 1:__ Considerando o valor "abcde" como "Letras mensagem encriptada" e "fghij" como "Letras mensagem comum", temos que, na mensagem encriptada, o "a" será trocado por "f", o "b" por "g", o "c" por "h"...

__EX 2:__ Para fazer a tradução do exemplo anterior, o "f" terá que virar "a", o "g" virará "b", e o "h" terá que se transformar em "c"...

__EX 3:__ __Mensagem:__ "A" não trocará, "a" trocará

__Letras mensagem comum:__ a

__Letras mensagem encriptada:__ !

__Mensagem encriptada:__ "A "não troc!rá, "!" troc!rá

__EX 4:__ __Mensagem:__ "A" trocará agora

__Letras mensagem comum:__ aA

__Letras mensagem encriptada:__ !?

__Mensagem encriptada:__ "?" troc!rá !gor!

## Algumas indicações
Caso tenha desejo em saber como essa cifra foi implementada em código Python, acesse o arquivo ["subst_simples.py"](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/subst_simples.py) na pasta "Cifras".