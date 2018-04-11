## Cenários

| | Cenário 001 |
| -- | -- |
| **Título** | Cursar [disciplina](#disciplina)
| **Objetivo** | Se matricular em uma [disciplina](#disciplina)
| **Contexto** | Período de matrícula da UnB, necessário possuir vínculo de graduação ou pós graduação com a instituição além de ter vaga na [disciplina](#disciplina) de interesse.
| **Atores** | [Aluno](#aluno) e [Coordenador](#coordenador) do curso.
| **Recursos** | Vaga na [disciplina](#disciplina), disponibilidade de horário no quadro horário do [aluno](#aluno), computador, internet, tempo.
| **Restrição** | [Disciplina](#disciplina)possuir horário agradável para o [aluno](#aluno).
| **Exceção** | Choque de horário entre a [disciplina](#disciplina) ofertada e outra presente no quadro horário do [aluno](#aluno).
| **Episódios** | [Aluno](#aluno) CHECA PERÍODO DE MATRÍCULA
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno ACESSA MATRÍCULA VINCULADA
| | Se [disciplina](#disciplina) encontra-se na lista, o Aluno CONFIRMA MATRÍCULA ou RECUSA MATRÍCULA na disciplina
| | Se [disciplina](#disciplina) não foi ofertada na lista de matrícula vinculada, ALUNO ADICIONA [DISCIPLINA](#disciplina)
| | Aluno VERIFICA RESULTADO,
| | Se solicitação de matrícula em [disciplina](#disciplina) não foi aceita por falta de vaga, ALUNO CONFIRMA LISTA DE ESPERA.
| | Se aluno não foi chamado, aluno vai até o [coordenador](#coordenador)
| | Se ainda há vaga em alguma [turmas](#turma) da [disciplina](#disciplina), [COODENADOR](#coordenador) MATRICULA ALUNO

| | Cenário 002 |
| -- | -- |
| **Título** | [Solicitar Diploma](#solicitardiploma)
| **Objetivo** | Obter Diploma de conclusão de curso
| **Contexto** | [Aluno](#aluno) apresentou e recebeu resultado da matéria de Trabalho de Conclusão de Curso II no fim de semestre , necessário ter cursado todas as [disciplinas](#disciplina) obrigatórias e  cumprir os créditos exigidos para conclusão.
| **Atores** | [Aluno](#aluno) e [secretaria](#secretaria) da UnB.
| **Recursos** | total de créditos cursados, tempo
| **Restrição** | Sistema deve processar rapidamente o pedido.
| **Exceção** | Falta horas [complementares](#atividade-complementar) ou créditos de [extensão](#atividade-extensao)
| **Episódios** | [Aluno](#aluno) ACESSA MATRÍCULA WEB
| | [Aluno](#aluno) REALIZA LOGIN
| | [Aluno](#aluno) CHECA CUMPRIMENTO DE CARGA HORÁRIA OBRIGATÓRIA
| | [Aluno](#aluno) CHECA CUMPRIMENTO DE CARGA HORÁRIA OPTATIVA
| | [Aluno](#aluno) CHECA CUMPRIMENTO DE CRÉDITOS DE EXTENSÃO  
| | Se cumprir com os requisitos, [ALUNO](#aluno) SOLICITA DIPLOMA
| | Se não cumprir requisitos, [ALUNO](#aluno) procura a [coordenação](#coordenacao)
| | Se faltar carga horária, [ALUNO](#aluno) prolonga um semestre para cumprir com o requisito
| | Se carga horária estiver completa, aluno abre um processo na [secretaria](#secretaria)

| | Cenário 003 |
| -- | -- |
| **Título** | Trancamento Geral de matrícula
| **Objetivo** | Desfazer vínculo com Universidade
| **Contexto** |  Qualquer época do semestre, necessário apenas possuir vínculo de graduação ou pós graduação com a instituição
| **Atores** | [Aluno](#aluno) e [Coordenação](#coordenacao)
| **Recursos** | Computador, Internet, tempo
| **Restrição** | Não identificado
| **Exceção** | Queda do sistema, falta de internet, falta de energia
| **Episódios** | [Aluno](#aluno) decide se afastar da universidade
| | [Aluno](#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](#aluno) REALIZA LOGIN
| | [Aluno](#aluno) visita a aba TRANCAMENTO GERAL
| | [Aluno](#aluno) reflete sobre a decisão
| | [Aluno](#aluno) clica no botão 'Trancamento Geral'
| | [Aluno](#aluno) se arrepende da decisão
| | [Aluno](#aluno) se direciona à [secretaria](#secretaria)
| | [Aluno](#aluno) solicita desfazer trancamento Geral
| | Funcionário da [secretaria](#secretaria) visita [disciplinas](#disciplina) em que o [aluno](#aluno) estava matriculado
| | Funcionário da [secretaria](#secretaria) desfaz trancamento Geral
| | Funcionário tenta matricular [aluno](#aluno) nas [disciplinas](#disciplina) em que estava matriculado
| | Se Funcionário conseguir matricular o [aluno](#aluno), [aluno](#aluno) possui estado anterior do período em curso
| | Se Funcionário não conseguir matricular [aluno](#aluno), [aluno](#aluno) possui novo quadro horário para o período em curso.

| | Cenário 004 |
| -- | -- |
| **Título** | Almoçar no Restaurante Universitário
| **Objetivo** | Visualizar Saldo do Restaurante Universitário
| **Contexto** | Horário de alguma das três principais refeições (café da manhã, almoço e janta), é preciso possuir vínculo de graduação ou pós graduação com a instituição de ensino
| **Atores** | [Aluno](#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Internet precisa estar veloz
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia
| **Episódios** | [Aluno](#aluno) se recorda de alguma refeição cujo horário está chegando
| | [Aluno](#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](#aluno) REALIZA LOGIN
| | [Aluno](#aluno) visualiza "Saldo do RU"
| | Se possui saldo acima de 2,50 o [aluno](#aluno) poderá consumir uma refeição, senão é preciso que se dirija ao caixa para recarregar

| | Cenário 005 |
| -- | -- |
| **Título** | Decidir quais [disciplinas](#disciplina) adicionar no reajuste de matrícula
| **Objetivo** | Visualizar quadro Horário e oferta de [disciplinas](#disciplina)
| **Contexto** | Período de reajuste online de matrícula, necessário possuir vínculo com a universidade e não ter ultrapassado o número máximo de créditos permitido no semestre.
| **Atores** | [Aluno](#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** |[Disciplinas](#disciplina) desejadas não chocarem com o horário das [disciplinas](#disciplina) já matriculadas
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia, cancelamento de [turmas](#turma) e [disciplinas](#disciplina).
| **Episódios** | [Aluno](#aluno) deseja ADICIONAR MATÉRIAS ao seu semestre
| | [Aluno](#aluno) não sabe que matéria adicionar
| | [Aluno](#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](#aluno) REALIZA LOGIN
| | [Aluno](#aluno) VISUALIZA OFERTA DE DISCIPLINAS
| | [Aluno](#aluno) seleciona matérias desejadas
| | [Aluno](#aluno) descreve relação de matérias
| | [Aluno](#aluno) VISUALIZA QUADRO HORÁRIO
| | Se [disciplina](#disciplina) desejada se encaixa em seu quadro horário, [Aluno](#aluno) SOLICITA MATRÍCULA na disciplina.
| | Se [disciplina](#disciplina) não se encaixa em seu quadro horário, [Aluno](#aluno) PROCURA POR DISCIPLINA que não esteja entre as listadas

| | Cenário 025 |
| -- | -- |
| **Título** | Pesquisar [Disciplina](#disciplina)
| **Objetivo** | Encontrar uma [disciplina](#disciplina) específica.
| **Contexto** | O [aluno](#aluno) deseja visualizar as informações de [oferta](#oferta) de alguma [disciplina](#disciplina)
| **Atores** | [Aluno](#aluno)
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O [aluno](#aluno) não precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](#aluno) clica no ícone de pesquisa, na barra superior da tela.
| | [Aluno](#aluno) digita uma palavra, para pesquisar a [disciplina](#disciplina)
| | Uma nova página é carregada com uma lista de [disciplinas](#disciplina) que contém a palavra informada.

| | Cenário 026 |
| -- | -- |
| **Título** | Visualizar [Disciplina](#disciplina)
| **Objetivo** | Visualizar informações de uma [disciplina](#disciplina)
| **Contexto** | O [aluno](#aluno) deseja visualizar as informações de [oferta](#oferta) de alguma [disciplina](#disciplina)
| **Atores** | [Aluno](#aluno)
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O [aluno](#aluno) não precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](#aluno) clica no ícone de pesquisa, na barra superior da tela.
| | [Aluno](#aluno) digita uma palavra, para pesquisar a [disciplina](#disciplina)
| | Uma nova página é carregada com uma lista de [disciplinas](#disciplina) que contém a palavra informada.
| | [Aluno](#aluno) clica na [disciplina](#disciplina) que de que deseja visualizar informações de oferta.
| | Um nova página é carregada com informações de oferta da [disciplina](#disciplina), como [turma(s)](#turma), [professor(es)](#professor), horários, etc.

| | Cenário 030 |
| -- | -- |
| **Título** | Solicitar revisão de [menção](#mencao)
| **Objetivo** | Solicitar que o colegiado revise a [menção](#mencao) que foi atribuída pelo [professor](#professor) ao [aluno](#aluno) em uma determinada [disciplina](#disciplina)
| **Contexto** | [Aluno](#aluno) recebeu uma menção que a seu ver não foi correta ou justa e deseja que sua menção seja revisada por um outro grupo de [professor](#professor)
| **Atores** | MW, [Aluno](#aluno), [Professor](#professor), Colegiado
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web, registros de notas e avaliações
| **Restrição** | O [aluno](#aluno) precisa ter cursado a [disciplina](#disciplina) e ter tal registro no matrícula web, bem como sua menção final
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Pré-condição** | Estar logado no sistema
| **Episódios** | O aluno clica no menu 'DADOS'
| | O [aluno](#aluno) clica na opção 'Histórico Escolar' para VISUALIZAR SEU HISTÓRICO
| | O [aluno](#aluno) visualiza a menção recebida na [disciplina](#disciplina) X
| | O [aluno](#aluno) clica no botão 'Solicitar Revisão de [Menção](#mencao)'
| | [Aluno](#aluno) preenche os devidos formulários e anexa os devidos documentos/evidências
| | [Aluno](#aluno) clica no botão 'Enviar'
| | Um e-mail com o resumo das informações é enviado ao [aluno](#aluno)
| | Um e-mail com a solicitação de revisão de [menção](#mencao) é enviado ao coordenador e aos membros do colegiado

## Léxicos

| Trancar Disciplina <a name="trancardisciplina"></a>|
| -- |
| **Noção:** |
|  Tarefa realizada pelo sistema matrícula web |
| * Ocorre quando o [aluno](#aluno) resolve interromper curso de disciplina, entra no matrícula web e solicita a tarefa ao sistema
| * [Aluno](#aluno) verifica se está matriculado na disciplina
| * [Aluno](#aluno) visita opção [trancar matrícula](#trancardisciplina) no sistema
| * [Aluno](#aluno) Seleciona a disciplina que deseja [retirar](#retirardisciplina) da sua grade horária
| **Impacto:** |
| * A disciplina não consta entre as disciplinas que estão sendo cursadas.
| * Se a disciplina não consta entre as disciplinas que estão sendo cursadas, não é possível trancá-la.
| * Conta no número de Trancamentos.
| * Reduz o valor do [IRA](#IRA) (Cerca de 0,2 pontos).
| * Produz horário vago na grade horária.

| Virgência do Currículo <a name="vigenciacurriculo"></a> |
| -- |
| **Noção:**
| * Período durante o qual as definições do curso/currículo são aceitas ou utilizadas
| * Conjunto de [professores](#professor) identificam necessidade de atualizar [Disciplinas](#disciplina) de um curso
| * Professores e [coordenadores](#coordenador) se unem para elaborar uma nova composição de currículo
| * Conselho de [professores](#professor) definem uma versão estável do currículo de um curso
| * Currículo é aceito e aprovado pelo MEC
| **Impacto:** |
| *  Quando o currículo de um curso está vigente uma nova lista de [Disciplinas](#disciplina) obrigatórias e optativas fica disponível
| *  O currículo vigente gera uma nova Oferta de [Disciplinas](#disciplina) e professores alocados

| Solicitar Diploma <a name="solicitardiploma"></a>|
| -- |
| **Noção:**
| * Tarefa realizada pelo sistema do matrícula web.
| * Acontece quando [aluno](#aluno) entra no sistema e faz o pedido ao sistema.
| * [Aluno](#aluno) é provável formando .
| * [Aluno](#aluno) visita o sistema Matrícula Web.
| * [Aluno](#aluno) realiza [pedido de diploma](#solicitardiploma).
| **Impacto:** |
| * [Aluno](#aluno) deve estar no semestre relativo ao limite de permanência do seu curso.
| * Se [aluno](#aluno) não se encontra no limite de permanência, não é possível solicitar o diploma.
| * Se [solicitação de diploma](#solicitardiploma) for concedida, [aluno](#aluno) se torna [aluno](#aluno) formado no sistema.

| Grau da formação <a name="grauformacao"> |
| -- |
| **Noção:**
| * Nível de estudo em uma instituição.
| *  Responsável por diferir Graduação, Mestrado e Doutorado entre as instituições de ensino.
| *  Possui códigos de acordo à instituição
| Impacto: |
| * [O grau da formação](#grauformacao) determina o tempo de estudo de um [aluno](#aluno).
| * Produz diferentes limites de permanência em semestres.
| * Diferencia número de créditos obrigatórios para uma formação.
| * [O grau da formação](#grauformacao) define áreas de concentração de estudo.

| Ementa <a name="ementa"> |
| -- |
| **Noção:**
| * Documento que define o que é ministrado em uma [Disciplina](#disciplina).
| * Responsável por orientar a listagem de referências bibliográficas de um curso por um [professor](#professor).
| * Documentação gerada pelo [professor](#professor) de uma [Disciplina](#disciplina).
| **Impacto:**
| *  Determina o fluxo de conteúdos das aulas de uma [Disciplina](#disciplina).
| *  Define o escopo de uma [Disciplina](#disciplina).
| *  Auxilia na decisão do [aluno](#aluno) na escolha de uma [Disciplina](#disciplina) optativa.

| Retirar disciplina <a name="retirardisciplina"> |
| -- |
| **Noção:**
| * Ato de remover uma [Disciplina](#disciplina) da matrícula .
| * Ocorre durante o período de matrícula quando o [aluno](#aluno) resolve remover [disciplina](#disciplina) da lista de [disciplinas](#disciplina) matriculadas.
| * [Aluno](#aluno) verifica lista de [disciplinas](#disciplina) em matrícula vinculada.
| * [Aluno](#aluno) resolve remover [disciplina](#disciplina).
| Impacto:
| * A [disciplina](#disciplina) não consta entre as [disciplina](#disciplina) disponíveis por matrícula vinculada
| * Se a [disciplina](#disciplina) não consta  na lista de matrícula vinculada, não é possível removê-la.
| * Se [aluno](#aluno) retira a [disciplina](#disciplina) ofertada na matrícula vínculada, pode escolher outra [turma](#turma).
| * Se [aluno](#aluno) retira a [disciplina](#disciplina), o número de créditos no semestre é reduzido.

| Órgão <a name="orgao"> |
| -- |
| **Noção:**
| *  Corresponde a um departamento ou unidade de divisão por conhecimento de uma universidade
| *  É responsável por uma área de conhecimento.
| *  Possui código único em cada instituição
| **Impacto:**
| * O [órgão](#orgao) determina uma área de conhecimento.
| * O [órgão](#orgao) permite a classificação de áreas de concentração das [disciplinas](#disciplina).

| Secretaria <a name="secretaria"> |
| -- |
| Noção: |
| * Local  em que se concentram os processos administrativos da universidade.
| * Responsável por gerenciar e conectar os diversos serviços da universidade
| * Fornece informações sobre transporte da universidade.
| * Divulga resultados de processos seletivos de monitoria
| * Fornece cronograma de atividades da universidade
| * Fornece documentos à graduação e pós graduação como declaração de [aluno](#aluno) regular
| * Responde a questões relacionadas a aproveitamento de créditos e situação de [alunos](#aluno)
| * Disponibiliza serviços de processo administrativo como aproveitamento de [disciplinas](#disciplina)
| * Realiza acompanhamento de processos como trancamento justificado
| **Impacto:**
| *  A [secretaria](#secretaria) permite o acompanhamento de processos.
| *  O [coordenador](#coordenador) consegue se comunicar diretamente com os [alunos](#aluno) por meio da [secretaria](#secretaria).
| *  Os [alunos](#aluno) recebem comunicados sobre os seus processos através da [secretaria](#secretaria).
| *  O [alunos](#aluno) consegue informações a respeito de processos de monitoria e pode iniciar as suas atividades
| *  [Aluno](#aluno) consegue realizar trancamento justificado de disciplinas por meio de abertura de processo
| *  Os [professores](#professor) podem obter reserva de [sala](#sala) .
| *  Monitores conseguem reservar [salas](#sala) para ministrar monitorias.
| *  [Alunos](#aluno) tem acesso à informações e documentos importantes de maneira rápida.

| Coordenador / Coordenadores <a name="coordenador"> |
| -- |
| **Noção:**
| * Pessoa que representa um curso em uma instituição
| * Responsável por gerenciar processos que envolvem [alunos](#aluno) de um determinado curso.
| * Gerencia alocação de [professores](#professor) de um curso.
| *  Responsável pela relação entre [professores](#professor), [alunos](#aluno)  e [disciplinas](#disciplina).
| **Impacto:**
| * O [coordenador](#coordenador) possibilita o trancamento de [disciplinas](#disciplina) fora do período.
| * O [coordenador](#coordenador) autoriza o aproveitamento de [disciplinas](#disciplina).
| * Validar compatibilidade entre [disciplinas](#disciplina) .
| * [Coordenador](#coordenador) oferece orientação sobre especialização de graduação aos [alunos](#aluno).
| *  [Aluno](#aluno) tem processos de transferência e trancamento de matrícula justificado analizados pelo [Coordenador](#coordenador).
| * O [coordenador](#coordenador) realiza o controle de [professores](#professor) para um curso.

| Coordenação <a name="coordenacao"> |
| -- |
| **Noção:**
| * Departamento que abrange os [coordenadores](#coordenador) dos cursos de um campus .
| * Responsável pela análise e despacho de processos de [alunos](#aluno).
| * Realiza a comunicação entre [alunos](#aluno) e processos administrativos da [secretaria](#secretaria)
| **Impacto:**
| * A [coordenação](#coordenacao) permite que os sistemas dos cursos de uma universidade permaneçam em harmonia.
| * Os [professores](#professor) recorrem à [coordenação](#coordenacao) para tratar de assuntos ligados às [disciplinas](#disciplina) que leciona.
| * Os [alunos](#aluno) recorrem à [coordenação](#coordenacao) para tratar de assuntos relacionados ao curso.
| * A [coordenação](#coordenacao) resolve problemas físicos enfrentados por [professores](#professor) e [alunos](#aluno) na alocação de [salas](#sala).
| * Os [coordenadores](#coordenador) conseguem comunicar entre si para gerenciar o espaço físico da universidade.

| Turma <a name="turma"> |
| -- |
| **Noção:**
| * Unidade formada pelo grupo de [alunos](#aluno) e [professor](#professor) de uma [disciplina](#disciplina)
| * [Disciplinas](#disciplina) encontra-se no currículo de um curso
| * [Professor](#professor) é designado para uma [disciplinas(#disciplina)
| * [Alunos](#aluno) de um curso geram demanda por uma [disciplina](#disciplina)
| **Impacto:**
| * Não há [turmas](#turma) para uma [disciplina](#disciplina).
| * Se não há [turma](#turma) para uma [disciplina](#disciplina) [alunos](#aluno) não podem se matricular nela
| * Se a [turma](#turma) de uma [disciplina](#disciplina) está cheia e não há outras, [aluno](#aluno) não pode se matricular pelo reajuste.
| * Se não há [salas](#sala) disponíveis na universidade, a [coordenação](#coordenacao) não pode abrir uma [turma](#turma).
| * Se a [turma](#turma) ofertada possui horário que choca com outras [disciplinas](#disciplina), o número de [alunos](#aluno) será reduzido.

| IRA <a name="IRA"> |
| -- |
| **Noção:**
| * Índice de Rendimento Acadêmico
| * Número calculado por meio de uma fórmula que relaciona aspectos da graduação de um [aluno](#aluno)
| * Define, no meio acadêmico, o rendimento de um [aluno](#aluno) através das horas cursadas.
| * Relaciona aspectos de trancamento, meção e equivalência das [disciplinas](#disciplina) constantes no histórico escolar.
| **Impacto:**
| * Se [aluno](#aluno) possui [IRA](#IRA) abaixo de 3,0 não pode participar de programas de pesquisa como o PIBIC.
| * [Aluno](#aluno) pode possuir [IRA](#IRA) máximo de 5 pontos.
| * Se [aluno](#aluno) [trancar matéria](#trancardisciplina)  durante o semestre, o [IRA](#IRA) terá a sua pontuação reduzida em aproximadamente 0,2.
| * Se [aluno](#aluno) tiver menção MM terá a pontuação do seu [IRA](#IRA) reduzida.
| * Se [aluno](#aluno) obtiver menção MI sua pontuação será reduzida em uma grande porcentagem.

| Posição de fluxo <a name="posicaoFluxo"> |
| -- |
| **Noção:**
| * Lugar em que o [aluno](#aluno) se encontra na ordem cronológica do curso.
| * Responsável por controlar o progresso de um [aluno](#aluno) em um curso.
| * Define status de um [aluno](#aluno) em um curso .
| **Impacto:**
| *  Se [aluno](#aluno) ultrapassa limite de permanência em semestres de um curso, é desvinculado da assistência social UnB
| *  Se [aluno](#aluno) cursa [disciplinas](#disciplina) de semestres a frente, possui [posição de fluxo](#posicaoFluxo) superior ao número de semestres.
| *  Se [aluno](#aluno) está no primeiro semestre do curso não possui direito de escolher as [disciplinas](#disciplina) cursadas.

| **CC (Crédito Concedido)** <a name="credito-concedido"> |
| -- |
| **Noção**
| Ocorre quando [créditos](#creditos) são concedidos por participação em projeto de [extensão](#atividade-extensao), empresa júnior, etc.
| **Impacto**
| Quando o [estudante](#estudante) apresenta TOEFL com [nota](#nota) elevada, [créditos](#creditos) são concedidos.
| Quando o [aluno](#aluno) comprova que participou de projeto de [extensão](#atividade-extensao), [créditos](#creditos) são concedidos.

| **Ingresso na Opção** <a name="ingresso-opcao"></a>|
| -- |
| **Noção**
| Informação dada no MW sobre o ano/[período](#periodo) em que o [aluno](#aluno) foi inserido (escolheu) sua opção de curso.
| Contém também a informação da modalidade em que o [aluno](#aluno) foi ingresso.
| **Impacto**
| Aluno escolhe sua opção de curso na [secretaria](#secretaria) e essa informação é salva como ingresso na opção.
| Aluno visita sua página de [quadro resumo](#quadroresumo) e visualiza a informação ingresso na opção.
| Funcionário da [secretaria](#secretaria) insere a informação ingresso na opção no MW após o aluno escolher sua opção de curso.


| **Ingresso na UnB** <a name="ingresso-unb"></a>|
| -- |
| **Noção**
| Informação dada no MW sobre o ano/[período](#periodo) em que o [aluno](#aluno) foi matriculado (ingressou) na UnB.
| **Impacto**
| Aluno pode ver seu [semestre](#semestre) de ingresso na página de seu [histórico escolar](#historicoescolar).
| O [Nr. Per. Opção](#nrperopcao) do aluno é calculado levando-se em consideração a sua informação de ingresso na UnB.
| Alunos costumam chamar a informação Ingresso na UnB como "meu [semestre](#semestre)" na UnB.

| **Atividade Complementar** <a name="atividade-complementar"></a>|
| -- |
| **Noção:** |
| Modalidade de créditos recebidos por participação em cursos, atividades extra curriculares, etc.
| **Impacto:** |
| [Aluno](#aluno) realiza curso complementar extra classe e solicita concessão de [créditos](#creditos).
| [Coordenador](#coordenador) avalia a atividade que o aluno realizou e aprova ou não a concessão de [créditos](#creditos).
| Funcionário da [secretaria](#secretaria) insere os [créditos](#creditos) concedidos como atividade complementar no sistema.

| **Atividade de Extensão** <a name="atividade-extensao"></a>|
| -- |
| **Noção:** |
| Modalidade de créditos recebidos por participicação ou realização de projetos de extensão.
| **Impacto:** |
| [Aluno](#aluno) participa de projeto de extensão e solicita concessão de [créditos](#creditos).
| [Coordenador](#coordenador) avalia a atividade que o aluno realizou e aprova ou não a concessão de [créditos](#creditos).
| Funcionário da [secretaria](#secretaria) insere os [créditos](#creditos) concedidos como atividade de extensão no sistema.

| OBR <a name="obr"></a>|
| -- |
| **Noção:** |
| Sigla utiliza para representar a palavra "obrigatoria".
| Utilizada geralmente para no contexto de [disciplinas](#disciplina).
| **Impacto:** |
| Aluno identifica a coluna de [créditos](#creditos) cursados por [disciplinas](#disciplina) [obrigatórias](#obrigatorias) vendo a que contém a sigla OBR.
| Aluno visualiza as [disciplinas](#disciplina) obrigatórias cursadas e seus respectivos [créditos](#creditos) na página de [quadro resumo](#quadroresumo).

| OPT <a name="opt"></a>|
| -- |
| **Noção:** |
| Sigla utiliza para representar a palavra "optativa".
| Utilizada geralmente para no contexto de [disciplinas](#disciplina).
| **Impacto:** |
| Aluno identifica a coluna de [créditos](#creditos) cursados por [disciplinas](#disciplina) [optativas](#optativa) vendo a que contém a sigla OPT.

| [OPT](#opt) - Área Concentração <a name="opt-concentracao"></a>|
| -- |
| **Noção:** |
| Informação de [disciplinas](#disciplina) [optativas](#optativa) do [curso](#curso) específico que o [aluno](#aluno) optou.
| **Impacto:** |
| [Aluno](#aluno) visualiza as informacoes da quantidade de [créditos](#creditos) relativos às [disciplinas](#disciplina) [optativas](#optativas) da área de concentração na página de [quadro resumo](#quadroresumo)
| [Aluno](#aluno) verifica que não há limites mínimos para a quantidade de [créditos](#creditos) da categoria [OPT](#opt) - Área Concentração.

| TJ <a name="tj"></a>|
| -- |
| **Noção**
| Sigla que representa a expressão "trancamento justificado".
| Utilizada no contexto de [disciplinas](#disciplina), quando um [aluno](#aluno) realizada o trancamento e o justifica.
| **Impacto**
| É permitido ao [aluno](#aluno) realizar N TJ.
| [Coordenador](#coordenador) aprova ou não o pedido de TJ.

| TR <a name="tr"></a>|
| -- |
| **Noção**
| Sigla que representa a palavra "trancamento".
| Utilizada no contexto de [disciplinas](#disciplina).
| **Impacto**
| [Aluno](#aluno) possui X TR.
| [Aluno](#aluno) pode realizar até 2 TR gerais durante o período do [curso](#curso).

| EQ <a name="eq"></a> |
| -- |
| **Noção**
| Sigla que representa a expressão "[equivalência](#equivalenciadedisciplinas)".
| Utilizada no contexto de [disciplinas](#disciplina), quando um aluno recebe [créditos](#creditos) por cursar uma [disciplina](#disciplina) semelhante.
| **Impacto**
| [Aluno](#aluno) recebeu X [créditos](#creditos) por [EQ](#eq).
| [Aluno](#aluno) visualiza informação de [créditos](#creditos) por [EQ](#eq) na página de [quadro resumo](#quadroresumo).
| [Coordenador](#coordenador) aprova ou não concessão [créditos](#creditos) por [EQ](#eq).

| **Aluno** <a name="aluno"></a>|
| -- |
| **Noção**
| Estudante que possui uma [matrícula](#matricula) na UnB.
| Pode ser regular ou não.
| Pode ser reintegrado, de gradução ou de pós-graduação.
| **Impacto**
| [Aluno](#aluno) busca [disciplinas](#disciplina) do curso.
| [Salas de aula](#sala) são utilizadas por [alunos](#aluno).
| [Disciplinas](#disciplina) são ofertadas para alunos.
| [Professores](#professor) ministram aulas para alunos.
| **Sinônimos**
| Estudante

| Professor <a name="professor">
| -- |
| **Noção**
| Indivíduo responsável por ministrar [aulas](#aulas) aos alunos.
| **Impacto**
| Professor atribui [menção](#mencao) aos [alunos](#aluno), de acordo com sua participação na [disciplina](#disciplina).
| Aluno busca professor para solucionar dúvidas.
| MW mostra informação de professor, [turma](#turma) e [sala](#sala) na oferta de [disciplinas](#disciplina).

| Sala de Aula <a name="sala"> |
| -- |
| **Noção**
| Espaço físico onde os professores ministram aulas aos [alunos](#aluno).
| Pode ser usado pelos alunos para estudos, atividades, etc.
| **Impacto**
| [Aluno](#aluno) vê a informação da sala de aula no MW na oferta da [disciplina](#disciplina).
| [Professor](#professor) verifica quantos [alunos](#aluno) a sala de aula comporta.

| Disciplina <a name="disciplina"></a>|
| -- |
| **Noção:** |
| Matéria em que se estuda um assunto específico do [curso](#curso).
| **Impacto:** |
| [Aluno](#aluno) matricula-se em uma ou mais disciplinas pelo MW.
| [Coordenador](#coordenador) prepara a oferta de [disciplinas](#disciplinas) pro semestre.
| [Aluno](#aluno) realiza o [trancamento](#trancamento) de disciplinas no período especificado.


