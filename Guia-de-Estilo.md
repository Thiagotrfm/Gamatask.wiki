# Guia de Estilo

## 1. Introdução

### 1.1 Objetivo do Guia de Estilo

Este documento tem como o objetivo especificar informações de design da interface do sistema Gamatask, estabelecendo padrões de interação e interface que serão utilizados durante os processos de desenvolvimento e manutenção do sistema.

### 1.2 Organização e conteúdo do Guia de Estilo

O documento está disposto em quatro principais seções, sendo elas:
* Introdução: Visão geral sobre o guia de estilo;
* Resultados da análise: Apresentação das principais informações adquiridas durante o processo de análise de requisitos no processo de engenharia de usabilidade;
* Elementos de interface: Apresentação dos padrões e estilos de layout que serão utilizados no sistema;
* Elementos de interação: Apresentação dos padrões de como o usuário poderá interagir com o sistema.

### 1.3 Público Alvo do Guia de Estilo

O público-alvo do guia são pessoas que estão envolvidas diretamente com o desenvolvimento do sistema, principalmente com os requisitos relacionados à interface de usuário. 

O guia poderá também auxiliar na validação dos requisitos de interface e servir de auxílio para quaisquer outras pessoas envolvidas de alguma forma com o desenvolvimento da interface. 

### 1.4 Como utilizar o Guia de Estilo

O guia de estilo do sistema Gamatask serve de orientação para criação e modificações das interfaces de usuário presentes no sistema. Logo, esses processos devem seguir as referências de design apresentadas neste documento.

### 1.5 Como manter o Guia de Estilo

O processo de engenharia de usabilidade é melhor aproveitado caso seja aplicado em um ciclo de desenvolvimento interativo. Por este motivo, é possível que os requisitos sejam alterados e os padrões presentes neste documento necessitem de alterações.

Nestes casos, o guia será atualizado juntamente com o sistema, para que os padrões continuem sendo obedecidos.

## 2. Resultados da Análise

### 2.1 Descrição do ambiente do usuário

Como definido nas etapas anteriores do processo de engenharia de usabilidade (Mayhew), o sistema Gamatask é um software baseado na plataforma Progressive Web Apps, para sistemas desktop e mobile que possuam suporte a um navegador web com a base do Chromium 42 ou superior.

Devido às necessidades do usuário, será utilizado o framework CSS Milligram para o desenvolvimento das interfaces do sistema. A escolha deste é devido principalmente por sua leveza no carregamento da página web, já que o ambiente em que o usuário está inserido possui uma péssima conexão com a internet.

Como citado no livro Cost-Justifying Usability, a definição de um guia de estilo para sistemas web pode ser um pouco mais complicado, pois não existe uma boa variedade de padrões de interface de usuário web que são comumente aceitos e também pelo fato de que a plataforma (Navegador e outros softwares de reuso) pode muitas vezes restringir os elementos de design do sistema. Por esse motivo, os principais elementos de design do sistema Gamatask serão baseados nos já fornecidos pelo framework CSS Milligram.

## 3. Elementos de interface

### 3.1 Disposição Espacial e Grid

#### Mobile

Ao abrir a aplicação web em seu smartphone, o usuário terá acesso à barra de navegação superior, onde se encontrarão o acesso ao menu lateral. O conteúdo se encontrará abaixo dessa barra, através de todo o corpo da página. A barra superior irá desaparecer caso o usuário desça a página (deslizando para cima), voltando a aparecer quando ele deslizar para baixo. Este modelo será utilizado em todas as páginas da aplicação.

![](https://imgur.com/4NIyo5m.jpg)

Ao abrir o menu lateral, o usuário terá links de acesso às páginas da aplicação. Podem conter, também, algumas informações extras, como a logo da aplicação, ainda a ser definido.

![](https://imgur.com/OQr7tPG.jpg)

#### Desktop

A aplicação web contará com uma página inicial de login que exibirá informações úteis ao usuário.

![](https://imgur.com/1EkNDqI.jpg)

Após realizar o login, teremos uma página com um menu lateral à esquerda para uma fácil navegação do usuário na aplicação. Enquanto no lado direito da tela encontrara-se-á o conteúdo da página atual, com elementos visuais.

![](https://imgur.com/y7gXYfV.jpg)

Ao clicar em "Adicionar nova tarefa" uma janela é aberta para que os dados da tarefa sejam inseridos.

![](https://imgur.com/b9HemLs.jpg)

### 3.2 Tipografia

Foram definidas duas famílias de fontes para a utilização no sistema Gamatask: Roboto e Open Sans.

A principal fonte no sistema é da família Roboto, e suas variações indicam qual melhor tipo de informação aquele texto representa. A fonte já está inclusa no framework CSS Milligram, que será utilizado. Umas das vantagens de utilizar a tipografia do framework é que o tamanho das fontes utiliza a nova unidade de medida do CSS3 “rem”, que se adapta de acordo com o tamanho os itens em que está inserida, como se fosse porcentagens.

A Open Sans é usada exclusivamente para _input_ de dados pelo usuário. Por exemplo, em campos onde o usuário pode digitar informações, a fonte que é mostrada no campo é a Open Sans (Regular).

#### Roboto - CSS Milligram
![](https://imgur.com/w5EGGoM.jpg)

Usos:
* **Botões:** Regular
* **Indicação de localização:** Italic
    * **Nível de localização anterior:** Use opacidade 50%
* **Apresentação de informações:** Light Italic
*** Descrição de tarefas/provas/trabalhos:** Medium
* **Descrição de barras da gamificação:** Regular
* **Descrição dos campos de input:** Medium

#### Open Sans
![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Open_Sans_sample.svg/396px-Open_Sans_sample.svg.png)

Fonte: [Wikipedia](https://en.wikipedia.org/wiki/File:Open_Sans_sample.svg)

Usos:
* **Entrada de dados:** Regular

### 3.3 Símbolos

Os símbolos e ícones que serão utilizados no sistema serão fornecidos pelo [Font Awesome](https://fontawesome.com/), uma plataforma gratuita e simples de símbolos que podem ser facilmente adicionados ao sistema. Os ícones fornecidos não irão sofrer alterações.

Agradecemos aos envolvidos pelo desenvolvimento desses ícones. 
Acesse a licença de uso: https://fontawesome.com/license

![](https://imgur.com/IGVfD4H.jpg)

### 3.4 Paleta de Cores

A paleta de cores que será utilizada nas interfaces do sistema foi obtida por diversas testes de combinações de cores por meio da ferramenta web coolors.co.

![](https://coolors.co/export/png/292f36-3e92cc-b5d6b2-fffacc-fefcfd)

As cores foram definidas por meio de seus respectivos códigos hexadecimais, HSL (Hue, Saturation, Lightness) e RGB (Red, Green, Blue), o que facilita durante o processo de desenvolvimento das interfaces.

* Hexadecimais:
   * Preto: 292f36
   * Azul: 3e92cc
   * Verde: b5d6b2
   * Amarelo: fffacc
   * Branco: fefcfd

* Códigos HSL:
   * Preto: hsla(212%, 14%, 19%, 1)
   * Azul: hsla(205%, 58%, 52%, 1)
   * Verde: hsla(115%, 31%, 77%, 1)
   * Amarelo: hsla(54%, 100%, 90%, 1)
   * Branco: hsla(330%, 50%, 99%, 1)

* Códigos RGB:
   * Preto: rgba(41, 47, 54, 1)
   * Azul: rgba(62, 146, 204, 1)
   * Verde: rgba(181, 214, 178, 1)
   * Amarelo: rgba(255, 250, 204, 1)
   * Branco: rgba(254, 252, 253, 1)

### 3.5 Animações

As animações do sistema serão fornecidas pela tecnologia CSS3 e suas capacidades de animação. 

As animações devem ser simples e utilizadas apenas para indicar feedback para o usuário. Por exemplo, caso o usuário deseja visualizar o menu do sistema, este menu deverá se tornar visível por meio de uma animação. O mesmo vale para:
* Selecionar elementos da interface: Por exemplo, apertar um botão.
* Apresentar elementos de feedback para o usuário: Por exemplo, apresentar uma janela de erro ao usuário.

As animações CSS3 devem utilizar a função de tempo “ease” em todas as animações. Essa função de tempo faz com que as animações comecem devagar, acelerem e, por fim, terminem devagar. Por meio da utilização dessa função, alguns dos doze princípios da animação podem ser adaptados para gerar uma interface mais agradável.

## 4. Elementos de Interação

### 4.1 Estilos de interação

A interação com o usuário será dada de forma mais jovial, buscando usar um linguajar utilizado em redes sociais, na internet. A aplicação estará disponível apenas na língua portuguesa. Serão bastante explorados os aspectos mais visuais, como gráficos, tabelas, ícones e outros elementos que facilitem a comunicação e entendimento dos usuários. Nossa aplicação preza pela fluidez da navegação do usuário, tentando sempre prever as suas próximas ações.

### 4.2 Aceleradores

Até o momento, o sistema não está utilizando aceleradores por meio de entradas do teclado. 
Estão definidos os atalhos na interface para:
* Tela principal
* Tela de informações da gamificação
* Adicionar tarefa
