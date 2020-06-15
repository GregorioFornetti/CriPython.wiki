# Cifra de Vigenère (vários caracteres).
Essa opção da cifra de Vignère ao invés de utilizar apenas o alfabeto e seus valores (A=0,B=1...) será utilizados mais caracteres para a criptografia (ao todo 702 caracteres). Esses caracteres possuem códigos que são definidos pela [tabela unicode](https://unicode-table.com/pt/). Para encriptar uma mensagem o caractere encriptado terá o valor unicode igual a soma do valor do caractere da chave com o valor do caractere da mensagem atual.

__OBS:__ a encriptação e tradução passam por alguns filtros para não ocorrer nenhum erro. Esses filtros serão explicados logo abaixo.

## Filtros
Como pode ser visto na [tabela unicode](https://unicode-table.com/pt/) existem alguns valores que não são imprimíveis, sendo importante filtra-los. No caso, esses valores estão entre: 0 a 31 e 127 a 160. Esses filtros farão o seguinte: a contagem não leva em conta o inicio da tabela como sendo o valor 0, e sim o valor 32 (toda vez que um valor der uma "volta", ou seja, passar do valor máximo, ele voltará para o valor 32). Caso o valor atual calculado seja maior que 127, será somado 34 a ele (garantindo que ele não irá entrar na "área vazia" (área não imprimível de 127 a 160).

## Chaves disponíveis
Qualquer tipo de texto será aceito como chave. Até mesmo textos com caracteres especias serão aceitos.

## Exemplos de funcionalidade
Alguns exemplos serão dados logo abaixo para deixar mais claro como que essa opção de cifra funciona.

__Ex 1:__ Considerando a chave atual como sendo "!" (valor = 33) e a letra da mensagem como "A" (valor = 65), teremos "b"(valor = 98 = 33 + 65) como caractere encriptado.

__Ex 2:__ Considerando a chave atual como sendo "c" (valor = 99) e a letra da mensagem como "m" (valor = 109), teremos "ò" (valor = 242 = 34 + 99 + 109) como caractere encriptado.

__Ex 3:__ Considerando a chave atual como sendo "é" (valor = 233) e a letra da mensagem como "Ƕ" (valor = 502), teremos "!" (valor = 33 = 34 + 233 + 502 - 736) como caractere encriptado. Houve a subtração de 736 no valor final para que o valor atual desse uma "volta" na tabela, voltando para o inicio que é 32. ( como ele passou o valor final por 2 pontos, ele anda mais um depois que der uma "volta").

## Implementação
Esse tipo de cifra foi implementado em um arquivo chamado "vigenere.py" em 3 funções diferentes que serão explicados logo abaixo:

1-__vigenere_varias_letras__: Essa função irá encriptar a mensagem. Essa função recebe como parâmetros: chave(string), mensagem(string) e modo_traducao(bool). Caso "modo_traducao" seja verdadeiro (true), todas as informações serão enviadas para outra função que será responsável por traduzir a mensagem. Na função atual, será verificado se a mensagem e a chave são validos (para ser válido, o usuário precisa pelo menos digitar um caractere para os dois). Depois dessa verificação, caso tudo seja válido, começará um "loop" coletando cada valor da chave atual e valor da mensagem atual, passando por todos os filtros citados no começo desse tópico, e criando cada caractere da mensagem encriptada. Após acabar o "loop", a mensagem encriptada será retornada.

2-__cria_chave_traducao_varias_letras__: função que recebe uma chave como parâmetro e retorna uma chave adaptada para a tradução. Para fazer essa adaptação é preciso pegar os valores dos caracteres das chaves antigas e utilizar a seguinte formula: tamanho_da_tabela - valor_antigo_da_chave. Com isso, a nova chave será o que falta para completar uma "volta", fazendo com que a tradução seja possível. (o tamanho da tabela é 702, ou seja, é a contagem de todos os caracteres válidos de 0 até 767).

3-__traduz_vigenere_varias_letras__: função que traduzirá a mensagem encriptada pela cifra de vigenère vários caracteres. Recebe como parâmetros: chave (string, valor antigo da chave), mensagem, tamanho_chave e valor_atual(int, referindo-se ao index da chave atual). No incio da execução será chamada a função cria_chave_traducao_varias_letras para criar uma chave de tradução. Depois disso, terá um "loop" aplicando a nova chave a todos os caracteres da mensagem. Além disso, haverá alguns filtros corretores para a tradução (aumentar 34 casas caso o valor encriptado não tenha ultrapassado 127 e nem dado uma "volta" e diminuir 34 casas caso o valor encriptado tenha dado uma "volta" e ainda assim passou de 127).

## Algumas indicações
Para entender melhor essa opção de cifra, é interessante ler mais sobre a [cifra de vigenere(apenas letras)](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Cifra-de-Vigen%C3%A8re-(apenas-letras)) para entender sobre o funcionamento geral da cifra. Além disso, é interessante olhar o código de implementação da cifra que está disponível no arquivo "vigenere.py" nesse repositório.