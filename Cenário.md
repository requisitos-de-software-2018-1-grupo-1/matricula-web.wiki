## Histórico de Revisões

Data | Versão | Descrição | Autor |
-- | -- | -- | --
05/04/2018 | 0.0 | Criação do Documento | Vinícius Cantuária
07/04/2018 | 0.1 | Adição de 5 diferentes Cenários | Adrianne Alves
08/04/2018 | 0.2 | Formatação dos Cenários | Vinícius Cantuária
08/04/2018 | 0.3 | Adição de 5 diferentes Cenários | Matheus Roberto
08/04/2018 | 0.4 | Adição de 5 diferentes Cenários | Mateus de Oliveira
09/04/2018 | 0.5 | Adição de 9 diferentes Cenários | Vinícius Cantuária
09/04/2018 | 0.6 | Formatação dos Cenários | Vinícius Cantuária
09/04/2018 | 0.7 | Adição de 2 cenários | Victor Leite
09/04/2018 | 0.8 | Adição de 3 cenários | Pedro Kelvin
10/04/2018 | 0.9 | Adição de tags em alguns Cenários | Vinícius Cantuária
10/04/2018 | 0.10 | Adição de tags em alguns Cenários | Mateus de Oliveira
11/04/2018 | 0.11 | Adição do cenário 'Solicitar Revisão de Menção' | Victor Leite

## Sobre a Estratégia

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou fluxo.

Faz uso de algumas abstrações específicas. São elas:

* Título
* Metas/Objetivos
* Contexto
* Ator(es)
* Recursos
* Restrições
* Exceções
* Episódios

## Aplicação da Estratégia

A equipe se dividiu de modo que contemplasse o mínimo de cinco cenários por pessoa, assim, segue abaixo os cenários e seus devidos produtores.

### Cenários produzidos por Adrianne

| | Cenário 001 |
| -- | -- |
| **Título** | Cursar Disciplina
| **Objetivo** | Se matricular em uma disciplina
| **Contexto** | Período de matrícula da UnB, necessário possuir vínculo de graduação ou pós graduação com a instituição além de ter vaga na disciplina de interesse.
| **Atores** | Aluno e Coordenador do curso.
| **Recursos** | Vaga na disciplina, disponibilidade de horário no quadro horário do aluno, computador, internet, tempo.
| **Restrição** | Disciplina possuir horário agradável para o aluno.
| **Exceção** | Choque de horário entre a disciplina ofertada e outra presente no quadro horário do aluno.
| **Episódios** | Aluno CHECA PERÍODO DE MATRÍCULA
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno ACESSA MATRÍCULA VINCULADA
| | Se disciplina encontra-se na lista, o Aluno CONFIRMA MATRÍCULA ou RECUSA MATRÍCULA na disciplina
| | Se disciplina não foi ofertada na lista de matrícula vinculada, ALUNO ADICIONA DISCIPLINA
| | Aluno VERIFICA RESULTADO,
| | Se solicitação de matrícula em disciplina não foi aceita por falta de vaga, ALUNO CONFIRMA LISTA DE ESPERA.
| | Se aluno não foi chamado, aluno vai até o coordenador
| | Se ainda há vaga em alguma turma da disciplina, COORDENADOR MATRICULA ALUNO

| | Cenário 002 |
| -- | -- |
| **Título** | Solicitar Diploma
| **Objetivo** | Obter Diploma de conclusão de curso
| **Contexto** | Aluno apresentou e recebeu resultado da matéria de Trabalho de Conclusão de Curso II no fim de semestre , necessário ter cursado todas as disciplinas obrigatórias e  cumprir os créditos exigidos para conclusão.
| **Atores** | Aluno e secretaria da UnB.
| **Recursos** | total de créditos cursados, tempo
| **Restrição** | Sistema deve processar rapidamente o pedido.
| **Exceção** | Falta horas complementares ou créditos de extensão
| **Episódios** | Aluno ACESSA MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno CHECA CUMPRIMENTO DE CARGA HORÁRIA OBRIGATÓRIA
| | Aluno CHECA CUMPRIMENTO DE CARGA HORÁRIA OPTATIVA
| | Aluno CHECA CUMPRIMENTO DE CRÉDITOS DE EXTENSÃO  
| | Se cumprir com os requisitos, ALUNO SOLICITA DIPLOMA
| | Se não cumprir requisitos, aluno procura a coordenação
| | Se faltar carga horária, aluno prolonga um semestre para cumprir com o requisito
| | Se carga horária estiver completa, aluno abre um processo na secretaria

| | Cenário 003 |
| -- | -- |
| **Título** | Trancamento Geral de matrícula
| **Objetivo** | Desfazer vínculo com Universidade
| **Contexto** |  Qualquer época do semestre, necessário apenas possuir vínculo de graduação ou pós graduação com a instituição
| **Atores** | Aluno e Coordenação
| **Recursos** | Computador, Internet, tempo
| **Restrição** | Não identificado
| **Exceção** | Queda do sistema, falta de internet, falta de energia
| **Episódios** | Aluno decide se afastar da universidade
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno visita a aba TRANCAMENTO GERAL
| | Aluno reflete sobre a decisão
| | Aluno clica no botão 'Trancamento Geral'
| | Aluno se arrepende da decisão
| | Aluno se direciona à secretaria
| | Aluno solicita desfazer trancamento Geral
| | Funcionário da secretaria visita disciplinas em que o aluno estava matriculado
| | Funcionário da secretaria desfaz trancamento Geral
| | Funcionário tenta matricular aluno nas disciplinas em que estava matriculado
| | Se Funcionário conseguir matricular o aluno, aluno possui estado anterior do período em curso
| | Se Funcionário não conseguir matricular aluno, aluno possui novo quadro horário para o período em curso.

| | Cenário 004 |
| -- | -- |
| **Título** | Almoçar no Restaurante Universitário
| **Objetivo** | Visualizar Saldo do Restaurante Universitário
| **Contexto** | Horário de alguma das três principais refeições (café da manhã, almoço e janta), é preciso possuir vínculo de graduação ou pós graduação com a instituição de ensino
| **Atores** | Aluno
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Internet precisa estar veloz
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia
| **Episódios** | Aluno se recorda de alguma refeição cujo horário está chegando
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno visualiza "Saldo do RU"
| | Se possui saldo acima de 2,50 o aluno poderá consumir uma refeição, senão é preciso que se dirija ao caixa para recarregar

| | Cenário 005 |
| -- | -- |
| **Título** | Decidir quais disciplinas adicionar no reajuste de matrícula
| **Objetivo** | Visualizar quadro Horário e oferta de disciplinas
| **Contexto** | Período de reajuste online de matrícula, necessário possuir vínculo com a universidade e não ter ultrapassado o número máximo de créditos permitido no semestre.
| **Atores** | Aluno
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** | Disciplinas desejadas não chocarem com o horário das disciplinas já matriculadas
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia, cancelamento de turmas e disciplinas.
| **Episódios** | Aluno deseja ADICIONAR MATÉRIAS ao seu semestre
| | Aluno não sabe que matéria adicionar
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno VISUALIZA OFERTA DE DISCIPLINAS
| | Aluno seleciona matérias desejadas
| | Aluno descreve relação de matérias
| | Aluno VISUALIZA QUADRO HORÁRIO
| | Se disciplina desejada se encaixa em seu quadro horário, Aluno SOLICITA MATRÍCULA na disciplina.
| | Se disciplina não se encaixa em seu quadro horário, Aluno PROCURA POR DISCIPLINA que não esteja entre as listadas

| | Cenário 006 |
| -- | -- |
| **Título** | Fazer logout do sistema
| **Objetivo** | Sair da conta no sistema
| **Contexto** |  O aluno se encontra logado no sistema e deseja se deslogar
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e conta no sistema.
| **Restrição** | O aluno estar logado no sistema.
| **Episódios** | Aluno entra no site do matrícula web
| | Aluno seleciona o nível em que ele se encontra (Graduação/Pós-graduação)
| | Aluno clica no botão entrar
| | Aluno coloca matrícula e senha válidas no login do matrícula web e valida o reCAPTCHA
| | Aluno clica no botão sair e faz o logout do sistema

| | Cenário 007 |
| -- | -- |
| **Título** | Histórico escolar
| **Objetivo** | Imprimir o histórico escolar
| **Contexto** |  O aluno deseja realizar a impressão do seu histórico escolar
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema
| **Restrição** | O aluno estar logado no sistema
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em "DADOS"
| | O aluno clica em histórico escolar
| | O aluno vai até o final da página e clica em imprimir

| | Cenário 008 |
| -- | -- |
| **Título** | Visualizar IRA
| **Objetivo** | Visualizar o Índice de Rendimento Acadêmico
| **Contexto** | O aluno deseja visualizar o seu índice de rendimento acadêmico para saber se pode participar de um projeto ou para dar monitoria
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema.
| **Restrição** | O aluno estar logado no sistema
| **Exceção** | O aluno deve ter cursado ao menos um semestre
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em "DADOS"
| | O aluno clica em quadro de resumo
| | O aluno verifica o Índ. Rend. Acad.(IRA)

| | Cenário 009 |
| -- | -- |
| **Título** | Retirar disciplina
| **Objetivo** | Retirar disciplina matriculada
| **Contexto** |  O aluno se matriculou em uma disciplina e deseja removê-la.
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema
| **Restrição** | O aluno estar logado no sistema
| **Exceção** | O aluno deve ter se matriculado em ao menos uma disciplina, o aluno deve ser regular e o aluno só poderá retirar a matrícula dentro do período de retirada de matrícula
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em matrícula
| | O aluno clica em retirar matrícula
| | O aluno seleciona a matéria que deseja retirar e clica em confirmar

| | Cenário 010 |
| -- | -- |
| **Título** | Resultado da matrícula
| **Objetivo** | Visualizar o resultado da matrícula
| **Contexto** |  O aluno solicitou a matrícula em determinadas disciplinas no período de matrícula e após esse período ele deseja verificar se realmente foi matriculado
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema
| **Restrição** | O aluno estar logado no sistema.
| **Exceção** | O aluno deve ter solicitado a matrícula em alguma disciplina
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em matrícula
| | O aluno clica em resultado
| | O aluno pode visualizar as matérias em que ele foi matriculado ou em que ele não conseguiu se matricular ou uma matéria que foi retirada

| | Cenário 011 |
| -- | -- |
| **Título** |  Fazer primeiro Login no sistema
| **Objetivo** | Logar pela primeira vez no matrícula web para definir sua senha
| **Contexto** |  Estudante passou no vestibular e acaba de receber sua matrícula e senha para logar no sistema
| **Atores** | Aluno e Funcionário da secretaria
| **Recursos** | Celular ou computador com internet, tempo, matricula e senha
| **Restrição** |  Aluno precisa ter pego sua matricula e senha presencialmente
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia
| **Episódios** | Aluno leva os documentos presencialmente e recebe sua matricula e senha do sistema.
| | Aluno ABRE o Matricula Web
| | Aluno Digita sua matricula
| | Aluno digita a senha recebida pela secretaria
| | Aluno resolve o reCAPTCHA
| | Aluno entra no sistema e recebe a opção de redefinir sua senha
| | Aluno pensa na senha que deseja e informa ao sistema

| | Cenário 012 |
| -- | -- |
| **Título** |  Esqueci minha [senha](senha)
| **Objetivo** | Recuperar a [senha](senha) do matricula web
| **Contexto** |  [Aluno](#aluno) deseja entrar no matricula web mas esqueceu sua [senha](senha)
| **Atores** | [Aluno](#aluno)
| **Recursos** | Celular ou computador com internet, tempo, dados pessoais
| **Restrição** |  O aluno precisa lembrar seus dados pessoais
| **Exceção** | Queda do sistema matrícula Web, falta de internet, falta de energia ou dados pessoais errados cadastrados no sistema
| **Episódios** | [Aluno](#aluno) deseja solicitar sua [senha](senha)
| | [Aluno](#aluno) ENTRA NO MATRÍCULA WEB
| | [Aluno](#aluno) aperta em "Esqueceu sua [senha](senha)?"
| | [Aluno](#aluno) é redirecionado para o endereço https://aluno.unb.br/solicitar-senha
| | [Aluno](#aluno) informa seus dados pessoais corretamente
| | [Aluno](#aluno) pode visualizar sua [senha](senha)

| | Cenário 013 |
| -- | -- |
| **Título** |  Editar dados pessoais
| **Objetivo** | Atualizar dados pessoais no matricula web
| **Contexto** |  Aluno mudou de casa e precisa atualizar seus novos dados pessoais
| **Atores** | Aluno
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** |  Só é possível alterar endereço, telefone, celular e raça/cor
| **Exceção** | Queda do sistema matrícula Web, falta de internet ou falta de energia
| **Episódios** | Aluno muda de endereço e deseja atualizar seus dados
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno seleciona a opção "Dados Pessoais"
| | Aluno entra com seus novos dados atualizados
| | Aluno ENVIA seu requerimento
| | Sistema atualiza os dados do aluno

| | Cenário 014 |
| -- | -- |
| **Título** |  Imprimir quadro resumo
| **Objetivo** | Realizar impressão do quadro resumo
| **Contexto** |  Aluno recebe uma proposta de estágio que pede seu quadro resumo impresso
| **Atores** | Aluno
| **Recursos** | Celular ou computador com internet, tempo e impressora
| **Restrição** |  Impressora precisa de tinta e papel
| **Exceção** | Queda do sistema matrícula Web, falta de internet, falta de energia, falta de tinta, falta de papel
| **Episódios** | Aluno deseja realizar a impressão de seu quadro resumo
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno clica na opção de "Dados"
| | Aluno seleciona o menu "Quadro Resumo"
| | Aluno seleciona a opção "Imprimir"
| | Janela de impressão é aberta

| | Cenário 015 |
| -- | -- |
| **Título** |  Resolver reCAPTCHA <a name="resolverrecaptcha"></a>
| **Objetivo** | Provar para o sistema que não é um robô.
| **Contexto** |  Aluno precisa realizar login mas antes precisa provar para o sistema que não é um robô.
| **Atores** | Aluno
| **Recursos** | Celular ou computador com internet, tempo
| **Restrição** |  Não ser um robô
| **Exceção** | Queda do sistema matrícula Web, falta de internet, falta de energia ou erros internos
| **Episódios** | Aluno precisa entrar no sistema rapidamente
| | Aluno ENTRA NO MATRÍCULA WEB
| | Aluno REALIZA LOGIN
| | Aluno clica em "Resolver reCAPTCHA"
| | Aluno marca as opções corretas(Fachadas de loja, carros, placas de transito, etc)
| | Aluno clica em "Verificar"
| | Sistema processa as informações e caso correto permite o login

| | Cenário 016 |
| -- | -- |
| **Título** | Selecionar Nível Superior <a name="selecionarnivelsuperior"></a>
| **Objetivo** | Visualizar [cursos](Léxico#curso) e [matérias](Léxico#disciplina) de um nível superior específico
| **Contexto** | O visitante deseja ver alguma informação específica de um nível superior
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante abre o Matrícula Web
| | Visitante seleciona o nível superior
| | Uma nova página é carregada com [cursos](Léxico#curso) e [matérias](Léxico#disciplina) do nível superior selecionado

| | Cenário 017 |
| -- | -- |
| **Título** | Visualizar Curso
| **Objetivo** | Visualizar informações de um [curso](Léxico#curso) específico
| **Contexto** | O visitante deseja ver alguma informação específica de um [curso](Léxico#curso)
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante seleciona o [campus](Léxico#campus) do [curso](Léxico#curso) procurado
| | Visitante seleciona o [curso](Léxico#curso) procurado
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)

| | Cenário 018 |
| -- | -- |
| **Título** | Visualizar Disciplina por meio da Busca
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante seleciona lupa no canto superior direito
| | Visitante escreve o nome da [disciplina](Léxico#disciplina) procurada
| | Visitante seleciona a [disciplina](Léxico#disciplina)
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 019 |
| -- | -- |
| **Título** | Visualizar Disciplina por meio do Fluxo
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [curso](Léxico#curso) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Visitante seleciona [fluxo](Léxico#fluxo)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 020 |
| -- | -- |
| **Título** | Visualizar Disciplina por meio do Currículo
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [curso](Léxico#curso) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [curso](Léxico#curso)
| | Uma nova página é carregada com informações básicas de [grau](Léxico#graudeformacao), [créditos](Léxico#creditosaobter) e [permanência](Léxico#permanencia) do [curso](Léxico#curso)
| | Visitante seleciona [currículo](Léxico#curriculo)
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 021 |
| -- | -- |
| **Título** | Visualizar Disciplina por meio da Oferta
| **Objetivo** | Visualizar informações de uma [disciplina](Léxico#disciplina) específica
| **Contexto** | O visitante deseja ver alguma informação específica de uma [disciplina](Léxico#disciplina)
| **Atores** | Visitante
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** |
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Visitante [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | Visitante aperta em [oferta](Léxico#ofertadedisciplina) no canto esquerdo
| | Visitante seleciona o [campus](Léxico#campus)
| | Visitante seleciona o [departamento](Léxico#departamento)
| | Visitante seleciona a [disciplina](Léxico#disciplina) procurada
| | Visitante seleciona o nome da [disciplina](Léxico#disciplina)
| | Uma nova página é carregada com informações da [disciplina](Léxico#disciplina)

| | Cenário 022 |
| -- | -- |
| **Título** | Realizar Login <a name="realizarlogin"></a>
| **Objetivo** | Logar no matrícula web para acessar alguma área restrita
| **Contexto** | O aluno deseja ver alguma informação restrita a cadastrados
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O aluno deve ser cadastrado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) aperto em "Entrar" no canto superior direito
| | [Aluno](Léxico#aluno) faz a [autenticação](Léxico#autenticacao) com sua [matrícula](Léxico#matricula) e [senha](Léxico#senha)
| | [Aluno](Léxico#aluno) [RESOLVE reCAPTCHA](#resolverrecaptcha)
| | [Aluno](Léxico#aluno) entra na área restrita a cadastrados

| | Cenário 023 |
| -- | -- |
| **Título** | Visualizar Histórico Escolar
| **Objetivo** | Visualizar informações de seu [histórico escolar](Léxico#historicoescolar)
| **Contexto** | O aluno deseja ver alguma informação em seu [histórico escolar](Léxico#historicoescolar)
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O aluno deve estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica em "Dados", ao lado de seu nome e [matrícula](Léxico#matricula)
| | [Aluno](Léxico#aluno) seleciona "[Histórico Escolar](Léxico#historicoescolar)"
| | Uma nova página é carregada com seu [histórico escolar](Léxico#historicoescolar)

| | Cenário 024 |
| -- | -- |
| **Título** | Visualizar Quadro Resumo
| **Objetivo** | Visualizar informações de seu [quadro resumo](Léxico#quadroresumo)
| **Contexto** | O aluno deseja ver alguma informação em seu [quadro resumo](Léxico#quadroresumo)
| **Atores** | [Aluno](Léxico#aluno)
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O aluno deve estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | [Aluno](Léxico#aluno) [SELECIONA O NÍVEL SUPERIOR](#selecionarnivelsuperior)
| | [Aluno](Léxico#aluno) [REALIZA LOGIN](#realizarlogin)
| | [Aluno](Léxico#aluno) clica em "Dados", ao lado de seu nome e [matrícula](Léxico#matricula)
| | [Aluno](Léxico#aluno) seleciona "[Quadro Resumo](Léxico#quadroresumo)"
| | Uma nova página é carregada com seu [quadro resumo](Léxico#quadroresumo)

| | Cenário 025 |
| -- | -- |
| **Título** | Pesquisar Disciplina
| **Objetivo** | Encontrar uma disciplina específica.
| **Contexto** | O aluno deseja visualizar as informações de oferta de alguma disciplina
| **Atores** | Aluno
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O aluno não precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Aluno clica no ícone de pesquisa, na barra superior da tela.
| | Aluno digita uma palavra, para pesquisar a disciplina
| | Uma nova página é carregada com uma lista de disciplinas que contém a palavra informada.

| | Cenário 026 |
| -- | -- |
| **Título** | Visualizar Disciplina
| **Objetivo** | Visualizar informações de uma disciplina
| **Contexto** | O aluno deseja visualizar as informações de oferta de alguma disciplina
| **Atores** | Aluno
| **Recursos** | Celular ou computador, acesso a internet
| **Restrição** | O aluno precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | Aluno clica no ícone de pesquisa, na barra superior da tela.
| | Aluno digita uma palavra, para pesquisar a disciplina
| | Uma nova página é carregada com uma lista de disciplinas que contém a palavra informada.
| | Aluno clica na disciplina que de que deseja visualizar informações de oferta.
| | Um nova página é carregada com informações de oferta da disciplina, como turma(s), professor(es), horários, etc.

| | Cenário 027 |
| -- | -- |
| **Título** | Visualizar Dados
| **Objetivo** | Visualizar os dados pessoais do aluno
| **Contexto** | Aluno deseja conferir seus dados pessoais, tais como email, telefone, nome, endereço, etc.
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema.
| **Restrição** | O aluno precisa estar logado no sistema
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em DADOS
| | O aluno clica DADOS PESSOAIS

| | Cenário 028 |
| -- | -- |
| **Título** | Trancar disciplina
| **Objetivo** | Se desmatricular de uma disciplina que está cursando
| **Contexto** | Aluno deseja se desvincular de uma disciplina pois não quer mais cursá-la.
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema.
| **Restrição** | O aluno precisa estar matriculado na disciplina
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em TRANCAR DISCIPLINAS
| | O aluno seleciona a disciplina que deseja
| | O aluno clica em CONFIRMAR

| | Cenário 029 |
| -- | -- |
| **Título** | Confirmar lista de espera
| **Objetivo** | Permanecer na lista de alunos que concorrem por uma vaga
| **Contexto** | Aluno solicitou matricula em determinada disciplina mas após o período de matrícula ele não conseguiu ser matriculado pois as vagas acabaram.
| **Atores** | Aluno
| **Recursos** | Computador, internet, acesso ao sistema do matrícula web e uma conta no sistema.
| **Restrição** | O aluno precisa ter requisitado a disciplina no período de matrícula
| **Exceção** | Matrícula Web ficar fora do ar, ficar sem internet, ficar sem energia
| **Episódios** | O aluno faz o login no sistema
| | O aluno clica em CONFIRMAR LISTA
| | O aluno seleciona a disciplina
| | O aluno clica em PERMANECER NA LISTA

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

***

#### Referências
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
