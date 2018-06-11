[Histórico de Revisão](Históricos-de-Revisões#validacao)

## Validação

A validação de software diz respeito à adequação ou não do produto ao desejo do usuário. Quando se trata de sistemas, os testes são conhecidos como uma forma de validação. Mas, a título dessa atividade, visto que propõe-se a validar artefatos, a mesma será realizada por meio da análise dos pontos de vistas por dupla. No tópico 1 está explícita a metodologia adotada pela equipe.

## Índice Analítico <a name="indiceValida"></a>
  - 1 [Metodologia](#validaMetodologia)
  - 2 [Validações Parciais](#parcial)
    - 2.1 [Pré-Rastreabilidade](#pre-rastreabilidade)
      - 2.1.1 [Rich Picture](#richpicture)
        - 2.1.1.1 [Ponto de Vista 1](#pv1rich)
        - 2.1.1.2 [Ponto de Vista 2](#pv2rich)
        - 2.1.1.3 [Colapso dos pontos de vistas](#colapsosrich)
      - 2.1.2 [Argumentação](#argumentacao)
        - 2.1.2.1 [Ponto de Vista 1](#pv1Argumentacao)
        - 2.1.2.2 [Ponto de Vista 2](#pv2Argumentacao)
        - 2.1.2.3 [Colapso dos pontos de vistas](#colapsoArgumentacao)
    - 2.2 [Priorização](#priorizacao)
      - 2.2.1 [Moscow](#moscow)
        - 2.2.1.1 [Ponto de Vista 1](#pv1Moscow)
        - 2.2.1.2 [Ponto de Vista 2](#pv2Moscow)
        - 2.2.1.3 [Colapso dos pontos de vistas](#colapsoMoscow)
    - 2.3 [Modelagem de Requisitos](#modelagem-de-requisitos)
      - 2.3.1 [Inicial](#incial)
        - 2.3.1.1 [Cenário](#cenarios)
          - 2.3.1.1.1 [Ponto de Vista 1](#pv1Cenario)
          - 2.3.1.1.2 [Ponto de Vista 2](#pv2Cenario)
          - 2.3.1.1.3 [Colapso dos pontos de vistas](#colapsoCenario)
        - 2.3.1.2 [Léxicos](#lexicos)
          - 2.3.1.2.1 [Ponto de Vista 1](#pv1Lexicos)  
          - 2.3.1.2.2 [Ponto de Vista 2](#pv2Lexicos)
          - 2.3.1.2.3 [Colapso dos pontos de vistas](colapsoLexicos)
      - 2.3.2 [Tradicional](#tradicional)
        - 2.3.2.1 [Diagrama de Casos de Uso](#diagrama)
          - 2.3.2.1.1 [Ponto de Vista 1](#pv1Diagrama)   
          - 2.3.2.1.2 [Ponto de Vista 2](#pv2Diagrama)  
          - 2.3.2.1.3 [Colapso dos pontos de vistas](#colapsoDiagrama)
        - 2.3.2.2 [Especificações dos Casos de Uso](#especificacoes)
          - 2.3.2.2.1 [Ponto de Vista 1](#pv1Especificacao)
          - 2.3.2.2.2 [Ponto de Vista 2](#pv2Especificacao)
          - 2.3.2.2.3 [Colapso dos pontos de vistas](#colapsoEspecificacao)
        - 2.3.2.3 [Documentação Suplementar](#suplementar)
          - 2.3.2.3.1 [Ponto de Vista 1](#pv1DocumentacaoSuplementar)
          - 2.3.2.3.2 [Ponto de Vista 2](#pv2DocumentacaoSuplementar)
          - 2.3.2.3.3 [Colapso dos pontos de vistas](#colapsoDocumentacaoSuplementar)
      - 2.3.3 [Ágil](#agil)
        - 2.3.3.1 [Backlog do Produto](#backlog-produto)
          - 2.3.3.1.1 [Ponto de Vista 1](#pv1BacklogProduto)  
          - 2.3.3.1.2 [Ponto de Vista 2](#pv2BacklogProduto)  
          - 2.3.3.1.3 [Colapso dos pontos de vistas](#colapsoBacklogProduto)  
        - 2.3.3.2 [Backlog da Sprint](#backlog-sprint)
          - 2.3.3.2.1 [Ponto de Vista 1](#pv1BacklogSprint)  
          - 2.3.3.2.2 [Ponto de Vista 2](#pv2BacklogProduto)  
          - 2.3.3.2.3 [Colapso dos pontos de vistas](#colapsoBacklogProduto)  
      - 2.3.4 [Intencional](#intencional)
        - 2.3.4.1 [NFR Framework](#nfr)
          - 2.3.4.1.1 [Ponto de Vista 1](#pv1Nfr)   
          - 2.3.4.1.2 [Ponto de Vista 2](#pv2Nfr)   
          - 2.3.4.1.3 [Colapso dos pontos de vistas](#colapsoNfr)   
        - 2.3.4.2 [iStar](#istar)
          - 2.3.4.2.1 [Ponto de Vista 1](#pv1Istar)    
          - 2.3.4.2.2 [Ponto de Vista 2](#pv2Istar)    
          - 2.3.4.2.3 [Colapso dos pontos de vistas](#colapsoIstar)    
  - 3 [Referências](#validaReferencias)  

## 1 Metodologia <a name="validaMetodologia"></a>

Dado que o processo de validação é complexo e deve ser realizado pelos próprios usuários ao longo de um tempo considerável, a equipe irá desenvolver uma validação parcial, fundamentada por pontos de vistas diferentes. Para isso, a equipe será dividida em duplas e, assim como realizado no processo de verificação, cada componente deverá expor o seu ponto de vista a respeito de cada artefato pelo qual ficou responsável, abrangendo algumas das versões produzidas, a critério de cada dupla. O resultado deste processo é a consolidação destes pontos de vistas, gerando uma validação parcial final, por assim dizer.

Dentro dos 20 artefatos disponíveis, foram escolhidos 12 principais para validar, conforme expresso na alocação contida na tabela abaixo.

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

Em casos em que os observadores não estavam presentes os pontos de vistas foram feitos por um integrante com dois diferentes viés : Positivamente e negativamente. Além disso, os pontos principais a serem avaliados foram : Totalidade do artefato em termos de abrangência, relação com as regras de negócio, clareza e relevância para o cliente e para o sistema.

[Retornar ao Índice](#indiceValida)

## 2 Validações Parciais <a name = "parcial"></a>

Como explicitado anteriormente a validação obtida por essa atividade é apenas parcial, pois uma validação total demanda tempo superior ao disposto nessa disciplina. Assim, segue abaixo a expressão dos pontos de vistas e compilação resultante.

[Retornar ao Índice](#indiceValida)

### 2.1 Pré-Rastreabilidade <a name="pre-rastreabilidade"></a>

#### 2.1.1 Rich Picture <a name="richpicture"></a>

##### 2.1.1.1 Ponto de Vista 1 <a name="pv1rich"></a>

Elaborado pela observadora Adrianne.

**RichPicture Inicial**

O RichPicture inicial possui uma visão geral do sistema em termos de necessidades anteriores ao desenvolvimento deste, entretanto, qualifica-se como um modelo que não atende às necessidades completas dos stakeholders, pois não consegue abordar as reais pendências na época. A principal justificativa da ocorrência disto decorre do déficit ou falta de conhecimento geral do universo de conhecimento na época relatada.

**RichPicture Geral**

O RichPicture geral possui uma melhor abordagem de todo o sistema pois representa os atores e seus perfis envolvidos ali, entretanto, não possui ideia de fluxo ou sequência de atividades, o que compromete a necessidade do cliente de definir de maneira mais sólida o principal processo do sistema, que é a matrícula do aluno. Além disso, os inúmeros dados faltantes a respeito dos sistemas desconhecidos que interagem com o matrícula web torna difícil ao cliente perceber a relevância desse sistema para a secretaria acadêmica, por exemplo.

**RichPicture  Aluno**

O RichPicture possui até uma boa ideia de fluxograma, mas não possui o aluno como centro, impossibilitando que sejam explicitadas outras iterações diferentes da matrícula pelo aluno. Entretanto, agrega valor ao cliente por demonstrar os principais processos relacionados à essa atividade, mas não é exatamente o que ele quer pois omite outras atividades importantes desse ator.

[Retornar ao Índice](#indiceValida)

##### 2.1.1.2 Ponto de Vista 2 <a name="pv2rich"></a>

Elaborado pelo observador Pedro.

**RichPicture Inicial**

 A representação do sistemas através dos desenhos está muito boa, foram produzidos diversos modelos pelos integrantes do grupo, o que dá uma ideia de abrangência muito boa. Entretanto, pode ser observada a falta do usuário comum, que não possui vínculo com a universidade, o mesmo, não foi representado.

**RichPicture Geral**

A única omissão foi a parte do usuário comum, aquele que não tem vínculo nenhum com a Universidade e está apenas acessando o sistema por curiosidade. Este usuário não foi representado, um problema que persistiu a partir do primeiro richpicture, entretanto, já é possível observar um compromisso maior da equipe com a especificação e diferenciação dos usuários, como por exemplo, o aluno de graduação e de pós graduação.

**RichPicture  Aluno**

O interessante desse modelo é que ele representa um fluxo bastante observável e importante para as regras de negócio, deixando bem explícito o papel do aluno no processo, entretanto, talvez pudesse ser melhor elaborado. Dessa forma, é possível concluir que o modelo atende as necessidades dos clientes.

[Retornar ao Índice](#indiceValida)

##### 2.1.1.3 Colapso dos pontos de vistas <a name="colapsosrich"></a>

**RichPicture Inicial**

O RichPicture inicial não atende completamente as necessidade dos stakeholders pois, apesar do seu objetivo de demonstrar as necessidades anteriores ao desenvolvimento do sistema, não faz isso com compromisso à realidade das pendências da época. A principal justificativa da ocorrência disto decorre do déficit ou falta de conhecimento geral do universo de conhecimento na época relatada. Além disso, observa-se a falta de alguns atores como o usuário comum, que não realiza login no sistema.

**RichPicture Geral**

O RichPicture geral possui uma melhor abordagem de todo o sistema pois representa os atores e seus perfis envolvidos , entretanto, não possui ideia de fluxo ou sequência de atividades, o que compromete a necessidade do cliente de definir de maneira mais sólida o principal processo do sistema, que é a matrícula do aluno. Além disso, os inúmeros dados faltantes a respeito dos sistemas desconhecidos que interagem com o matrícula web torna difícil ao cliente perceber a relevância desse sistema para a secretaria acadêmica, por exemplo. É preciso relatar entretanto, que se observa um melhor compromisso da equipe em representar a diferenciação entre os atores, como o que acontece com a figura do aluno de graduação e pós graduação.

**RichPicture  Aluno**

O RichPicture possui até uma boa ideia de fluxograma, mas não possui o aluno como centro, impossibilitando que sejam explicitadas outras interações além da matrícula pelo aluno. Entretanto, agrega valor ao cliente por demonstrar os principais processos relacionados à essa atividade, mas não é exatamente o que ele quer pois omite outras atividades importantes desse ator. O interessante de ser observado é a definição clara do papel do aluno no processo, que atende à necessidade do cliente.

#### 2.1.2 Argumentação <a name="argumentacao"></a>

##### 2.1.2.1 Ponto de Vista 1 <a name="pv1Argumentacao"></a>

Elaborado pela observadora Adrianne.

A argumentação apresentada, apesar de estar dentro dos padrões, não agrega valor nenhum para o cliente pois expressa uma discussão interna e não possui qualquer vínculo real com o sistema ou as regras de negócio envolvidas por ele.

##### 2.1.2.2 Ponto de Vista 2 <a name="pv2Argumentacao"></a>

Elaborado pelo observador Pedro.

Este documento está bem estruturado, e é possível ver que o grupo procurou expressar todas as discussões importantes que ocorreram e de forma detalhada. Um único ponto que atrapalha é o tamanho das imagens quando são fotos do caderno, pois não possuem uma resolução tão boa.

##### 2.1.2.3 Colapso dos pontos de vistas <a name="colapsoArgumentacao"></a>

Apesar do documento possuir uma boa estrutura, apresentando explicações a respeito de cada um dos richpictures adicionados, não agrega valor pro cliente por não possui vínculo direto do sistema. Além disso, não expressa as regras de negócio importantes para descrevê-lo. Entretanto, as discussões apresentadas estão bem detalhadas.

### 2.2 Priorização <a name="priorizacao"></a>
#### 2.2.1 Moscow <a name="moscow"></a>
##### 2.2.1.1 Ponto de Vista 1 <a name="pv1Moscow"></a>

Elaborado pela observadora Adrianne.

O moscow está bem dividido em módulos e contempla de maneira satisfatórias as histórias, entretanto, não possui ligação com o backlog do produto, que é base para essa priorização. Essa falha afeta muito a rastreabilidade, o que o torna inútil para uso direto.

##### 2.2.1.2 Ponto de Vista 2 <a name="pv2Moscow"></a>

Elaborado pelo observador Pedro.

Esse modelo agregou muito valor ao trabalho do grupo, uma vez que não só foi representado corretamente através das notações do próprio modelo, mas também por que utilizou questionários com usuários reais para a validação dos dados que se encontram na tabela. Assim, possui valor junto à visão do cliente.

##### 2.2.1.3 Colapso dos pontos de vistas <a name="colapsoMoscow"></a>

O moscow contempla as histórias de maneira satisfatória, obedecendo as notações do modelo, entretanto não possui ligação com o backlog do produto, que seria a base dessa priorização. Esse tipo de falha torna a rastreabilidade muito ruim, danificando a sua utilização. Todavia, foi realizada uma validação das decisões tomadas com os usuários do sistema, o que tornam os dados explicitados mais seguros de serem utilizados.

[Retornar ao Índice](#indiceValida)

### 2.3 Modelagem de Requisitos <a name="modelagem-de-requisitos"></a>

### 2.3.1 Inicial <a name="inicial"></a>

#### 2.3.1.1 Cenários <a name="daa"></a>

##### 2.3.1.1.1 Ponto de Vista 1 <a name="pv1Cenarios"></a>

Elaborado pelo observador Matheus Roberto.

O documento de cenários está quase completo. Existem algumas correções a serem realizadas, principalmente na parte de Restrições e Pré-condições, onde existe uma leve confusão em alguns momentos. Além disso, é preciso referenciar mais léxicos no corpo do documento, com os devidos links, e ainda implementar as ocorrência de sub-cenários que estão faltando. Mas de forma geral, o documento está bom, pois expõe os cenários mais importante da aplicação.

##### 2.3.1.1.2 Ponto de Vista 2 <a name="pv2Cenarios"></a>

Elaborado pela observadora Adrianne Alves.

A maioria dos cenários estão presentes, possuem objetivos claros e contextos e atores bem estabelecidos, entretanto possui exceções confusas em alguns casos. Uma coisa a ser observada é a boa estruturação dos episódios que englobam grande parte dos que deveriam ser expressos. Nesses termos, o artefato tem grande relevância para o cliente, pois deixa claro o funcionamento do sistema em termos de envolvidos e dá até mesmo uma noção de fluxo de execução e etapas.

##### 2.3.1.1.2 Colapso dos pontos de vistas <a name="colapsoCenarios"></a>

Há certa aproximação da completude no artefato, de modo que os cenários mais importantes às regras de negócio estão expressos. Há problemas nas restrições e pré-condições de alguns deles, mas os objetivos, contextos e atores foram bem estabelecidos. Apesar dos episódios englobarem grande parte dos que deveriam ser expressos em cada cenário, há sub-cenários faltantes, assim como as referências entre eles. Dessa forma, o artefato atende sim às necessidades do cliente, mas necessita de algumas correções.

#### 2.3.1.2 Léxicos <a name="referencias"></a>

##### 2.3.1.2.1 Ponto de Vista 1 <a name="pv1Lexicos"></a>

Elaborado pelo observador Matheus Roberto.

O documento de Léxicos possui uma vasta abrangência de conceitos. No geral, o documento está bem feito, com um grande número de links e referências. A maioria dos léxicos possui mais de um impacto, e uma noção bem explicativa. Existem correções pontuais a serem realizadas nesses aspectos, mas, de forma geral, o documento está bom para as necessidades do cliente.

##### 2.3.1.2.2 Ponto de Vista 2 <a name="pv2Lexicos"></a>

Elaborado pela observadora Adrianne.

Foram identificados e construídos um grande número de léxicos, abordando os principais dentro do universo de informações da aplicação. Nesse sentido, possui noções e impactos bem estruturados e possui grande relevância para o correto entendimento das demais documentações elaboradas. Dessa maneira, atende às necessidades do cliente e as regras de negócio envolvidas.

##### 2.3.1.2.3 Colapso dos pontos de vistas <a name="colapsoLexicos"></a>

O documento por si só possui uma boa estruturação, abrangendo um grande número de léxicos importantes e principais no universo de informações referente. A maioria dos léxicos possui diferentes impactos e noções bem explicativas o que é de enorme relevância para o correto entendimento das demais documentações. Conclui-se assim, que ela agrega valor ao cliente.

[Retornar ao Índice](#indiceValida)

### 2.3.2 Tradicional <a name="tradicional"></a>

#### 2.3.2.1 Diagrama de Casos de Uso <a name="diagrama"></a>

##### 2.3.2.1.1 Ponto de Vista 1  <a name="pv1Diagrama"></a>

Elaborado pela observadora Adrianne.

O diagrama encontra-se incompleto e não abrange todas as funcionalidades do sistema, além disso, não representa todos os atores e está bastante simplificado. Tendo em vista esses pontos observados, têm-se que o diagrama desenvolvido não condiz com a realidade e, por tanto, não agrega valor algum para o cliente.

##### 2.3.2.1.2 Ponto de Vista 2 <a name="pv2Diagrama"></a>

Elaborado pela observadora Adrianne.

Apesar de bastante incompleto, o diagrama envolve as principais funcionalidades do matrícula web e representa também os atores que possuem maior envolvimento com o seu funcionamento. Por tanto, se considerado como um artefato inicial, tende a agregar valor ao cliente.

##### 2.3.2.1.3 Colapso dos pontos de vistas <a name="colapsoDiagrama"></a>

O artefato desenvolvido precisa ser completado com as demais funcionalidades do sistema, da mesma forma, devem ser representados os demais atores envolvidos. Entretanto, do modo como se encontra o mesmo não condiz com a realidade, a menos que considerado como um artefato de início de projeto, assim, não agrega valor algum para o cliente.

[Retornar ao Índice](#indiceValida)

#### 2.3.2.2 Especificação dos casos de uso <a name="especificacao"></a>

##### 2.3.2.2.1 Ponto de Vista 1 <a name="pv1Especificacao"></a>

Elaborado pela observadora Adrianne.

Abrange os principais casos de uso do sistema, possui fluxos principais e alternativos bem especificados, assim como os atores, definições e pré condições relacionadas. Agrega muito valor ao cliente pois abrange bem o funcionamento da plataforma.

##### 2.3.2.1.2 Ponto de Vista 2 <a name="pv2Especificacao"></a>

Elaborado pela observadora Adrianne.

Há alguns nomes confusos para os casos de uso e também, o documento ou artefato não abrange todos os casos de usos do sistema, o que o torna incompleto. Entretanto, ainda assim, agrega valor ao cliente.

##### 2.3.2.1.3 Colapso dos pontos de vistas <a name="colapsoEspecificacao"></a>

O documento abrange os principais casos de uso do sistema estando este bem especificado através das definições, pré condições, atores e fluxos. Entretanto, há alguns nomes confusos e casos de uso faltantes. Assim, agrega valor ao cliente mas necessita de uma nova versão mais completa.

[Retornar ao Índice](#indiceValida)

#### 2.3.2.3 Documentação Suplementar <a name="suplementar"></a>

##### 2.3.2.3.1 Ponto de Vista 1 <a name="pv1DocumentacaoSuplementar"></a>

Elaborado pela observadora Adrianne.

Abrange os principais aspectos críticos do sistema, que são : Usabilidade, confiabilidade, desempenho, suportabilidade, design, sistema de Ajuda e interfaces. Apresenta definições relativamente claras e bem organizadas. Por esse motivo, agrega muito valor para o cliente.

##### 2.3.2.3.2 Ponto de Vista 2 <a name="pv2DocumentacaoSuplementar"></a>

Elaborado pela observadora Adrianne.

Existem alguns requisitos não funcionais faltantes, como por exemplo a disponibilidade. Além disso, faltam requisitos não funcionais focados na utilidade das funcionalidades, como por exemplo: Mostrar dados corretos sobre o fluxo do curso, visto os diferentes fluxos existentes de cada curso. Nesse exemplo, um aluno pode estar em um fluxo cuja vigência para novos alunos sejam até 2016 e outro em um fluxo formado a partir daí.

##### 2.3.2.3.3 Colapso dos pontos de vistas <a name="colapsoDocumentacaoSuplementar"></a>

De maneira geral, a especificação dos casos de uso está bem elaborada. Entretanto, faltam requisitos funcionais específicos como disponibilidade e específicos das regras de negócio. Contudo, devido à sua abrangência agrega muito valor ao cliente.

[Retornar ao Índice](#indiceValida)

### 2.3.3 Ágil <a name="agil"></a>

#### 2.3.3.1 Backlog do Produto <a name="backlog-produto"></a>

##### 2.3.3.1.1 Ponto de Vista 1 <a name="pv1BacklogProduto"></a>

Elaborado pela observadora Adrianne.

Está próximo ao desejado, uma vez que expressa quase que em totalidade os requisitos do sistema. Dessa forma, é um artefato que agrega muito valor ao cliente e é essencial para as etapas subsequentes. Além disso, deve-se salientar que possui códigos identificadores que possibilitam uma maior rastreabilidade das histórias.

##### 2.3.3.1.2 Ponto de Vista 2 <a name="pv2BacklogProduto"></a>

Elaborado pelo observador Pedro.

Esse artefato deixou um pouco a desejar. Várias histórias de usuário ficaram soltas dentro do documento e o grupo não as alocou corretamente na estrutura hierárquica montada. Também há disparidade entre à tabela e as imagens dos quadros, faltando algumas coisas nos quadros que estão na tabela.

##### 2.3.3.1.3 Colapso dos pontos de vistas <a name="colapsoBacklogProduto"></a>

Contém grande quantidade dos requisitos reais do sistema e possui correspondência com os requisitos elicitados nas etapas anteriores. Entretanto, deixa um pouco a desejar devido a existência de requisitos soltos, demonstrando falta de maturidade da equipe para alocá-las adequadamente. Além disso, há diferenças entre as tabelas e quadros o que revela certa instabilidade. Entretanto, agrega muito valor ao cliente pois necessita de apenas algumas correções e demonstra-se completo no que tem.

[Retornar ao Índice](#indiceValida)

#### 2.3.3.2 Backlog da Sprint <a name="backlog-sprint"></a>

##### 2.3.3.2.1 Ponto de Vista 1 <a name="pv1BacklogSprint"></a>

Elaborado pela observadora Adrianne.

Encontra-se no formato desejado, possui justificativas para as escolhas feitas e respaldo no desempenho da equipe em módulos anteriores, além de mostrar o status da história selecionada (Se dívida técnica ou não),  logo agrega valor ao trabalho.

##### 2.3.3.2 .2 Ponto de Vista 2 <a name="pv2BacklogSprint"></a>

Elaborado pelo observador Pedro.

Ficou muito boa a divisão de papéis, pontuações e divisão das histórias. O grupo já ter trabalhado junto anteriormente facilitou a alocação de cada um em determinada atividade.

##### 2.3.3.2.3 Colapso dos pontos de vistas <a name="colapsoBacklogSprint"></a>

O backlog da sprint foi bem planejado e bem estruturado pois possui justificativas para as escolhas feitas e se respalda no desempenho anterior da equipe. Além disso, mostra o status da história selecionada pela sprint, informando se está é dívida técnica ou não. Tem ainda uma boa divisão de papéis e pontuações, de maneira que agrega bastante valor ao cliente em termos de acompanhamento do processo de desenvolvimento.

[Retornar ao Índice](#indiceValida)

### 2.3.4 Intencional <a name="intencional"></a>

#### 2.3.4.1 NFR <a name="nfr"></a>

##### 2.3.4.1.1 Ponto de Vista 1 <a name="pv1Nfr"></a>

Elaborado pelo observador Matheus Roberto.

No geral, o documento está bom. Apresenta a modelagem dos requisitos não funcionais mais importantes e em um bom grau de detalhamento. Possui labels, impactos e relacionamentos de contribuições entre softgoals e operacionalizações. Os defeitos são pontuais, e de fácil resolução.

##### 2.3.4.1.2 Ponto de Vista 2 <a name="pv2Nfr"></a>

Elaborado pela observadora Adrianne Alves.

Engloba os requisitos não funcionais mais importantes para o sistema, mas é pobre em detalhamento e não possui interação entre os softgoals e operacionalizações de maneira total. Demandaria um esforço para complementá-lo, pois também faltam aspectos do sistema mais específicos relacionados às atividades. Dessa forma, agrega pouco valor para o cliente.

##### 2.3.4.1.3 Colapso dos pontos de vistas <a name="colapsoNfr"></a>

Apesar de conter os requisitos não funcionais mais importantes para a aplicação MW com labels, impactos e relacionamentos de contribuições entre os softgoals especificados, é pobre em detalhamento e poderia ter representado um maior número de operacionalizações. Além disso, faltam aspectos mais específicos relacionados às atividades do sistema. Tendo isso em vista, agrega pouco ou baixo valor ao cliente.

#### 2.3.4.2 iStar <a name="istar"></a>

##### 2.3.4.2.1 Ponto de Vista 1 <a name="pv1Istar"></a>

Elaborado pelo observador Matheus Roberto.

Está bom, mas precisa de algumas correções importantes. No entanto, o documento foi feito com esforço,com muitas relações de dependência, entre todos os atores, o que mostra que o documento está com uma boa abrangência e que muitos pontos e regras de negócio foram consideradas. Os SDs estão bons, mas os SRs podem ficar melhores, pois precisam de algumas correções importantes, como o relacionamento de tasks com hardgoals e mais contribuições em softgoals.

##### 2.3.4.2.2 Ponto de Vista 2 <a name="pv2Istar"></a>

Elaborado pela observadora Adrianne Alves.

Possui SD's bem completos demonstrando todos os atores que interagem com o sistema, levando em consideração a análise das regras de negócio do sistema. Entretanto, nem todas as dependências estão demonstradas entre eles, de modo que seria necessário esforço para completá-lo. Os SR's possuem alguns erros graves, em que alguns deles apresentam semelhanças com o NFR framework, ao invés da notação SR. Entretanto, de maneira geral é um documento bastante completo, por esse motivo, agrega bastante valor para o cliente.

##### 2.3.4.2.3 Colapso dos pontos de vistas <a name="colapsoIstar"></a>

O artefato abrange várias regras de negócio do sistema, de modo que os SD's apresentados estão bastante completos demonstrando os atores que interagem de fato com o sistema. No entanto, é necessário que algumas dependências faltantes sejam adicionadas, além disso, os SR's possuem erros graves de notação, se assemelhando ao NFR framework. Entretanto, o documento está bem completo e agrega muito valor ao cliente.

[Retornar ao Índice](#indiceValida)

#### 3 Referências <a name="validaReferencias"></a>

  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 22. 2018. 53 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.

[**Drive do artefato**](https://drive.google.com/open?id=1ONjm1mgpvbHTXtS-X0ywv8qxTU9VVymeB67Ac_wyfWs)
