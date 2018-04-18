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

O GQM é praticado para a obtenção de o quê deverá ser medido, auxiliando na escolha dos objetivos mais importantes ou quais conhecimentos de usabilidade medir. Basicamente, a abordagem define o objetivo primeiro, originando perguntas a serem respondidas por meio das métricas definidas. O GQM é um modelo genérico que pode ser utilizado em várias áreas de medição, como propósito, objeto, problemas, pontos de vista, e vários outros¹. O estudo mostra como o GQM pode ser utilizado para desenvolver métricas de usabilidade².
 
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

|Q02M01|Taxa de casos de usos do CRUD de tarefas que são realizados em até 2 telas|
|---|---|
|Objetivo da medição|Conhecer a porcentagem de casos de usos relacionados ao CRUD de tarefas que são realizados em até 2 telas.|
|Fórmula da obtenção|**TCT = CT2t/CT**. Onde: TCT é a taxa de casos de usos do CRUD de tarefas que são realizados em até 2 telas; CT2t é o número de casos de usos do CRUD de tarefas que são realizados em até 2 telas; CT é o número total de casos de usos do CRUD de tarefas.|
|Escala de medição|Racional|
|Coleta|**Responsável**: Equipe de design; **Procedimentos**: Contagem dos casos de uso relacionados ao CRUD de tarefas; Contagem do número de telas necessárias para a realização de cada UC do CRUD de tarefas.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisar o valor TCT obtido.|
|Meta|Fazer com que 80% dos UC relacionados ao CRUD de tarefas sejam realizados em até duas telas.|

|Q03M01|Taxa de casos de uso de gamificação que são realizados em até 3 telas|
|---|---|
|Objetivo da medição|Conhecer a porcentagem de casos de usos relacionados à gamificação que são realizados em até 2 telas.|
|Fórmula da obtenção|**TCG = CG3t/CG**. Onde: TCG é a taxa de casos de usos de gamificação que são realizados em até 3 telas; CG3t é o número de casos de usos de gamificação que são realizados em até 3 telas; CG é o número total de casos de usos de gamificação.|
|Escala de medição|Racional|
|Coleta|**Responsável**: Equipe de design; **Procedimentos**: Contagem dos casos de uso relacionados à gamificação; Contagem do número de telas necessárias para a realização de cada UC da gamificação.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisar o valor TCG obtido.|
|Meta|Fazer com que 90% dos UC relacionados à gamificação sejam realizados em até três telas.|

|Q04M01|Taxa de casos de uso que dão feedback ao usuário|
|---|---|
|Objetivo da medição|Conhecer a porcentagem de casos de uso que dão feedback ao usuário.|
|Fórmula da obtenção|**TFB = CFB/UC**. Onde: TFB é a taxa de casos de usos que dão feedbacks ao usuário; CFB é o número de casos de usos que dão feedbacks ao usuário; UC é o número total de casos de usos do sistema.|
|Escala de medição|Racional|
|Coleta|**Responsável**: Equipe de design; **Procedimentos**: Contagem dos casos de uso que dão feedback ao usuário; Contagem do número de casos de uso do sistema.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisar o valor TFB obtido.|
|Meta|Fazer com que 85% dos UC dêem feedback ao usuário.|

|Q05M01|Grau de satisfação em relação à facilidade de uso|
|---|---|
|Objetivo da medição|Conhecer o grau de satisfação do usuário em relação à facilidade de uso do sistema|
|Fórmula da obtenção|SFU|
|Escala de medição|Inteiro|
|Coleta|**Responsável**: Equipe de design; **Procedimentos**: Perguntar ao usuário o seu grau de satisfação em relação à facilidade do uso do sistema.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisfaçãar o valor SFU obtido.|
|Meta|Fazer com que SFU seja de, no mínimo, 4 pontos. SFU = 1 a 5, onde: 5 é completamente satisfeito e 1 é completamente insatisfeito.|

|Q06M01|Grau de satisfação em relação à interface|
|---|---|
|Objetivo da medição|Conhecer o grau de satisfação do usuário em relação à interface do sistema|
|Fórmula da obtenção|SFI|
|Escala de medição|Inteiro|
|Coleta|**Responsável**: Equipe de design; **Procedimentos**: Perguntar ao usuário o seu grau de satisfação em relação à interface do sistema.|
|Análise|**Responsável**: Equipe de design; **Procedimentos**: Analisfaçãar o valor SFI obtido.|
|Meta|Fazer com que SFI seja de, no mínimo, 4 pontos. SFI = 1 a 5, onde: 5 é completamente satisfeito e 1 é completamente insatisfeito.|

**¹ Usability Metric for Mobile Application: A Goal Question Metric (GQM) Approach**. Hussain, Azham. Ferneley, Elaine. University of Salford, United Kingdom. 2008.

**² Extension of Pacmad model for usability evaluation metrics using goal question metrics (GQM) approach**. Ashraf, Saleh. Roesnita, Binti Isamil. Norasikin, Binti Fabil. Universiti Sains Isalm Malaysia. 2015.