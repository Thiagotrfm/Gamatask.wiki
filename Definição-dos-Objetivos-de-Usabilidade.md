# Objetivos qualitativos:

**O que são**: Objetivos que não podem ser quantificados, de alto-nível.

**Definição**: Os objetivos qualitativos foram definidos a partir dos princípios gerais de interface do usuário apresentados no SWEBOK v3 2014. Princípios como aprendibilidade, familiarização do usuário, consistência, surpresas mínimas, recuperabilidade, orientação do usuário e diversidade do usuário. São eles:

1. O sistema deverá apresentar o menor número de informações possíveis para que o usuário não fique distraído. (Consistência e aprendizado)
2. O sistema deverá apresentar informações que possam auxiliar a navegação do usuário pelo sistema caso ele se perca. (Auxílio ao usuário)
3. O sistema deverá ser consistente em relação à navegação, cores e ícones por toda sua interface. (Consistência)
4. O sistema deve ser simples ao ponto de que o usuário não precise conhecer as tecnologias que estão por trás das operações realizadas. (Aprendizado)
5. O sistema deverá permitir a configuração de alguns temas pré-definidos para que o usuário possa deixar o sistema mais amigável ou para auxiliá-lo na visualização das interfaces. (Familiaridade e diversidade)
6. O sistema deverá permitir que o usuário realize a tarefa de adicionar tarefa de forma simples e que seja autoexplicativa. (Consistência e aprendizagem)

# Objetivos quantitativos:
**O que são**: Objetivos que são diretos e mensuráveis, que podem servir como critérios de aceitação
Podem ser classificados em absolutos (possuem uma quantificação específica) ou relativos (experiência do usuário com o produto em comparação com outras experiências de outros produtos)
A satisfação do usuário pode ser um critério quantitativo.

**Definição**:

1. Usuários que conhecem o sistema deverão realizar a tarefa de adicionar uma tarefa mais rápido do que escrever num post-it a tarefa.
2. Novos usuários deverão adicionar uma nova tarefa ao sistema mais rápido do que escrever a tarefa manualmente.
3. O sistema deverá fornecer feedback útil para no mínimo 85% dos casos de uso que estão presentes no sistema.
4. O sistema deverá realizar 80% dos casos de uso relacionados ao CRUD de tarefas em no máximo 2 telas.
5. O sistema deverá realizar 90% dos casos de usos relacionados à gamificação em no máximo 3 telas.
6. A satisfação de novos usuários em relação à facilidade de uso deverá ser no mínimo 4, numa escala de 1 a 5.
7. A satisfação de novos usuários em relação à interface deverá ser no mínimo 5, numa escala de 1 a 5.
8. O sistema deverá completar as operações de CRUD das tarefas em no máximo 500 ms, desde o usuário solicitar a tarefa ao sistema e o sistema apresentar o feedback.

## Goal-question-metric

O GQM é praticado para a obtenção de o quê deverá ser medido, auxiliando na escolha dos objetivos mais importantes ou quais conhecimentos de usabilidade medir. Basicamente, a abordagem define o objetivo primeiro, originando perguntas a serem respondidas por meio das métricas definidas. O GQM é um modelo genérico que pode ser utilizado em várias áreas de medição, como propósito, objeto, problemas, pontos de vista, e vários outros.
 
|Goals|
|---|
|G01 - O sistema deverá efetuar a operação de adicionar uma tarefa de maneira mais eficiente que na vida real|
|G02 - O sistema deverá realizar os casos de uso com uma experiência agradável|

|Questions G01|
|---|
|Q01 - O sistema cadastra uma nova tarefa mais rápido que o tempo de escrevê-la em um post-it?|

|Questions G02|
|---|
|Q02 - O sistema realiza 80% dos casos de uso relacionados ao CRUD de tarefas em até 2 telas?|
|Q03 - O sistema realiza 90% dos casos de uso relacionados à gamificação em até 3 telas?|
|Q04 - O sistema concede feedback em 85% dos casos de usos do sistema?|
|Q05 - Qual a satisfação do cliente em relação à facilidade de uso?|
|Q06 - Qual a satisfação do cliente em relação à interface?|

|Q01M01|Eficiência ao cadastrar nova tarefa|
|---|---|
|Objetivo da medição|Conhecer a efetividade do sistema em relação à realização da tarefa no “mundo real”.|
|Fórmula da obtenção|**E = TMR/TS** Onde: E é a efetividade do sistema; TMR é o tempo para escrever a atividade no “mundo real”; TS é o tempo para realizar o cadastro no sistema.|
|Escala de Medição|Racional|
|Coleta|**Responsável**: Equipe de design; **Periodicidade/evento**: Ao fim de cada iteração do ciclo de instalação; **Procedimentos**: Milimetrar o tempo de execução de adicionar uma tarefa no sistema; Milimetrar o tempo de escrita da tarefa em um post-it; Calcular o valor E.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisar o valor E obtido.|
|Meta|A meta é que a atividade seja realizada de maneira mais rápida no sistema; **E > 1**: A atividade é realizada mais rapidamente no sistema; **E = 1**: A atividade tem o mesmo tempo de execução no sistema e no “mundo real”; **E < 1**: A atividade é realizada mais rapidamente no “mundo real”.|

**Usability Metric for Mobile Application: A Goal Question Metric (GQM) Approach**. Hussain, Azham. Ferneley, Elaine. University of Salford, United Kingdom. 2008.