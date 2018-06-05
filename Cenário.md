[Histórico de Revisões](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Hist%C3%B3ricos-de-Revis%C3%B5es/#cenario)

## Sobre a Estratégia

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou fluxo.

Faz uso de algumas abstrações específicas. São elas:

* Título
* Metas/Objetivos
* Pré-Condição
* Contexto
* Ator(es)
* Recursos
* Restrições
* Exceções
* Episódios
[[1](#referencias)]

## Aplicação da Estratégia

A equipe se dividiu de modo que contemplasse o mínimo de cinco cenários por pessoa, assim, a fim de cobrir uma boa quantidade de características do sistema Matrícula Web segue abaixo os cenários e seus devidos produtores.

Para maior organização e acesso, segue abaixo uma listagem dos produtores e devidos cenários:

 * [Adrianne](#adrianne)
 * [Mateus de Oliveira](#mateus)
 * [Matheus Roberto](#matheus)
 * [Pedro](#pedro)
 * [Victor](#victor)
 * [Vinícius](#vinicius)

### === <a name="adrianne"></a>

| | Cenário 001 <a name="cenario001"></a> |
| -- | -- |
| **Título** | Cursar [Disciplina](Léxico#disciplina)
| **Objetivo** | Se matricular em uma [disciplina](Léxico#disciplina)
| **Contexto** | Período de [matrícula](Léxico#matriculanasdisciplinas) da UnB, necessário possuir vínculo de [graduação](Léxico#graduacao) ou [pós-graduação](Léxico#posgraduacao) com a instituição além de ter vaga na [disciplina](Léxico#disciplina) de interesse.
| **Atores** | [Aluno](Léxico#aluno) e [Coordenador](Léxico#coordenador) do [curso](Léxico#curso).
| **Recursos** | Vaga na [disciplina](Léxico#disciplina), disponibilidade de horário no [grade horário](Léxico#gradehoraria) do [aluno](Léxico#aluno), computador, internet, tempo.
| **Restrição** | [Disciplina](Léxico#disciplina) possuir horário agradável para o [aluno](Léxico#aluno).
| **Exceção** | Choque de horário entre a [disciplina ofertada](Léxico#ofertadedisciplina) e outra presente no [grade horário](Léxico#gradehoraria) do [aluno](Léxico#aluno).
| **Episódios** | [Aluno](Léxico#aluno) CHECA PERÍODO DE MATRÍCULA
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) ACESSA MATRÍCULA VINCULADA
| | Se a [disciplina](Léxico#disciplina) encontra-se na lista, o [Aluno](Léxico#aluno) CONFIRMA MATRÍCULA ou RECUSA MATRÍCULA na [disciplina](Léxico#disciplina)
| | Se a [disciplina](Léxico#disciplina) não foi ofertada na lista de [matrícula](Léxico#matriculanasdisciplinas) vinculada, ALUNO ADICIONA DISCIPLINA
| | [Aluno](Léxico#aluno) VERIFICA RESULTADO,
| | Se solicitação de [matrícula](Léxico#matriculanasdisciplinas) em [disciplina](Léxico#disciplina) não foi aceita por [falta de vaga](Léxico#faltadevagas), ALUNO CONFIRMA LISTA DE ESPERA.
| | Se [aluno](Léxico#aluno) não foi chamado, [aluno](Léxico#aluno) vai até o [coordenador](Léxico#coordenador)
| | Se ainda há vaga em alguma [turma](Léxico#turma) da [disciplina](Léxico#disciplina), COORDENADOR MATRICULA ALUNO

| | Cenário 002 <a name="cenario002"></a> |
| -- | -- |
| **Título** | [Solicitar Diploma](Léxico#solicitardiploma)
| **Objetivo** | Obter Diploma de conclusão de [curso](Léxico#curso)
| **Contexto** | [Aluno](Léxico#aluno) apresentou e recebeu resultado da matéria de Trabalho de Conclusão de Curso II no fim de [semestre](Léxico#semestre), necessário ter cursado todas as [disciplinas obrigatórias](Léxico#disciplinaobrigatorias) e  cumprir os [créditos exigidos](Léxico#creditosexigidos) para conclusão.
| **Atores** | [Aluno](Léxico#aluno) e [secretaria](Léxico#secretaria) da UnB.
| **Recursos** | total de créditos cursados, tempo
| **Restrição** | Sistema deve processar rapidamente o pedido.
| **Exceção** | Falta horas complementares ou créditos de extensão
| **Episódios** | [Aluno](Léxico#aluno) ACESSA MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) CHECA CUMPRIMENTO DE CARGA HORÁRIA OBRIGATÓRIA
| | [Aluno](Léxico#aluno) CHECA CUMPRIMENTO DE CARGA HORÁRIA OPTATIVA
| | [Aluno](Léxico#aluno) CHECA CUMPRIMENTO DE CRÉDITOS DE EXTENSÃO  
| | Se cumprir com os requisitos, ALUNO SOLICITA DIPLOMA
| | Se não cumprir requisitos, aluno procura a [coordenação](Léxico#coordenacao)
| | Se faltar carga horária, aluno prolonga um [semestre](Léxico#semestre) para cumprir com o requisito
| | Se carga horária estiver completa, aluno abre um processo na [secretaria](Léxico#secretaria)

| | Cenário 003 <a name="cenario003"></a> |
| -- | -- |
| **Título** | [Trancamento Geral](#totalTGM) de matrícula
| **Objetivo** | Desfazer vínculo com Universidade
| **Contexto** | Qualquer época do semestre, necessário apenas possuir vínculo de [graduação](Léxico#graduacao) ou [pós-graduação](Léxico#posgraduacao) com a instituição
| **Atores** | [Aluno](Léxico#aluno) e [Coordenação](#coordenacao)
| **Recursos** | Computador, Internet, tempo
| **Restrição** | Não identificado
| **Exceção** | Queda do sistema, falta de internet, falta de energia
| **Episódios** | [Aluno](Léxico#aluno) decide se afastar da universidade
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) visita a aba [TRANCAMENTO GERAL](#totalTGM)
| | [Aluno](Léxico#aluno) reflete sobre a decisão
| | [Aluno](Léxico#aluno) clica no botão '[Trancamento Geral](#totalTGM)'
| | [Aluno](Léxico#aluno) se arrepende da decisão
| | [Aluno](Léxico#aluno) se direciona à [secretaria](Léxico#secretaria)
| | [Aluno](Léxico#aluno) solicita desfazer [trancamento Geral](Léxico#TGM)
| | Funcionário da [secretaria](Léxico#secretaria) visita disciplinas em que o [aluno](Léxico#aluno) estava matriculado
| | Funcionário da [secretaria](Léxico#secretaria) desfaz [trancamento Geral](#totalTGM)
| | Funcionário tenta [matricular](Léxico#matriculanasdisciplinas) [aluno](Léxico#aluno) nas disciplinas em que estava matriculado
| | Se Funcionário conseguir [matricular](Léxico#matriculanasdisciplinas) o [aluno](Léxico#aluno), [aluno](Léxico#aluno) possui estado anterior do [período](Léxico#periodo) em curso
| | Se Funcionário não conseguir [matricular](Léxico#matriculanasdisciplinas) [aluno](Léxico#aluno), [aluno](Léxico#aluno) possui novo [grade horário](Léxico#gradehoraria) para o [período](Léxico#periodo) em curso.

| | Cenário 004 <a name="cenario004"></a> |
| -- | -- |
| **Título** | Almoçar no Restaurante Universitário
| **Objetivo** | Visualizar Saldo do Restaurante Universitário
| **Contexto** | Horário de alguma das três principais refeições (café da manhã, almoço e janta), é preciso possuir vínculo de [graduação](Léxico#graduacao) ou [pós-graduação](Léxico#posgraduacao) com a instituição de ensino
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Internet precisa estar veloz
| **Exceção** | Queda do sistema Matrícula Web, falta de internet ou falta de energia
| **Episódios** | [Aluno](Léxico#aluno) se recorda de alguma refeição cujo horário está chegando
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) visualiza "Saldo do RU"
| | Se possui saldo acima de 2,50 o [aluno](Léxico#aluno) poderá consumir uma refeição, senão é preciso que se dirija ao caixa para recarregar

| | Cenário 005 <a name="cenario005"></a> |
| -- | -- |
| **Título** | Decidir quais disciplinas adicionar no reajuste de [matrícula](Léxico#matriculanasdisciplinas)
| **Objetivo** | Visualizar quadro Horário e [oferta de disciplinas](Léxico#ofertadedisciplina)
| **Contexto** | Período de reajuste online de [matrícula](Léxico#matriculanasdisciplinas), necessário possuir vínculo com a universidade e não ter ultrapassado o número máximo de créditos permitido no semestre.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Disciplinas desejadas não chocarem com o horário das disciplinas já matriculadas
| **Exceção** | Queda do sistema Matrícula Web, falta de internet ou falta de energia, cancelamento de [turmas](Léxico#turma) e disciplinas.
| **Episódios** | [Aluno](Léxico#aluno) deseja ADICIONAR MATÉRIAS ao seu semestre
| | [Aluno](Léxico#aluno) não sabe que matéria adicionar
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) VISUALIZA [OFERTA DE DISCIPLINA](Léxico#ofertadedisciplina)
| | [Aluno](Léxico#aluno) seleciona matérias desejadas
| | [Aluno](Léxico#aluno) descreve relação de matérias
| | [Aluno](Léxico#aluno) VISUALIZA QUADRO HORÁRIO
| | Se [disciplina](#disciplina) desejada se encaixa em seu [grade horário](Léxico#gradehoraria), [Aluno](Léxico#aluno) SOLICITA MATRÍCULA na [disciplina](#disciplina).
| | Se [disciplina](#disciplina) não se encaixa em seu [grade horário](Léxico#gradehoraria), [Aluno](Léxico#aluno) PROCURA POR DISCIPLINA que não esteja entre as listadas

### === <a name="matheus"></a>

| | Cenário 006 <a name="cenario006"></a> |
| -- | -- |
| **Título** | Fazer [logout](Léxico#logout) do sistema
| **Objetivo** | Sair da conta no sistema
| **Contexto** | O [aluno](Léxico#aluno) se encontra logado no sistema e deseja se deslogar
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e conta no sistema.
| **Restrição** | O [aluno](Léxico#aluno) estar logado no sistema.
| **Episódios** | [Aluno](Léxico#aluno) entra no site do Matrícula Web
| | [Aluno](Léxico#aluno) seleciona o nível em que ele se encontra (Graduação/Pós-graduação)
| | [Aluno](Léxico#aluno) clica no botão entrar
| | [Aluno](Léxico#aluno) coloca matrícula e [senha](Léxico#senha) válidas no login do Matrícula Web e valida o [reCAPTCHA](#recaptcha)
| | [Aluno](Léxico#aluno) clica no botão sair e faz o [logout](Léxico#logout) do sistema

| | Cenário 007 <a name="cenario007"></a> |
| -- | -- |
| **Título** | [Histórico Escolar](Léxico#historicoescolar)
| **Objetivo** | Imprimir o [histórico escolar](Léxico#historicoescolar)
| **Contexto** | O [aluno](Léxico#aluno) deseja realizar a impressão do seu [histórico escolar](Léxico#historicoescolar)
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema
| **Restrição** | O [aluno](Léxico#aluno) estar logado no sistema
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em "DADOS"
| | O [aluno](Léxico#aluno) clica em [histórico escolar](Léxico#historicoescolar)
| | O [aluno](Léxico#aluno) vai até o final da página e clica em imprimir

| | Cenário 008 <a name="cenario008"></a> |
| -- | -- |
| **Título** | Visualizar [IRA](Léxico#IRA)
| **Objetivo** | Visualizar o Índice de Rendimento Acadêmico
| **Contexto** | O [aluno](Léxico#aluno) deseja visualizar o seu índice de rendimento acadêmico para saber se pode participar de um projeto ou para dar monitoria
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema.
| **Restrição** | O [aluno](Léxico#aluno) estar logado no sistema
| **Exceção** | O [aluno](Léxico#aluno) deve ter cursado ao menos um semestre
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em "DADOS"
| | O [aluno](Léxico#aluno) clica em quadro de resumo
| | O [aluno](Léxico#aluno) verifica o Índ. Rend. Acad.([IRA](Léxico#IRA))

| | Cenário 009 <a name="cenario009"></a> |
| -- | -- |
| **Título** | Retirar [disciplina](#disciplina)
| **Objetivo** | Retirar [disciplina](#disciplina) matriculada
| **Contexto** | O [aluno](Léxico#aluno) se matriculou em uma [disciplina](#disciplina) e deseja removê-la.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema
| **Restrição** | O [aluno](Léxico#aluno) estar logado no sistema
| **Exceção** | O [aluno](Léxico#aluno) deve ter se matriculado em ao menos uma [disciplina](#disciplina), o [aluno](Léxico#aluno) deve ser regular e o [aluno](Léxico#aluno) só poderá retirar a matrícula dentro do [período](Léxico#periodo) de retirada de matrícula
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em matrícula
| | O [aluno](Léxico#aluno) clica em retirar matrícula
| | O [aluno](Léxico#aluno) seleciona a matéria que deseja retirar e clica em confirmar

| | Cenário 010 <a name="cenario010"></a> |
| -- | -- |
| **Título** | Resultado da matrícula
| **Objetivo** | Visualizar o resultado da matrícula
| **Contexto** | O [aluno](Léxico#aluno) solicitou a matrícula em determinadas disciplinas no [período](Léxico#periodo) de matrícula e após esse [período](Léxico#periodo) ele deseja verificar se realmente foi matriculado
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema
| **Restrição** | O [aluno](Léxico#aluno) estar logado no sistema.
| **Exceção** | O [aluno](Léxico#aluno) deve ter solicitado a matrícula em alguma disciplina
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em matrícula
| | O [aluno](Léxico#aluno) clica em resultado
| | O [aluno](Léxico#aluno) pode visualizar as matérias em que ele foi matriculado ou em que ele não conseguiu se [matrícula](Léxico#matriculanasdisciplinas) ou uma matéria que foi retirada

### === <a name="mateus"></a>

| | Cenário 011 <a name="cenario011"></a> |
| -- | -- |
| **Título** | Fazer primeiro Login no sistema
| **Objetivo** | Logar pela primeira vez no Matrícula Web para definir sua [senha](Léxico#senha)
| **Contexto** | Estudante passou no vestibular e acaba de receber sua [matrícula](Léxico#matricula) e [senha](Léxico#senha) para logar no sistema
| **Atores** | [Aluno](Léxico#aluno) e Funcionário da [secretaria](Léxico#secretaria)
| **Recursos** | Celular ou computador com internet, tempo, matricula e [senha](Léxico#senha)
| **Restrição** | [Aluno](Léxico#aluno) precisa ter pego sua matricula e [senha](Léxico#senha) presencialmente
| **Exceção** | Queda do sistema Matrícula Web, falta de internet ou falta de energia
| **Episódios** | [Aluno](Léxico#aluno) leva os documentos presencialmente e recebe sua matricula e [senha](Léxico#senha) do sistema.
| | [Aluno](Léxico#aluno) ABRE o Matricula Web
| | [Aluno](Léxico#aluno) Digita sua matricula
| | [Aluno](Léxico#aluno) digita a [senha](Léxico#senha) recebida pela [secretaria](Léxico#secretaria)
| | [Aluno](Léxico#aluno) resolve o [reCAPTCHA](#recaptcha)
| | [Aluno](Léxico#aluno) entra no sistema e recebe a opção de redefinir sua [senha](Léxico#senha)
| | [Aluno](Léxico#aluno) pensa na [senha](Léxico#senha) que deseja e informa ao sistema

| | Cenário 012 <a name="cenario012"></a> |
| -- | -- |
| **Título** | Esqueci minha [senha](Léxico#senha)
| **Objetivo** | Recuperar a [senha](Léxico#senha) do Matrícula Web
| **Contexto** | [Aluno](Léxico#aluno) deseja entrar no matricula web mas esqueceu sua [senha](Léxico#senha)
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo, [dados pessoais](Léxico#dadospessoais)
| **Restrição** | O [aluno](Léxico#aluno) precisa lembrar seus [dados pessoais](Léxico#dadospessoais)
| **Exceção** | Queda do sistema Matrícula Web, falta de internet, falta de energia ou [dados pessoais](Léxico#dadospessoais) errados cadastrados no sistema
| **Episódios** | [Aluno](Léxico#aluno) deseja solicitar sua [senha](Léxico#senha)
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) aperta em "Esqueceu sua [senha](Léxico#senha)?"
| | [Aluno](Léxico#aluno) é redirecionado para o endereço https://aluno.unb.br/solicitar-senha
| | [Aluno](Léxico#aluno) informa seus [dados pessoais](Léxico#dadospessoais) corretamente
| | [Aluno](Léxico#aluno) pode visualizar sua [senha](Léxico#senha)

| | Cenário 013 <a name="cenario013"></a> |
| -- | -- |
| **Título** | Editar dados pessoais
| **Objetivo** | Atualizar dados pessoais no matricula web
| **Contexto** | [Aluno](Léxico#aluno) mudou de casa e precisa atualizar seus novos dados pessoais
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Só é possível alterar endereço, telefone, celular e raça/cor
| **Exceção** | Queda do sistema Matrícula Web, falta de internet ou falta de energia
| **Episódios** | [Aluno](Léxico#aluno) muda de endereço e deseja atualizar seus dados
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) seleciona a opção "Dados Pessoais"
| | [Aluno](Léxico#aluno) entra com seus novos dados atualizados
| | [Aluno](Léxico#aluno) ENVIA seu requerimento
| | Sistema atualiza os dados do [aluno](Léxico#aluno)

| | Cenário 014 <a name="cenario014"></a> |
| -- | -- |
| **Título** | Imprimir [quadro resumo](#quadroresumo)
| **Objetivo** | Realizar impressão do [quadro resumo](#quadroresumo)
| **Contexto** | [Aluno](Léxico#aluno) recebe uma proposta de estágio que pede seu [quadro resumo](#quadroresumo) impresso
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo e impressora
| **Restrição** | Impressora precisa de tinta e papel
| **Exceção** | Queda do sistema Matrícula Web, falta de internet, falta de energia, falta de tinta, falta de papel
| **Episódios** | [Aluno](Léxico#aluno) deseja realizar a impressão de seu [quadro resumo](#quadroresumo)
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica na opção de "Dados"
| | [Aluno](Léxico#aluno) seleciona o menu "[Quadro resumo](#quadroresumo)"
| | [Aluno](Léxico#aluno) seleciona a opção "Imprimir"
| | Janela de impressão é aberta

| | Cenário 015 <a name="cenario015"></a> |
| -- | -- |
| **Título** | Resolver [reCAPTCHA](#recaptcha) <a name="resolverrecaptcha"></a>
| **Objetivo** | Provar para o sistema que não é um robô.
| **Contexto** | [Aluno](Léxico#aluno) precisa realizar login mas antes precisa provar para o sistema que não é um robô.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Não ser um robô
| **Exceção** | Queda do sistema Matrícula Web, falta de internet, falta de energia ou erros internos
| **Episódios** | [Aluno](Léxico#aluno) precisa entrar no sistema rapidamente
| | [Aluno](Léxico#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica em "Resolver [reCAPTCHA](#recaptcha)"
| | [Aluno](Léxico#aluno) marca as opções corretas(Fachadas de loja, carros, placas de transito, etc)
| | [Aluno](Léxico#aluno) clica em "Verificar"
| | Sistema processa as informações e caso correto permite o login

### === <a name="vinicius"></a>

| | Cenário 016 <a name="cenario016"></a> |
| -- | -- |
| **Título** | Selecionar Nível Superior <a name="selecionarnivelsuperior"></a>
| **Objetivo** | Visualizar [cursos](Léxico#curso) e [matérias](Léxico#disciplina) de um nível superior específico
| **Contexto** | O visitante deseja ver alguma informação específica de um nível superior
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante abre o Matrícula Web
| | Visitante seleciona o nível superior
| | Uma nova página é carregada com [cursos](Léxico#curso) e [matérias](Léxico#disciplina) do nível superior selecionado

| | Cenário 017 <a name="cenario017"></a> |
| -- | -- |
| **Título** | Visualizar Curso
| **Objetivo** | Visualizar informações de um [curso](Léxico#curso) específico
| **Contexto** | O visitante deseja ver alguma informação específica de um [curso](Léxico#curso)
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante seleciona o [campus](Léxico#campus) do [curso](Léxico#curso) procurado
| | Visitante seleciona o [curso](Léxico#curso) procurado
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)

| | Cenário 018 <a name="cenario018"></a> |
| -- | -- |
| **Título** | Visualizar Disciplina por meio da Busca
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante seleciona lupa no canto superior direito
| | Visitante escreve o nome da [disciplina](Léxico#disciplina) procurada
| | Visitante seleciona a [disciplina](Léxico#disciplina)
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 019 <a name="cenario019"></a> |
| -- | -- |
| **Título** | Visualizar Disciplina por meio do [Fluxo](Léxico#fluxo)
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [curso](Léxico#curso) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Visitante seleciona [fluxo](Léxico#fluxo)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 020 <a name="cenario020"></a> |
| -- | -- |
| **Título** | Visualizar Disciplina por meio do [Currículo](Léxico#curriculo)
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [curso](Léxico#curso) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Visitante seleciona [currículo](Léxico#curriculo)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 021 <a name="cenario021"></a> |
| -- | -- |
| **Título** | Visualizar Disciplina por meio da [Oferta](Léxico#ofertadedisciplina)
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [oferta](Léxico#ofertadedisciplina) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [departamento](Léxico#departamento)
| | Visitante seleciona a [disciplina](Léxico#disciplina) procurada
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 022 <a name="cenario022"></a> |
| -- | -- |
| **Título** | Realizar Login <a name="realizarlogin"></a>
| **Objetivo** | Logar no Matrícula Web para acessar alguma área restrita
| **Pré-Condição** | O [aluno](Léxico#aluno) deve ser cadastrado no sistema
| **Contexto** | O [aluno](Léxico#aluno) deseja ver alguma informação restrita a cadastrados
| **Atores** | [Aluno](Léxico#aluno) e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) aperto em "Entrar" no canto superior direito
| | [Aluno](Léxico#aluno) faz a [autenticação](Léxico#autenticacao) com sua [matrícula](Léxico#matricula) e [senha](Léxico#senha)
| | [Aluno](Léxico#aluno) [RESOLVE reCAPTCHA](#resolverrecaptcha)
| | [Aluno](Léxico#aluno) entra na área restrita a cadastrados

| | Cenário 023 <a name="cenario023"></a> |
| -- | -- |
| **Título** | Visualizar [Histórico Escolar](Léxico#historicoescolar)
| **Objetivo** | Visualizar informações de seu [histórico escolar](Léxico#historicoescolar)
| **Pré-Condição** | O [aluno](Léxico#aluno) deve estar logado no sistema
| **Contexto** | O [aluno](Léxico#aluno) deseja ver alguma informação em seu [histórico escolar](Léxico#historicoescolar)
| **Atores** | [Aluno](Léxico#aluno) e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica em "Dados", ao lado de seu nome e [matrícula](Léxico#matricula)
| | [Aluno](Léxico#aluno) seleciona "[Histórico Escolar](Léxico#historicoescolar)"
| | Uma nova página é carregada com seu [histórico escolar](Léxico#historicoescolar)

| | Cenário 024 <a name="cenario024"></a> |
| -- | -- |
| **Título** | Visualizar [Quadro resumo](#quadroresumo)
| **Objetivo** | Visualizar sua condição na universidade
| **Pré-Condição** | O [aluno](Léxico#aluno) deve estar logado no sistema
| **Contexto** | O [aluno](Léxico#aluno) deseja ver alguma informação em seu [quadro resumo](Léxico#quadroresumo)
| **Atores** | [Aluno](Léxico#aluno) e sistema
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | Matrícula Web ficar lento
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica em "Dados", ao lado de seu nome e [matrícula](Léxico#matricula)
| | [Aluno](Léxico#aluno) seleciona "[Quadro Resumo](Léxico#quadroresumo)"
| | Uma nova página é carregada com seu [quadro resumo](Léxico#quadroresumo)

### === <a name="victor"></a>

| | Cenário 025 <a name="cenario025"></a> |
| -- | -- |
| **Título** | Pesquisar Disciplina
| **Objetivo** | Encontrar uma [disciplina](#disciplina) específica.
| **Contexto** | O [aluno](Léxico#aluno) deseja visualizar as informações de [oferta](Léxico#ofertadedisciplina) e [currículo](Léxico#curriculo) de alguma [disciplina](#disciplina)
| | Não há necessidade que o aluno esteja logado na aplicação para utilizar tal funcionalidade
| **Atores** | [Aluno](Léxico#aluno), MW
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | Internet lenta, grande quantidade de requisições no servidor da aplicação, limitação de recursos no servidor
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) clica no ícone de pesquisa, na barra superior da tela.
| | [Aluno](Léxico#aluno) digita uma palavra, para pesquisar a [disciplina](#disciplina)
| | Uma nova página é carregada com uma lista de [disciplinas](#disciplina) que contém a palavra informada.
| | [Aluno](Léxico#aluno) seleciona a [disciplina](#disciplina) desejada

| | Cenário 026 <a name="cenario026"></a> |
| -- | -- |
| **Título** | Visualizar Oferta de Disciplina
| **Objetivo** | Visualizar [oferta](#oferta) de uma [disciplina](#disciplina)
| **Contexto** | Visualizar as informações de [oferta](#oferta) de alguma [disciplina](#disciplina)
| | O aluno não precisa estar logado no sistema para utilizar tal funcionalidade
| **Atores** | [Aluno](Léxico#aluno), MW
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | Sistema lento, grande número de requisições para pesquisa da mesma disciplina
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) clica no ícone de pesquisa, na barra superior da tela.
| | [Aluno](Léxico#aluno) digita uma palavra, para pesquisar a [disciplina](#disciplina)
| | Uma nova página é carregada com uma lista de [disciplinas](#disciplina) que contém a palavra informada.
| | [Aluno](Léxico#aluno) clica na [disciplina](#disciplina) de que deseja visualizar informações de [oferta](#oferta).
| | Um nova página é carregada com informações de [oferta](#oferta) da [disciplina](#disciplina), como [turma](Léxico#turma)(s), [professor](Léxico#professor)(es), [sala de aula](#sala), horários, etc.

| | Cenário 033 <a name="cenario033"></a> |
| -- | -- |
| **Título** | Solicitar revisão de [menção](#mencao)
| **Objetivo** | Solicitar que o colegiado revise a [menção](#mencao) que foi atribuída pelo [professor](#professor) ao [aluno](#aluno) em uma determinada [disciplina](#disciplina)
| **Contexto** | [Aluno](#aluno) recebeu uma menção que a seu ver não foi correta ou justa e deseja que sua menção seja revisada por um outro grupo de [professor](#professor)
| **Atores** | MW, [Aluno](#aluno), [Professor](#professor), Colegiado
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web, registros de notas e avaliações
| **Restrição** | Internet lenta, muitas requisições ao mesmo tempo na aplicação, servidor com baixos recursos
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Pré-condição** | Estar logado no sistema
| **Episódios** | O aluno clica no menu 'DADOS'
| | O [aluno](#aluno) clica na opção ['Histórico escolar'](Léxico#historicoescolar) para VISUALIZAR SEU HISTÓRICO
| | O [aluno](#aluno) visualiza a menção recebida na [disciplina](#disciplina) X
| | O [aluno](#aluno) clica no botão 'Solicitar Revisão de [Menção](#mencao)'
| | [Aluno](#aluno) preenche os devidos formulários e anexa os devidos documentos/evidências
| | [Aluno](#aluno) clica no botão 'Enviar'
| | Um e-mail com o resumo das informações é enviado ao [aluno](#aluno)
| | Um e-mail com a solicitação de revisão de [menção](#mencao) é enviado ao [coordenador](Léxico#coordenador) e aos membros do colegiado

### === <a name="pedro"></a>

| | Cenário 027 <a name="cenario027"></a> |
| -- | -- |
| **Título** | Visualizar Dados
| **Objetivo** | Visualizar os dados pessoais do [aluno](Léxico#aluno)
| **Contexto** | [Aluno](Léxico#aluno) deseja conferir seus dados pessoais, tais como email, telefone, nome, endereço, etc.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema.
| **Restrição** | O [aluno](Léxico#aluno) precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em DADOS
| | O [aluno](Léxico#aluno) clica DADOS PESSOAIS

| | Cenário 028 <a name="cenario028"></a> |
| -- | -- |
| **Título** | Trancar [disciplina](#disciplina)
| **Objetivo** | Se desmatricular de uma [disciplina](#disciplina) que está cursando
| **Contexto** | [Aluno](Léxico#aluno) deseja se desvincular de uma [disciplina](#disciplina) pois não quer mais cursá-la.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema.
| **Restrição** | O [aluno](Léxico#aluno) precisa estar matriculado na [disciplina](#disciplina)
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em TRANCAR DISCIPLINAS
| | O [aluno](Léxico#aluno) seleciona a [disciplina](#disciplina) que deseja
| | O [aluno](Léxico#aluno) clica em CONFIRMAR

| | Cenário 029 <a name="cenario029"></a> |
| -- | -- |
| **Título** | Confirmar [lista de espera](Léxico#listadeespera)
| **Objetivo** | Permanecer na lista de alunos que concorrem por uma vaga
| **Contexto** | [Aluno](Léxico#aluno) solicitou matricula em determinada [disciplina](#disciplina) mas após o [período](Léxico#periodo) de [matrícula](Léxico#matriculanasdisciplinas) ele não conseguiu ser matriculado pois as vagas acabaram.
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Computador, internet, acesso ao sistema do Matrícula Web e uma conta no sistema.
| **Restrição** | O [aluno](Léxico#aluno) precisa ter requisitado a [disciplina](#disciplina) no [período](Léxico#periodo) de [matrícula](Léxico#matriculanasdisciplinas)
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O [aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | O [aluno](Léxico#aluno) clica em CONFIRMAR LISTA
| | O [aluno](Léxico#aluno) seleciona a [disciplina](#disciplina)
| | O [aluno](Léxico#aluno) clica em PERMANECER NA LISTA

***

| | Cenário 030 <a name="cenario030"></a> |
| -- | -- |
| **Título** | Visualizar Disciplinas Optativas
| **Objetivo** | Visualizar as disciplinas optativas de um curso específico
| **Contexto** | O aluno deseja visualizar todas as disciplinas optativas que ele pode pegar para o seu curso
| **Atores** | Aluno
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | O aluno deve estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Aluno loga no sistema
| | Aluno clica em CURSO
| | Aluno seleciona o [campus](Léxico#campus)
| | Aluno seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Aluno seleciona [currículo](Léxico#curriculo)
| | Aluno tem acesso as disciplinas optativas do curso escolhido

| | Cenário 031 <a name="cenario031"></a> |
| -- | -- |
| **Título** | Visualizar Disciplinas Obrigatórias
| **Objetivo** | Visualizar as disciplinas obrigatórias de um curso específico
| **Contexto** | O aluno deseja visualizar todas as disciplinas obrigatórias que ele deve cursar
| **Atores** | Aluno
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | O aluno deve estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Aluno loga no sistema
| | Aluno clica em CURSO
| | Aluno seleciona o [campus](Léxico#campus)
| | Aluno seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Aluno seleciona [currículo](Léxico#curriculo)
| | Aluno tem acesso as disciplinas obrigatórias do seu curso

| | Cenário 032 <a name="cenario032"></a> |
| -- | -- |
| **Título** | Visualizar Fluxo
| **Objetivo** | Visualizar o fluxo de um curso específico
| **Contexto** | O visitante deseja visualizar o fluxo de um curso específico para verificar todas as matérias que deverão ser cursadas para a conclusão do curso
| **Atores** | Visitante e aluno graduação
| **Recursos** | Celular ou computador e acesso a internet
| **Restrição** | O visitante deve estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante acessa o matrícula web
| | Seleciona a opção graduação
| | O visitante Clica em CURSO
| | O visitante seleciona o campus que ele deseja
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | O visitante seleciona a opção FLUXO
| | O visitante tem acesso ao fluxo do curso escolhido

#### Referências <a name="referencias"></a>
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
