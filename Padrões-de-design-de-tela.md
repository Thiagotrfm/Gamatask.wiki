# Sumário
<a name="sumario"></a><a name="1."></a>
1. [Sumário](#sumario)
2. [Introdução](#intro)
3. [Padrões de controle](#controle)
4. [Padrões de feedback](#feedback)
5. [Referências](#ref)

<a name="intro"></a><a name="2."></a>
# Introdução

Assim como os Designs de Modelo conceitual garantem consistência e simplicidade para o design de interfaces em alto-nível, os Padrões de design de telas garantem consistência e simplicidade no Design Detalhado em todas as telas de um produto. Usuários esperam consistência e irão cometer erros caso encontrem inconsistências.

Nesta etapa, um conjunto de padrões e convenções específicos ao sistema, para as telas detalhadas, é desenvolvido. É possível se basear em outros padrões apresentados por outras empresas ou produtos. 

Os dados obtidos nas fases anteriores, como a de Perfis de Usuário, Reengenharia do trabalho e Objetivos de usabilidade irão servir como entrada para que os padrões aqui desenvolvidos garantam qualidade do produto¹. Outra vantagens de definir esses padrões em websites é a de que ajudam o usuário a manter um “senso de lugar em um site”¹.

Seguindo o passo-a-passo sugerido por Mayhew, a definição de alguns padrões foi desconsiderada por ser retrabalho ou não se aplicar. Além disso, em sistemas web pequenos, os padrões dessa etapa não precisam ser explicitamente documentados, mas devem ser definidos com a equipe¹.

<a name="tipo"></a><a name="3."></a>
# Padrões de controle

* Ações de navegação: Botões push
	* Visto em: Botões de navegação da sidebar; botões de referência da localização no site; botão de adicionar nova atividade;
* Ações de confirmar/cancelar: Botões push
	* Visto em: Criar atividade; alterar data/horário; desfazer alteração; confirmar realização de atividade
* Selecionar datas/horários: Date Picker
	* Visto em: Alterar data; alterar horário;
* Input variável de texto: Campo de texto
	* Visto em: Descrição; Observações
* Matérias: Dropdown personalizado com pesquisa e criação de valores
	* Visto em: Criação e edição de atividades
* Conteúdo e subtarefas: Lista
	* Visto em: Criação e edição de provas e trabalhos

<a name="itens"></a><a name="4."></a>
# Padrões de feedback

* Ação concluída com sucesso:
	* Visto em: Deletar atividade; adicionar nova atividade; editar atividade; operações similares sem internet;
* Feedback positivo:
	* Visto em: Confirmação conexão à internet;
* Feedback negativo
	* Visto em: Perda de conexão à internet;


<a name="ref"></a><a name="5."></a>
# Referências

¹ MAYHEW, D. J. **The Usability Engineering Lifecycle: A Practitioner’s Handbook for User Interface Design**. 1st. ed. San Francisco, CA, USA: Morgan Kaufmann Publishers Inc., 1999.

² BIAS, R. G.; MAYHEW, D. J. (EDS.). **Cost-justifying usability: an update for an Internet age**. 2nd ed ed. Amsterdam ; Boston: Morgan Kaufman, 2005.  