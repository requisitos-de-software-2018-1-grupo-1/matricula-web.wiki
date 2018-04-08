## Histórico de Revisões

Data | Versão | Descrição | Autor |
-- | -- | -- | --
05/04/2018 | 0.0 | Criação do Documento | Vinícius Cantuária
07/04/2018 | 0.1 | Adição de 5 diferentes cenários | Adrianne Alves

## Sobre a Estratégia

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou fluxo.

Faz uso de algumas abstrações específicas. São elas:

* Título
* Metas/Objetivos
* Contexto
* Ator(es)
* Recursos
* Episódios
* Restrições
* Exceções

## Aplicação da Estratégia

A equipe se dividiu de modo que contemplasse o mínimo de cinco cenários por pessoa, assim, segue abaixo os cenários e seus devidos produtores.

### Cenários produzidos por Adrianne

| Cenário 001 |
| -- |
| **Título :**  Cursar Disciplina
| **Objetivo :** Se matricular em uma disciplina
| **Contexto :**  Período de matrícula da UnB, necessário possuir vínculo de graduação ou pós graduação com a instituição além de ter vaga na disciplina de interesse, 
| **Atores :** Aluno e Coordenador do curso.
| **Recursos :** Vaga na disciplina, disponibilidade de horário no quadro horário do aluno, computador, internet, tempo.
| **Restrição :** Disciplina possuir horário agradável para o aluno.
| **Exceção :** Choque de horário entre a disciplina ofertada e outra presente no quadro horário do aluno.
| **Episódios :**
|                * Aluno CHECA PERÍODO DE MATRÍCULA
|                * Aluno ENTRA NO MATRÍCULA WEB
|                * Aluno REALIZA LOGIN
|                * Aluno ACESSA MATRÍCULA VINCULADA
|                * Se disciplina encontra-se na lista, o Aluno CONFIRMA MATRÍCULA ou RECUSA MATRÍCULA na disciplina
|                * Se disciplina não foi ofertada na lista de matrícula vínculada, ALUNO ADICIONA DISCIPLINA
|                * Aluno VERIFICA RESULTADO,
|                * Se solicitação de matrícula em disciplina não foi aceita por falta de vaga, ALUNO CONFIRMA LISTA DE ESPERA.
|                * Se aluno não foi chamado, aluno vai até o coordenador
|                * Se aluno ainda há vaga em alguma turma da disciplina, COORDENADOR MATRICULA ALUNO

| Cenário 002 |
| -- |
| **Título :**  Solicitar Diploma
| **Objetivo :**  Obter Diploma de conclusão de curso
| **Contexto :**  Aluno apresentou e recebeu resultado da matéria de Trabalho de Conclusão de Curso II no fim de semestre , necessário ter cursado todas as disciplinas obrigatórias e  cumprir os créditos exigidos para conclusão.
| **Atores :** Aluno e secretaria da UnB.
| **Recursos :** total de créditos cursados, tempo
| **Restrição :** Sistema deve processar rapidamente o pedido.
| **Exceção :** Falta horas complementares ou créditos de extensão
| **Episódios :**
|                * Aluno ACESSA MATRÍCULA WEB
|                * Aluno REALIZA LOGIN
|                * Aluno CHECA CUMPRIMENTO DE CARGA HORÁRIA OBRIGATÓRIA
|                * Aluno CHECA CUMPRIMENTO DE CARGA HORÁRIA OPTATIVA
|                * Aluno CHECA CUMPRIMENTO DE CRÉDITOS DE EXTENSÃO  
|                * Se cumprir com os requisitos, ALUNO SOLICITA DIPLOMA
|                * Se não cumprir requisitos, aluno procura a coordenação
|                * Se faltar carga horária, aluno prolonga um semestre para cumprir com o requisto
|                * Se carga horária estiver completa, aluno abre um processo na secretaria

| Cenário 003 |
| -- |
| **Título :**  Trancamento Geral de matrícula
| **Objetivo :** Desfazer vínculo com Universidade
| **Contexto :**  Qualquer época do semestre, necessário apenas possuir vínculo de graduação ou pós graduação com a instituição
| **Atores :** Aluno e Coordenação
| **Recursos :** Computador, Internet, tempo
| **Restrição :** Não identificado
| **Exceção :** Queda do sistema, falta de internet, falta de energia
| **Episódios :**
|                * Aluno decide se afastar da universidade
|                * Aluno ENTRA NO MATRÍCULA WEB
|                * Aluno REALIZA LOGIN
|                * Aluno TRANCAMENTO GERAL
|                * Aluno reflete sobre a decisão
|                * Aluno clica no botão 'Trancamento Geral'

| Cenário 004 |
| -- |
| **Título :**  Almoçar no Restaurante Universitário
| **Objetivo :** Visualizar Saldo do Restaurante Universitário
| **Contexto :**  Horário de alguma das três principais refeições ( café da manhã, almoço e janta) , é preciso possuir vínculo de graduação ou pós graduação com a instituição deensino
| **Atores :** Aluno
| **Recursos :** Celular ou computador com internet, tempo
| **Restrição :**  Internet precisa estar veloz
| **Exceção :** Queda do sistema matrícula Web, falta de internet ou falta de energia
| **Episódios :**
|                * Aluno se recorda de alguma refeição cujo horário está chegando
|                * Aluno ENTRA NO MATRÍCULA WEB
|                * Aluno REALIZA LOGIN
|                * Aluno visualiza "Saldo do RU"
|                * Se possui saldo acima de 2,50 o aluno poderá consumir uma refeição, senão é preciso que se dirija ao caixa para recarregar *

| Cenário 005 |
| -- |
| **Título :**  Decidir quais disciplinas adicionar no reajuste de matrícula
| **Objetivo :** Visualizar quadro Horário e oferta de disciplinas
| **Contexto :**  Período de reajuste online de matrícula, necessário possuir vínculo com a universidade e não ter ultrapassado o número máximo de créditos permitido no semestre.
| **Atores :** Aluno
| **Recursos :** Celular ou computador com internet, tempo
| **Restrição :**  Disciplinas desejadas não chocarem com o horário das disciplinas já matriculadas
| **Exceção :** Queda do sistema matrícula Web, falta de internet ou falta de energia, cancelamento de turmas e disciplinas.
| **Episódios :**
|                * Aluno deseja ADICIONAR MATÉRIAS ao seu semestre
|                * Aluno não sabe que matéria adicionar
|                * Aluno ENTRA NO MATRÍCULA WEB
|                * Aluno REALIZA LOGIN
|                * Aluno VISUALIZA OFERTA DE DISCIPLINAS
|                * Aluno seleciona matérias desejadas
|                * Aluno descreve relação de matérias
|                * Aluno VISUALIZA QUADRO HORÁRIO
|                * Se disciplina desejada se encaixa em seu quadro horário, Aluno SOLICITA MATRÍCULA na disciplina.
|                * Se disciplina não se encaixa em seu quadro horário, Aluno PROCURA POR DISCIPLINA que não esteja entre as listadas.

***

#### Referências
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
