## Histórico de Revisões

Data | Versão | Descrição | Autor |
-- | -- | -- | --
05/04/2018 | 0.0 | Criação do Documento | Vinícius Cantuária
07/04/2018 | 0.1 | Adição de 15 léxicos | Adrianne Alves

## Sobre a Técnica

Trata-se de uma técnica que procura descrever os símbolos de uma linguagem.

O principal objetivo a ser perseguido pelos Engenheiros de Requisitos é a identificação de palavras ou frases peculiares ao meio social da aplicação sob estudo.

Cada símbolo é descrito com noção e impacto.

* Noção é o que significa o símbolo (denotação).
* Impacto descreve efeito/uso/ocorrência do símbolo na aplicação ou do efeito de algo na aplicação sobre o símbolo (conotação).

## Aplicação da Técnica

A equipe se dividiu de modo que contemplasse o maior número de léxicos possíveis, assim, segue abaixo os léxicos e seus devidos produtores.

### Léxicos produzidos por Adrianne

| Trancar Disciplina |
| -- |
| **Noção:** |
|  Tarefa realizada pelo sistema matrícula web |
| * Ocorre quando o **aluno** resolve interromper curso de disciplina, entra no matrícula web e solicita a tarefa ao sistema
| * Aluno verifica se está matriculado na disciplina
| * Aluno visita opção 'trancar matrícula' no sistema
| * Aluno Seleciona a disciplina que deseja retirar da sua grade horária
| **Impacto:** |
| * A disciplina não consta entre as disciplinas que estão sendo cursadas.
| * Se a disciplina não consta entre as disciplinas que estão sendo cursadas, não é possível trancá-la.
| * Conta no número de Trancamentos.
| * Reduz o valor do IRA (Cerca de 0,2 pontos).
| * Produz horário vago na grade horária.

| Virgência do Currículo |
| -- |
| **Noção:**
| * Período durante o qual as definições do curso/currículo são aceitas ou utilizadas
| * Conjunto de professores identificam necessidade de atualizar disciplinas de um curso
| * Professores e coordenadores se unem para elaborar uma nova composição de currículo
| * Conselho de professores definem uma versão estável do currículo de um curso
| * Currículo é aceito e aprovado pelo MEC
| **Impacto:** |
| *  Quando o currículo de um curso está vigente uma nova lista de disciplinas obrigatórias e optativas fica disponível
| *  O currículo vigente gera uma nova Oferta de disciplinas e professores alocados

| Solicitar Diploma |
| -- |
| **Noção:**
| * Tarefa realizada pelo sistema do matrícula web.
| * Acontece quando aluno entra no sistema e faz o pedido ao sistema.
| * Aluno é provável formando .
| * Aluno visita o sistema Matrícula Web.
| * Aluno realiza pedido de diploma.
| **Impacto:** |
| * Aluno deve estar no semestre relativo ao limite de permanência do seu curso.
| * Se aluno não se encontra no limite de permanência, não é possível solicitar o diploma.
| * Se solicitação de diploma for concedida, aluno se torna aluno formado no sistema.

| Grau da formação |
| -- |
| **Noção:**
| * Nível de estudo em uma instituição.
| *  Responsável por diferir Graduação, Mestrado e Doutorado entre as instituições de ensino.
| *  Possui códigos de acordo à instituição
| Impacto: |
| * O grau da formação determina o tempo de estudo de um aluno.
| * Produz diferentes limites de permanência em semestres.
| * Diferencia número de créditos obrigatórios para uma formação.
| * O grau da formação define áreas de concentração de estudo.

| Ementa |
| -- |
| **Noção:**
| * Documento que define o que é ministrado em uma disciplina.
| * Responsável por orientar a listagem de referências bibliográficas de um curso por um professor.
| * Documentação gerada pelo professor de uma disciplina.
| **Impacto:**
| *  Determina o fluxo de conteúdos das aulas de uma disciplina.
| *  Define o escopo de uma disciplina.
| *  Auxilia na decisão do aluno na escolha de uma disciplina optativa.

| Retirar disciplina|
| -- |
| **Noção:**
| * Ato de remover uma disciplina da matrícula .
| * Ocorre durante o período de matrícula quando o aluno resolve remover disciplina da lista de disciplinas matriculadas.
| * Aluno verifica lista de disciplinas em matrícula vinculada.
| * Aluno resolve remover disciplina.
| Impacto:
| * A disciplina não consta entre as disciplinas disponíveis por matrícula vinculada
| * Se a disciplina não consta  na lista de matrícula vinculada, não é possível removê-la.
| * Se aluno retira a disciplina ofertada na matrícula vínculada, pode escolher outra turma.
| * Se aluno retira a disciplina, o número de créditos no semestre é reduzido.

| Órgão |
| -- |
| **Noção:**
| *  Corresponde a um departamento ou unidade de divisão por conhecimento de uma universidade
| *  É responsável por uma área de conhecimento.
| *  Possui código único em cada instituição
| **Impacto:**
| * O órgão determina uma área de conhecimento.
| * O órgão permite a classificação de áreas de concentração das disciplinas.

| Secretaria |
| -- |
| Noção: |
| * Local  em que se concentram os processos administrativos da universidade.
| * Responsável por gerenciar e conectar os diversos serviços da universidade
| * Fornece informações sobre transporte da universidade.
| * Divulga resultados de processos seletivos de monitoria
| * Fornece cronograma de atividades da universidade
| * Fornece documentos à graduação e pós graduação como declaração de aluno regular
| * Responde a questões relacionadas a aproveitamento de créditos e situação de alunos
| * Disponibiliza serviços de processo administrativo como aproveitamento de disciplinas
| * Realiza acompanhamento de processos como trancamento justificado
| **Impacto:**
| *  A secretaria permite o acompanhamento de processos.
| *  O coordenador consegue se comunicar diretamente com os alunos por meio da secretaria.
| *  Os alunos recebem comunicados sobre os seus processos através da secretaria.
| *  O aluno consegue informações a respeito de processos de monitoria e pode iniciar as suas atividades
| *  Aluno consegue realizar trancamento justificado de disciplinas por meio de abertura de processo
| *  Os professores podem obter reserva de salas .
| *  Monitores conseguem reservar salas para ministrar monitorias.
| *  Alunos tem acesso à informações e documentos importantes de maneira rápida.

| Coordenador / Coordenadores|
| -- |
| **Noção:**
| * Pessoa que representa um curso em uma instituição
| * Responsável por gerenciar processos que envolvem alunos de um determinado curso.
| * Gerencia alocação de professores de um curso.
| *  Responsável pela relação entre professores, alunos  e disciplinas.
| **Impacto:**
| * O coordenador possibilita o trancamento de disciplinas fora do período.
| * O coordenador autoriza o aproveitamento de disciplinas.
| * Validar compatibilidade entre disciplinas .
| * Coordenador oferece orientação sobre especialização de graduação aos alunos.
| *  Aluno tem processos de transferência e trancamento de matrícula justificado analizados pelo Coordenador.
| * O coordenador realiza o controle de professores para um curso.

| Coordenação |
| -- |
| **Noção:**
| * Departamento que abrange os coordenadores dos cursos de um campus .
| * Responsável pela análise e despacho de processos de alunos.
| * Realiza a comunicação entre alunos e processos administrativos da secretaria
| **Impacto:**
| * A coordenação permite que os sistemas dos cursos de uma universidade permaneçam em harmonia.
| * Os professores recorrem à coordenação para tratar de assuntos ligados às disciplinas que leciona.
| * Os alunos recorrem à coordenação para tratar de assuntos relacionados ao curso.
| * A coordenação resolve problemas físicos enfrentados por professores e alunos na alocação de salas.
| * Os coordenadores conseguem comunicar entre si para gerenciar o espaço físico da universidade.

| Turma |
| -- |
| **Noção:**
| * Unidade formada pelo grupo de alunos e professor de uma disciplina
| * Disciplina encontra-se no currículo de um curso
| * Professor é designado para uma disciplina
| * Alunos de um curso geram demanda por uma disciplina
| **Impacto:**
| * Não há turmas para uma disciplina.
| * Se não há turma para uma disciplina alunos não podem se matricular nela
| * Se a turma de uma disciplina está cheia e não há outras, aluno não pode se matricular pelo reajuste.
| * Se não há salas disponíveis na universidade, a coordenação não pode abrir uma turma.
| * Se a turma ofertada possui horário que choca com outras disciplinas, o número de alunos será reduzido.

| IRA |
| -- |
| **Noção:**
| * Índice de Rendimento Acadêmico
| * Número calculado por meio de uma fórmula que relaciona aspectos da graduação de um aluno
| * Define, no meio acadêmico, o rendimento de um aluno através das horas cursadas.
| * Relaciona aspectos de trancamento, meção e equivalência das disciplinas constantes no histórico escolar.
| **Impacto:**
| * Se aluno possui IRA abaixo de 3,0 não pode participar de programas de pesquisa como o PIBIC.
| * Aluno pode possuir IRA máximo de 5 pontos.
| * Se aluno trancar matéria  durante o semestre, o IRA terá a sua pontuação reduzida em aproximadamente 0,2.
| * Se aluno tiver menção MM terá a pontuação do seu IRA reduzida.
| * Se aluno obtiver menção MI sua pontuação será reduzida em uma grande porcentagem.

| Posição de fluxo |
| -- |
| **Noção:**
| * Lugar em que o aluno se encontra na ordem cronológica do curso.
| * Responsável por controlar o progresso de um aluno em um curso.
| * Define status de um aluno em um curso .
| **Impacto:**
| *  Se aluno ultrapassa limite de permanência em semestres de um curso, é desvinculado da assistência social UnB
| *  Se aluno cursa disciplinas de semestres a frente, possui posição de fluxo superior ao número de semestres.
| *  Se aluno está no primeiro semestre do curso não possui direito de escolher as disciplinas cursadas.

***

#### Referências
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
