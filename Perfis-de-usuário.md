# Perfis de usuário

## 1. Introdução

Após a definição da aplicação a ser desenvolvida, realizamos um _brainstorming_ para entender o comportamento dos nossos usuários e como isso seria introduzido ao sistema a ser desenvolvido. Nós analisamos as atividades que são desenvolvidas pelo público alvo da aplicação e predizemos algumas atividades que poderiam ser desenvolvidas por eles. Assim, podemos definir o perfil dos usuários principais que utilizarão o nosso _software_ e uma ideia do escopo a ser definido, tendo o resultado a seguir.

## 2. _Brainstorming_/Observação de usuários

### Estudantes
* Como um estudante comum de uma universidade, provavelmente ele deve ser bastante atarefado.
  * Ideia de design: Mostrar informações relevantes sem poluição visual.
* O usuário desempenha atividades que podem ser diárias e podem ser repetidas, como estudos.
  * Ideia de funcionalidades: Controle de atividades repetidas.
* Os usuários são mais “descontraídos” do que sérios e podem possuir personalidades específicas:
  * Ideia de funcionalidades: Possível personalização;
  * Ideia de design: Linguagem informal.
* Os usuários não possuem disciplina para aderir a um sistema de to-do com facilidade, pois esquecem ou não se sentem motivados a fazer.
  * Ideia de funcionalidades: Gamificação; lembretes;
  * Ideia de design: Utilizar elementos gráficos que chamem atenção do usuário;
* A frequência de uso de um sistema como esse é baixa, mas com os hábitos sendo melhorados, a frequência pode subir.
* A idade média (21) do usuários não é muito alta¹. Logo, se supõe que eles já tiveram algum contato com computadores e sabem desempenhar atividades básicas.
  * Ideia de design: O sistema não deve ser tão complexo e nem tão simples em relação à escolha dos elementos presentes na tela.
* Os usuários podem perder a paciência com facilidade dependendo dos problemas apresentados pelo sistema, buscando utilizar outros.

## 3. Personas

De acordo com o livro “The Essential Persona Lifecycle”, a utilização de personas pode ajudar-nos a direcionar nossas pesquisas sem obtenção dos dados desses usuários e, ainda assim, possuir as vantagens da criação de personas. Para a construção de personas utilizamos um processo baseado da dissertação “Engaging Personas and Narrative Scenarios”, de Lene Nielsen. Para a primeira parte, da concepção das personas, seguimos os cinco primeiros passos:

### 3.1 Encontrando os usuários

* Quem são os usuários: Estudantes universitários
* Quantos são: Mais de 8 milhões de possíveis usuários²
* O que eles vão fazer com o sistema: Organizar as atividades propostas pela universidade e atividades de estudo individual por meio do aplicativo.

### 3.2 Construindo uma hipótese

Quais são as diferenças entre os usuários:
* Existem usuários que possuem muitas tarefas e necessitam de organização;
* Existem usuários que possuem poucas tarefas e precisam visualizar elas de forma organizada;
* Existem usuários que falta motivação no dia a dia para a realização dessas tarefas

### 3.3 Verificações

Dados das personas:
* Gosta: Simplicidade; Organização; Facilidade de uso; Entretenimento
* Não gosta: Bagunça; Tarefas complexas

Dados para as situações:
* Área de trabalho: Possui acesso a um computador e a um smartphone na maior parte do tempo. Possui certa confiança na utilização desses equipamentos.
* Condições de trabalho: As condições de uso desses equipamentos podem variar. Por exemplo, ao utilizar um desses em casa, a conexão com a internet está disponível na maior parte do tempo, quase que integral. Porém, no ambiente de trabalho como a universidade, às vezes é difícil confiar na qualidade da internet oferecida. 

Dados para os cenários:
* Estratégias de trabalho e objetivos: A maior parte do tempo de trabalho é gasto estudando as matérias do semestre e realizando as atividades propostas por elas. Geralmente, existe um conjunto de informações pré-definidas que irão ocorrer durante o semestre, porém, ao mesmo tempo novas informações são geradas e planejadas. Logo, um dos objetivos principais é ter o controle da lista de itens que devem ser satisfeitos.

### 3.4 Encontrando padrões

* O grupamento inicial se mantém?
   * Grupo 1: Usuários com muitas tarefas e falta de motivação de organização
   * Grupo 2: Usuários com número razoável de tarefas e necessidade de organização
* Existem outros grupos para serem considerados? Existem outros grupos que podem ser formados com a combinação entre as diferenças entre os usuários descritas no passo 2.
* Todos são igualmente importantes? Os grupos iniciais possuem maior importância, pois representam as duas principais hipóteses, e que mais se beneficiariam com o uso do sistema.

### 3.5 Construindo personas
A partir do modelo disponibilizado pelo U.S. Department of Health & Human Services³, construímos as seguintes personas:

|Persona|Estudante de Engenharia de Software|
|---|---|
|Foto|![]()|
|Nome|Valentina Enzo| 
|Responsabilidade|Estudante do curso de engenharia de software|
|Dados Gerais|22 anos, solteira, mora com os pais e é estagiária na BadCode Inc. Está no 8º semestre|
|Objetivos e tarefas|Valentina está quase chegando à formatura e está matriculada em 5 disciplinas, além do estágio. Todas as disciplinas possuem projetos que precisam ser desenvolvidos durante o semestre e necessitam de  um acompanhamento constante. Para isso, ela realiza: Desenvolvimento de um software privado; Evolução e manutenção de um software livre; Análise de um processo de desenvolvimento de software; Planejamento e organização das atividades do estágio|
|Ambiente|Possui bastante familiaridade com computadores e desenvolvimento de sistemas para esses computadores. Geralmente possui acesso à internet em casa e na universidade. Fica na frente do computador por mais de 3 horas por dia|
|Frase principal|"Vocês estão atrasados!"|

|Persona|Estudante de Engenharia de Energia|
|---|---|
|Foto|![]()|
|Nome|Lucas Enzo|
|Responsabilidade|Estudante do curso de engenharia de energia|
|Dados Gerais|19 anos, namorando, mora com os pais e é monitor de Engenharia e Ambiente. Está no 3º semestre|
|Objetivos e tarefas|Lucas está na faculdade há pouco tempo, e ainda está se adaptando à mudança do ensino médio para a universidade. Está matriculado em 5 disciplinas, sendo seu objetivo principal é alcançar a melhor nota possível, mesmo que ele não se dedique tanto para isso. Por este motivo, ele sente necessidade de organizar seus estudos de forma eficaz: Estudos preparatórios para provas; Planejamento e execução de monitorias|
|Ambiente|Está bem familiarizado com equipamentos como computadores e consoles, já que passou boa parte do Ensino Médio jogando neles. Passa boa parte do dia na frente do computador realizando coisas e faculdade mas principalmente se entretendo com vídeos no VocêTubo|
|Frase principal|"Engenharia de software nem é engenharia!"|

## 4. Referências bibliográficas

¹ **Mulheres são maioria entre universitários, revela o Censo**. Ministério da Educação. Disponível  em: http://portal.mec.gov.br/ultimas-noticias/212-educacao-superior-1690610854/16227-mulheres-sao-maioria-entre-os-universitarios-revela-o-censo. Acesso em: 12/março/2018.

² **Ensino superior tem 8,05 milhões de alunos matriculados em 2016**. Governo do Brasil. Disponível em: http://www.brasil.gov.br/educacao/2017/08/ensino-superior-tem-8-05-milhoes-de-alunos-matriculados-em-2016. Acesso em: 12/março/18.

³ **Personas**.  U.S. Department of Health & Human Services. Disponível em: https://www.usability.gov/how-to-and-tools/methods/personas.html. Acesso em: 14/março/18.

⁴ **Engaging Personas and Narrative Scenarios**. Nielsen, Lene. 2004. 358f. Dissertação de PhD - Copenhagen Business School, Copenhagen, 2004.