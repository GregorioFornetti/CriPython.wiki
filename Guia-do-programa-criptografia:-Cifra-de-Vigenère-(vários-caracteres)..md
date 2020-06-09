# Cifra de Vigenère (vários caracteres).
Essa opção da cifra de Vignère ao invés de utilizar apenas o alfabeto e seus valores (A=0,B=1...) será utilizados mais caracteres para a criptografia (ao todo tem 702 caracteres). Esses caracteres possuem códigos que são definidos pela [tabela unicode](https://unicode-table.com/pt/). Para encriptar uma mensagem, o caractere encriptado terá o valor unicode igual a soma do valor do caractere da chave com o valor do caractere da mensagem atual.

__OBS:__ a encriptação e tradução passam por alguns filtros para não ocorrer nenhum erro. Esses filtros serão explicados logo abaixo.

## Filtros
Como pode ser visto na [tabela unicode](https://unicode-table.com/pt/) existem alguns valores que não são imprimíveis, portanto é importante filtra-los. No caso, esses valores estão entre: 0 a 31 e 127 a 160. Esses filtros farão o seguinte: a contagem não leva em conta o inicio da tabela como sendo o valor 0, e sim o valor 32 (toda vez que um valor der uma "volta", ou seja, passar do valor máximo, ele voltará para o valor 32). Caso valor atual calculado seja maior que 127, será somado 34 a ele (garantindo que ele não irá entrar na "área vazia" (área não imprimível).

## Chaves disponíveis
Qualquer tipo de texto será aceito como chave. Até mesmo textos com caracteres especias serão aceitos.

## Exemplos de funcionalidade
Alguns exemplos serão dados logo abaixo para deixar mais claro como que essa opção de cifra funciona.

__Ex 1:__ Considerando a chave atual como sendo "!" (valor = 33) e a letra da mensagem como "A" (valor = 65), teremos "b"(valor = 98 = 33 + 65) como caractere encriptado.

__Ex 2:__ Considerando a chave atual como sendo "c" (valor = 99) e a letra da mensagem como "m" (valor = 109), teremos "ò" (valor = 242 = 34 + 99 + 109) como caractere encriptado.

__Ex 3:__ Considerando a chave atual como sendo "é" (valor = 233) e a letra da mensagem como "Ƕ" (valor = 502), teremos "" (valor = 33 = 34 + 233 + 502 - 736) como caractere encriptado. Houve a subtração de 736 no valor final para que o valor atual desse uma "volta" na tabela, voltando para o inicio é 32. ( como ele passou o valor final por 2 pontos, ele anda mais um depois que der uma "volta").