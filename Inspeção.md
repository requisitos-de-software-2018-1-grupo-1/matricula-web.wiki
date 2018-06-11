[Histórico de Revisão](Históricos-de-Revisões#inspecao)

# Inspeção

Para fazer a verificação do trabalho realizado até agora, utilizamos o método de inspeção, que segundo Fagan possui seis passos principais: Planejamento, visão Geral, preparação, inspeção, correção e Acompanhamento. Neste documento está contemplado o passo da inspeção propriamente dito. Esse tipo de abordagem, no que diz respeito à definição dos requisitos, atua na verificação de artefatos de elicitação ou não, que os envolvam, quer eles sejam produzidos por clientes, e sem uma estrutura própria, ou produzidos por Engenheiros de Software/Requisitos, o que o configura, nesse caso, como uma lista de requisitos.

Assim, o objetivo básico da aplicação de uma inspeção é verificar se o modelo de requisitos está de acordo com a notação do modelo e com o que se espera deste. No que tange a disciplina de requisitos, a equipe adotou uma metodologia própria de aplicação, como será relatado abaixo.

## Índice Analítico <a name = "indiceInspecao"></a>

  - 1 [Metodologia](#metodologiaIns)
  - 2 [Planejamento](#planejamento)
  - 3 [Preparação](#preparacao)
  - 4 [Visão Geral](#visaoGeral)
  - 5 [Inspeção](#apInspecao) 
  - 5.1 [Checklist](#checklist)
    - 5.1.1 [Pré-Rastreabilidade](#pre-rastreabilidade)
      - 5.1.1.2 [Rich Picture](#richpicture)
      - 5.1.1.3 [Argumentação](#argumentacao)
    - 5.1.2 [Priorização](#priorizacao)
      - 5.1.2.1 [MoSCoW](#moscow)
    - 5.1.3[Modelagem de Requisitos](#modelagem-de-requisitos)
      - 5.1.3.1 [Inicial](#inicial)
        - 5.1.3.1.1 [Cenário](#cenario)
        - 5.1.3.1.2 [Léxico](#lexico)
      - 5.1.3.2 [Tradicional](#tradicional)
        - 5.1.3.2.1 [Diagrama de Casos de Uso](#diagrama)
        - 5.1.3.2.2 [Especificações dos Casos de Uso](#especificacoes)
        - 5.1.3.2.3 [Documentação Suplementar](#suplementar)
      - 5.1.3.3 [Ágil](#agil)
        - 5.1.3.3.1 [Backlog do Produto](#backlog-produto)
        - 5.1.3.3.2 [Backlog da Sprint](#backlog-sprint)
      - 5.1.3.4 [Intencional](#intencional)
        - 5.1.3.4.1 [NFR Framework](#nfr)
        - 5.1.3.4.2 [iStar](#istar)
  - 6 [Correção](#correcao)
  - 7 [Referências](#inspecReferencias)
    

## 1. Metodologia <a name = "metodologiaIns"></a>

Tendo em vista a natureza das atividades da equipe destinada a realizar essa verificação, o grupo acordou a necessidade de adotar uma metodologia própria, fugindo um pouco das figuras bem estabelecidas de avaliador e inspetor, de modo que todos puderam executar esses papéis. Assim, o grupo foi separado em 3 pares e 13 de todos os documentos apresentados até então foram divididos entre eles, como é possível visualizar no planejamento.

Cada par montou o próprio checklist, de maneira que entre os dois membros um revisasse e sugerisse alterações. Estando consolidados os checklists, cada dupla aplicou individualmente o checklist nos documentos referentes e os resultados de ambos foram consolidados nos expressos abaixo. Essa dinâmica pode ser vista de modo mais pontual no [drive](https://drive.google.com/drive/folders/1rjSv8j5UpKjUcqe4ghOG6f7fXBTFAGfs). Com essa etapa concluída, houve um esforço da equipe para atualizar ou corrigir os problemas levantados. É preciso salientar que o exercício dessa atividade foi completamente aberto, de modo que uma dupla revisou também a atuação da outra.

[<-](#indiceInspecao)

## 2. Planejamento <a name="planejamento"></a>

O planejamento da inspeção se deu conforme explicitado na metodologia acima, de modo que a equipe se dividiu em duplas e cada dupla representou, nessa atividade, o papel do moderador. Assim, a inspeção foi realizada sobre artefatos gerados pela equipe a respeito do sistema matrícula web, com o objetivo de levantar possíveis erros cometidos no processo. São eles: [Rich Picture](Rich-Picture), [Argumentação](Argumentação), [MoSCoW](MoSCoW), [Cenário](Cenário), [Léxico](Léxico), [Diagrama de Casos de Uso](Diagrama-de-Casos-de-Uso), [Especificações dos Casos de Uso](Especificação-dos-Casos-de-Uso), [Documentação Suplementar](Documentação-Suplementar), [Backlog do Produto](Backlog-do-Produto), [Backlog da Sprint](Backlog-da-Sprint), [NFR Framework](NFR-Framework) e [iStar](iStar). Definiu-se que a inspeção a ser realizada utilizaria de checklists para obter as informações, como expresso na metodologia.

A alocação de recursos e pessoal envolvido se deu conforme a tabela abaixo:


| Par | Documentos
| -- | --
| Adrianne e Pedro | Rich Picture
| | Argumentação
| | MoSCoW
| | Backlog do produto
| | Backlog da sprint
| Mateus de Oliveira e Vinícius | Diagrama de Casos de Uso
| | Especificações dos Casos de Uso
| | Documentação Suplementar
| Matheus Roberto e Victor | Cenário
| | Léxico
| | NFR Framework
| | iStar

[<-](#indiceInspecao)

## 3. Visão Geral <a name="visaoGeral"></a>

A equipe possui um total de 20 artefatos, a partir dos quais pretende-se analisar os 13 principais deles de modo a procurar inconsistências e erros. O processo de inspeção a ser realizado tem como parâmetros de avaliação a adequação do artefato produzido ao modelo deste e regras estabelecidas e a adequação do documento produzido com os objetivos dentro da plataforma matrícula web. Espera-se que a equipe, desempenhando os papeis estabelecidos, possa alcançar a avaliação em sua totalidade, pontuando e corrigindo os erros, dando origem à novas versões dos artefatos. 

[<-](#indiceInspecao)

## 4. Preparação <a name="preparacao"></a>

Essa etapa consiste em um estudo por parte das duplas do grupo da parte teórica de todos os artefatos criados, para possibilitar um melhor entendimento a respeito da forma como estes funcionam a fim de aplicar as técnicas de forma mais coerente aos artefatos produzidos pelo grupo. Tendo em vista essa necessidade, as fontes de informação principais são os materiais da disciplina que serviram de apoio, inclusive, para a elaboração dos checklists.

[<-](#indiceInspecao)

## 5. Inspeção <a name="apInspecao"></a>

Como dito anteriormente, a inspeção foi realizada por meio da aplicação de checklists destinados a cada artefato a ser observado. Abaixo seguem os checklists e o resultado final da sua aplicação, advindo do consenso entre cada dupla e avaliação dos demais. 

[<-](#indiceInspecao)

## 5. Checklist <a name="checklist"></a>

### 5.1 Pré-Rastreabilidade <a name="pre-rastreabilidade"></a>

#### 5.1.1 Rich Picture <a name="richpicture"></a>

- [ ] Representação correta do modelo inicial (antes do Matricula Web)
  - [ ] Todos os atores são representados no modelo.
  - [ ] Representa o ponto de vista de apenas um ator.
  - [x] Os desenhos e representações são de fácil entendimento.
  - [ ] Demonstra requisitos de um processo de negócio.
  - [x] Todos os atores possuem funções bem explícitas.
  - [x]  Há um problema central.
  - [ ] Possui escopo do problema bem delimitado.

- [ ] Representação correta do modelo geral.
  - [ ] Todos os atores são representados no modelo.
  - [ ] Representa o ponto de vista de apenas um ator.
  - [x] Os desenhos e representações são de fácil entendimento.
  - [x] Demonstra requisitos de um processo de negócio.
  - [x] Todos os atores possuem funções bem explícitas.
  - [x]  Há um problema central.
  - [x] Possui escopo do problema bem delimitado.

- [ ] Representação correta do modelo de matrícula do aluno
  - [ ] Todos os atores são representados no modelo.
  - [x] Representa o ponto de vista de apenas um ator.
  - [x] Os desenhos e representações são de fácil entendimento.
  - [x] Demonstra requisitos de um processo de negócio.
  - [x] Todos os atores possuem funções bem explícitas.
  - [ ]  Há um problema central.
  - [x] Possui escopo do problema bem delimitado.

[<-](#indiceInspecao)

#### 5.1.2 Argumentação <a name="argumentacao"></a>

- [x] O modelo de argumentação é abrangente.
- [x] Possui legendas explicativas para fácil entendimento.
- [x] Alcançou uma conclusão consistente e racional.
- [x] Os pontos de vista controversos foram resolvidos.
- [x] É possível rastrear a origem dos argumentos.
- [x] Realiza a validação relativa de alguma situação.
- [x] Respeita a notação de argumento.
- [x] Inferências são feitas corretamente.
- [x] Conflitos entre pontos de vistas opostos estão bem representados.
- [x] Preferências geram conflito com os conflitos corretamente.

[<-](#indiceInspecao)

### 5.2 Priorização <a name="priorizacao"></a>

#### 5.2.1 MoSCoW <a name="moscow"></a>

- [x]  Contém todas os requisitos compatíveis com as histórias presentes no backlog do produto.
- [x] Possui código de identificação de requisito.
- [x] Requisito possui referência para história do backlog de produto.[Corrigido](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/MoSCoW/_compare/4d9bd200ead610b97d52ee0f3f6202fbda60b2fa)
- [x] Todas as histórias possuem priorização.
- [x] Cada história possui peso único de priorização.
- [x] Toda história utiliza o mesmo padrão de priorização.
- [x] A priorização de cada história pertence à escala Would, could, should, must.
- [x] Existe justificativa para a priorização de cada história.
- [x] Priorização foi parcialmente validada pela visão de usuários.

[<-](#indiceInspecao)

### 5.3 Modelagem de Requisitos <a name="modelagem-de-requisitos"></a>

### 5.3.1 Inicial <a name="inicial"></a>

#### 5.3.1.1 Cenário <a name="cenario"></a>

- [x] Todos os cenários possuem título.
- [x] Todos os cenários possuem objetivo.
- [ ] Todos os usuários estão devidamente definidos.
- [ ] É possível distinguir os usuários do sistema (Aluno graduação e pós-graduação).
- [x] Todos os atores estão devidamente definidos.

- [ ] Todos os cenários foram adicionados.
  - [ ] Mudar a senha.
  - [ ] Reajuste com o Coordenador.
  - [x] Filtrar Disciplina por horário disponível. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/5db19c70f044ddefb30d9df3dd5e730cb0ff836d)
  - [ ] Solicitação de mudança de curso.
  - [ ] Visualizar menções.
  - [x] Visualizar todas as disciplinas optativas do curso. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/1823415d2c97a378559496335c41f54be0867ea5)
  - [x] Visualizar todas as disciplinas obrigatórias do curso. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/1823415d2c97a378559496335c41f54be0867ea5)
  - [x] Visualizar Fluxo. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/1823415d2c97a378559496335c41f54be0867ea5)
  - [ ] Verificar Alunos não atendidos por falta de vagas.
  - [ ] Visualizar posição no fluxo.
  - [ ] Visualizar turno da disciplina.

- [ ] Todos os cenários possuem nomes significativos
  - [ ] Cenário 001 -> Cursar Disciplina (Sugestão: Alterar para matricular em disciplina).
  - [ ] Cenário 004 -> Almoçar no Restaurante Universitário (Sugestão: Saldo RU).
  - [ ] Cenário 027 -> Visualizar Dados (Sugestão: Alterar para visualizar dados pessoais).

- [ ] Todas as tags para os léxicos estão presentes no cenário.
  - [x] graduação. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] coordenador. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] coordenação. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] créditos exigidos. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] currículo. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] disciplinas obrigatórias. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] falta de vaga. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] fluxo. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] histórico escolar. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] IRA/Índice de rendimento acadêmico. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [x] lista de espera. [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Cen%C3%A1rio/_compare/a870100cf606ba8185affc79b05c1887e4c3805a)
  - [ ] logout.
  - [ ] oferta de disciplinas.
  - [ ] quadro de resumo.
  - [ ] reCAPTCHA.
  - [ ] secretaria.
  - [ ] senha.
  - [ ] trancamento geral.

- [x] Links para os léxicos estão disponíveis.

- [ ] Corrigir erros de digitação.
  - [ ] grade horário.

[<-](#indiceInspecao)

#### 5.3.1.2 Léxico <a name="lexico"></a>

- [x] Existe uma quantidade significante de léxicos, visto o tamanho do universo de informações e domínio da aplicação.
- [ ] Léxicos possuem ‘noção’ detalhada e auto explicativa.
- [ ] Léxicos possuem ‘impactos’ identificando todas as ocorrências do léxico no domínio da aplicação.
- [ ] Existe pelo menos 1 sinônimo (plural) para cada léxico.
- [x] Não existe definição de impacto no campo de noção.
- [ ] Todas as ocorrências de cada léxicos estão devidamente referenciadas (links) no corpo do documento.
- [ ] Todas as ocorrências dos léxicos no corpo do documento de cenários estão devidamente referenciadas (links).
- [x] Não existe redundância e/ou conflitos de léxicos.
- [ ] Corrigir erros de ortografia e erros gramaticais nos textos.

[<-](#indiceInspecao)

### 5.3.2 Tradicional <a name="tradicional"></a>

#### 5.3.2.1 Diagrama de Casos de Uso <a name="diagrama"></a>

- [ ] Todos os casos de uso especificados se encontram no diagrama.
- 5 casos de uso não se encontram no diagrama.
- [ ] Todos os atores identificados na especificação se encontram no diagrama.
- Não, o coordenador, visitante e secretaria não se encontram no diagrama.
- [x] As relações de include e extends foram utilizadas corretamente.
- [ ] Está condizente com os cenários.
- [ ] O diagrama de cada escopo do projeto está definido.
- Adicionar novos diagramas para funcionalidades específicas.

#### 5.3.2.2 Especificações dos Casos de Uso <a name="especificacoes"></a>

- [ ] Todos os casos de uso estão especificados.
  - Há casos de uso faltantes.
- [x] Todos os casos de uso possuem tags.
- [x] Os casos de uso seguem um padrão de numeração.
  - Há Fluxos Alternativos com a numerações erradas.
  - [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especificação-dos-Casos-de-Uso/_compare/4fb7dc6958de80fb4943ffe394de97ab06b83c7e...17452b17233a529c233374efb477d48f9e6fb539)
- [x] Todos os nomes dos casos de uso estão padronizados.
  - Há nomes diferentes.
  - [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especificação-dos-Casos-de-Uso/_compare/fab396070524a64fe6e5d1ff65da7e1f54eb7207...4fb7dc6958de80fb4943ffe394de97ab06b83c7e)
- [x] Todos os tópicos seguem o mesmo padrão de estilo.
  - O tópico de “breve descrições” possui diferença de estilos em certos casos de uso.
  - [Correção](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especificação-dos-Casos-de-Uso/_compare/17452b17233a529c233374efb477d48f9e6fb539...38c41eb794f9833a73b9985025a792b43777fb85)
- [x] O nome dos atores se encontram padronizados.
- [ ] Todas as Pós condições indicam exatamente onde o sistema deve seguir após o caso de uso.
  - Algumas pós condições não se encontram descritas.
- [x] Os fluxos alternativos, de exceção e básicos se encontram devidamente indexados.

[<-](#indiceInspecao)

#### 5.3.2.3 Documentação Suplementar <a name="suplementar"></a>

- [X] A especificação suplementar segue o modelo FURPS+.
- [ ] Os requisitos não funcionais estão bem definidos.
- Falta falar sobre manutenibilidade.
- [ ] Todos os requisitos não funcionais possuem suas necessidades definidas.
- Há tópicos que necessitam de uma definição mais aprofundada.
- [ ] Todos os tópicos estão bem definidos e enumerados.
- Há tópicos com necessidade de sub tópicos.

[<-](#indiceInspecao)

### 5.3.3 Ágil <a name="agil"></a>

#### 5.3.3.1 Backlog do Produto <a name="backlog-produto"></a>

- [x] Todas as histórias estão representadas seguindo um padrão de escrita.
- [x] As histórias são especificadas tendo em vista o que e não como fazer.
- [x] Os épicos são especificados tendo em vista o que e não como fazer.
- [x] Descrição das tarefas inicializa com verbos.
- [x] Existem épicos.
- [ ] Existem features.
- [x] As histórias são separadas por tema.
- [ ] Existem tasks para as histórias.
- [x] Não existem tarefas sem tema.
- [x] A descrição dos temas, épicos e histórias de usuários e tarefas são coerentes.
- [ ] As histórias possuem códigos de especificação (ex: US01)

[<-](#indiceInspecao)

#### 5.3.3.2 Backlog da Sprint <a name="backlog-sprint"></a>

- [x] Os itens do backlog da Sprint encontram-se no backlog do produto.
- [x] Os itens do backlog da Sprint foram escolhidos conforme prioridades.
- [x] Os itens do backlog da Sprint estão pontuados.
- [x] Possui indicação informando se item é dívida técnica.
- [x] O número de pontos do backlog da sprint condiz com o velocity da equipe.
- [ ] O código da história no backlog da Sprint corresponde ao código do backlog do produto.

[<-](#indiceInspecao)

### 5.3.4 Intencional <a name="intencional"></a>

#### 5.3.4.1 NFR Framework <a name="nfr"></a>

- [x] Todos os requisitos não funcionais possuem softgoal.
- [x] Todas as softgoals e operacionalizações possuem labels.
- [ ] Softgoals devem possuir nomes claros (Ex.: Bom desempenho != Desempenho).
- [ ] Impactos entre softgoals devem ser incluídas (Ex.: Suportabilidade afeta Usabilidade).
- [ ] Uso de claims para comentar impactos gerados de uma softgoal para outra.
- [ ] Operacionalizações no softgoal de Interface [Sistema] devem enumerar ações concretas a ser realizadas.
- [ ] Impactos devem ser de um único tipo de operacionalizações/softgoals para softgoals (Ex.: Contribuição AND não pode existir junto com +).
- [ ] As contribuições (impactos positivos ou negativos, ou mesmo as contribuições OR ou AND) precisam existir, ou seja, não pode haver ligação sem um impacto.

[<-](#indiceInspecao)

#### 5.3.4.1 iStar <a name="istar"></a>

- [x] Os atores estão bem definidos.
- [x] Hardgoal estão bem definidos.
- [x] Softgoal estão bem definidos.
- [x] As tasks estão bem definidas.
- [x] Associação entre atores estão bem definidas.
- [x] Links de dependência estão bem definidos.
- [ ] Tasks devem estar ligadas à alguma hardgoal ou softgoal, não podendo estar ‘soltas’ no diagrama.
- [ ] Todas as dependência de um ator devem estar descritas e
detalhadas no SR do mesmo.
- [ ] Geralmente, pode existir um recurso logo após uma hardgoal
que exija ação direta de um dos atores envolvidos.
- [ ] Todas as labels devem ter textos claros e concisos.
- [ ] Utiliza o conceito de herança (Ex.: De aluno de graduação para aluno de pós-graduação).
- [ ] O maior número possível de impactos de tarefas em softgoals deve estar presente no diagrama.

[<-](#indiceInspecao)

## 6 Correção 

Conforme aplicação do questionário obtermos os seguintes pontos a serem melhorados : 

| Artefato | Aspectos a serem melhorados ou corrigidos
| -- | --
| Rich Picture Modelo Inicial | * Representar atores faltantes 
| | * Dar foco maior aos processos importantes para o negócio
| | * Dar um sentido maior de fluxo 
| Rich Picture Modelo Geral| * Representar atores faltantes 
| | * Criar richpictures mais específicos
| Rich Picture Matrícula do Aluno| * Representar atores faltantes 
| | * Representar um problema central 
| Argumentação | * Sem inconsistências observadas, mas seria interessante a elaboração de outros
| MoSCoW | * Adicionar rastreabilidade requisito e história do backlog do produto
| Backlog do produto | * Representar features que sejam necessárias 
| | * Adicionar tasks às histórias
| | * Adicionar código de identificação às histórias de usuário 
| Backlog da sprint | * Corrigir correspondência entre código da história no backlog do produto e da sprint 
| Diagrama de Casos de Uso | * Especificar os 5 casos de uso que não se encontram no diagrama 
| | * Adicionar os atores coordenador, visitante e secretaria ao diagrama
| | * Fazer modificações para produzir equivalência com os cenários produzidos
| | * Adicionar novos diagramas para funcionalidades específicas
| Especificações dos Casos de Uso | * Adicionar casos de uso que estão faltando
| | * Padronizar as descrições
| | * Descrever pós condições faltantes
| Documentação Suplementar | * Adicionar requisitos de manutenabilidade
| | * Aprofundar descrição de alguns requisitos
| | * Adicionar subtópicos para melhor organização
| Cenário | * Definir usuários faltantes
| | * Distinguir usuários que exercem funções diferentes no sistema
| | * Adicionar cenários faltantes :  Mudar a senha, Reajuste com o Coordenador, Filtrar Disciplina por horário disponível, Solicitação de mudança de curso, Visualizar menções, Verificar Alunos não atendidos por falta de vagas, Visualizar posição no fluxo, Visualizar turno da disciplina
| | * Melhorar denominação de alguns cenários
| | * Adicionar links para os léxicos faltantes: logout, oferta de disciplinas, quadro de resumo, reCAPTCHA, secretaria, senha e trancamento geral
| | * Corrigir erros de digitação
| Léxico | * Detalhar noção dos léxicos
| | * Atualizar impactos englobando todas as ocorrências do mesmo na aplicação
| | * Adicionar versão plural dos léxicos
| | * Referenciar ocorrências de cada léxico no próprio documento
| | * Referenciar léxicos faltantes nos cenários
| NFR Framework | * Colocar nomes mais claros em softgoals
| | * Incluir impactos faltantes entre softgoals
| | * Adicionar Claims sobre altos impactos
| | * Enumerar Operacionalizações no softgoal de Interface [Sistema], indicando ações concretas a ser realizadas
| | * Homogeneizar uso de ands e ors entre tipos de operacionalizações e softgoals
| iStar | * Conectar tasks que não estejam ligadas à  nenhuma hardgoal ou softgoal
| | * Colocar dependências faltantes dos atores
| | * Clarificar os textos das labels 
| | * Adicionar herança necessária

Tendo isso em mente, a equipe destinou um esforço para refatoração dos artefatos. A parte de acompanhamento consiste em apenas uma fase após a inspeção, referente à entrega do trabalho final para a disciplina de requisitos, motivadora do desenvolvimento de todos os artefatos apresentados nesse github.

[<-](#indiceInspecao)

#### Referências <a name="inspecReferencias"></a>

  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 22. 2018. 53 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.

  * [2]   Importância da validação e da verificação. Disponível em : <https://www.devmedia.com.br/a-importancia-da-validacao-e-da-verificacao/24559> 

[**Drive do artefato**](https://drive.google.com/open?id=1ONjm1mgpvbHTXtS-X0ywv8qxTU9VVymeB67Ac_wyfWs)