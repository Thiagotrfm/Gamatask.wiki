# Visão Geral de Projeto  
  
**Descrição:** Trata-se de um sistema de organização pessoal com foco em gamificação. O usuário será capaz de criar e editar tarefas. A execução de tais tarefas será fundamental para a evolução de um personagem. Esta evolução se fará necessária para a conclusão de diversos desafios apresentados no contexto de um jogo, como inimigos a serem derrotados. Com esta proposta, espera-se fornecer ao usuário uma ferramenta que o auxilie em alcançar seus objetivos de organização de forma lúdica.  
  
**Visão Geral:**  
* Listas de tarefas do usuário (CRUD)  
* Personagem e batalha diária  
* Loja de upgrades para o personagem  
* Possibilidade: Integração com a API do Google Drive para salvar estado  
  
## 1. Introdução  
  
### 1.1. Objetivo  
  
O objetivo deste documento é definir o escopo, e principais funcionalidades do sistema Gamatask. Seu foco é apresentar o contexto que levou à idealização do sistema e sua justificativa, bem como uma breve descrição do público ao qual o projeto está dirigido.  
  
### 1.2. Escopo  
  
Este documento de visão se refere ao sistema Gamatask, que será desenvolvido como uma plataforma web. O objetivo do projeto Gamatask é fornecer a seus usuários uma forma prática e lúdica de atingir metas de organização do cotidiano. A partir deste sistema, o público será capaz de registrar suas tarefas - sejam elas diárias ou únicas -, e acompanhar sua execução de forma simples e conveniente.  
  
### 1.3. Descrição  
  
O Sistema Gamatask é um projeto web cujo foco é auxiliar seus usuários a alcançarem suas metas de organização de tarefas. Ele foi idealizado com o público estudantil (mais especificamente, alunos da UnB/FGA) - que deve realizar um grande volume de atividades de estudo cotidianamente - como alvo central, podendo também ser utilizado por outros públicos para fins diversos (e.g. organização de rotina, desenvolvimento de hábitos saudáveis, etc.).  
  
Por meio do Gamatask, o usuário será capaz de registrar tarefas a serem realizadas e registrar sua execução. Tais tarefas podem ser de realização única ou cotidiana, podendo se repetir de acordo com o desejo do usuário. Ao realizar as tarefas registradas, o usuário irá receber recompensas baseadas no tipo e no nível de dificuldade da tarefa (características que podem ser editadas pelo próprio usuário).  
  
Uma das características fundamentais do Gamatask é a presença de gamificação. Através das recompensas adquiridas por meio da execução de suas tarefas, o usuário irá evoluir um personagem customizado que o representará dentro de um contexto de RPG. Um dos principais benefícios da gamificação são o maior engajamento do usuário com o sistema. Maiores informações sobre a parte de gamificação do projeto se encontram no documento de gamificação.  
  
## 2. Posicionamento  
  
### 2.1. Oportunidade de Negócio  
  
A vida urbana se encontra em um estado de constante aceleração. Faculdade, trabalho, trânsito, alimentação, exercícios, entretenimento, a lista de necessidades da pessoa moderna é vasta, variada e dinâmica, enquanto o tempo disponível se mantém o mesmo - 24 horas em um dia. No meio do caos da vida cotidiana, é comum que alguma coisa passe despercebida - um relatório não escrito, um livro não lido, ou um exercício não realizado.  
  
A necessidade por organização dentro de uma janela de tempo limitada é crescente. O sistema Gamatask foi idealizado como uma forma de suprir tal necessidade, fornecendo uma ferramenta engajante e intuitiva capaz de registrar e lembrar o usuário de todas as tarefas a serem executadas.  
  
### 2.2. Definição do Problema  
   
||| 
| :---: | :---: |  
| **O problema de** | pessoas terem dificuldade em organizar seus afazeres diários em meio a uma vida cotidiana caótica |    
| **afeta** | estudantes, trabalhadores e o público em geral |  
| **cujo impacto é** | dificuldade em alcançar objetivos de vida tais como evolução acadêmica, sucesso no ambiente de trabalho, objetivos de saúde, etc. |  
| **uma solução eficiente seria** | um sistema web de uso simples, intuitivo e lúdico que oferece uma forma de controlar tarefas e afazeres. Ao utilizar uma ferramenta de organização, o público seria capaz de se manter focado em seus objetivos, assim como desenvolver uma rotina eficiente e contínua para alcançá-los. |  
  
## 3. Stakeholders  
  
Para fins tanto de gerenciamento quanto de desenvolvimento, serão analisados a seguir todos os stakeholders identificados do projeto.  
  
### 3.1. Demografía de Mercado  
  
O sistema Gamatask tem como público alvo a população de estudantes que necessitam de uma forma otimizada de organização para seus estudos. Mais especificamente, o sistema será desenvolvido com o conjunto de estudantes da UnB/FGA como usuários principais.  
  
De um modo geral, essa população possui um cotidiano agitado e atarefado, não possuindo muito tempo para organizar suas tarefa e frequentemente encontrando dificuldade em gerenciar seu tempo. Este projeto visa auxiliar nestas atividades, de forma que o usuário possa manter seu foco e esforços na realização das atividades que lhe são mais cruciais de forma organizada.  
  
### 3.2. Resumo dos Stakeholders  
  
| Nome   | Descrição   | Responsabilidades   |  
| :----: | :---------: | :-----------------: |  
| Equipe de Desenvolvimento | Equipe composta por alunos de Tópicos Especiais em Engenharia de Software na UnB/FGA | Definir e planejar o desenvolvimento do sistema, identificar requisitos, gerenciar e realizar o desenvolvimento do sistema |  
| Professor | Professor ministrante da disciplina de Tópicos Especiais em Engenharia de Software na UnB/FGA | Acompanhar a execução do projeto, orientar a equipe de desenvolvimento e avaliar o desenvolvimento do projeto |  
| Usuários | Estudantes universitários da UnB/FGA interessados em utilizar uma ferramenta de organização para alcançar seus objetivos pessoais de estudo | Utilizar o sistema para atingir seus objetivos de organização para estudos e atividades relacionadas à universidade |  
  
### 3.3. Ambiente dos Usuários  
  
Os usuários são estudantes universitários que possuem um cotidiano movido pelas atividades referentes a seus cursos, entre elas estudar as diferentes matérias, executar projetos, realizar pesquisas, etc.  
  
Em meio a essa quantidade de tarefas, organizar tempo e objetivos pode se tornar um desafio. A utilização de um sistema que requer uma alta curva de aprendizado se torna algo proibitivo nessas condições. Aos usuários deve ser oferecido um sistema simples e de fácil compreensão, que se encaixe com facilidade nas atividades cotidianas dos mesmos.  
  
### 3.4. Perfil dos Envolvidos  
  
#### 3.4.1.Equipe de Desenvolvimento  
  
| Ítem   | Descrição |  
| :----: | :-------: |
| **Representantes** | Leonardo Sagmeister de Melo; <br> Matheus de Oliveira Silva; <br> Thiago Rafael Felix Moreira. |  
| **Descrição** | Os alunos da disciplina de Tópicos Especiais em Engenharia de Software irão gerenciar e desenvolver o sistema |  
| **Tipo** | Desenvolvedores e estudantes de Tópicos Especiais em Engenharia de Software |  
| **Responsabilidades** | Planejar, gerenciar e desenvolver o sistema | . 
| **Critérios de Sucesso** | Entrega de um produto de software bem planejado e documentado, que satisfaça a todos os critérios e requisitos estabelecidos. |  
| **Envolvimento** | Alto |  
  
#### 3.4.2. Professor  
  
| Ítem  | Descrição |  
| :---: | :-------: |  
| **Representantes** | André Barros de Sales |  
| **Descrição** | Professor da disciplina de Tópicos Especiais em Engenharia de Software da UnB/FGA |  
| **Tipo** | Professor |  
| **Responsabilidades** | Orientar os alunos durante a execução do projeto e avaliar as entregas do mesmo |  
| **Envolvimento** | Médio |  
  
### 3.5. Perfil dos Usuários  
  
| Ítem  | Descrição |  
| :---: | :-------: |  
| **Representantes** | Estudantes universitários da UnB/FGA interessados em uma forma de otimizar sua organização diária |  
| **Descrição** | Estudantes universitários que busquem maior organização em seu cotidiano e possuam uma forma de acessar uma plataforma web via navegador |  
| **Tipo** | Usuário |  
| **Responsabilidades** | Utilizar o sistema |  
| **Critérios de Sucesso** | Utilizar o sistema com satisfação |  
  
### 3.6. Principais Necessidades do Usuário  
  
| Necessidade | Prioridade | Preocupação | Solução Atual | Solução Proposta |  
| :---------: | :--------: | :---------: | :-----------: | :--------------: |  
| Gerenciamento de Atividades | Alta | Proporcionar uma forma eficaz de organizar e gerenciar atividades | Anotações físicas, planilhas, e aplicativos mobile | Sistema web responsivo que proporcione uma forma simples e eficaz de registrar e gerenciar atividades |  
| Interação Humano-Computador | Alta | Tornar a aplicação intuitiva e de fácil utilização por novos usuários, de forma a se integrar facilmente ao cotidiano dos mesmos | Aplicativos com interfaces confusas, poluídas e de utilização não intuitiva | Sistema web responsivo que busque atingir uma lista de objetivos de usabilidade pré definidos |  
| Gamificação | Média | Aumentar o engajamento dos usuários com o sistema | Aplicativos com princípios básicos de gamificação | Sistema web responsivo que busque atingir objetivos de gamificação utilizando diferentes estratégias |  
  
## 4. Sistemas Atuais  
  
O Habitica é um aplicativo para smartphones com uma proposta semelhante de TO-DO Lists gamificados. Ele cria um personagem customizável para o usuário, e possibilita ao mesmo criar e editar tarefas, atividades e hábitos, assim como registrar sua execução. A partir de um estudo deste aplicativo e outros existentes, serão desenvolvidos requisitos e metas de usabilidade para o sistema Gamatask.  
  
## 5. Visão Geral do Produto  
  
### 5.1. Perspectiva do Produto  
  
Tendo como objetivo fornecer aos estudantes interessados uma forma simples e eficiente de organizar suas diversas atividades e tarefas, o sistema Gamatask será um sistema web responsivo, que pode ser acessado tanto por navegadores em tablets e smartphones, quanto por navegadores em notebooks ou outros computadores.  
  
O sistema irá permitir que o usuário registre novas tarefas e determine se elas são de realização diária ou única; se possuem uma data limite; seu nível de dificuldade; seu nível de importância; entre outras configurações.  
  
### 5.2. Funcionalidades do Produto  
  
#### 5.2.1. Registrar Atividade  
  
O sistema irá permitir ao usuário a realização de registro de novas atividades. A partir da seção de registro de atividades, o usuário será capaz de definir o nome da atividade, seu tipo (i.e. realização única, realização contínua ou diária), seu nível de importância, seu nível de dificuldade, sua data limite, caso possua, e determinar uma lista de subtarefas, caso seja necessário. Desta forma, o usuário poderá manter o controle de quais atividades que deve executar.  
  
#### 5.2.2. Editar Atividade  
  
Após uma atividade ter sido efetivamente registrada no sistema, será possível editar suas informações a qualquer momento, por meio de uma página de edição. Todos os dados definidos quando a atividade tiver sido registrada podem ser alterados. A atividade pode também ser deletada. Desta forma, caso haja alguma mudança nas atividades já registradas, elas podem ser refletidas na aplicação.  
  
#### 5.2.3. Registrar Atividade  
  
O usuário será capaz de registrar a execução de uma dada atividade. Desta forma, será possível acompanhar quais atividades o usuário já executou, quais faltam ser executadas, quais estão atrasadas, e o progresso de atividades que possuam subtarefas. Isto possibilitará também a criação de relatórios a serem apresentados ao usuário.  
  
#### 5.2.4. Configurar Sistema  
  
O usuário será capaz de realizar certas configurações do sistema, tais como a aparência do mesmo. Desta forma, o usuário terá maior controle sobre a utilização do aplicativo, podendo utilizá-lo da forma que achar mais conveniente.  
  
#### 5.2.5. Visualizar Dados de Gamificação  
  
O sistema será desenvolvido com objetivos e técnicas de gamificação. Para o usuário, isso será apresentado como a evolução de uma personagem que o representará em um mundo fictício. Os dados referentes à evolução desta personagem, que estarão diretamente ligados ao progresso do usuário em suas atividades, poderão ser observados em uma área específica.  
  
## 6. Restrições  
  
* O sistema irá possuir suporte apenas para a língua portuguesa (Brasil);  
* O sistema será desenvolvido para uso em território nacional brasileiro;  
* O sistema irá exigir conexão com a internet;  
* O sistema poderá ser utilizado em ambientes que possuam conexão limitada com a internet.  
  
## 7. Alcance de Qualidade  
  
A seguir são apresentados os principais alcances de qualidade do sistema, que não são apresentados na seção de características do produto.  
  
### 7.1. Disponibilidade  
  
O sistema deve estar disponível para uso, contanto que haja conexão com a internet e seja utilizado um navegador instalado em um aparelho que atenda aos requisitos básicos (sistemas operacionais: iOS 10.0 ou superior; Android 4.4 ou superior; Windows 7 ou superior; Yosemite OS 10.0 ou superior; Base Debian 8 ou superior).  
  
### 7.2. Usabilidade  
  
O sistema deve ser de utilização fácil e intuitiva. Ele não deve exigir um alto nível de aprendizagem por parte do usuário e deve se integrar facilmente ao cotidiano do mesmo.  
  
### 7.3. Disponibilidade  
  
O sistema deve ser capaz de completar as operações CRUD das tarefas em no máximo 500 ms.  
