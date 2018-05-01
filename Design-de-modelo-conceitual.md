# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Introdução](#intro)
3. [Definição do tipo do modelo conceitual](#tipo)
4. [Definição de produtos ou processos](#itens)
5. [Design de regras de apresentação para produtos ou processos](#regras-ap)
6. [Design de regras para janelas](#regras-j)
7. [Identificar telas principais](#telas)
8. [Definir e projetar principais caminhos de navegação](#caminhos)
9. [Documentação gerada](#documentação)
10. [Referências](#ref)

<a name="intro"></a><a name="2."></a>
# Introdução

Com base em todas as informações obtidas até o momento, principalmente na etapa de reengenharia do trabalho e requisitos do sistema, essa etapa dá início ao design de interfaces do sistema. Mayhew (1999) considera mais eficiente fazer a divisão do design do sistema em três etapas na fase de design do sistema. A documentada aqui é a primeira delas.

De acordo com Jeff Johnson (2013) Um modelo conceitual de um sistema é um modelo sobre o sistema que os designers querem que os usuários entendam. O modelo é criado na expectativa de que o modelo mental que os usuários criam sobre o sistema seja semelhante ao que foi projetado pelos designers.

Um modelo conceitual descreve abstratamente, em termos de tarefas, o que os usuários podem fazer com o sistema e que conceitos eles precisam conhecer¹. O foco são objetos e tarefas do usuário e não teclas do teclado, ações do mouse ou itens gráficos da interface.

Neste documento, está definido o modelo conceitual que foi projetado para o sistema. O foco da etapa é definir, em alto-nível, uma série de questões que devem ser resolvidas nas interfaces, como regras de design e caminhos de navegação. Definindo com cuidado e planejamento o modelo conceitual, criar uma interface de usuário com base nele resulta em uma aplicação mais limpa, simples e de fácil entendimento¹.

<a name="tipo"></a><a name="3."></a>
# Definição do tipo do modelo conceitual

De acordo com a definição descrita por Mayhew (1999), o melhor tipo de modelo conceitual que se encaixa com o sistema Gamatask é um modelo conceitual “orientado a processo”. 

Esse tipo de modelo melhor descreve sistemas onde não existe claramente um produto final de trabalho, como um documento gerado por um editor de texto. Aplicações que trabalham com suporte ao usuário e gerência de produtos ou processos são tipos de aplicações que se encaixam na categoria de “orientado a processo”.

Não existem padrões reconhecidos na indústria para modelos conceituais orientados a processo, logo, este será um híbrido do passo-a-passo descrito por Mayhew (1999)² com conceitos propostos por Jeff Johnson¹.

<a name="itens"></a><a name="4."></a>
# Definição de produtos ou processos

Como descrito por Mayhew, o modelo orientado a processos é definido pelos processos e subprocessos, com suas suas hierarquias, descritos na parte de reengenharia do trabalho. 

Essa etapa do processo de desenvolvimento do modelo conceitual é a análise de objeto/operação descrita por Johnson, onde são enumerados tipos de objetos visíveis para o usuário, seus atributos e as operações que podem ser feitas com cada um desses tipos de objetos. Esses objetos ainda podem ser organizados em um tipo de hierarquia. A ideia é que o modelo seja estruturado para que os usuários aprendam apenas alguns comandos genéricos que podem ser aplicados para os mesmos tipos de objetos semelhantes.

|Objetos|Atributos|Operações|
|---|---|---|
|Trabalho|Descrição; Matéria; Data e horário; Lista de atividades.|Criar; Editar; Remover; Visualizar.|
|Prova|Descrição; Matéria; Data e horário; Lista de conteúdos.|Criar; Editar; Remover; Visualizar.|
|Tarefa|Descrição; Data e horário; Matéria; Status.|Criar; Editar; Remover; Visualizar|
|Matéria|Descrição; Semestre.|Criar; Editar; Remover.|
|Atividade|Descrição; Data e horário; Prioridade; Status.|Criar; Editar; Remover.|
|Conteúdo|Descrição; Prioridade; Duração recomendada; Status.|Criar; Editar; Remover.|
|Itens da gamificação|Descrição; Preço; Bônus de status.|Comprar; Equipar.|

<a name="regras-ap"></a><a name="5."></a>
# Design de regras de apresentação para produtos ou processos

Essa etapa do processo de design de modelo conceitual, de acordo com Mayhew (1999), é baseada na hierarquia de processos gerada na etapa de Reengenharia do trabalho, já que o sistema é orientado a processos.

Assim, deve-se utilizar-se dessa hierarquia e definir regras de como cada nível da hierarquia será representada visualmente no sistema. Por exemplo, o uso de abas pode ser considerado como para representar processos de primeiro nível hierárquico, subsequentemente, o uso de um tipo de menu dentro das abas para processos de segundo nível.

A ideia é que todos os objetos e processos em um determinado nível hierárquico sejam sempre representados de forma similar e preferencialmente, da mesma maneira.

<a name="regras-j"></a><a name="6."></a>
# Design de regras para janelas

Nesta etapa do processo, com base nas regras de apresentação definidas anteriormente, devem ser definidas regras de comportamento para janelas do sistema, como visibilidade, ajuste de dimensões, o que será apresentado e possíveis ações. Mayhew (1999) tem como exemplo a estruturação de janelas do Windows 95, orientado a produto. Para casos orientados a processos, o conjunto de regras para as janelas também pode ser definido, mas será diferente das regras de um orientado a produto.

No caso do sistema Gamatask, o sistema pode ser considerado como um SPA (Single-page Application), onde o usuário interage apenas com uma “página” web e essa possui diversos estados que definem o que está sendo apresentado na tela. Esses “estados” seriam as diversas funcionalidades que o sistema apresenta ao usuário.

Todas as janelas do sistema são completamente fixas, não permitindo que o usuário modifique o tamanho ou posição dos itens apresentados. A variação de apresentações da tela ocorre quando o espaço de visualização é alterado, por exemplo, quando a janela do navegador web é redimensionada. O sistema é responsivo em relação a sua apresentação em diferentes tamanhos de tela, como em desktops e dispositivos mobile. 

<a name="telas"></a><a name="7."></a>
# Identificar telas principais

As principais telas ou “estados” do sistema são:
* Tela inicial
  * Descrição: Possui algumas tarefas, provas e trabalhos em uma lista, ordenados por ordem de data/prioridade, além de resumir as informações que são suporte à gamificação aplicada ao sistema.
* Matéria
  * Descrição: Lista completa de tarefas/provas/trabalhos referentes à matéria ordenados por data/prioridade.
* Criação de tarefas/provas/trabalhos
  * Descrição: Possui campos para que o usuário insira os dados necessários para a criação de um dos tipos de objeto editáveis.
* Visualização/Edição de tarefas/provas/trabalhos
  * Descrição: Possui a apresentação de todos os dados de um dos tipos de objetos editáveis e dá ao usuário a possibilidade de edição destes dados.
* Loja
  * Descrição: Possui uma lista de itens compráveis e equipáveis para dar suporte à gamificação aplicada ao sistema, além de informações básicas da gamificação como as “moedas”.

<a name="caminhos"></a><a name="8."></a>
# Definir e projetar principais caminhos de navegação

* Adicionar objeto

	O usuário poderá adicionar uma tarefa, prova, trabalho ou atividade a partir de um botão localizado na página inicial. Após clicar neste botão, será apresentada ao usuário uma página para a inserção dos dados necessários para aquela atividade que ele deseja inserir. Ao finalizar o preenchimento dos dados, o objeto é salvo através de um botão no fim da página.

* Visualizar objeto

	O usuário poderá visualizar uma tarefa, prova, trabalho ou atividade. Alguns destes itens estarão na página inicial em forma de lista. Ao ser clicado, a página daquele objeto é aberta, mostrando todas as suas informações.
        No fim da lista, na página inicial, terá um link para uma página com todos os objetos daquele tipo. Nesta segunda página os objetos estarão em forma de lista, sendo clicáveis para a visualização de seus dados.

* Pesquisar objeto

	A partir da sidebar, o usuário poderá pesquisar por uma tarefa, prova, trabalho ou atividade. A lista do resultado será mostrada logo abaixo da barra de pesquisa. Ao clicar em um dos resultados, uma página com os dados do objeto é aberta.

* Visitar loja

	A partir da sidebar, o usuário poderá clicar em um botão para ser redirecionado a uma loja, onde poderá visualizar seu conteúdo.


<a name="documentacao"></a><a name="9."></a>
# Documentação gerada

Ao fim do processo de design do modelo conceitual do projeto, tivemos a elaboração de três principais telas onde todos os processos serão executados. Foram desenvolvidos modelos conceituais para os nossos dois contextos: aplicação funcionando em um computador desktop e aplicação funcionando em um smartphone.

Nas telas abaixo temos vários tipos de elementos:
* Botão vermelho: Localização atual na aplicação
* Botão branco: Link que leva para outra página
* Botão preto: Retorna à última página visitada

## Desktop

![](https://i.imgur.com/4gNc6UW.png)

Imagem 1: Página inicial para exibição de conteúdo no contexto desktop

![](https://i.imgur.com/yac3UqE.png)

Imagem 2: Página para a inserção de um novo objeto no contexto desktop

![](https://i.imgur.com/ov770JR.png)

Imagem 3: Página para a apresentação da loja no contexto desktop

## Mobile

![](https://i.imgur.com/l3YqsyV.png)

Imagem 4: Página inicial para exibição de conteúdo no contexto mobile

![](https://i.imgur.com/kDnSNS9.png)

Imagem 5: Página para a inserção de um novo objeto no contexto mobile

![](https://i.imgur.com/geyOX1L.png)

Imagem 6: Página para a apresentação da loja no contexto mobile


<a name="ref"></a><a name="10."></a>
# Referências

¹ CONCEPTUAL MODELS IN A NUTSHELL. BOXESANDARROWS, Jeff Johnson. Disponível em: \< http://boxesandarrows.com/conceptual-models-in-a-nutshell/ >. Acesso em: 16 abr. 2018.
  
² MAYHEW, D. J. **The Usability Engineering Lifecycle: A Practitioner’s Handbook for User Interface Design**. 1st. ed. San Francisco, CA, USA: Morgan Kaufmann Publishers Inc., 1999. 

³ THE SINGLE PAGE INTERFACE MANIFESTO. ITSNAT. Disponível em: \< http://itsnat.sourceforge.net/php/spim/spi_manifesto_en.php >. Acesso em: 18 abr. 2018.

BIAS, R. G.; MAYHEW, D. J. (EDS.). **Cost-justifying usability: an update for an Internet age**. 2nd ed ed. Amsterdam ; Boston: Morgan Kaufman, 2005.  