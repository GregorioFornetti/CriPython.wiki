# Cifra de Vigenère
A cifra de Vigenère é uma cifra de criptografia que consiste em basicamente utilizar a Cifra de César trocando de chave a cada letra passada. Para fazer cada troca de letra na mensagem encriptada é feito a soma da letra atual da mensagem com a letra atual da chave (com A=0, B=1, C=2, ...), e desse valor é aplicado o módulo de 26 (pegar o resto da divisão de um número X por 26). Uma das formas de traduzir essa cifra é subtrair o valor da letra atual da mensagem atual com o valor da chave atual, e depois somar 26 e aplicar o módulo de 26. Abaixo estão representadas as formulas:

__Formula para encriptar:__   ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/39a787a0418b972925bbdd20119f0b84433a62bb)

__Formula para traduzir:__ ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/1eeb58257aa814d0777ab5427e17bd29dadd0a95)

__ Observação importante:__ quando a chave chega ao seu fim, ela volta para seu inicio. Por exemplo, se a chave é __"casa"__ e a mensagem a encriptar é __"mundo novo"__, a primeira letra será formada juntando "c" e o "m" (primeira letra da chave e da mensagem) e segunda será a junção de "a" com "u", ..., agora, na 5° iteração, a chave casa chegou ao fim, e voltou ao "c" e a letra da mensagem é "o".

## Chaves disponíveis
As chaves disponíveis nessa cifra são qualquer texto que não tenha caracteres especiais nem números, ou seja, as chaves são palavras apenas com letras. __Exs. de chaves:__ *casa, oi, atacar, ...*

## Grade de Vigenère/tabula recta
A grade de Vigenère/tabula recta é uma tabela que pode ser utilizada para encriptar/traduzir uma mensagem com a cifra de Vigenère. Abaixo está representado graficamente a tabela: ![](https://upload.wikimedia.org/wikipedia/commons/9/9a/Vigen%C3%A8re_square_shading.svg)

__Usando a tabela:__ para exemplificar o uso dessa tabela, vamos utilizar alguns exemplos. __Exemplos:__ considerando que a letra da chave atual é "D" e o letra da mensagem atual é "G", para saber qual será a letra criptografada basta escolher a coluna D e a linha G e ver qual é a letra referente (nesse caso, é a letra "J"). Agora considerando a chave como "C" e a letra da mensagem "K", a letra referente é "M".

## 




