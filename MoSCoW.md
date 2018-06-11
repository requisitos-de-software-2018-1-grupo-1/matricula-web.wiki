[Histórico de Versões](Históricos-de-Revisões#moscow)

## Índice Analítico <a name = "indicemoscow"></a>
  - 1 [Moscow](#moscow)
    - 1.1 [Metodologia](#metodologiamoscow)
    - 1.2 [Moscow com participação de todo o Grupo](#moscow01)
    - 1.3 [Aplicações por membro da Equipe](#moscow02)
      - 1.3.1 [Adrianne](#adrianne)
      - 1.3.2 [Matheus Roberto](#matheus)
      - 1.3.3 [Vinícius](#vinicius)
      - 1.3.4 [Mateus de Oliveira](#mateus)
    - 1.4 [Moscow colapsado após validação de priorização](#moscow03)
  - 2 [Referências](#questionarioReferencias)

## 1 Moscow <a name="moscow"></a>

A técnica é muito simples: para cada requisito ou tem do seu backlog, você deverá atribuir uma das quatro letras M, S, C ou W; e cada uma delas tem um significado diferente.

Prioridade | |
-- | --
Must | Prioritários/Críticos para o negócio.
Should | Importante, mas não são necessários (do ponto de vista estratégico) para entrega neste momento.
Could |  Desejável, mas não são necessários (do ponto de vista estratégico) e podem melhorar a satisfação do cliente com algum esforço de desenvolvimento.
Would | Menos crítico, com menos retorno sobre o investimento ou não adequados para serem realizados.
[[1](#referencias)]

[Retornar ao Índice](#indicemoscow)

### Metodologia <a name="metodologiamoscow"></a>

A metodologia adotada consistiu em 3 diferentes fases. A primeira delas diz respeito à aplicação da técnica com todo o grupo presente, de modo a contemplar as divergências de opinião. A segunda fase, por sua vez abrange o processo de análise e produção individual, contemplando a visão de cada membro da equipe. A fim de dar maior confiabilidade à priorização feita, os resultados advindos dos questionários são aplicados, produzindo a versão final do artefato.

[Retornar ao Índice](#indicemoscow)

### 1.2 Aplicação do Grupo <a name="moscow01"></a>

Esta se deu por meio da reunião de todos os membros do grupo para priorizar os requisitos escolhidos para esse primeiro processo de priorização.

Requisito | Must Have | Should Have | Could Have | Would Have |
-- | -- | -- | -- | --
Login no sistema | X |  |  |  
Confirmação de login por reCaptcha |  |  |  | X
Mensagens e/ou informações em geral na página inicial |  | X |  |  
Aba de opções de dados |  |  |  | X
Visualizar grade horária |  | X |  |  
Imprimir grade horária |  |  |  | X
Barra de pesquisa na navbar |  |  | X |  
Menu lateral fixo com as opções Curso e Oferta |  | X |  |  
Tabela com informações básicas/gerais do curso |  |  | X |  
Visualizar fluxo | X |  |  |  
Visualizar currículo | X |  |  |  
Matricular em disciplina | X |  |  |  
Visualizar disciplinas ofertadas | X |  |  |  
Visualizar menções |  | X |  |  
Gerenciar dados pessoais |  |  |  | X
Visualizar Saldo do RU |  |  |  | X
Visualizar histórico escolar |  | X |  |
Trancar disciplina |  |  | X |

[Retornar ao Índice](#indicemoscow)

***

### 1.3 Aplicação por membro da equipe <a name="moscow02"></a>

#### 1.3.1 Produzido por Adrianne <a name="adrianne"></a>

#### Versão modular

Produzida pela integrante Adrianne Alves como entrega individual da disciplina. É preciso salientar que a classificação de prioridades foi de julgamento pessoal, mas justificado. Entretanto, não possui validação com usuário como o modelo anterior, para gerar um modelo mais estável será preciso mesclar ambos os modelos, mas validar as prioridades com toda a equipe.

**REQUISITOS FUNCIONAIS**

(*) Funcionalidades disponíveis para módulo visitante (graduação e pós) e logado ao mesmo tempo

**Módulo Generalizado**

ID | Descrição | Must Have | Should have | Could Have |	Would Have | Justificativa
| -- | -- | -- | -- | -- | -- | -- |			
1 | Ver relação de campus da Universidade |  | X |  |  | É muito importante para a administração de informações de toda a universidade, mas é possível apresentar de outra forma			
2 | Realizar Login | X | |  |  | Muito importante pois divide os atores relacionados à regra do negócio			
3 | Recuperar Senha | X | |  |  | Muito importante pois permite ao usuário recuperar sua senha e obter acesso ao sistema novamente			
4 | Validar Login (captcha) |  | | X |  | Garante maior segurança ao cliente, mas a regra de negócio não depende disso			
5 | Ver Semestre Atual |  | | X |  | Não é tão importante pois o próprio aluno ou visitante é capaz de detectar sem esforço, entretanto, agregaria satisfação pois existem universidades que estão atrasadas, permitindo a dúvida ao usuário		

[Retornar ao Índice](#indicemoscow)

**Módulo Visitante**

**SubModulo - Graduação	**

ID | Descrição | Must Have | Should have | Could Have |	Would Have | Justificativa		
| -- | -- | -- | -- | -- | -- | -- |
6 | Pesquisar Disciplina* | X |  |  |  | Extremamente importante, pois caracteriza a regra de negócio da aplicação, que gira em torno principalmente da matrícula de disciplinas			
7 | Ver relação de cursos de um campus* |  | X |  |  | É uma informação necessária pois consiste em um dos principais interesses do ator visitante			
8 | Pesquisar Curso em um campus* |  |  | X |  | Agiliza a tarefa de acessar os cursos, mas não é imprecindível para que isso ocorra.			
9 | Ver dados de um curso* |  |  | X |  | É uma informação pouco acessada, pois exceto em casos visitante os demais conhecem o perfil do curso antes mesmo de iniciar o aprendizado			
10 | Ver fluxo de uma habilitação* |  | X |  |  | É importante para acompanhamento da graduação, entretanto, não é tão essencial para o sistema pois não poder visualizá-lo não te impede de realizar matrícula			
11 | Ver currículo de um curso* |  |  | X |  | É desejável para conhecer melhor um curso mas não define nenhuma atividade			
12 | Listar disciplinas obrigatórias de um curso* |  | X |  |  | É importante para acompanhamento do próprio aluno em relação à sua trajetória no curso, mas não define nenhuma regra de negócio			
13 | Listar disciplinas optativas de um curso* |  | X |  |  | É importante para acompanhamento do próprio aluno em relação à sua trajetória no curso, mas não define nenhuma regra de negócio			
14 | Ver disciplinas equivalentes em um curso* |  | X |  |  | É importante para acompanhamento do próprio aluno em relação à sua trajetória no curso, mas não define nenhuma regra de negócio			
15 | Ver departamentos de um campus* |  |  |  | X | Organiza a estrutura de apresentação de dados, mas não é tão decisivo uma vez que o que realmente interessa são as disciplinas de um departamento			
16 | Pesquisar departamento de um campus* |  |  |  | X | Agiliza a tarefa mas não é tão importante para encontrar um departamento			
17 | Ver disciplinas de um departamento * | X |  |  |  | É imprescindível que tenha pois consiste em um recurso muito importante para realização da matrícula ( a relação de disciplinas)			
18 | Buscar disciplina ofertada * |  | X |  |  | É muito importante pois existem departamentos com um grande número de disciplinas, o que dificulta a sua localização			
19 | Visualizar dados da oferta de uma disciplina* | X |  |  |  | Imprescindível para o cadastro do aluno pois este consegue organizar os seus horários			
20 | Ver alunos não atendidos por falta de vagas em uma disciplina* |  |  | X |  | Não é tão importante para a regra de negócio, mas é útil para a gerência de vagas ofertadas			
21 | Pesquisar aluno não atendido por falta de vaga* |  |  |  | X | Não é tão importante para acessar o dado procurado			
22 | Ver orientações sobre o período de matrícula atual |  | X |  |  | É importante para a regra de negócio no que diz respeito à matrícula de alunos, mas a matrícula poderia ser realizada ainda que não fosse divulgada essa informação			

[Retornar ao Índice](#indicemoscow)

**SubModulo - Pós Graduação(Mestrado/Doutorado)**

ID | Descrição | Must Have | Should have | Could Have |	Would Have | Justificativa			
| -- | -- | -- | -- | -- | -- | -- |		
23 | Ver informações gerais sobre pós graduação  |  |  |  | X | No geral, o aluno que chega até uma pós graduação reconhece as definições básicas 			
24 | Ver relação de cursos de pós graduação em um campus |  |  | X |  | É uma informação necessária pois consiste em um dos principais interesses do ator visitante			
25 | Pesquisar Curso de pós graduação em um campus | X |  |  |  | Agiliza a tarefa de acessar os cursos, mas não é imprescindível para que isso ocorra.			
26 | Ver dados de um curso de pós graduação |  | X |  |  | É uma informação procurada por quem deseja realizar um curso de pós graduação, mas que não impede essa ação.			
27 | Ver currículo de uma habilitação |  | X |  |  | Não é uma informação extremamente necessária, mas melhora a experiência do cliente			

[Retornar ao Índice](#indicemoscow)

**Módulo Logado	**

**SubModulo - Graduação**

ID | Descrição | Must Have | Should have | Could Have |	Would Have | Justificativa
| -- | -- | -- | -- | -- | -- | -- |			
28 | Visualizar saldo do RU |  |  | X |  | Agrega valor ao cliente mas não é de extrema prioridade 			
29 | Ver dados Pessoais |  | X |  |  | Auxilia no gerenciamento de informações fornecidas à universidade, mas não é essencial para nenhuma atividade			
30 | Ver grade horária | X |  |  |  | Imprescindível para o gerenciamento de horário por parte dos alunos			
31 | Visualizar lista de disciplinas matriculadas |  | X |  |  | Importante para o acompanhamento do semestre, entretanto, não é extremamente necessária			
32 | Visualizar histórico escolar | X |  |  |  | Imprescindível documento para rastrear a evolução no curso			
33 | Ver total de cŕeditos |  | X |  |  | Importante para a gestão de matrícula do aluno, mas a ausência não impede que a atividade ocorra de fato			
34 | Ver esquema de menções | X |  |  |  | Importante uma vez que está presente em toda a regra de negócio			
35 | Ver dados do aluno para simples conferência |  | X |  |  | Não é tão importante para a regra de negócio			
36 | Ver quadro resumo | X |  |  |  | Contém toda a informação de rendimento do aluno, por tanto, é importante para as regras de negócio			
37 | Ver contabilização de créditos | X |  |  |  | Importante para acompanhar evolução do curso, importantíssimo para as regras de negócio			
38 | Ver contabilização de menções |  | X |  |  | Acompanha relação de menções, mas não é imprescindível para nenhuma atividade			
39 | Sair do sistema | X |  |  |  |  |							
40 | Ver site geral da UnB |  |  |  | X | É possível acessar de outra maneira, logo não é tão importante para a aplicação			
41 | Matricular em uma disciplina | X |  |  |  | Imprescindível para a execução das regras de negócio, pois qualifica a tarefa base			
42 | Gerenciar disciplinas ofertadas individualmente | X |  |  |  | Nível inicial da matrícula, é importante para as regras de negócio			
43 | Ver oferta individual de disciplinas | X |  |  |  | Nível inicial da matrícula, é importante para as regras de negócio			
44 | Confirmar lista de Espera | X |  |  |  | Extremamente importante para garantir o direito de "reajuste imediato", ou seja, para as regras do negócio			
45 | Visualizar resultado da matrícula | X |  |  |  | Muito importante para o usuário, pois o permite o controle ou gerenciamento de sua matrícula			
46 | Imprimir relatório |  |  | X |  | Uma vez que se tem acesso online não é tão importante imprimir, entretanto, agrega valor ao cliente			
47 | Retirar Disciplina | X |  |  |  | Nível de matrícula, é importante para as regras de negócio			
48 | Trancar Disciplina | X |  |  |  | Nível de matrícula, é importante para as regras de negócio			
49 | Trancar matrícula do semestre | X |  |  |  | Define basicamente a existência do usuário nas demais funcionalidades, é muito importante 			
50 | Solicitar Diploma |  |  |  | X | A atividade poderia ser realizada direto na secretaria, uma vez que não é recorrente, mas agrega valor ao cliente

[Retornar ao Índice](#indicemoscow)

#### 1.3.2 Produzido por Matheus Roberto <a name="matheus"></a>

#### Seguindo as abas do Matrícula Web

Produzido pelo integrante Matheus Roberto como entrega individual da disciplina. Se tratando de uma entrega individual, a classificação de prioridades foi de julgamento pessoal.

| Prioridade | ID | Descrição | Comentários |
| -- | -- | -- | -- |
| Would | 1 | Como usuário, gostaria de visualizar notícias sobre a unb para ficar por dentro das novidades |   |
| Should | 2 | Como usuário, gostaria de visualizar os cursos de todos os campus para escolher o que mais me agrada |   |
| Should | 3 | Como usuário, gostaria de visualizar informações sobre um determinado curso para ter uma noção sobre o curso |   |
| Must | 4 | Como usuário, gostaria de visualizar o fluxo de um determinado curso para verificar quais as disciplinas que preciso fazer em cada semestre |   |
| Should | 5 | Como usuário, gostaria de visualizar o currículo de um determinado curso para verificar todas as disciplinas do meu curso |   |
| Must | 6 | Como usuário, gostaria de visualizar a oferta de disciplinas de um determinado campus para verificar o número de vagas de uma determiada disciplina |   |
| Would | 7 | Como usuário, gostaria de filtrar as disciplinas ofertadas por um horário específico para facilitar a minha escolha por uma disciplina |   |
| Must | 8 | Como usuário, gostaria de me matricular em uma disciplina para conseguir assistir as aulas que necessito para me formar |   |
| Should | 9 | Como usuário, gostaria de me matricular no período de ajuste em uma disciplina que ainda tem vaga para conseguir me matricular | Matrícula vinculada |
| Should | 10 | Como usuário, gostaria de visualizar a oferta individual para saber se me ofertaram as disciplinas que eu gostaria de cursar |   |
| Should | 11 | Como usuário, gostaria de visualizar o resultado para saber se eu conseguir me matricular nas disciplinas solicitadas |   |
| Could | 12 | Como usuário, gostaria de retirar minha matrícula para conseguir remover uma disciplina que me matriculei e não tenho mais interesse |   |
| Could | 13 | Como usuário, gostaria de trancar disciplina para conseguir remover uma disciplina depois que o período de retirada de disciplina acabar |   |
| Could | 14 | Como usuário, gostaria de realizar o trancamento geral para não cursar nenhuma disciplina nesse semestre |   |
| Would | 15 | Como usuário, gostaria de solicitar o diploma para ter um certificado da minha formação |   |
| Would | 16 | Como usuário, gostaria de visualizar o meu saldo do restaurante universitário para verificar se preciso colocar crédito |   |
| Could | 17 | Como usuário, gostaria de visualizar meus dados pessoais para ver se tudo está correto |   |
| Could | 18 | Como usuário, gostaria de editar os meus dados pessoais para conseguir mudar o meu telefone ou endereço quando precisar |   |
| Sould | 19 | Como usuário, gostaria de visualizar a grade horária para saber todas as disciplinas, e os seus respectivos horários, que eu estou pegando |   |
| Could | 20 | Como usuário, gostaria de visualizar a descrição de uma disciplina para ver quais os conteúdos serão tratados nela |   |
| Should | 21 | Como usuário, gostaria de visualizar o histórico escolar para conseguir comprovar as matérias que já cursei | Outras informações do histórico: Menções nas disciplinas cursadas, número de créditos obtidos e a obter, informações pessoais, data do ingresso e entre outros |
| Should | 22 | Como usuário, gostaria de visualizar o quadro de resumo para verificar quais matérias eu ainda preciso cursar | Outras informações do quadro de resumo: Posição no fluxo, IRA, número de créditos obtidos e a obter, modulo livre, número de menções e entre outros. |
| Would | 23 | Como usuário, gostaria de uma barra de busca por disciplinas de um determinado curso para facilitar a minha pesquisa sobre as ofertas | Barra de busca |
| Could | 24 | Como usuário, gostaria de selecionar o nível que eu me encontro para não precisar ver informações desnecessárias | Graduação e pós-Graduação |
| Would | 25 | Como usuário, gostaria de visualizar o período atual para deixar claro de qual semestre o sistema está tratando |   | |

[Retornar ao Índice](#indicemoscow)

Uma animação foi produzida com o intuito de facilitar e deixar mais interessante a visualização da tabela do MoSCoW

![](https://image.ibb.co/h79GXS/Music_Timeline_2018_04_12_17_05_47_online_video_cutter_com.gif)
[Animação](https://image.ibb.co/h79GXS/Music_Timeline_2018_04_12_17_05_47_online_video_cutter_com.gif)

[Retornar ao Índice](#indicemoscow)

#### 1.3.3 Produzido por Vinícius <a name="vinicius"></a>

O integrante Vinícius utilizou a aplicação Matrícula Web afim de obter os requisitos funcionais, utilizando da introspecção para a escolha das prioridades.

ID | Requisito | Must Have | Should Have | Could Have | Would Have |
-- | -- | -- | -- | -- | --
1 | O usuário deve ser capaz de escolhe o ensino superior | | | X |
2 | O sistema deve ser capaz de mostrar mensagens informativas da secretaria | | X | |
3 | O usuário deve ser capaz de pesquisar matérias dos cursos | | | X |
4 | O usuário deve ser capaz de visualizar os cursos de um campus específico à qualquer momento | | | X |
5 | O usuário deve ser capaz de selecionar um curso de um campus específico | | X | |
6 | O usuário deve ser capaz de visualizar informações básicas do curso selecionado | | X | |
7 | O usuário deve ser capaz de visualizar o fluxo do curso selecionado | X | | |
8 | O usuário deve ser capaz de visualizar informações da disciplina selecionada | X | | |
9 | O usuário deve ser capaz de visualizar as ofertas da disciplina selecionada | X | | |
10 | O usuário deve ser capaz de visualizar o currículo do curso selecionado | X | | |
11 | O usuário deve ser capaz de visualizar informações gerais do curso selecionado | | X | |
12 | O usuário deve ser capaz de visualizar as disciplinas obrigatórias, optativas e enfáticas do curso selecionado | X | | |
13 | O usuário deve ser capaz de selecionar uma disciplina do curso selecionado | X | | |
14 | O usuário deve ser capaz de visualizar os departamentos de um campus específico à qualquer momento | | | X |
15 | O usuário deve ser capaz de selecionar um departamento de um campus específico | | X | |
16 | O usuário deve ser capaz de visualizar as disciplinas do departamento selecionado | X | | |
17 | O usuário deve ser capaz de fazer _login_ no sistema | X | | |
18 | O usuário deve ser capaz de fazer _logout_ no sistema | X | | |
19 | O usuário deve fazer confirmação de usuário por reCAPTCHA para fazer _login_ | | | X |
20 | O usuário deve ser capaz de fazer solicitação de nova senha | X | | |
21 | O sistema deve ser capaz de mostrar mensagens informativas ao usuário na página inicial | | X | |
22 | O usuário deve ser capaz de visualizar saldo no RU | | | | X
23 | O usuário deve ser capaz de visualizar seus dados pessoais | | | | X
24 | O usuário deve ser capaz de editar seu endereço, telefone e raça/cor | | | | X
25 | O usuário deve ser capaz de visualizar sua grade horária | | X | |
26 | O usuário deve ser capaz de imprimir sua grade horária | | | X |
27 | O usuário deve ser capaz de visualizar seu histórico escolar | | X | |
28 | O usuário deve ser capaz de imprimir seu histórico escolar | | | X |
29 | O usuário deve ser capaz de visualizar seu quadro resumo | | X | |
30 | O usuário deve ser capaz de imprimir seu quadro resumo | | | X |
31 | O sistema deve ofertar disciplinas ao usuário | | | X |
32 | O usuário deve ser capaz de se matricular em disciplinas | X | | |
33 | O usuário deve ser capaz de visualizar o resultado de matrículas nas matérias | X | | |
34 | O usuário deve ser capaz de retirar disciplinas em que está matriculado | | X | |
35 | O usuário deve ser capaz de trancar disciplinas em que está matriculado | | X | |
36 | O usuário deve ser capaz de fazer o trancamento geral de sua matrícula | | X | |

[Retornar ao Índice](#indicemoscow)

### 1.3.4 MoSCoW produzido por Mateus <a name="mateus"></a>

O integrante Mateus utilizou da técnica de voto sigiloso através do site: ​https://www.adoodle.org/index.php​ no qual permite definir as opções, participantes e também gera um ticket de voto e um identificador no qual o participante só pode visualizar os resultados da votação caso insira seu identificador, assim como delimitar uma data limite para envio. Esta plataforma foi utilizada para que as priorizações fossem feitas de maneira democrática, sem que houvesse interferências verbais de outros participantes como forma de convencer uma pessoa a mudar seu voto. Os participantes da votação foram estudantes da UnB de cursos distintos.

**Tela de criação do voto**
![img](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Elicita%C3%A7%C3%A3o%20de%20Requisitos/Prioriza-o/Voto.JPG)

[Retornar ao Índice](#indicemoscow)

**Tela de alternativas para votação**
![img](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Elicita%C3%A7%C3%A3o%20de%20Requisitos/Prioriza-o/escolhas.JPG)

[Retornar ao Índice](#indicemoscow)

##### Resultado Obtido

![img](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Elicita%C3%A7%C3%A3o%20de%20Requisitos/Prioriza-o/Tabela.JPG)

[Retornar ao Índice](#indicemoscow)

### 1.4 [Moscow final colapsado após validação de priorização](#moscow03)

A primeira versão do MoSCoW apresentado pela equipe contou com uma validação posterior por meio de um questionário aplicado nos grupos da UnB, rede social do facebook. Com os resultados apresentados na página de [questionários](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Question%C3%A1rio), atualizou-se o MoSCoW. Uma curiosidade da observação do ponto de vista dos usuários do sistema é que eles consideram que todas as funcionalidades apresentadas são essenciais para a existência e correto funcionamento do sistema.  

[Retornar ao Índice](#indicemoscow)

Requisito | Must Have | Should Have | Could Have | Would Have |
-- | -- | -- | -- | --
[Login no sistema](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us21) | X |  |  |  
[Confirmação de login por reCaptcha](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto) |  |  |  | X
[Mensagens e/ou informações em geral na página inicial](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto) |  | X |  |  
[Aba de opções de dados](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us26) |  |  |  | X
[Visualizar grade horária](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us27) |  | X |  |  
[Imprimir grade horária](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us33) |  |  |  | X
[Barra de pesquisa na navbar](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us18) |  |  | X |  
[Menu lateral fixo com as opções Curso e Oferta](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto) |  | X |  |  
[Tabela com informações básicas/gerais do curso](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto) |  |  | X |  
[Visualizar fluxo](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us36) | X |  |  |  
[Visualizar currículo](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us37) | X |  |  |  
[Matricular em disciplina](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us03) | X |  |  |  
[Visualizar disciplinas ofertadas](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us01) | X |  |  |  
[Visualizar menções](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us28) |  | X |  |  
[Gerenciar dados pessoais](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto) |  |  |  | X
[Visualizar Saldo do RU](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us30) |  |  |  | X
[Visualizar histórico escolar](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us31) |  | X |  |
[Trancar disciplina](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Backlog-do-Produto/#us14) |  |  | X |

[Retornar ao Índice](#indicemoscow)

***

#### Referências <a name="referencias"></a>
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
