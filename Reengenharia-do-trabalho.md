# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Introdução](#intro)
3. [Reengenharia](#reengenharia)
4. [Validação e refino](#check)
5. [Diagrama](#diagrama)
6. [Referências](#ref)

<a name="intro"></a><a name="2."></a>
# Introdução

De acordo com Mayhew², algumas vezes a atividade de reengenharia do trabalho será considerado mais como engenharia do que reengenharia, porque o sistema web irá várias vezes realizar o trabalho de forma diferente do que os usuários fariam. Por exemplo, o usuário que utilizava anotações no papel para verificar o tempo de estudo para cada atividade terá que executar atividades diferentes no sistema para realizar a mesma tarefa.

Outras vezes, o usuário não irão realizar um trabalho específico, mas sim algo muito similar, que pode ser foco para a atividade de análise contextual de tarefas². Então, é possível descobrir como uma atividade está sendo executada, quebrá-la em partes e utilizar as ideias presentes para fazer a reengenharia.

Essa fase possui como foco pegar os dados obtidos na fase de análise de requisitos e refinar as tarefas de forma que elas alcancem os objetivos de usabilidade propostos e que elas utilizem da melhor forma possível o poder a automação de processos.

Assim como descrito por Mayhew¹, a intenção não é fazer mímica dos processos já existentes na organização, nem forçar os usuários a aprender novas formas de realizar o seu trabalho. Deve ser criada uma aplicação e interface de usuário que busque equilibrar esses lados.

<a name="reengenharia"></a><a name="2."></a>
# Reengenharia
## Prova
### Adicionar prova:
* Sequência: Clicar no botão “Adicionar Prova” -> Seleciona a data e o horário da prova -> Preencher os campos necessários (Descrição, Matéria) -> Prova adicionada
* Observações sobre o sistema:
  * A maior parte dos dados deverá ser preenchida automaticamente pelo sistema, tirando a responsabilidade tediosa do usuário em preencher uma longa lista de tarefas.
  * Deverá ser evitado a poluição de cadastro de dados.

### Editar prova:
* Sequência: Acessar a lista de provas -> Selecionar prova -> Clicar no botão “Editar” -> Editar os campos necessários -> Ao sair do campo, as alterações são salvas
* Observações sobre o sistema:
  * Ao selecionar a prova, o sistema já deverá permitir que o usuário edite os dados da prova, evitando assim uma nova interface somente para a edição dos dados. O botão de “salvar” só deverá se tornar disponível caso o usuário tenha feito alguma alteração no sistema.

### Remover prova:
* Sequência 1: Acessar lista de provas -> Arrastar para a esquerda a prova desejada -> Prova removida
* Sequência 2: Acessar lista de provas -> Selecionar prova desejada -> Clicar no botão “Remover” -> Prova removida
* Observações sobre o sistema:
  * O sistema deverá indicar de alguma forma que a prova pode ser removida simplesmente arrastando ela. Essa funcionalidade permite que sejam economizadas telas e complexidade em troca de um pouco de aprendizagem.

## Trabalho
### Adicionar trabalho:
* Sequência: Clicar no botão “Adicionar trabalho” -> Seleciona o dia e o horário da entrega final -> Preenche os dados necessários (Descrição, Disciplina) -> Clica no botão “Salvar”
* Observações sobre o sistema:
  * Segue a mesma ideia de adicionar prova e os princípios de automação dos dados.
  * É uma boa ideia sugerir brevemente ao usuário uma edição mais profunda ao clicar em editar, já que a atividade será criada apenas com informações básicas.

### Editar trabalho:
* Sequência: Acessar lista de trabalhos -> Seleciona trabalho desejado -> Editar os campos desejados -> Ao sair do campo, as alterações são salvas
* Observações sobre o sistema:
  * Mesmos princípios do “editar prova”.

### Remover trabalho:
* Sequência 1: Acessar lista de trabalhos -> Arrastar para a esquerda o trabalho desejada -> Trabalho removido
* Sequência 2: Acessar lista de trabalhos-> Selecionar trabalho desejado -> Clicar no botão “Remover” -> Trabalho removido
* Observações sobre o sistema:
  * Mesmos princípios do “remover prova”.

## Tarefa
### Adicionar tarefa:
* Sequência: Clicar no botão “Adicionar trabalho” -> Seleciona o dia e o horário da entrega final -> Preenche os dados necessários (Descrição, Disciplina) -> Clica no botão “Salvar”
* Observações sobre o sistema:
  * Mesmos princípios da edição de trabalhos e provas

### Editar tarefa:
* Sequência: Acessar lista de tarefas -> Seleciona tarefa desejada -> Editar os campos desejados -> Ao sair do campo, as alterações são salvas automaticamente
* Observações sobre o sistema:
  * Mesmos princípios da edição de trabalhos e provas

### Remover tarefa:
* Sequência 1: Acessar lista de tarefas -> Arrastar para a esquerda o trabalho desejada -> Tarefa removida
* Sequência 2: Acessar lista de tarefas -> Selecionar tarefa desejada -> Clicar no botão “Remover” -> Tarefa removida
* Observações sobre o sistema:
  * Mesmos princípios da remoção de trabalhos e provas

<a name="check"></a><a name="2."></a>
# Validação e refino

**_Refino (18/04/2018):_** Durante a fase de Design de modelos conceituais, durante a especificação de produtos e processos, surgiu a necessidade de atualizar a reengenharia do trabalho com o processo de “tarefa”. Além disso, o diagrama de reengenharia deveria ser atualizado para comportar o novo produto e sua hierarquia deveria ser otimizada.

**_Refino (23//04/2018):_** Nas atividades que envolvem edição dos campos de algum objeto, percebeu-se a confirmação do usuário raramente seria necessária. Logo, o campo poderia ser salvo automaticamente assim que o usuário terminasse a edição, com a opção de retornar a alteração feita, como na remoção.


<a name="diagrama"></a><a name="2."></a>
# Diagrama

## Versão 2
![diagrama2](https://imgur.com/pVkqgVp.png)

## Versão 1
![diagrama1](https://imgur.com/bqfMU4u.png)

<a name="ref"></a><a name="2."></a>
# Referências

¹ BIAS, R. G.; MAYHEW, D. J. (EDS.). **Cost-justifying usability: an update for an Internet age**. 2nd ed ed. Amsterdam ; Boston: Morgan Kaufman, 2005.  
  
² MAYHEW, D. J. **The Usability Engineering Lifecycle: A Practitioner’s Handbook for User Interface Design**. 1st. ed. San Francisco, CA, USA: Morgan Kaufmann Publishers Inc., 1999. 