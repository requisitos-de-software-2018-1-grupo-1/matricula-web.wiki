## Histórico de Revisões

Data | Versão | Descrição | Autor
-- | -- | -- | --
28/03/2018 | 0.1 | Criação do MoSCoW com Requisitos do Análise de Protocolo e Storytelling | Victor Leite e Vinícius Cantuária
28/03/2018 | 0.2 | Atualização do MoSCoW com Requisitos do Análise de Protocolo e Storytelling | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin e Victor Leite
04/04/2018 | 0.3 | Adição de novos requisitos ao MoSCoW | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin, Victor Leite e Vinícius Cantuária
06/04/2018 | 0.1 | Versão do Moscow sem validação (funcionalidades por módulos) | Adrianne Alves

## Sobre a Técnica

A técnica é muito simples: para cada requisito ou tem do seu backlog, você deverá atribuir uma das quatro letras M, S, C ou W; e cada uma delas tem um significado diferente.

Prioridade | |
-- | --
Must | Prioritários/Críticos para o negócio.
Should | Importante, mas não são necessários (do ponto de vista estratégico) para entrega neste momento.
Could |  Desejável, mas não são necessários (do ponto de vista estratégico) e podem melhorar a satisfação do cliente com algum esforço de desenvolvimento.
Would | Menos crítico, com menos retorno sobre o investimento ou não adequados para serem realizados.

## Aplicação da Técnica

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

### Comentários

A primeira versão do moscow apresentado pela equipe contou com uma validação posterior por meio de um questionário aplicado nos grupos da UnB, rede social do facebook. Com os resultados apresentados na página de [questionários](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Question%C3%A1rio), atualizou-se o moscow. Uma curiosidade da observação do ponto de vista dos usuários do sistema é que eles consideram que todas as funcionalidades apresentadas são essenciais para a existência e correto funcionamento do sistema.  

## Versão modular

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

**SubModulo - Pós Graduação(Mestrado/Doutorado)**

ID | Descrição | Must Have | Should have | Could Have |	Would Have | Justificativa			
| -- | -- | -- | -- | -- | -- | -- |		
23 | Ver informações gerais sobre pós graduação  |  |  |  | X | No geral, o aluno que chega até uma pós graduação reconhece as definições básicas 			
24 | Ver relação de cursos de pós graduação em um campus |  |  | X |  | É uma informação necessária pois consiste em um dos principais interesses do ator visitante			
25 | Pesquisar Curso de pós graduação em um campus | X |  |  |  | Agiliza a tarefa de acessar os cursos, mas não é imprescindível para que isso ocorra.			
26 | Ver dados de um curso de pós graduação |  | X |  |  | É uma informação procurada por quem deseja realizar um curso de pós graduação, mas que não impede essa ação.			
27 | Ver currículo de uma habilitação |  | X |  |  | Não é uma informação extremamente necessária, mas melhora a experiência do cliente			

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

***

#### Referências
  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2018. 50 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
