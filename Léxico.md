## Histórico de Revisões

Data | Versão | Descrição | Autor |
-- | -- | -- | --
05/04/2018 | 0.0 | Criação do Documento | Vinícius Cantuária
07/04/2018 | 0.1 | Adição de 15 Léxicos | Adrianne Alves
08/04/2018 | 0.2 | Formatação e ordenação dos Léxicos | Vinícius Cantuária
08/04/2018 | 0.3 | Adição de 15 Léxicos | Matheus Roberto
08/04/2018 | 0.4 | Adição de 15 Léxicos | Mateus de Oliveira

## Sobre a Técnica

Trata-se de uma técnica que procura descrever os símbolos de uma linguagem.

O principal objetivo a ser perseguido pelos Engenheiros de Requisitos é a identificação de palavras ou frases peculiares ao meio social da aplicação sob estudo.

Cada símbolo é descrito com noção e impacto.

* Noção é o que significa o símbolo (denotação).
* Impacto descreve efeito/uso/ocorrência do símbolo na aplicação ou do efeito de algo na aplicação sobre o símbolo (conotação).

## Aplicação da Técnica

A equipe se dividiu de modo que contemplasse o maior número de léxicos possíveis, assim, segue abaixo os léxicos.

[A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

### A

| Autenticação <a name="autenticação"></a>|
| -- |
| **Noção:** |
|  Responsável por verificar se a matrícula do usuário existe |
| Verificar se a senha corresponde a matrícula do usuário
| Analisar se o recaptcha foi inserido corretamente
| **Impacto:** |
| O usuário não poderá ter acesso ao sistema se a autenticação falhar
| A autenticação exibe mensagens sobre possíveis erros


### B

### C

| Cadeias para a integralização curricular <a name="integralizaçãocurricular"> |
| -- |
| **Noção**
| Quantidade de matérias do tronco comum que ainda faltam serem cursadas.
| **Impacto**
| O estudante só pode [solicitar diploma](#solicitardiploma) se já tiver cursado todas as matérias do tronco comum.

| Campus <a name="campus"></a>|
| -- |
| **Noção:** |
|  Conjunto de instituições de ensino |
|  Área que compreende os edifícios e terrenos de uma universidade
|  Dentro da UNB existem 4 campus
| **Impacto:** |
|  Cada campus possuí uma localidade diferente

| Coordenador / Coordenadores <a name="coordenador"> |
| -- |
| **Noção**
| Pessoa que representa um curso em uma instituição
| Responsável por gerenciar processos que envolvem alunos de um determinado curso.
| Gerencia alocação de professores de um curso.
| Responsável pela relação entre professores, alunos  e disciplinas.
| **Impacto**
| O [coordenador](#coordenador) possibilita o trancamento de disciplinas fora do período.
| O [coordenador](#coordenador) autoriza o aproveitamento de disciplinas.
| Validar compatibilidade entre disciplinas .
| [Coordenador](#coordenador) oferece orientação sobre especialização de graduação aos alunos.
| Aluno tem processos de transferência e trancamento de matrícula justificado analizados pelo [Coordenador](#coordenador).
| O [coordenador](#coordenador) realiza o controle de professores para um curso.

| Coordenação <a name="coordenacao"> |
| -- |
| **Noção**
| Departamento que abrange os [coordenadores](#coordenador) dos cursos de um campus .
| Responsável pela análise e despacho de processos de alunos.
| Realiza a comunicação entre alunos e processos administrativos da [secretaria](#secretaria)
| **Impacto**
| A [coordenação](#coordenacao) permite que os sistemas dos cursos de uma universidade permaneçam em harmonia.
| Os professores recorrem à [coordenação](#coordenacao) para tratar de assuntos ligados às disciplinas que leciona.
| Os alunos recorrem à [coordenação](#coordenacao) para tratar de assuntos relacionados ao curso.
| A [coordenação](#coordenacao) resolve problemas físicos enfrentados por professores e alunos na alocação de salas.
| Os [coordenadores](#coordenador) conseguem comunicar entre si para gerenciar o espaço físico da universidade.

| Co-Requisitos da disciplina <a name="corequisitos"> |
| -- |
| **Noção**
| Indica que duas disciplinas devem ser cursadas no mesmo período.
| **Impacto**
| Impede a realização da função: [Matrícula em disciplina](#matricula).

| Currículo <a name="currículo"></a>|
| -- |
| **Noção:** |
|  Exibe ao usuário o conjunto de disciplinas que compõe a formação do aluno de um determinado curso |
|  Mostra a quantidade de créditos exigidos do curso, número de créditos por período e entre outras informações
| **Impacto:** |
| O usuário pode verificar todas as matérias do curso que ele deseja
| Permite que o usuário planeje toda sua vida acadêmica


| Curso <a name="curso"></a>|
| -- |
| **Noção:** |
|  Uma divisão de disciplinas para diferentes áreas |
|  É composto por um conjunto de disciplinas obrigatórias e optativas
| **Impacto:** |
|  É necessário escolher um curso para ingressar na UNB
|  O curso definirá qual será a sua formação


### D

| Departamento <a name="departamento"></a>|
| -- |
| **Noção:** |
|  O Departamento é uma divisão da instituição para efeitos de organização didática, científica, administrativa e de distribuição de pessoal |
| **Impacto:** |
|  Cada departamento possui cursos de uma área específica


### E

| Ementa <a name="ementa"> |
| -- |
| **Noção**
| Documento que define o que é ministrado em uma disciplina.
| Responsável por orientar a listagem de referências bibliográficas de um curso por um professor.
| Documentação gerada pelo professor de uma disciplina.
| **Impacto**
| Determina o fluxo de conteúdos das aulas de uma disciplina.
| Define o escopo de uma disciplina.
| Auxilia na decisão do aluno na escolha de uma disciplina optativa.

| Etapa de matrícula <a name="etapamatricula"> |
| -- |
| **Noção**
| Exibe ao usuário a data na qual deve realizar a função de [matrícula](#matricula).
| **Impacto**
| Dentro da data indicada: Libera a função de [matrícula em uma disciplina](#matricula).
| Fora da data indicada: Bloqueia a opção de se [matricular em uma disciplina](#matricula).

### F

| Fluxo <a name="fluxo"></a>|
| -- |
| **Noção:** |
|  Apresenta as disciplinas que o aluno deve pegar em cada semestre |
|  Indica as disciplinas que são optativas e obrigatórias
| **Impacto:** |
|  Dá uma visão ao aluno de quais matérias escolher em cada semestre, para conseguir sua formação em 5 anos

| Formando <a name="formando"> |
| -- |
| **Noção**
| Estudante encontra-se em seu ultimo semestre.
| Ocorre quando o estudante cumprirá todos os requisitos de créditos, permanência mínima e permanência máxima. Assim como finalizar todas as disciplinas obrigatórias neste semestre.
| **Impacto**
| Quando o Estudante se encontra em seu ultimo semestre, o sistema libera a opção de [solicitar diploma](#solicitardiploma): ESTADO - Formado.

| Formado <a name="formado"> |
| -- |
| **Noção**
| Ocorre após o [formando](#formando) cumprir todos os requisitos de sua graduação.
| **Impacto**
| Quando o Estudante se forma, o sistema bloqueia seu acesso ao matrícula web imediatamente

### G

| Graduação <a name="graduação"></a>|
| -- |
| **Noção:** |
|  Formação profissional de nível superior |
| Indica o nível do curso
| **Impacto:** |
| Ao escolher a opção graduação, o sistema irá apresentar cursos e ofertas apenas do nível de graduação
| É necessário para fazer a pós-graduação


| Grau da formação <a name="grauformacao"> |
| -- |
| **Noção**
| Nível de estudo em uma instituição.
| Responsável por diferir Graduação, Mestrado e Doutorado entre as instituições de ensino.
| Possui códigos de acordo à instituição
| **Impacto**
| [O grau da formação](#grauformacao) determina o tempo de estudo de um aluno.
| Produz diferentes limites de permanência em semestres.
| Diferencia número de créditos obrigatórios para uma formação.
| [O grau da formação](#grauformacao) define áreas de concentração de estudo.

### H

### I

| IRA <a name="IRA"> |
| -- |
| **Noção**
| Índice de Rendimento Acadêmico
| Número calculado por meio de uma fórmula que relaciona aspectos da graduação de um aluno
| Define, no meio acadêmico, o rendimento de um aluno através das horas cursadas.
| Relaciona aspectos de trancamento, meção e equivalência das disciplinas constantes no histórico escolar.
| **Impacto**
| Se aluno possui [IRA](#IRA) abaixo de 3,0 não pode participar de programas de pesquisa como o PIBIC.
| Aluno pode possuir [IRA](#IRA) máximo de 5 pontos.
| Se aluno [trancar matéria](#trancardisciplina)  durante o semestre, o [IRA](#IRA) terá a sua pontuação reduzida em aproximadamente 0,2.
| Se aluno tiver menção MM terá a pontuação do seu [IRA](#IRA) reduzida.
| Se aluno obtiver menção MI sua pontuação será reduzida em uma grande porcentagem.

| Índice de Rendimento Acadêmico <a name="indicerendimentoacademico"> |
| -- |
| **Noção**
| Conhecido também como [IRA](#IRA).
| Conjunto de cálculos que resultam em um número entre 0 e 5.
| **Impacto**
| Caso seja zerado, indica que o aluno será desligado da universidade.
| Interfere na tentativa de conseguir bolsas de projetos, entre outros fatores.
| É afetado pelas [menções](#menções) que o estudante obtém.

### J

### K

### L

| Login <a name="login"></a>|
| -- |
| **Noção:** |
|  Faz a requisição da matrícula, senha e da validação do recaptcha |
| Responsável por permitir o acesso do usuário ao sistema
| **Impacto:** |
| O sistema identifica o usuário após o login
| O usuário entra no sistema tendo acesso a todas suas informações


| Logout <a name="logout"></a>|
| -- |
| **Noção:** |
|  Funcionalidade responsável por permitir o usuário sair da sua conta |
| **Impacto:** |
| O usuário não poderá ver os seus dados sem antes logar no sistema novamente
| O usuário volta a ter as opções de um visitante no sistema


### M

| Matrícula <a name="matrícula"></a>|
| -- |
| **Noção:** |
|  Responsável por identificar um aluno na universidade |
|  A matrícula é composta por números, no qual, os 4 primeiros dígitos representam o ano e semestre de entrada
| **Impacto:** |
|  A matrícula é necessária para atribuir as menções para cada aluno
|  A matrícula é usada para fazer o login no matrícula web

| Máx. Créd. Período <a name="maxcredperiodo"> |
| -- |
| **Noção**
| Identifica a quantidade máxima de [créditos](#creditos) que um aluno pode pegar por [semestre](#semestre).
| **Impacto**
| O sistema impede de realizar a função de: [Matrícula em disciplina](#matricula), caso o estudante já tenha atingido o máximo.

| Menção de aprovação <a name="mençãoaprovação"> |
| -- |
| **Noção**
| Apresenta ao usuário seu rendimento em uma disciplina
| Pode receber o valor de [SR](#SR), [II](#II), [MI](#MI), [MM](#MM), [MS](#MS) ou [SS](#SS)
| **Impacto**
| Aumenta ou diminui o [IRA](#IRA).
| Caso o resultado seja[MM](#MM), [MS](#MS) ou [SS](#SS): A matéria entra como cursada, liberando outras que a tenham como [pré-requisito](#prerequisito), e também a quantidade de [créditos](#creditos) da disciplina é adicionada ao total do aluno.

| Min. Créd. Período <a name="maxcredperiodo"> |
| -- |
| **Noção**
| Identifica a quantidade mínima de [créditos](#creditos) que um aluno pode pegar por [semestre](#semestre).
| **Impacto**
| Caso o estudante não pegue pelo menos esta quantidade, entrará no ESTADO - condição por créditos.

### N

| Nr.Per.Opção <a name="nrperopção"> |
| -- |
| **Noção**
| Representa o [semestre](#semestre). de ingresso do aluno na faculdade.
| **Impacto**
| Observar caso esteja perto da [Permanência máxima](#permanenciamaxima) ou [Permanência mínima](#permanenciaminima) para se formar.

### O
| Oferta de disciplina <a name="oferta de disciplina"></a>|
| -- |
| **Noção:** |
|  Mostra qual o professor que irá ministrar a disciplina |
|  Apresenta o número de vagas ocupadas e disponíveis para uma disciplina
|  Apresenta os horários que as disciplinas serão ministradas e a sala
|  Identifica os alunos que não foram atendidos e exibe a fila com os nomes dos alunos e suas respectivas posições
| **Impacto:** |
| Permite que o aluno tenha uma visão da possibilidade de pegar uma matéria
| Permite ao aluno acompanhar o número de vagas que estão sobrando na disciplina


| Órgão <a name="orgao"> |
| -- |
| **Noção**
| Corresponde a um departamento ou unidade de divisão por conhecimento de uma universidade
| É responsável por uma área de conhecimento.
| Possui código único em cada instituição
| **Impacto**
| O [órgão](#orgao) determina uma área de conhecimento.
| O [órgão](#orgao) permite a classificação de áreas de concentração das disciplinas.

### P

| Posição de fluxo <a name="posicaoFluxo"> |
| -- |
| **Noção**
| Lugar em que o aluno se encontra na ordem cronológica do curso.
| Responsável por controlar o progresso de um aluno em um curso.
| Define status de um aluno em um curso .
| **Impacto**
| Se aluno ultrapassa limite de permanência em semestres de um curso, é desvinculado da assistência social UnB
| Se aluno cursa disciplinas de semestres a frente, possui [posição de fluxo](#posicaoFluxo) superior ao número de semestres.
| Se aluno está no primeiro semestre do curso não possui direito de escolher as disciplinas cursadas.

| Pós-Graduação <a name="pós-graduação"></a>|
| -- |
| **Noção:** |
|  O ensino de pós-graduação é destinado para indivíduos que já possuem diploma de graduação |
| Nível que vem após a graduação
| **Impacto:** |
| Ao escolher a opção pós-graduação, o sistema irá apresentar cursos e ofertas apenas do nível de pós-graduação
| Não é possível fazer uma pós-graduação sem antes fazer a graduação

| Permanência mínima <a name="permanenciaminima"></a>|
| -- |
| **Noção:** |
|  Índica o mínimo de [semestres](#semestres) que um aluno deve fazer para se formar.
| **Impacto:** |
| O aluno precisa ter este mínimo para realizar a função: [Solicitar Diploma](#solicitardiploma).

| Permanência máxima <a name="permanenciamaxima"></a>|
| -- |
| **Noção:** |
|  Índica o máximo de [semestres](#semestres) que um aluno pode permanecer em seu [curso](#curso).
| **Impacto:** |
| Caso o aluno exceda este valor será desligado.

| Pré-requisito da disciplina <a name="prerequisito"></a>|
| -- |
| **Noção:** |
|  Indica quais [disciplinas](#disciplinas) que o estudante deve cursar para poder ser matriculado nesta.
| **Impacto:** |
| Impede a realização da função: [Matrícula em disciplina](#matriculadisciplina) caso este pré-requisito não seja atendido

| Prioridade da disciplina<a name="prioridadedisciplina"></a>|
| -- |
| **Noção:** |
|  Caso duas [disciplinas](#disciplinas) sejam ofertadas no mesmo horário o aluno pode definir uma lista de preferências no período de [ajuste](#ajuste) de qual deseja ser matriculado.
| **Impacto:** |
| O sistema tentará matricular o aluno de acordo com sua preferência, e uma vez que matriculado na disciplina o sistema não tenta matricular na próxima.


### Q

### R

| Recaptcha <a name="recaptcha"></a>|
| -- |
| **Noção:** |
|  É composto por uma imagem com um texto e uma caixa de texto para o usuário escrever o que está na imagem |
| Aumenta a segurança do sistema
| Analisar se o recaptcha foi inserido corretamente
| Responsável por identificar se o usuário que está tentando acessar o sistema é um humano ou um robô
| **Impacto:** |
| O usuário precisa inserir o texto corretamente no recaptcha para ter acesso a sua conta


| Retirar disciplina <a name="retirardisciplina"> |
| -- |
| **Noção**
| Ato de remover uma disciplina da matrícula .
| Ocorre durante o período de matrícula quando o aluno resolve remover disciplina da lista de disciplinas matriculadas.
| Aluno verifica lista de disciplinas em matrícula vinculada.
| Aluno resolve remover disciplina.
| **Impacto**
| A disciplina não consta entre as disciplinas disponíveis por matrícula vinculada
| Se a disciplina não consta  na lista de matrícula vinculada, não é possível removê-la.
| Se aluno retira a disciplina ofertada na matrícula vínculada, pode escolher outra [turma](#turma).
| Se aluno retira a disciplina, o número de créditos no semestre é reduzido.

### S

| Secretaria <a name="secretaria"> |
| -- |
| **Noção**
| Local  em que se concentram os processos administrativos da universidade.
| Responsável por gerenciar e conectar os diversos serviços da universidade
| Fornece informações sobre transporte da universidade.
| Divulga resultados de processos seletivos de monitoria
| Fornece cronograma de atividades da universidade
| Fornece documentos à graduação e pós graduação como declaração de aluno regular
| Responde a questões relacionadas a aproveitamento de créditos e situação de alunos
| Disponibiliza serviços de processo administrativo como aproveitamento de disciplinas
| Realiza acompanhamento de processos como trancamento justificado
| **Impacto**
| A [secretaria](#secretaria) permite o acompanhamento de processos.
| O[ coordenador](#coordenador) consegue se comunicar diretamente com os alunos por meio da [secretaria](#secretaria).
| Os alunos recebem comunicados sobre os seus processos através da [secretaria](#secretaria).
| O aluno consegue informações a respeito de processos de monitoria e pode iniciar as suas atividades
| Aluno consegue realizar trancamento justificado de disciplinas por meio de abertura de processo
| Os professores podem obter reserva de salas .
| Monitores conseguem reservar salas para ministrar monitorias.
| Alunos tem acesso à informações e documentos importantes de maneira rápida.

| Semestre <a name="semestre"></a>|
| -- |
| **Noção:** |
|  Identifica a quantidade de tempo que o aluno possui dentro da universidade |
| Cada semestre dura cerca de x meses
| **Impacto:** |
| Um aluno pode ficar até 16 semestres na universidade


| Senha <a name="senha"></a>|
| -- |
| **Noção:** |
|  Chave que, juntamente com a matrícula, permite o acesso de um usuário ao sistema |
|  Responsável por garantir segurança ao sistema
| **Impacto:** |
|  Se o usuário esquecer a senha, ele pode solicitar uma nova ao sistema
|  Sem a senha não é possível logar no sistema


| Solicitar Diploma <a name="solicitardiploma"></a>|
| -- |
| **Noção**
| Tarefa realizada pelo sistema do matrícula web.
| Acontece quando aluno entra no sistema e faz o pedido ao sistema.
| Aluno é provável formando .
| Aluno visita o sistema Matrícula Web.
| Aluno realiza [pedido de diploma](#solicitardiploma).
| **Impacto**
| Aluno deve estar no semestre relativo ao limite de permanência do seu curso.
| Se aluno não se encontra no limite de permanência, não é possível solicitar o diploma.
| Se [solicitação de diploma](#solicitardiploma) for concedida, aluno se torna aluno formado no sistema.

### T

| Trancar Disciplina <a name="trancardisciplina"></a>|
| -- |
| **Noção**
| Tarefa realizada pelo sistema matrícula web
| Ocorre quando o aluno resolve interromper curso de disciplina, entra no matrícula web e solicita a tarefa ao sistema
| Aluno verifica se está matriculado na disciplina
| Aluno visita opção [trancar matrícula](#trancardisciplina) no sistema
| Aluno Seleciona a disciplina que deseja [retirar](#retirardisciplina) da sua grade horária
| **Impacto**
| A disciplina não consta entre as disciplinas que estão sendo cursadas.
| Se a disciplina não consta entre as disciplinas que estão sendo cursadas, não é possível trancá-la.
| Conta no número de Trancamentos.
| Reduz o valor do [IRA](#IRA) (Cerca de 0,2 pontos).
| Produz horário vago na grade horária.

| Turma <a name="turma"> |
| -- |
| **Noção**
| Unidade formada pelo grupo de alunos e professor de uma disciplina
| Disciplina encontra-se no currículo de um curso
| Professor é designado para uma disciplina
| Alunos de um curso geram demanda por uma disciplina
| **Impacto**
| Não há [turmas](#turma) para uma disciplina.
| Se não há [turma](#turma) para uma disciplina alunos não podem se matricular nela
| Se a [turma](#turma) de uma disciplina está cheia e não há outras, aluno não pode se matricular pelo reajuste.
| Se não há salas disponíveis na universidade, a [coordenação](#coordenacao) não pode abrir uma [turma](#turma).
| Se a [turma](#turma) ofertada possui horário que choca com outras disciplinas, o número de alunos será reduzido.

| Total de TGM <a name="totalTGM"></a>|
| -- |
| **Noção:** |
|  Indica a quantidade de vezes que um aluno realizou a função de trancamento geral de matrícula.
| **Impacto:** |
|  Informar o aluno a quantidade de Trancamentos gerais de matrícula.

| Total de TGJ <a name="totalTGJ"></a>|
| -- |
| **Noção:** |
|  Apresenta a quantidade de vezes que o estudante trancou justificadamente seu semestre.
| **Impacto:** |
|  Informar o aluno a quantidade de Trancamentos gerais justificados.

### U

### V

| Virgência do Currículo |
| -- |
| **Noção**
| Período durante o qual as definições do curso/currículo são aceitas ou utilizadas
| Conjunto de professores identificam necessidade de atualizar disciplinas de um curso
| Professores e [coordenadores](#coordenador) se unem para elaborar uma nova composição de currículo
| Conselho de professores definem uma versão estável do currículo de um curso
| Currículo é aceito e aprovado pelo MEC
| **Impacto** |
| Quando o currículo de um curso está vigente uma nova lista de disciplinas obrigatórias e optativas fica disponível
| O currículo vigente gera uma nova Oferta de disciplinas e professores alocados

### W

### X

### Y

### Z

***

#### Referências
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
