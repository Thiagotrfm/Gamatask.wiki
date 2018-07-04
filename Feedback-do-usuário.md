# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Introdução](#intro)
3. [Objetivos](#objetivos)
4. [Referências](#ref)

<a name="intro"></a><a name="2."></a>
# Introdução
Está é a etapa final do ciclo de vida de Engenharia de Usabilidade proposto por Mayhew, posterior ao desenvolvimento do sistema e esse ser disponibilizado em produção, ou seja, já está sendo utilizado por um usuário final. Assim, após a instalação do produto e ele estar em produção por algum tempo, é coletado feedback para auxiliar no design de aprimoramento¹.

Em casos de aplicações web, é possível solicitar feedback diretamente pela aplicação¹. Isso pode ser feito de várias formas, desde fornecer um link de feedback, enviar um e-mail solicitando feedback ao usuário e até o uso de mensagens pop-up. Algumas das técnicas mais adequadas aos sistemas web são questionários e estudos de uso.

Talvez seja necessário incentivar o usuário a que eles reservem um tempo para fornecer o feedback, especialmente caso o formulário de feedback seja mais complexo e estruturado¹. Algumas formas de incentivo incluem descontos, produtos e serviços.  

<a name="objetivos"></a><a name="3."></a>
# Objetivos
A etapa de Feedback do Usuário serve para obter algumas informações importantes a respeito do software que está em produção, como fornecer dados de manutenção e melhorias, dados para releases futuras, dados para o design e desenvolvimento de produtos relacionados com os mesmos conjuntos de usuários e dados que servem como lições de usabilidade que podem ser aplicados futuramente².

O foco da avaliação, novamente, baseia-se principalmente na avaliação de facilidade de aprendizado, além de diversos outros pontos descritos no documento [Objetivos de Usabilidade](https://github.com/Thiagotrfm/Gamatask/wiki/Defini%C3%A7%C3%A3o-dos-Objetivos-de-Usabilidade).

Pode-se dizer que essa avaliação se assemelha às outras etapas passadas de avaliação do produto.

<a name="escopo"></a><a name="4."></a>
# Escopo

Devido ao prazo limitado para o desenvolvimento do projeto, o escopo de avaliação foi definido apenas nas funcionalidades de CRUD disponíveis para "Provas", já que essas atividades conseguem explorar uma grande quantidade dos Padrões de Design definidos para o projeto.

<a name="planejamento"></a><a name="5."></a>
# Planejamento

Com base nas recomendações citadas por Mayhew², a etapa de Feedback do Usuário será conduzida de forma a atender um planejamento definido neste documento.

## Usuários

Como o principal foco é facilidade de aprendizado, é necessário que os usuários escolhidos não tenham nenhum contato prévio com o uso do sistema Gamatask, seja via protótipos anteriores ou sistemas implementados.

A amostra de usuários será retirada de estudantes da Universidade de Brasília - Campus Gama, que atendam os requisitos descritos pelo documento de [Perfis de Usuário](https://github.com/Thiagotrfm/Gamatask/wiki/Perfis-de-usu%C3%A1rio)

## Preparação

Serão utilizadas duas formas de teste de usabilidade, por recomendação para caso de sistemas Web.

* **Questionários:**
  * Será desenvolvido um questionário com questões específicas sobre a facilidade de aprendizado e o quão fácil foi realizar uma das tarefas inclusas na atividade de "provas".
  * As perguntas utilizarão uma escala quantitativa de 1 a 5.
* **Estudos de uso:**
  * Os usuários que estão utilizando o sistema em produção serão observados por um período, a fim de obter informações de como o produto está realmente sendo utilizado, como suas funcionalidades e questões de usabilidade.
  * Após a coleta de algumas das informações sobre o uso do sistema, os usuários observados serão entrevistados para melhor entendimento das situações que aconteceram.

## Execução

* **Questionários:**
  * O formulário será disponibilizado em uma nova versão do sistema Gamatask, onde após o usuário realizar uma tarefa que está inclusa na análise de feedback do usuário o sistema irá solicitar feedback ao usuário.
  * Para novos usuários do sistema, um formulário completo será fornecido para que estes possam executar as tarefas planejadas e então responder ao questionário.
* **Estudos de uso:**
  * Será solicitado a um usuário do sistema a possibilidade de observação da interação deste com o sistema Gamatask.
  * Os dados sobre o uso do sistema serão coletados e possíveis questões levantadas pelo observador serão informadas ao usuário para que possam ser respondidas.

## Documentação e Análise de Resultados

Com todos os dados de feedback em mãos, será feito um relatório apresentando os dados obtidos, além de possíveis melhorias que podem ser feitas no sistema.

<a name="ref"></a><a name="6."></a>
# Referências

¹ BIAS, R. G.; MAYHEW, D. J. (EDS.). **Cost-justifying usability: an update for an Internet age**. 2nd ed ed. Amsterdam; Boston: Morgan Kaufman, 2005.  

² MAYHEW, D. J. **The Usability Engineering Lifecycle: A Practitioner’s Handbook for User Interface Design**. 1st. ed. San Francisco, CA, USA: Morgan Kaufmann Publishers Inc., 1999.