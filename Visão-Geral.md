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
  
| Ítem   | Descrição   |  
| :----: | :---------: |
| Representantes | Leonardo Sagmeister de Melo; <br> Matheus de Oliveira Silva; <br> Thiago Rafael Felix Moreira. |
