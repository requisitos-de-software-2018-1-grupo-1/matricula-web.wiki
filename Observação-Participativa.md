[Histórico de Versões](Históricos-de-Revisões#observacaoParticipativa)

## Matrícula WEB

Para realizar a observação participativa com relação ao matrícula web, é necessário acessar o site [matriculaweb.unb.br](https://matriculaweb.unb.br/) e possuir acesso ao perfil de aluno disponibilizado pela plataforma. Entretanto, no perfil de visitante não é preciso nenhum dado de login. Abaixo segue o índice com o resultado de diferentes membros da equipe. 

## Índice Analítico <a name = "indiceObservacao"></a>
  - 1 [Observação Participativa](#observacaoParticipativa)
    - 1.1 [Metodologia](#metodologiaObservacao)
    - 1.2 [Versão catalogada 1](#versaoCatalogada1)
    - 1.3 [Versão catalogada 2](#versaoCatalogada2)
    - 1.4 [Resultado](#resultadoObservacao)
  - 7 [Referências](#inspecReferencias)

## 1 Observação Participativa

<p align="justify"> Observação é uma técnica que possibilita observar, no próprio ambiente, no qual o software será implementado, as tarefas sendo executadas pelos interessados, sem interferir no ambiente. Obtem-se, dessa forma, os requisitos com base nas tarefas realizadas pelos interessados.</p>

Por fim, existe o conceito de Observação Participativa. Aqui, cabe interferência do Engenheiro de Software no ambiente em estudo[[1](#referencias)].

[<-](#indiceObservacao)

### 1.1 Metodologia <a name="metodologiaObservacao"></a>

A execução da observação observativa foi condicionada à todos os membros, a fim de adquirir uma primeira relação dos requisitos elicitados. Dessa maneira, não houve divisão de tarefas, os membros que se sentiram confortáveis para desempenhar essa atividade a fizeram e por fim, foi feita a condensação de ambos os resultados. Esse colapso deu origem à primeira lista de Requisitos.

[<-](#indiceObservacao)

### 1.2 Versão catalogada 1 <a name="versaoCatalogada1"></a>

Esta versão é composta pela aplicação da observação participativa no Matrícula Web, pelo aluno **Vinícius Cantuária**, afim de obter os requisitos funcionais relacionados à plataforma.

Número | Requisito
-- | --
1 | O usuário deve ser capaz de escolher o ensino superior
2 | O sistema deve ser capaz de mostrar mensagens informativas da secretaria
3 | O usuário deve ser capaz de pesquisar matérias dos cursos
4 | O usuário deve ser capaz de visualizar os cursos de um campus específico à qualquer momento
5 | O usuário deve ser capaz de selecionar um curso de um campus específico
6 | O usuário deve ser capaz de visualizar informações básicas do curso selecionado
7 | O usuário deve ser capaz de visualizar o fluxo do curso selecionado
8 | O usuário deve ser capaz de visualizar informações da disciplina selecionada
9 | O usuário deve ser capaz de visualizar as ofertas da disciplina selecionada
10 | O usuário deve ser capaz de visualizar o currículo do curso selecionado
11 | O usuário deve ser capaz de visualizar informações gerais do curso selecionado
12 | O usuário deve ser capaz de visualizar as disciplinas obrigatórias, optativas e enfáticas do curso selecionado
13 | O usuário deve ser capaz de selecionar uma disciplina do curso selecionado
14 | O usuário deve ser capaz de visualizar os departamentos de um campus específico à qualquer momento
15 | O usuário deve ser capaz de selecionar um departamento de um campus específico
16 | O usuário deve ser capaz de visualizar as disciplinas do departamento selecionado
17 | O usuário deve ser capaz de fazer _login_ no sistema
18 | O usuário deve ser capaz de fazer _logout_ no sistema
19 | O usuário deve fazer confirmação de usuário por reCAPTCHA para fazer _login_
20 | O usuário deve ser capaz de fazer solicitação de nova senha
21 | O sistema deve ser capaz de mostrar mensagens informativas ao usuário na página inicial
22 | O usuário deve ser capaz de visualizar saldo no RU
23 | O usuário deve ser capaz de visualizar seus dados pessoais
24 | O usuário deve ser capaz de editar seu endereço, telefone e raça/cor
25 | O usuário deve ser capaz de visualizar sua grade horária
26 | O usuário deve ser capaz de imprimir sua grade horária
27 | O usuário deve ser capaz de visualizar seu histórico escolar
28 | O usuário deve ser capaz de imprimir seu histórico escolar
29 | O usuário deve ser capaz de visualizar seu quadro resumo
30 | O usuário deve ser capaz de imprimir seu quadro resumo
31 | O sistema deve ofertar disciplinas ao usuário
32 | O usuário deve ser capaz de se matricular em disciplinas
33 | O usuário deve ser capaz de visualizar o resultado de matrículas nas matérias <a name = "resultado">
34 | O usuário deve ser capaz de retirar disciplinas em que está matriculado
35 | O usuário deve ser capaz de trancar disciplinas em que está matriculado
36 | O usuário deve ser capaz de fazer o trancamento geral de sua matrícula

[<-](#indiceObservacao)

## 1.3 Versão catalogada 2 <a name="versaoCatalogada2"></a>

Esta observação foi realizada pela aluna **Adrianne Alves** através de engenharia reversa e possui comentários a cerca das funcionalidades levantadas. Decidiu-se por uma divisão em módulos e subdivisão subsequente, de modo que só não foi possível introduzir a visão e uso do coordenador sobre a ferramenta, uma vez que o seu acesso ao mw não é conhecida. É preciso salientar que esta é uma listagem de requisitos por módulo, por esse motivo contempla funcionalidades idênticas, essas marcadas com o asterisco (*).

**Requisitos Funcionais**

**Módulo Generalizado**		

ID | Descrição | Identificador | Comentário
-- | -- | -- | -- 								
-1 | Ver relação de campus da Universidade | Adrianne							
0 | Realizar Login | Adrianne							
1 | Recuperar Senha | Adrianne							
2 | Validar Login (captcha) | Adrianne							
3 | Ver Semestre Atual | Adrianne

[<-](#indiceObservacao)

**Módulo Visitante**

**SubModulo - Graduação**

ID | Descrição | Identificador | Comentário
-- | -- | -- | -- 						
4 | Pesquisar Disciplina* | Adrianne							
5 | Ver relação de cursos de um campus* |  Adrianne | Ver quantidade, turno e modalidade						
6 | Pesquisar Curso em um campus* | Adrianne | Buscar curso por código ou denominação, dentro de um campus						
7 | Ver dados de um curso* | Adrianne |	ver código, número de habilitações , informações sobre permanência, créditos e portaria de reconhecimento						
8 | Ver fluxo de uma habilitação* | Adrianne | Ver fluxo de um curso : matérias por período, quantidade de créditos deste. Ver prioridade, tipo, departamento, código, nome, créditos de uma matéria, período de referência						
9 | Ver currículo de um curso* | Adrianne | código do curso, habilitação, Nível, currículo vigente, reconhecimento pelo MEC, duração , créditos por período, permanência semestral, créditos totais, módulo livre.						
10 | Listar disciplinas obrigatórias de um curso* | Adrianne | Ver lista de disciplinas obrigatórias ( por código, disciplina, créditos, area)						
11 | Listar disciplinas optativas de um curso* | Adrianne | Ver lista de disciplinas optativas ( por código, disciplina, créditos, area)						
12 | Ver disciplinas equivalentes em um curso* | Adrianne | Ver as opções de diciplinas a serem cursadas levando em conta um determinado ciclo e área de conhecimento.						
13 | Ver departamentos de um campus* | Adrianne | Ver número de departamentos existentes, código, sigla e denominação dos departamentos						
14 | Pesquisar departamento de um campus* | Adrianne | Pesquisar por código e denominação						
15 | Ver disciplinas de um departamento * | Adrianne | Ver código e denominação das disciplinas de um departamento, além do número de disciplinas disponíveis						
16 | Buscar disciplina ofertada * | Adrianne | Por código ou denominação e por horário da aula						
17 | Visualizar dados da oferta de uma disciplina* | Adrianne | Ver departamento a que pertence, código, créditos, nome, turmas disponíveis. Número de vagas, turno, horário/local,professor, reserva para um curso						
18 | Ver alunos não atendidos por falta de vagas em uma disciplina* | Adrianne | número de alunos, departamento, denominação, código, créditos da disciplina, turmas e vagas solicitadas, número do aluno, nome, curso, turmas solicitadas, modalidade, créditos a obter, se teve SR,  se já se matriculou em outra turma e desistente						
19 | Pesquisar aluno não atendido por falta de vaga* | Adrianne	| Busca por nome						
20 | Ver orientações sobre o período de matrícula atual <a name = "periodoAtual">| Adrianne | Texto informativo a respeito das datas de matrícula	

[<-](#indiceObservacao)					

**SubModulo - Pós Graduação(Mestrado/Doutorado)**

ID | Descrição | Identificador | Comentário 	
-- | -- | -- | -- 						
21 | Ver informações gerais sobre pós graduação | Adrianne | Texto informativo descrevendo o que são o mestrado e o doutorado						
22 | Ver relação de cursos de pós graduação em um campus | Adrianne | Ver quantidade, turno e modalidade , código e denominação dos cursos						
23 | Pesquisar Curso de pós graduação em um campus | Adrianne | Buscar curso por código ou denominação, dentro de um campus						
24 | Ver dados de um curso de pós graduação | Adrianne | Ver código, número de áreas de concentração , informações sobre permanência, créditos e portaria de reconhecimento, classificação (Mestrado, Doutorado)						
25 | Ver currículo de uma habilitação | Adrianne | Ver currículo de um curso :  número, nome, nível (mestrado/doutorado), vigência do currículo,  grau da formação, duração, créditos por período, permanência semestral, créditos exigidos						
26 | Listar disciplinas obrigatórias de um curso* | Adrianne | Ver lista de disciplinas obrigatórias ( código, disciplina, créditos, area)						
27 | Listar disciplinas optativas de um curso* | Adrianne | Ver lista de disciplinas optativas ( por código, disciplina, créditos, area)						
28 | Ver disciplinas equivalentes em um curso* | Adrianne | Ver as opções de diciplinas a serem cursadas levando em conta um determinado ciclo e área de conhecimento.						
29 | ver dados/ementa/programa de uma disciplina* | Adrianne | órgão, código, denominação, nível, vigência, pré-requisitos						
30 | Visualizar dados da oferta de uma disciplina* | Adrianne | Ver departamento a que pertence, código, créditos, nome, turmas disponíveis. Número de vagas, turno, horário/local,professor						
31 | Ver disciplinas de um departamento * | Adrianne | Ver código e denominação das disciplinas de um departamento, além do número de disciplinas disponíveis						

[<-](#indiceObservacao)

**Módulo Logado**

**SubModulo - Graduação**

ID | Descrição | Identificador | Comentário
-- | -- | -- | -- 							
32 | Ver informações gerais sobre pós graduação  | Adrianne | Texto com orientação a respeito da matrícula						
33 | Visualizar saldo do RU | Adrianne							
34 | Ver dados Pessoais | Adrianne | nome, mãe, pai, data de nascimento, Nacionalidade, UF nascimento, município, rg, cpf, nível, matrícula, status (bloqueado ou n), PNE, conclusão médio, tipo de escola médio, email, endereço(logradouro, cidade, UF, cep, telefone, celular, raça/cor.						
35 | Ver grade horária | Adrianne | nome do aluno, numeromatrícula, grade (horario X dias )						
36 | Visualizar lista de disciplinas matriculadas | Adrianne | código,disciplina, turma, professor						
37 | Visualizar histórico escolar | Adrianne | Disciplina (código, descrição,departamento), menção, crédito [ área concentrada (OBR, OPT), domínio conexo( OBR, OPT), módulo livre das disciplinas por período. 						
38 | Ver dados de uma disciplina* | Adrianne | órgão, código, denominação, nível, vigência, pré-requisitos, programa/ementa da disciplina						
39 | Visualizar dados da oferta de uma disciplina* | Adrianne | Ver departamento a que pertence, código, créditos, nome, turmas disponíveis. Número de vagas, turno, horário/local,professor, reserva para um curso						
40 | Ver alunos não atendidos por falta de vagas em uma disciplina* | Adrianne | número de alunos, departamento, denominação, código, créditos da disciplina, turmas e vagas solicitadas, número do aluno, nome, curso, turmas solicitadas, modalidade, créditos a obter, se teve SR,  se já se matriculou em outra turma e desistente						
41 | Pesquisar aluno não atendido por falta de vaga* | Adrianne | Busca por nome						
42 | Ver total de cŕeditos | Adrianne | exigidos, obtidos, a obter						
43 | Ver esquema de menções | Adrianne | SR, II , MI, MM , MS, SS						
44 | Ver dados do aluno para simples conferência | Adrianne | nome, mãe, pai, data de nascimento, Nacionalidade, semestre de ingresso, forma de ingresso, matrícula, curso, habilitação, grau, portaria de reconhecimento						
45 | Ver quadro resumo | Adrianne | disciplinas por periodo, créditos cursados e recomendados						
46 | Ver contabilização de créditos | Adrianne | Créditos exigidos, obtidos, a obter e integralizado a respeito de atividade complementar, atividade de extensão, OPT - área de concentração, OPT - Domínio conexo, módulo livre e do curso.						
47 | Ver contabilização de menções | Adrianne | SR, II , MI, MM , MS, SS,CC, TR, TJ, SC, EQ, DP, AP, débito acumulado, posição do fluxo, ira, tgm, permanência max e min, max e min crédito por período						
48 | Sair do sistema | Adrianne | Deslogar, voltar ao estado de visitante do sistema						
49 | Ver site geral da UnB | Adrianne | http://www.unb.br/graduacao?menu=439						
50 | Ver relação de cursos de um campus* | Adrianne |  Ver quantidade, turno e modalidade						
51 | Pesquisar Curso em um campus* | Adrianne | Buscar curso por código ou denominação, dentro de um campus						
52 | Ver dados de um curso* | Adrianne | ver código, número de habilitações , informações sobre permanência, créditos e portaria de reconhecimento						
53 | Ver fluxo de uma habilitação* | Adrianne | Ver fluxo de um curso : matérias por período, quantidade de créditos deste. Ver prioridade, tipo, departamento, código, nome, créditos de uma matéria			
54 | Ver currículo de um curso* | Adrianne | código do curso, habilitação, Nível, currículo vigente, reconhecimento pelo MEC, duração , créditos por período, permanência semestral, créditos totais, módulo livre.						
55 | Ver departamentos de um campus* | Adrianne | Ver número de departamentos existentes, código, sigla e denominação dos departamentos						
56 | Pesquisar departamento de um campus* | Adrianne | Pesquisar por código e denominação						
57 | Ver disciplinas de um departamento * | Adrianne | Ver código e denominação das disciplinas de um departamento, além do número de disciplinas disponíveis						
58 | Ver dados/ementa/programa de uma disciplina* | Adrianne | órgão, código, denominação, nível, vigência, pré-requisitos						
59 | Visualizar dados da oferta de uma disciplina* | Adrianne | Ver departamento a que pertence, código, créditos, nome, turmas disponíveis. Número de vagas, turno, horário/local,professor, reserva para um curso						
60 | Ver alunos não atendidos por falta de vagas em uma disciplina* | Adrianne | número de alunos, departamento, denominação, código, créditos da disciplina, turmas e vagas solicitadas, número do aluno, nome, curso, turmas solicitadas, modalidade, créditos a obter, se teve SR,  se já se matriculou em outra turma e desistente						
61 | Pesquisar aluno não atendido por falta de vaga* | Adrianne | Busca por nome						
62 | Matricular em uma disciplina <a name = "adicionarDisciplina">  | Adrianne | Adicionar disciplinas por código, definir prioridade e turma						
63 | Gerenciar disciplinas ofertadas individualmente | Adrianne	 | Confirmar ou retirar disciplina, enviar matrícula 						
64 | Ver oferta individual de disciplinas <a name = "ObservacaoofertaIndividual"> | Adrianne | ver nome, código e turma das disciplinas ofertadas de acordo ao perfil do aluno						
65 | Confirmar lista de Espera | Adrianne							
66 | Visualizar resultado da matrícula | Adrianne | Nome, código das disciplinas,turma, etapa e situação (matriculado, processando, não matriculado)						
67 | Imprimir relatório | Adrianne | Imprimir resultado, histórico, quadro Resumo,						
68 | Retirar Disciplina <a name = "retirarDisciplina">| Adrianne | Retirar matrícula de disciplinas durante perído de reajuste						
69 | Trancar Disciplina | Adrianne | Trancar ou desistir da matrícula em uma disciplina após período de ajuste						
70 | Trancar matrícula do semestre | Adrianne | Tranca assim que clicar na opção						
71 | Solicitar Diploma | Adrianne | Precisa ser possível formando (semestre que está cursando)						

[<-](#indiceObservacao)

## 1.4 Resultado <a name="resultadoObservacao"></a>

Identificador | Descrição | Comentário
-- | -- | -- 
1 | O usuário deve ser capaz de escolher o ensino superior |
2 | O sistema deve ser capaz de mostrar mensagens informativas da secretaria |
3 | O usuário deve ser capaz de pesquisar matérias dos cursos | 
4 | O usuário deve ser capaz de visualizar os cursos de um campus específico à qualquer momento | Ver quantidade, turno e modalidade
5 | O usuário deve ser capaz de selecionar um curso de um campus específico |
6 | O usuário deve ser capaz de visualizar informações básicas do curso selecionado |
7 | O usuário deve ser capaz de visualizar o fluxo do curso selecionado |
8 | O usuário deve ser capaz de visualizar informações da disciplina selecionada |
9 | O usuário deve ser capaz de visualizar as ofertas da disciplina selecionada | Ver departamento a que pertence, código, créditos, nome, turmas disponíveis. Número de vagas, turno, horário/local,professor, reserva para um curso
10 | O usuário deve ser capaz de visualizar o currículo do curso selecionado | código do curso, habilitação, Nível, currículo vigente, reconhecimento pelo MEC, duração , créditos por período, permanência semestral, créditos totais, módulo livre.
11 | O usuário deve ser capaz de visualizar informações gerais do curso selecionado | ver código, número de habilitações , informações sobre permanência, créditos e portaria de reconhecimento
12 | O usuário deve ser capaz de visualizar as disciplinas obrigatórias, optativas e enfáticas do curso selecionado |
13 | O usuário deve ser capaz de selecionar uma disciplina do curso selecionado |
14 | O usuário deve ser capaz de visualizar os departamentos de um campus específico à qualquer momento | Ver número de departamentos existentes, código, sigla e denominação dos departamentos
15 | O usuário deve ser capaz de selecionar um departamento de um campus específico |
16 | O usuário deve ser capaz de visualizar as disciplinas do departamento selecionado |
17 | O usuário deve ser capaz de fazer _login_ no sistema |
18 | O usuário deve ser capaz de fazer _logout_ no sistema | Deslogar, voltar ao estado de visitante do sistema
19 | O usuário deve fazer confirmação de usuário por reCAPTCHA para fazer _login_ |
20 | O usuário deve ser capaz de fazer solicitação de nova senha |
21 | O sistema deve ser capaz de mostrar mensagens informativas ao usuário na página inicial |
22 | O usuário deve ser capaz de visualizar saldo no RU | 
23 | O usuário deve ser capaz de visualizar seus dados pessoais | nome, mãe, pai, data de nascimento, Nacionalidade, semestre de ingresso, forma de ingresso, matrícula, curso, habilitação, grau, portaria de reconhecimento
24 | O usuário deve ser capaz de editar seu endereço, telefone e raça/cor |
25 | O usuário deve ser capaz de visualizar sua grade horária |
26 | O usuário deve ser capaz de imprimir sua grade horária |
27 | O usuário deve ser capaz de visualizar seu histórico escolar | Disciplina (código, descrição,departamento), menção, crédito [ área concentrada (OBR, OPT), domínio conexo( OBR, OPT), módulo livre das disciplinas por período.
28 | O usuário deve ser capaz de imprimir seu histórico escolar |
29 | O usuário deve ser capaz de visualizar seu quadro resumo | disciplinas por periodo, créditos cursados e recomendados
30 | O usuário deve ser capaz de imprimir seu quadro resumo |
31 | O sistema deve ofertar disciplinas ao usuário | Nome, código e turma das disciplinas ofertadas de acordo ao perfil do aluno
32 | O usuário deve ser capaz de se matricular em disciplinas |  Adicionar disciplinas por código, definir prioridade e turma
33 | O usuário deve ser capaz de visualizar o resultado de matrículas nas matérias <a name = "resultado"> | Nome, código das disciplinas,turma, etapa e situação (matriculado, processando, não matriculado)
34 | O usuário deve ser capaz de retirar disciplinas em que está matriculado | Retirar matrícula de disciplinas durante perído de reajuste
35 | O usuário deve ser capaz de trancar disciplinas em que está matriculado | Trancar ou desistir da matrícula em uma disciplina após período de ajuste
36 | O usuário deve ser capaz de fazer o trancamento geral de sua matrícula | Tranca assim que clicar na opção
37 | O usuário deve ser capaz de Solicitar Diploma |  Precisa ser possível formando (semestre que está cursando)	
38 | O usuário deve ser capaz de Imprimir o resultado da sua matrícula | 
39 | O usuário deve ser capaz de confirmar participação na lista de espera | 
40 | O usuário deve ser capaz de confirmar matrícula em uma disciplina |
41 | O usuário deve ser capaz de retirar matrícula em uma disciplina |
42 | O usuário deve ser capaz de pesquisar aluno não atendido por falta de vaga | Busca por nome
43 | O usuário deve ser capaz de Ver os alunos não atendidos por falta de vagas em uma disciplina | número de alunos, departamento, denominação, código, créditos da disciplina, turmas e vagas solicitadas, número do aluno, nome, curso, turmas solicitadas, modalidade, créditos a obter, se teve SR, se já se matriculou em outra turma e desistente 
44 | O usuário deve ser capaz de pesquisar por departamento de um campus | Pesquisar por código e denominação
45 | O usuário deve ser capaz de ver o fluxo de uma habilitação | Ver fluxo de um curso : matérias por período, quantidade de créditos deste. Ver prioridade, tipo, departamento, código, nome, créditos de uma matéria
46 | O usuário deve ser capaz de pesquisar por um curso em um campus | Buscar curso por código ou denominação, dentro de um campus
47 | O usuário deve ser capaz de ver as menções das disciplinas já cursadas | SR, II , MI, MM , MS, SS
48 | O usuário deve ser capaz de visualizar alunos não atendidos por falta de vaga em uma disciplina | número de alunos, departamento, denominação, código, créditos da disciplina, turmas e vagas solicitadas, número do aluno, nome, curso, turmas solicitadas, modalidade, créditos a obter, se teve SR, se já se matriculou em outra turma e desistente
49 | O usuário deve ser capaz de pesquisar por alunos não atendido por falta de vaga em uma disciplina | Busca por nome
50 | O usuário deve ser capaz de visualizar disciplinas em que está matriculado | código,disciplina, turma, professor
51 | O sistema deve fornecer a grade horária do aluno de acordo às disciplinas em curso | nome do aluno, numeromatrícula, grade (horario X dias )
52 | O sistema deve fornecer o semestre atual ao aluno | 
53 | O usuário deve ser capaz de visualizar os campus da universidade | 

[<-](#indiceObservacao)

***

#### Referências <a name="inspecReferencias"></a>
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.

[**Drive do artefato**](https://drive.google.com/drive/folders/1nr3g36micAZ8QeVRnTeoBk_7py8a-B78?usp=sharing)