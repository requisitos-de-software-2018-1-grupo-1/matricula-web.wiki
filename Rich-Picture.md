[Histórico de Revisões](Históricos-de-Revisões#richPicture)

## Índice Analítico <a name = "indicerich"></a>
  - 1 [Rich Picture](#richpicture)
    - 1.1 [Matrícula Web](#matriculaweb)
    - 1.2 [Metodologia](#metodologia)
    - 1.3 [Artefatos](#artefatos)
      - 1.3.1 [Modelo Inicial](#richpicture01)
      - 1.3.2 [Modelo geral primeira versão](#richpicture02)
      - 1.3.3 [Modelo geral segunda versão](#richpicture03)
      - 1.3.4 [Matrícula de Aluno](#richpicture04)
      - 1.3.5 [Rich Picture Geral](#richpicture05)
      - 1.3.6 [Coordenador](#richpicture06)
      - 1.3.7 [Aluno de Graduação](#richpicture07)
  - 2 [Referências](#diagramasReferencias)

## 1 Rich Picture <a name="richpicture"></a>

Na modelagem de um programa existem muitos aspectos envolvidos e, sendo essa atividade intimamente ligada ao cliente, é preciso que o mesmo expresse suas ideias, sendo assim, é necessário que não seja utilizada linguagem técnica com um cliente que não é técnico, pois não o permite compreender os aspectos envolvidos na concepção do sistema. Nesse sentido, o **rich picture** consiste em um artefato de **pré-rastreabilidade** focado na representação de ideias de maneira menos formal, o que deixa mais claro pro cliente o que está sendo concebido e o possibilita introduzir novas ideias e auxiliar a equipe de desenvolvimento no entendimento do problema e aspectos obscuros à ele.

É um artefato importante para a compilação de ideias, assim como a observação clara de atividades desempenhadas por papeis bem determinados no ecossistema que abrange o problema estudado. É flexível e permite a participação direta do cliente, o que o deixa mais confortável sobre o resultado do projeto que está em produção. Além disso, é de produção livre, permitindo que possa ser feito à mão livre e em qualquer ambiente que seja conveniente.

[<--](#indicerich)

## 1.1 Matrícula Web <a name="matriculaweb"></a>

Observou-se que o sistema estudado possui quatro principais atores, sendo eles : Coordenador, secretaria, aluno e o professor. A abordagem do grupo consistiu na produção de um rich picture geral considerando um período pré- matriculaWeb, ou seja, com foco nas questões que levaram à criação do matrícula web existente hoje, como por exemplo, os principais problemas enfrentados na realização de matrícula por alunos. Após esse período o grupo se empenhou em produzir outro rich picture geral contando com as funcionalidades presentes no sistema e considerando especificação de alguns atores como pós graduação, aluno especial, graduação, coordenador e sistemas externos.

Estudando os rich pictures elaborados, percebeu-se que a atividade de realização de matrícula consistia na principal funcionalidade do sistema, de modo que tornou-se necessário elaborar um rich picture especial para esse caso. Assim, o aluno se tornou ator principal e foi representado o fluxograma que descreve a sucessão de passos para se obter êxito nessa tarefa. 

[<--](#indicerich)

## 1.2 Metodologia Adotada <a name="metodologia"></a>

Os RichPictures foram desenvolvidos em grupo, com todos da equipe em **brainstorms** de ideias, a partir dos quais iniciavam-se com o relato de todas as ideias possíveis, partindo de um ator ou de uma regra de negócio, até se obter algo próximo da totalidade. Após esse processo, na mesma reunião a equipe montava em conjunto o RichPicture, relacionando os elementos de maneira lógica e que fizesse sentido para todos. Levando em consideração as regras de negócio, o richPicture mais importante para o correto entendimento de acordo às regras de negócio é o de matrícula do aluno.

Abaixo segue a relação dos RichPictures produzidos.</p> 

ID<a name="Richs"></a> | Título
-- | --
[RP1](#richpicture01) | Modelo Inicial
[RP2](#richpicture02) | Modelo geral primeira versão
[RP3](#richpicture03) | Modelo geral segunda versão
[RP4](#richpicture04) | Matrícula de Aluno
[RP5](#richpicture05) | Rich Picture Geral
[RP6](#richpicture06) | Coordenador
[RP7](#richpicture07) | Aluno de Graduação

[<--](#indicerich)

## 1.3 Artefatos <a name="artefatos"></a>

## 1.3.1 [Modelo Inicial](#Richs) <a name="richpicture01"></a>

Produzido por toda equipe, consiste em um modelo inicial do sistema.

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Modelo%20Inicial.jpg)

[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Modelo%20Inicial.jpg)

[<--](#Richs)

<p align = "justify"> Nessa imagem temos quatro diferentes atores : A secretaria, coordenador, professor e aluno. Nessa modelagem foram representados os fatores levantados através de divagação dos membros do grupo a respeito das necessidades e problemas enfrentados anteriormente ao surgimento do matrícula web. O Coordenador sempre lotado de atividades relacionadas ao reajuste de matrículas, assim como o gerenciamento da lista de espera, o professor com preocupações a respeito do controle de menção e matrícula de alunos, sendo essa atividade posteriormente relacionada ao menção Web, sistema utilizado por eles para responder a essa demanda.

Além disso, o aluno constantemente levado a se deslocar para realizar atividades simples como matrícula, consulta de oferta de disciplinas, reajustes, trancamento, relatórios como o quadro resumo, lista de espera ou grade horária. A secretaria, por sua vez sempre concentrando todas as atividades, atendendo ligações  e atendendo a demandas de uma grande quantidade de pessoas, responsável pelo controle de vagas, matrícula de alunos, gerência de grande quantidade de cursos e consequente responsabilidade na perda de arquivos. Em caso de atualização de informações sobre os alunos as atividade se davam manualmente, tanto para mudança de curso, matérias cursadas, status do aluno na universidade e seu rendimento.

Um ponto forte a ser considerado de responsabilidade excessiva da secretaria é a constante necessidade de divulgação de informações, como grade horária, fluxograma do curso, oferta de disciplinas, os quais antes de serem feitos pelo matrícula web se davam manualmente. O fluxo dessa atividade partia da solicitação à consequente impressão do documento.</p>

[<--](#Richs)

## 1.3.2 [Modelo geral primeira versão](#Richs) <a name="richpicture02"></a>

Produzido por toda equipe, consiste em um modelo geral inicial do sistema.

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Geral%20Versão%201.jpg)
[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Geral%20Versão%201.jpg)

[<--](#Richs)

## 1.3.3 [Modelo geral segunda versão](#Richs) <a name="richpicture03"></a>

Produzido por toda equipe, consiste na evolução do modelo geral do sistema apresentado anteriormente.

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Geral.jpg)
[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Geral.jpg)

[<--](#indicerich)

<p align = "justify"> Esse modelo ilustra o matrícula web em sua totalidade, reconhecendo personagens diferenciados como graduação, pós graduação e aluno especial que podem desempenhar ou realizar atividades específicas no sistema. De maneira geral, procurou-se ilustrar toda a logística demonstrando a relação da aplicação com sistemas externos reconhecidos ou não reconhecidos como SAA e SAEWEB que apresentam grande dúvida pra equipe por não ficar explícito de que maneira ocorre a interação. Por suposição do grupo, adotou-se que a secretaria desempenha um papel importante nessa relação, que através do processamento do sistema deixa algumas funções bem definidas.

Os pontos centrais das atividades englobam os departamentos, os cursos, disciplinas, dados dos alunos e corpo docente, o que possibilita que o coordenador consiga gerenciar a lista de espera, assim como a matrícula confirmando, recusando, requisitando,trancando ou retirando matérias para os alunos. Os alunos de pós-graduação possuem, nesse rich picture ainda uma atividade obscura para a equipe possivelmente sendo capaz de gerenciar a sua matrícula pelo sistema. Nessa versão foi possível constatar o aluno especial, que pode realizar curso de verão ou participar no sistema como visitante.

A graduação pode visualizar seus dados por meio de relatórios como histórico, grade horária, quadro resumo, dados pessoais ou saldo do R.U, sendo essa última uma funcionalidade não tão antiga. De maneira ampla, esse modelo expressa os desejos dos alunos, como preferência por professor, dúvidas sobre final da formação, trancamentos, vagas nas turmas ou matérias conseguidas por meio da realização da matrícula.</p>

[<--](#Richs)

## 1.3.4 [Matrícula de Aluno](#Richs) <a name = "richmatriculaAluno"> <a name="richpicture04"></a>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Aluno.jpg)
[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Aluno.jpg)

[<--](#Richs)

<p align = "justify"> O rich picture destinado a matrícula de aluno consiste em um rich picture que traduz o fluxo de matrícula, assim, como o esperado, no centro encontra-se o ator aluno. Além disso, ele se relaciona diretamente com o coordenador em casos de condição, reintegrados ou PNE e indireta ao necessitar da realização do ajuste de matrícula. Para o coordenador existem as tarefas de matrícula e adição à fila em caso de solicitação de matrícula em disciplinas sem vaga.

O aluno tem acesso à oferta individual na pré-matrícula ou simples solicitação de matrícula, representando como resultado o sucesso na matrícula ou insucesso que encaminha o processo à fila de espera. Além disso, mesmo após a obtenção do resultado é possível retirar ou adicionar disciplinas no ajuste de matrícula. Uma ação imediata disponível após o login é o trancamento geral ou exclusivo de uma disciplina.</p>

[<--](#Richs)

### 1.3.5 [Rich Picture Geral](#Richs) <a name="richpicture05"></a>

<p align = "justify"> O Rich Picture abaixo foi desenvolvido por Adrianne Alves tendo como foco uma maior descontração para o Rich Picture geral do sistema.</p>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Geral.jpeg)

[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Geral.jpeg)

[<--](#Richs)

<p align = "justify"> O Rich Picture abaixo foi desenvolvido por Matheus Roberto.</p>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/RichPicMatheus.png)

### 1.3.6 [Coordenador](#Richs) <a name="richpicture06"></a>

<p align = "justify"> Rich Picture desenvolvido pela aluna Adrianne Alves da Silva a fim de compreender a função do coordenador de curso no matrícula web. Entretanto, observa-se que existem ainda muitas informações a serem descobertas a partir da atividade desenvolvida por este ator.</p>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Coordenador.jpeg)

[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Coordenador.jpeg)

[<--](#Richs)

<p align = "justify"> É possível perceber que com relação às regras de negócio da aplicação, o coordenador desempenha papel importante para a realização da matrícula do aluno, definindo em último estágio a sua matrícula nas disciplinas desejadas. Além disso, percebe-se uma forte relação com o professor, um ator que não utiliza de maneira direta o matrícula web, mas participa das regras de negócio existentes.</p>

[<--](#Richs)

### 1.3.7 [Aluno de Graduação](#Richs) <a name = "richAlunoGraduacao"> <a name="richpicture07"></a>

<p align = "justify"> O Rich Picture abaixo foi desenvolvido por Vinícius Cantuária.</p>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Vin%C3%ADcius%20Aluno%20Graduação.jpg)

[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Vin%C3%ADcius%20Aluno%20Graduação.jpg)

[<--](#Richs)

<p align = "justify"> O Rich Picture abaixo foi desenvolvido por Adrianne Alves como uma versão ilustrativa das atividades do aluno de graduação dentro do sistema.</p>

![](https://github.com/Requisitos-Grupo1/MatriculaWeb/blob/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Aluno.jpeg)

[Imagem Ampliada](https://raw.githubusercontent.com/Requisitos-Grupo1/MatriculaWeb/master/Pré-Rastreabilidade/Rich%20Picture/Adrianne%20Aluno.jpeg)

[<--](#Richs)

<p align = "justify"> O Rich Picture abaixo foi desenvolvido por Pedro Kelvin.</p>

![Imgur](https://i.imgur.com/vCzV8Qx.png?1)


[Ampliar imagem](https://i.imgur.com/vCzV8Qx.png?1)




[<--](#Richs)

#### 2 Referências <a name="diagramasReferencias"></a>

  * [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 22. 2018. 37 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.

[**Drive do artefato**](https://drive.google.com/drive/folders/1EjhDMxKUJuw_elg6WrM4dNyHC9GyeAlt)
