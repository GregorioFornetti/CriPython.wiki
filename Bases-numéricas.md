## Vídeo tutorial
Caso goste de assistir vídeos tutorias, [clique aqui](https://youtu.be/108_48-T3iU) para assistir um vídeo sobre a Cifra de César do modo apenas letras.

# Janela das Bases numéricas
![imagem menu bases numéricas](https://raw.githubusercontent.com/GregorioFornetti/Cripythongrafia/master/Screenshots/Com%20modifica%C3%A7%C3%A3o/Bases_numericas_modificado.png)

Na imagem acima, existem algumas áreas demarcadas com um retângulo vermelho e um número. Explicando cada área enumerada, temos:

__1 -__ Na região do retângulo número 1, você pode selecionar o tipo de base numérica que você que aplicar para encriptar ou traduzir sua mensagem.

__2 -__ Digite a sua mensagem na região do 2° retângulo. Caso esteja no modo encriptação, digite a mensagem que você deseja encriptar, e caso esteja no modo tradução, digite uma mensagem encriptada por uma das bases numéricas e clique em "traduzir".

__3 -__ Ao clicar no botão "encriptar", a mensagem encriptada aparecerá nessa região. Caso esteja no modo de tradução, ao clicar no botão "traduzir", a mensagem traduzida aparecerá nessa mesma área. __OBS:__ Na tradução, caso tenha algum erro na mensagem, como um caractere inválido para a base numérica, será mostrado uma mensagem de erro.

## Funcionamento

Para explicar melhor o funcionamento dessa opção de cifra, a explicação será dividida em 2 tópicos: "Encriptação" e "Tradução". Esses tópicos serão explicados logo abaixo:

### Encriptação

Para encriptar uma mensagem com essa opção de cifra, o programa coletará o __valor unicode__ de cada caractere da mensagem (na base decimal) e converterá esse número para a base numérica escolhida (exceto para o decimal, que já vem convertido).

__Exemplos:__

__Binário:__ A = 65(na tabela unicode) = 1000001 | AB = 65 66 = 1000001 1000010

__Octal:__ A = 65 = 101 | AB = 65 66 = 101 102

__Decimal:__ A = 65 | AB = 65 66

__Hexadecimal:__ A = 65 = 41 | AB = 65 66 = 41 42

### Tradução

Para traduzir uma mensagem encriptada por essa cifra, é necessário converter cada valor para a base decimal(unicode), e depois converter para o caractere referente ao valor unicode.

__Exemplos:__

__Binário:__ 1000001 = 65 = A | 1000001 1000010 = 65 66 = AB

__Octal:__ 101 = 65 = A | 101 102 = 65 66 = AB

__Decimal:__ 65 = A | 65 66 = AB

__Hexadecimal:__ 41 = 65 = A | 41 42 = 65 66 = AB

__OBS:__ Mensagens de erros: caso você digite um digito inválido para a base numérica (EX: digitar o número: 1101(2)1 para binário, (8)212 para octal e A45(G) para hexadecimal aparecerá uma mensagem de erro. Caso você digite um valor muito elevado, isso também pode levar a ocorrência de um erro.

## Recomendações

Caso não tenha muito conhecimento sobre as bases numéricas e deseja conhecer mais, existe um [mini curso do canal Curso Em Vídeo](https://www.youtube.com/watch?v=J5q7s7l2EuI&list=PLHz_AreHm4dlmeSpWzJGWOmFnVF5k_IYi) que é muito bom para aprender esse conteúdo. Caso não saiba oque é o unicode, [clique aqui](https://pt.wikipedia.org/wiki/Unicode). Caso queira ver como foi implementado o código em Python, [clique aqui](https://github.com/GregorioFornetti/Cripythongrafia/blob/master/Cifras/bases_numericas.py)