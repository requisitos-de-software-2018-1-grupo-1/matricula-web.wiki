[Histórico de Versões](Históricos-de-Revisões#entrevista)

#### [Entrevistas no Repositório da Equipe](https://github.com/Requisitos-Grupo1/MatriculaWeb/tree/master/Elicitação%20de%20Requisitos/Entrevista/Perguntas)

## Índice Analítico <a name = "indiceEntrevista"></a>
  - 1 [Entrevista](#entrevista)
    - 1.1 [Metodologia](#metodologiaEntrevista)
    - 1.2 [Entrevista aos usuários do R.U](#entrevista01)
      - 1.2.1 [Resultado Obtido](#resultado1entrevista)
    - 1.3 [Entrevista aos desenvolvedores do matrícula web](#entrevista02)
      - 1.3.1 [Resultado Obtido](#resultado2entrevista)
    - 1.4 [Entrevista com Coordenador](#entrevista03)
      - 1.4.1 [Resultado Obtido](#resultado3entrevista)
    - 1.5 [Entrevista com Funcionário SAA](#entrevista04)
      - 1.5.1 [Resultado Obtido](#resultado4entrevista)
    - 1.6 [Solicitar diploma](#entrevista05)
      - 1.6.1 [Resultado Obtido](#resultado5entrevista)
  - 2 [Resultado](#resultadoEntrevistas)
  - 3 [Referências](#entrevistasReferencias)

## 1 Entrevista <a name="entrevista"></a>

Consiste em uma técnica de elicitação de requisitos para encontrar os requisitos ideais para o sistema, funciona basicamente com a produção de perguntas que quando respondidas auxiliam a encontrar novos requisitos. Entretanto, devido à possível subjetividade das respostas, é preciso que estas sejam filtradas para que se tornem úteis. Essa técnica pode ser realizada de duas diferentes formas : Entrevistas fechadas e abertas.

As entrevistas fechadas se baseiam basicamente em perguntas definidas a priori, de modo que os entrevistados seguem as perguntas da maneira como elas foram especificadas. Por sua vez, as entrevistas abertas há apenas um roteiro pré definido de questões que podem ser modificadas ao longo da entrevista, a fim de obter uma maior compreensão das necessidades dos interessados. Dessa forma, a técnica se torna mais flexível de modo que as informações sejam mais subjetivas.

[<--](#indiceEntrevista)

## Metodologia <a name="metodologiaEntrevista"></a>

Foram alocadas duplas para planejarem e executarem essa atividade, os responsáveis são descritos nos tópicos referentes. Cada dupla elaborou um modelo de entrevista fechada, de modo a não fornecer tanta liberdade para o entrevistado, uma vez que existe dificuldade para lidar com esse tipo de elicitação devido ao grande número de dados obtidos. Abaixo encontram-se relacionadas as entrevistas realizadas pela equipe.

ID<a name="table"></a> | Título
-- | --
[E1](#entrevista01) | Entrevista aos usuários do R.U (versão 1)
[E2](#entrevista02) | Entrevista aos desenvolvedores do matrícula web
[E3](#entrevista03) | Entrevista com Coordenador
[E4](#entrevista04) | Entrevista com Funcionário SAA
[E5](#entrevista05) | Solicitar diploma
[Resultados](#resultado) | Resultados das entrevistas


## Matrícula Web

As entrevistas destinaram-se aos seguintes atores: Coordenador, usuários do R.U, desenvolvedores do MW e Funcionários do SAA.

### [Entrevista aos usuários do R.U (versão 1)](#table) <a name="entrevista01"></a>

A entrevista esboçada abaixo foi desenvolvida pela dupla **Adrianne Alves e Mateus Oliveira** , com o objetivo de validar o suposto desenvolvimento de uma nova funcionalidade de realizar recarga na carteirinha do R.U pelo matrícula web.

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Elicitação%20de%20Requisitos/Entrevista/Imagens/Geral%201.jpg)
[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Elicitação%20de%20Requisitos/Entrevista/Imagens/Geral%201.jpg)

As questões dessa versão da entrevista, são:

1. Você me permite gravar esta entrevista em áudio?
2. Todo dia tem fila para a recarga, já pensou se não fosse preciso pegá-la?
3. Você costuma recarregar a carteirinha aqui todos os dias ou coloca créditos para a semana ou mês?
4. Pelo menos agora você tem como ver seu saldo no MW antes de pegar essa fila, né? Você costuma usar esse recurso?
5. Já que há essa opção, você acha que seria bom poder colocar recarga também por lá?
6. Nas você tem costume de comprar coisas pela internet?
7. O que mais você acha que o MW poderia fazer por você?

Essa foi a primeira entrevista gerada, que reflete os erros da dupla, pois, como avaliado na figura acima, tornou-se um questionário. É importante lembrar que a entrevista trata de detalhes, então deve ser o mais direto possível e não tão abrangente quanto essa primeira versão. Entretanto, essa elaboração nos permitiu levantar questionamentos importantes relacionados ao matrícula web,, como por exemplo o motivo de ter o valor máximo de 32 créditos por semestre, esses questionamentos geraram as questões a seguir.

## [Entrevista aos desenvolvedores do matrícula web](table) <a name="entrevista02"></a> <a name = "entrevistasDesenvolvedores">

A entrevista esboçada abaixo foi desenvolvida pela dupla **Adrianne Alves e Mateus Oliveira** , com o objetivo de coletar informações desconhecidas a respeito do sistema Matrícula Web, aquelas que não conseguimos ter acesso apenas através da internet.

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Elicitação%20de%20Requisitos/Entrevista/Imagens/Cpd%202.jpg)
[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Elicitação%20de%20Requisitos/Entrevista/Imagens/Cpd%202.jpg)

As questões dessa entrevista são:

1. Quando o matrícula web foi concebido?
2. Quais eram as principais demandas para a criação/concepção do matrícula web?
3. A partir de quanto tempo o aluno é excluído do banco de dados do sistema? (alunos não regulares)
4. Quais são os sistemas com os quais o matrícula web é integrado? Como essa integração funciona?
5. Qual é o papel da secretaria no sistema?
6. Quais são os critérios para o trancamento geral?
7. Quais são os critérios para o trancamento de disciplinas?
8. Como é disponibilizada a relação de matérias e professores que compõe a oferta de disciplinas?
9. Qual é o papel do coordenador no matrícula web (ex: limitação de créditos)?

As perguntas dessa entrevista se tornaram mais específicas e destinadas à levantar informações obscuras a cerca das funcionalidades do sistema. Posterior à montagem pela dupla, **todos os componentes do grupo revisaram** e apontaram sugestões de escrita, que culminou em uma solicitação ao cpd no horário de atendimento para a realização da entrevista que acontecerá em tempo posterior à essa postagem.

## [Entrevista com Coordenador](#table) <a name="entrevista03"></a>

Entrevista fechada elaborada por **Victor Leite**, com o intuito de elicitar requisitos relacionados ao ator Coordenador.

Propósito: Entender a participação do(a) coordenador(a) no MW, especialmente no processo de oferta de disciplinas.

1. Quais são as permissões/features que só você, como coordenador, possui?
2. Qual é a sua participação na oferta de disciplinas? Como esse processo acontece?
3. Quais são as regras de negócio para a oferta de disciplinas? E para a oferta individual (pré-matrícula)?
4. Quais são os critérios/informações importantes para que uma disciplina seja ofertada? E como você recebe as informações de quantidade de professores, salas disponíveis, etc?
5. É você mesmo quem faz o “lançamento” da oferta de disciplinas? Se sim, você utiliza o MW pra isso, e como? Se não, qual sistema e como ele se integra ao MW (seu escopo)?

## [Entrevista com Funcionário SAA](#table) <a name="entrevista04"></a>

Entrevista fechada elaborada por **Victor Leite**, com o intuito de elicitar requisitos relacionados à figura da Secretaria da UnB.

Propósito: Entender a participação do(a) funcionário(a) do SAA no MW, especialmente no processo de matrícula.

1. Quais são as permissões/features que só você, como funcionário(a) do SAA, possui?
2. Qual sua participação no processo de matrículas? Como esse processo acontece?
3. Você utiliza o MW para realizar as matrículas? Se sim, que funcionalidade(s) você utiliza? Se não, que 4. sistema utiliza e como ele é integrado ao MW (seu escopo)?
5. Que funcionalidade você mais utiliza? E como?
6. Que processos hoje realizados “manualmente” por você, você gostaria que fosse realizado de forma automática e/ou pelos próprios alunos pelo MW?

## [RESULTADOS](#table) <a name="resultado"></a>

### Na época da Postagem

Apesar de possuir o roteiro das entrevistas pronto, o grupo entrou em contato com os atores listados mas até o momento não existem respostas. Foi enviado um email para a coordenação e para o atual coordenador de engenharia de software, além disso, procurou-se por meio de outras mídias, como whatsapp,  ex-coordenadores de curso, a fim de obter a visão destes.

### Após 1 mês

#### Entrevista com Coordenador

Tendo em vista a dificuldade em marcar horário para a entrevista, **Adrianne Alves** enviou um email para o coordenador André, checando se, visto o tempo ocupado dele, poderia responder às perguntas por email. O corpo do email, foi o seguinte:

"""
Boa tarde, Meu nome é Adrianne, sou estudante de engenharia de software e gostaria de sanar algumas dúvidas a respeito do matrícula web para um trabalho da matéria de Requisitos de software. Segue abaixo um compilado de 5 perguntas abertas, ficaria extremamente grata caso respondesse.

Propósito: Entender a participação do(a) coordenador(a) no Matrícula Web, especialmente no processo de oferta de disciplinas.

Quais são as atividades relacionadas ao matrícula web as quais só você, como coordenador, tem acesso?
Qual é a sua participação na oferta de disciplinas? Como esse processo acontece?
Quais são as principais regras para formulação da oferta de disciplinas? E para a oferta individual (pré-matrícula)?
Quais são os critérios importantes para que uma disciplina seja ofertada? E como você recebe as informações de quantidade de professores, salas disponíveis, etc?
É você mesmo quem faz o “lançamento” da oferta de disciplinas? Se sim, você utiliza o Matrícula Web para isso, como? Se não, qual sistema e como ele se integra ao Matrícula Web?

Adrianne Alves
Estudante de Engenharia de Software - UnB
"""

**A resposta do coordenador foi a seguinte:**

"""
Bom dia Adrianne,

Caso deseje conversar comigo, podemos conversar na quinta-feira às 10:00.
Aguardo a sua confirmação.


Cordialmente,

André Barros de Sales.
"""

Dessa forma, na quarta feira, o aluno **Mateus Oliveira** foi à sala dele e realizou a entrevista.

Os resultados obtidos, de maneira sintetizada, foram os seguintes:

O coordenador não tem acesso nenhum ao matrícula web, não possui login ou senha no sistema. Para atividades de reajuste de matrícula ele utiliza um sistema específico chamado SIGRA, que não se comunica diretamente com o matrícula web. Além disso, quando precisa de informações específicas de uma disciplina ou oferta ele precisa acessar o matrícula web no perfil de aluno. A partir de então ficou mais claro como ocorre a participação do coordenador no ambiente do sistema estudado.
