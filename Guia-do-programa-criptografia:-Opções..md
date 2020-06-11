# Guia do programa criptografia: Opções.

![Anotação 2020-05-24 192236 - Copia (5)](https://user-images.githubusercontent.com/63006135/83539274-33a62980-a4cd-11ea-9927-ff2c0b2a1fe3.png)

__Observação:__ O programa teve algumas mudanças no layout, e o mais recente layout está mostrado logo acima. Algumas imagens disponíveis logo abaixo estão desatualizadas (imagens dos tópicos 1 a 4).

Nesse tópico, será explicado de forma mais completa cada opção do menu principal (imagem da tela principal mostrado logo acima).

No programa, existem 6 opções selecionáveis no menu principal, cada uma com uma função diferente que serão explicadas separadamente logo abaixo. As opções disponíveis no momento são:
1. [Criar mensagem criptografada.](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#1--criar-mensagem-criptografada
)
2. [Traduzir mensagem criptografada.](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#2--traduzir-mensagem-encriptada)
3. [Ajuda.](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#3--ajuda)
4. [Testes automatizados.](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#4--testes-automatizados)
5. [Força bruta: Cifra de César](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#5---for%C3%A7a-bruta-cifra-de-c%C3%A9sar)
6. [Finalizar programa.](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-do-programa-criptografia:-Op%C3%A7%C3%B5es.#6--finalizar-programa)

## 1- Criar mensagem criptografada.
Ao clicar na primeira opção da tela principal, você será redirecionado a uma nova aba parecida com essa:

![Anotação 2020-05-24 003714 - Copia](https://user-images.githubusercontent.com/63006135/82766938-a6424580-9df9-11ea-8992-3fa7e2e48551.png)

Na imagem acima cada componente da nova aba estão demarcados com um retângulo vermelho e um número de referência. Explicando cada componente dessa nova aba temos:

1- __Tipo de criptografia__: ao clicar na área demarcada pelo retângulo 1, será possível escolher qual criptografia encriptará sua mensagem. No momento, existem três cifras disponíveis: cifra de César, substituição simples e cifra de Vigenère(cada uma explicada em um outro tópico).

2- __Mensagem__: na área demarcada pelo retângulo 2 é possível digitar algum texto. Essa mensagem digitada será a mesma que irá ser encriptada pelo programa.

3- __Chave__: na área demarcada pelo retângulo 3 também é possível digitar um texto. A mensagem digitada nessa região será utilizada como chave da cifra selecionada, portanto, para saber quais chaves são validas para cada tipo de cifra visite o [guia rápido das cifras](https://github.com/GregorioFornetti/Programa-criptografia/wiki/Guia-r%C3%A1pido-das-cifras.)

4- __Mensagem encriptada__: após escrever uma mensagem e uma chave clique em "Encriptar" para criar sua mensagem criptografada (que será mostrada na região do retângulo 4). Caso alguma coisa esteja errada (chave ou mensagem invalidas), será mostrado uma das seguintes mensagens: "Chave Invalida !" ou "Mensagem Invalida !".

## 2- Traduzir mensagem encriptada.
Ao clicar na segunda opção da tela principal, você será redirecionado a uma nova janela parecida com essa:

![Anotação 2020-05-24 192547 - Copia](https://user-images.githubusercontent.com/63006135/82767602-2cad5600-9dff-11ea-9879-59d24d51a68c.png)

Na imagem acima, cada componente da nova aba estão demarcados com um retângulo vermelho e um número de referência, do mesmo jeito que foi mostrado no exemplo anterior. Explicando cada componente dessa nova aba temos:

1- __Tipo de criptografia__: ao clicar na área demarcada pelo retângulo 1, será possível escolher qual criptografia traduzirá sua mensagem.

2- __Mensagem__: na área demarcada pelo retângulo 2 é possível digitar algum texto encriptado. Essa mensagem digitada será a mesma que irá ser traduzida.

3- __Chave__: na área demarcada pelo retângulo 3 também é possível digitar um texto. A mensagem digitada nessa região será utilizada como chave da cifra selecionada. __OBS__: a mesma chave que foi utilizada para criar a mensagem encriptada deverá ser utilizada aqui, caso contrário ocorrerá uma tradução incorreta.

4- __Mensagem traduzida__: após escrever uma mensagem e uma chave, clique em "Traduzir" para receber sua mensagem traduzida (que será mostrada na região do retângulo 4). Caso alguma coisa esteja errada (chave ou mensagem invalidas), será mostrado uma das seguintes mensagens: "Chave Invalida !" ou "Mensagem Invalida !".

## 3- Ajuda.
Ao clicar na terceira opção da tela principal, uma nova janela será aberta, parecida com a imagem abaixo:

![Anotação 2020-05-24 192547a](https://user-images.githubusercontent.com/63006135/82767696-cffe6b00-9dff-11ea-8f38-37dc3fb5734f.png)

Da mesma forma que nos outros exemplos, na imagem estão demarcados cada componentes dessa nova aba. Explicando cada elemento demarcado temos:

1- __Menu de ajuda__: na região demarcada pelo retângulo 1, é possível ver uma breve explicação sobre cada opção da tela principal.

2- __Mais informações__: na região demarcada pelo 2° retângulo, há um link que leva o usuário até a wiki do programa (essa que você está lendo agora =P).

## 4- Testes automatizados.
Ao clicar na quarta opção da tela principal, você será enviado para outra janela, igual á imagem abaixo:

![Anotação 2020-05-24 192547b](https://user-images.githubusercontent.com/63006135/82767675-a34a5380-9dff-11ea-9d44-722f6ff40ae9.png)

No único retângulo demarcado na foto, temos:

1- __Testes__: ao clicar no botão "Testar", será realizado uma série de testes no programa para verificar se todas as cifras estão funcionando. Todos os testes serão mostrados na região do retângulo vermelho.

## 5 - Força bruta: Cifra de césar
Ao clicar nessa opção, você será redirecionado para essa aba (mostrada logo abaixo):

![Aba](https://user-images.githubusercontent.com/63006135/83543691-2d1ab080-a4d3-11ea-86d3-11c7cb0fa0be.png)

Nas áreas demarcadas, temos:

1-__Mensagem encriptada:__ Região que o usuário pode escrever uma mensagem. Ao clicar no botão testar com uma mensagem escrita, serão testadas todas as chaves possíveis da cifra de César. Caso a mensagem digitada pelo usuário seja encriptada por essa cifra, em algum dos testes sairá a mensagem traduzida.

2- __Output:__ Região que serão mostrados todos os testes realizados. __OBS:__ São 26 testes no total (cada um testando uma chave diferente).

## 6- Finalizar programa.
Como o nome já diz, ao clicar nessa opção (opção 6), o programa será fechado.
