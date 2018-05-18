## Histórico de Revisões

Data | Versão | Descrição | Autor
-- | -- | -- | --
14/03/2018 | 0.1 | Criação do Rich Picture Modelo Inicial | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin, Victor Leite e Vinícius Cantuária
15/03/2018 | 0.1 | Criação do Rich Picture Modelo Geral versão 1 | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin, Victor Leite e Vinícius Cantuária
16/03/2018 | 0.2 | Atualização do Rich Picture Modelo Geral | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin, Victor Leite e Vinícius Cantuária
16/03/2018 | 0.3 | Criação do Rich Picture Matrícula de aluno | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin, Victor Leite e Vinícius Cantuária
18/03/2018| 0.4 | Criação do Rich Picture Coordenador | Adrianne Alves
12/04/2018 | 0.5 | Adição de tags para os Rich Pictures individuais | Vinícius Cantuária

## Sobre a Técnica

Na modelagem de um programa existem muitos aspectos envolvidos e, sendo essa atividade intimamente ligada ao cliente, é preciso que o mesmo expresse suas ideias, sendo assim, é necessário que não seja utilizada linguagem técnica com um cliente que não é técnico, pois não o permite compreender os aspectos envolvidos na concepção do sistema. Nesse sentido, o rich picture consiste em um artefato de pré-rastreabilidade focado na representação de ideias de maneira menos formal, o que deixa mais claro pro cliente o que está sendo concebido e o possibilita introduzir novas ideias e auxiliar a equipe de desenvolvimento no entendimento do problema e aspectos obscuros à ele.

É um artefato importante para a compilação de ideias, assim como a observação clara de atividades desempenhadas por papeis bem determinados no ecossistema que abrange o problema estudado. É flexível e permite a participação direta do cliente, o que o deixa mais confortável sobre o resultado do projeto que está em produção. Além disso, é de produção livre, permitindo que possa ser feito à mão livre e em qualquer ambiente que seja conveniente.

## Aplicação da Técnica

#### Aplicações Individuais
* [Adrianne](#adrianne)
* Mateus de Oliveira
<!-- * [Mateus de Oliveira](#mateus) -->
* Matheus Roberto
<!-- * [Matheus Roberto](#matheus) -->
* Pedro
<!-- * [Pedro](#pedro) -->
* Victor
<!-- * [Victor](#victor) -->
* [Vinícius](#vinicius)

### Matrícula Web

Observou-se que o sistema estudado possui quatro principais atores, sendo eles : Coordenador, secretaria, aluno e o professor. A abordagem do grupo consistiu na produção de um rich picture geral considerando um período pré- matriculaWeb, ou seja, com foco nas questões que levaram à criação do matrícula web existente hoje, como por exemplo, os principais problemas enfrentados na realização de matrícula por alunos. Após esse período o grupo se empenhou em produzir outro rich picture geral contando com as funcionalidades presentes no sistema e considerando especificação de alguns atores como pós graduação, aluno especial, graduação, coordenador e sistemas externos.

Estudando os rich pictures elaborados, percebeu-se que a atividade de realização de matrícula consistia na principal funcionalidade do sistema, de modo que tornou-se necessário elaborar um rich picture especial para esse caso. Assim, o aluno se tornou ator principal e foi representado o fluxograma que descreve a sucessão de passos para se obter êxito nessa tarefa.

### Modelo Inicial

![img](https://preview.ibb.co/dbc0pn/richpicture_Modelo_Inicial_Mao.jpg)

Nessa imagem temos quatro diferentes atores : A secretaria, coordenador, professor e aluno. Nessa modelagem foram representados os fatores levantados através de divagação dos membros do grupo a respeito das necessidades e problemas enfrentados anteriormente ao surgimento do matrícula web. O Coordenador sempre lotado de atividades relacionadas ao reajuste de matrículas, assim como o gerenciamento da lista de espera, o professor com preocupações a respeito do controle de menção e matrícula de alunos, sendo essa atividade posteriormente relacionada ao menção Web, sistema utilizado por eles para responder a essa demanda.

Além disso, o aluno constantemente levado a se deslocar para realizar atividades simples como matrícula, consulta de oferta de disciplinas, reajustes, trancamento, relatórios como o quadro resumo, lista de espera ou grade horária. A secretaria, por sua vez sempre concentrando todas as atividades, atendendo ligações  e atendendo a demandas de uma grande quantidade de pessoas, responsável pelo controle de vagas, matrícula de alunos, gerência de grande quantidade de cursos e consequente responsabilidade na perda de arquivos. Em caso de atualização de informações sobre os alunos as atividade se davam manualmente, tanto para mudança de curso, matérias cursadas, status do aluno na universidade e seu rendimento.

Um ponto forte a ser considerado de responsabilidade excessiva da secretaria é a constante necessidade de divulgação de informações, como grade horária, fluxograma do curso, oferta de disciplinas, os quais antes de serem feitos pelo matrícula web se davam manualmente. O fluxo dessa atividade partia da solicitação à consequente impressão do documento.

### Geral

#### Versão 1

![img](https://preview.ibb.co/cm3XkS/richpicture_Geral_Versao1.jpg)

#### Versão 2

![img](https://preview.ibb.co/egh89n/richpicture_Geral_Mao.jpg)

Esse modelo ilustra o matrícula web em sua totalidade, reconhecendo personagens diferenciados como graduação, pós graduação e aluno especial que podem desempenhar ou realizar atividades específicas no sistema. De maneira geral, procurou-se ilustrar toda a logística demonstrando a relação da aplicação com sistemas externos reconhecidos ou não reconhecidos como SAA e SAEWEB que apresentam grande dúvida pra equipe por não ficar explícito de que maneira ocorre a interação. Por suposição do grupo, adotou-se que a secretaria desempenha um papel importante nessa relação, que através do processamento do sistema deixa algumas funções bem definidas.

Os pontos centrais das atividades englobam os departamentos, os cursos, disciplinas, dados dos alunos e corpo docente, o que possibilita que o coordenador consiga gerenciar a lista de espera, assim como a matrícula confirmando, recusando, requisitando,trancando ou retirando matérias para os alunos. Os alunos de pós-graduação possuem, nesse rich picture ainda uma atividade obscura para a equipe possivelmente sendo capaz de gerenciar a sua matrícula pelo sistema. Nessa versão foi possível constatar o aluno especial, que pode realizar curso de verão ou participar no sistema como visitante.

A graduação, de maneira geral pode visualizar seus dados por meio de relatórios como histórico, grade horária, quadro resumo, dados pessoais ou saldo do R.U, sendo essa última uma funcionalidade não tão antiga. De maneira geral, esse modelo expressa os desejos dos alunos, como preferência por professor, dúvidas sobre final da formação, trancamentos, vagas nas turmas ou matérias conseguidas por meio da realização da matrícula.

#### Matrícula de Aluno

![img](https://preview.ibb.co/gDxY9n/richpicture_Aluno_Maos.jpg)

O rich picture destinado a matrícula de aluno consiste em um rich picture que traduz o fluxo de matrícula, assim, como o esperado, no centro encontra-se o ator aluno. Além disso, ele se relaciona diretamente com o coordenador em casos de condição, reintegrados ou PNE e indireta ao necessitar da realização do ajuste de matrícula. Para o coordenador existem as tarefas de matrícula e adição à fila em caso de solicitação de matrícula em disciplinas sem vaga.

O aluno tem acesso à oferta individual na pré-matrícula ou simples solicitação de matrícula, representando como resultado o sucesso na matrícula ou insucesso que encaminha o processo à fila de espera. Além disso, mesmo após a obtenção do resultado é possível retirar ou adicionar disciplinas no ajuste de matrícula. Uma ação imediata disponível após o login é o trancamento geral ou exclusivo de uma disciplina.

## Rich Picture produzido por Adrianne <a name="adrianne"></a>

### Coordenador

Rich Picture desenvolvido pela aluna Adrianne Alves da Silva a fim de compreender a função do coordenador de curso no matrícula web. Entretanto, observa-se que existem ainda muitas informações a serem descobertas a partir da atividade desenvolvida por este ator.

![img](https://preview.ibb.co/dOa0jx/rich_Picture_Coordenador.jpg)

É possível perceber que com relação às regras de negócio da aplicação, o coordenador desempenha papel importante para a realização da matrícula do aluno, definindo em último estágio a sua matrícula nas disciplinas desejadas. Além disso, percebe-se uma forte relação com o professor, um ator que não utiliza de maneira direta o matrícula web, mas participa das regras de negócio existentes.

## Rich Picture produzido por Vinícius <a name="vinicius"></a>

### Aluno de Graduação

![](Rich-Picture/aluno-graduacao-vinicius.png)
[Imagem ampliada](https://camo.githubusercontent.com/27b93a48fd7d393b0b5635e1d9d805935736eacc/687474703a2f2f6936352e74696e797069632e636f6d2f6477617a72722e6a7067)
