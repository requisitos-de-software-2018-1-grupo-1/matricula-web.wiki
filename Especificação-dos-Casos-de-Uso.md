Data | Versão | Descrição | Autor |
-- | -- | -- | --
17/04/2018 | 0.0 | Criação do documento | Adrianne Alves da Silva
17/04/2018 | 0.1 | Adição da estrutura inicial  | Adrianne Alves da Silva
17/04/2018 | 0.2 | Adição do caso de uso US01 | Adrianne Alves da Silva
17/04/2018 | 0.3 | Adição do caso de uso US02 | Adrianne Alves da Silva
17/04/2018 | 0.4 | Adição do caso de uso US03 | Adrianne Alves da Silva
17/04/2018 | 0.5 | Adição do caso de uso US04 | Adrianne Alves da Silva
17/04/2018 | 0.6 | Adição do caso de uso US05 | Adrianne Alves da Silva
17/04/2018 | 0.7 | Adição do UC16 - Selecionar Nível Superior | Vinícius Cantuária
17/04/2018 | 0.8 | Adição do UC06 - Confirmar Lista de Espera | Pedro Kelvin
17/04/2018 | 0.9 | Adição do UC07 - Visualizar dados | Pedro Kelvin
17/04/2018 | 0.10 | Adição do UC08 - Trancar disciplina | Pedro Kelvin
17/04/2018 | 0.11 | Adição do UC09 - Fazer logout do sistema | Matheus Roberto
17/04/2018 | 0.12 | Adição do UC10 - Visualizar histórico escolar | Matheus Roberto
17/04/2018 | 0.13 | Adição do UC11 - Visualizar IRA | Matheus Roberto
17/04/2018 | 0.14 | Adição do UC12 - Retirar Disciplina | Matheus Roberto
17/04/2018 | 0.15 | Adição do UC13 - Visualizar resultado da matrícula | Matheus Roberto
18/04/2018 | 0.16 | Adição do UC17 - Visualizar Curso | Vinícius Cantuária
18/04/2018 | 0.17 | Atualização de numeração dos casos de Uso | Adrianne Alves da Silva
18/04/2018 | 0.18 | Adição do UC18 - Realizar Login | Vinícius Cantuária
18/04/2018 | 0.19 | Adição do UC19 - Confirmar Cadastro no MW | Mateus de Oliveira
18/04/2018 | 0.20 | Adição do UC20 - Recuperar Senha | Mateus de Oliveira
18/04/2018 | 0.21 | Adição do UC21 - Editar dados pessoais | Mateus de Oliveira
18/04/2018 | 0.22 | Adição do UC22 - Imprimir Quadro Resumo | Mateus de Oliveira
18/04/2018 | 0.23 | Adição do UC23 - Resolver reCAPTCHA | Mateus de Oliveira
18/04/2018 | 0.24 | Adição do UC14 - Visualizar Histórico Escolar | Vinícius Cantuária
18/04/2018 | 0.25 | Adição do UC15 - Visualizar Quadro Resumo | Vinícius Cantuária
18/04/2018 | 0.26 | Adição de atores a alguns casos de uso | Vinícius Cantuária
18/04/2018 | 0.27 | Adição do UC24 - Visualizar Disciplina | Vinícius Cantuária
18/04/2018 | 0.28 | Adição do índice | Vinícius Cantuária
15/03/2018 | 0.29 | Alteração das chaves primárias | Adrianne Alves, Mateus de Oliveira, Matheus Roberto, Pedro Kelvin e Vinícius Cantuária

# Matrícula Web

#### Índice dos Casos de Uso

  * [UC01 - Matricular em Disciplina](#UC01)
  * [UC02 - Solicitar Diploma](#UC02)
  * [UC03 - Trancar Matrícula Geral](#UC03)
  * [UC04 - Visualizar Saldo do Restaurante Universitário](#UC04)
  * [UC05 - Visualizar Oferta de Disciplinas](#UC05)
  * [UC06 - Confirmar Lista de Espera](#UC06)
  * [UC07 - Visualizar Dados](#UC07)
  * [UC08 - Trancar Disciplina](#UC08)
  * [UC09 - Fazer Logout do Sistema](#UC09)
  * [UC10 - Visualizar histórico escolar](#UC10)
  * [UC11 - Visualizar IRA](#UC11)
  * [UC12 - Retirar Disciplina](#UC12)
  * [UC13 - Visualizar resultado da matrícula](#UC13)
  * [UC14 - Visualizar Histórico Escolar](#UC14)
  * [UC15 - Visualizar Quadro Resumo](#UC15)
  * [UC16 - Selecionar Nível Superior](#UC16)
  * [UC17 - Visualizar Curso](#UC17)
  * [UC18 - Realizar Login](#UC18)
  * [UC19 - Confirmar Cadastro no MW](#UC19)
  * [UC20 - Recuperar Senha](#UC20)
  * [UC21 - Editar dados pessoais](#UC21)
  * [UC22 - Imprimir Quadro Resumo](#UC22)
  * [UC23 - Resolver reCAPTCHA](#UC23)
  * [UC24 - Visualizar Disciplina](#UC24)

## Caso de Uso : UC01 - Matricular em Disciplina <a name="UC01"></a>

FP01 - Matricular em Disciplina

1.0 Breve Descrição

Tem como objetivo incluir uma disciplina na matrícula do aluno, para que este consiga cursá-la durante o semestre corrente.

2.0   Breve descrição dos atores

      2.1 Aluno
      2.2 Coordenador  

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Deve haver vaga nas turmas da disciplina de interesse;

      Aluno deve estar logado no sistema.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide se matricular em uma disciplina e realiza login na plataforma.

      1. Aluno acessa a opção matrícula vínculada.
      2. Aluno aperta em confirmar matrícula na matéria desejada.
      3. Aluno clica em enviar solicitação.
      4. Sistema apresenta mensagem de solicitação realizada com sucesso.
      5. O caso de uso se encerra.

5.0 Fluxos Alternativos

      5.1 FA01 - Recusar disciplina

      Se no passo 2 do fluxo básico o aluno percebe que a disciplina desejada foi ofertada, mas não na turma que ele quer, então

        1. Aluno aperta em recusar matrícula na turma indesejada
        2. Aluno clica em enviar solicitação.
        3. Sistema apresenta mensagem de solicitação realizada com sucesso.
        4. O caso de uso se encerra.

      5.2 FA02 - Adicionar Disciplina

      Se no passo 1 do fluxo básico o aluno percebe que a disciplina desejada não foi ofertada, então

        1. Aluno acessa a área Adicionar Disciplina
        2. Aluno Preenche os campos turma, código da disciplina e prioridade
        3. Aluno aperta em Adicionar Disciplina.
        4. Aluno aperta em Enviar Solicitação.
        5. Sistema apresenta mensagem de solicitação realizada com sucesso.
        6. Aluno acessa a opção Resultado e observa a matrícula na disciplina.

      5.3 FA03 - Entrar na lista de espera

      Se no passo 6 o aluno observa que a matrícula não pôde ser concluída, então

        1. Aluno seleciona a opção confirmar lista de espera.
        2. Aluno consulta opção Resultado e observa que foi matriculado.

      5.4 FA04 - Matricular com o coordenador

      Se no passo 2 aluno observa que não foi matriculado na disciplina que deseja, então

        1. Aluno visita a coordenação
        2. Coordenador vai em pesquisar
        3. Coordenador pesquisa por disciplinas
        4. Coordenador matricula o aluno através do SIGRA
        5. Aluno consulta Resultado e observa que foi matriculado.

6.0 Fluxo de Excessão

      6.1 FE01 - Erro ao solicitar Disciplina

        1. Aluno acessa a opção matrícula vínculada.
        2. Aluno aperta em confirmar matrícula na matéria desejada.
        3. Aluno clica em enviar solicitação.
        4. Sistema apresenta erro avisando que disciplina possui pré requisito não cumprido pelo aluno.
        5. Caso de Uso se Encerra.

7.0 Pós Condições

      7.1 O sistema apresentar mensagem informando sucesso na matrícula do aluno.

## Caso de Uso : UC02 - Solicitar Diploma <a name="UC02"></a>

FP02 - Solicitar Diploma

1.0 Breve Descrição

Tem como objetivo fornecer ao aluno a possibilidade de solicitar o diploma por meio do sistema web.

2.0 Breve descrição dos atores

      2.1 Aluno
      2.2 Secretaria

3.0 Pré Condições

    Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;    

    Aluno deve ser provável formando        

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno está em situação de possível formando e decide solicitar o seu diploma.

      1. Aluno acessa o menu Serviços;
      2. Aluno seleciona a opção solicitar diploma;
      3. Aluno envia solicitação;
      4. Sistema apresenta mensagem de solicitação realizada com sucesso.
      5. O caso de uso se encerra.

5.0 Fluxos Alternativos

      Não se aplica.

6.0 Fluxo de Excessão

      6.1 FE02 - Erro ao solicitar Diploma

        1. Aluno acessa o menu Serviços;
        2. Aluno seleciona a opção solicitar diploma;
        3. Sistema retorna mensagem de erro, pois aluno não é provável formando.
        4. Caso de Uso se Encerra.

7.0 Pós Condições

      7.1 O sistema apresentar mensagem informando sucesso na solicitação de diploma.

## Caso de Uso : UC03 - Trancar Matrícula Geral <a name="UC03"></a>

FP03 - Trancar Matrícula Geral

1.0 Breve Descrição

Objetiva desfazer vínculo do aluno com a universidade durante o semestre letivo.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado no sistema.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide se desvincular da universidade e realiza login na plataforma.

      1. Aluno acessa a opção matrícula;
      2. Aluno aperta em Trancamento Geral, aparecerá um botão com o mesmo nome;
      3. Aluno clica em Tracamento Geral;
      4. Sistema apresenta mensagem de Trancamento Realizado com sucesso.
      5. Caso de Uso se encerra.

5.0 Fluxos Alternativos

  Não se aplica.

6.0 Fluxo de Excessão

  Não se aplica

7.0 Pós Condições

      7.1 O sistema apresentar mensagem informando sucesso no trancamento geral.


## Caso de Uso : UC04 - Visualizar Saldo do Restaurante Universitário <a name="UC04"></a>

FP04 - Visualizar Saldo do Restaurante Universitário

1.0 Breve Descrição

Responsável pelo acesso do aluno ao saldo disponível para refeições no R.U.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide visualizar o seu saldo do R.U e realiza login na plataforma.

      1. Aluno loga no sistema;
      2. Aluno vê o saldo no campo superior esquerdo, ao lado da foto;
      3. Caso de Uso se encerra.

5.0 Fluxos Alternativos

  Não se aplica.

6.0 Fluxo de Excessão

    6.1 FE03 - Erro ao tentar visualizar o saldo

      1. Aluno loga no sistema;
      2. Aluno não vê o saldo no campo superior esquerdo, ao lado da foto;
      2. Sistema substitui por mensagem "Visualizar Saldo"
      3. Caso de Uso se Encerra.

7.0 Pós Condições

    7.1 O sistema apresentar o saldo disponível.

## Caso de Uso : UC05 - Visualizar Oferta de Disciplinas <a name="UC05"></a>

FP05 - Visualizar Oferta de Disciplinas

1.0 Breve Descrição

Fornece a informações sobre as disciplinas que estão sendo ofertadas pela universidade.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide visualizar as disciplinas que estão sendo ofertadas na universidade.

      1. Aluno vai até a aba oferta
      2. Aluno seleciona um campus
      3. Aluno seleciona departamento
      4. Aluno visualiza disciplinas ofertadas.      
      5. Caso de Uso se encerra.

5.0 Fluxos Alternativos

    5.1 FA05 - Pesquisar campus

    Se no passo 2 do Fluxo básico o aluno observa que há um grande número de campus, então

      1. Aluno vai até a aba oferta
      2. Aluno pesquisa por um campus
      3. Aluno seleciona um campus
      4. Aluno seleciona departamento
      5. Aluno visualiza disciplinas ofertadas.      
      5. Caso de Uso se encerra.

    5.2 FA03 - Pesquisar departamento

    Se no passo 3 do Fluxo básico ou 4 fluxo alternativo FA06 o aluno observa que há um grande número de departamentos, então

      1. Aluno vai até a aba oferta
      2. Aluno seleciona um campus
      3. Aluno pesquisa por um departamento
      4. Aluno seleciona departamento
      5. Aluno visualiza disciplinas ofertadas.      
      5. Caso de Uso se encerra.

6.0 Fluxo de Excessão

  Não se aplica.

7.0 Pós Condições

    7.1 O sistema apresentar a listagem das disciplinas ofertadas.

## Caso de Uso : UC06 - Confirmar Lista de Espera <a name="UC06"></a>

FP06 - Confirmar lista de espera

1.0 Breve Descrição

Aluno solicitou matricula em determinada disciplina mas após o período de matrícula ele não conseguiu ser matriculado pois as vagas acabaram. Então essa ação é para permanecer na lista de alunos que concorrem por uma vaga.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado;

      Aluno precisa ter requisitado matricula na disciplina que não tem vaga;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide confirmar sua presença na lista de espera para determinada disciplina que está sem vagas.

      1. O aluno faz o login no sistema
      2. O aluno clica em confirmar lista
      3. O aluno seleciona a disciplina
      4. O aluno clica em permanecer na lista
      5. Caso de Uso se encerra.

5.0 Fluxos Alternativos

    5.1 FA06 - Recusar fila de espera

      Se no passo 2 o aluno quiser não confirmar o nome dele na fila de espera, ele pode seguir os seguintes:

      1. O aluno clica em recusar lista
      2. Caso de Uso se encerra.

6.0 Fluxo de Excessão

  Não se aplica.

7.0 Pós Condições

    7.1 O sistema inserir o aluno na fila de espera.

## Caso de Uso : UC07 - Visualizar dados <a name="UC07"></a>

FP07 - Visualizar dados

1.0 Breve Descrição

Aluno deseja conferir seus dados pessoais, tais como email, telefone, nome, endereço, etc.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide visualizar seus dados:

      1. O aluno faz o login no sistema
      2. O aluno clica em DADOS
      3. O aluno clica DADOS PESSOAIS
      4. Caso de Uso se encerra.

5.0 Fluxos Alternativos

  Não se aplica.

6.0 Fluxo de Excessão

  Não se aplica.

7.0 Pós Condições

    7.1 O aluno ter visualizado seus dados com sucesso.

## Caso de Uso : UC08 - Trancar disciplina <a name="UC08"></a>

FP08 - Visualizar dados

1.0 Breve Descrição

Aluno deseja se desvincular de uma disciplina pois não quer mais cursá-la.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado;

      Aluno deve estar matriculado na disciplina que quer trancar;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide se desmatricular de uma disciplina:

      1. O aluno faz o login no sistema
      2. O aluno clica em trancar disciplina
      3. O aluno seleciona a disciplina que deseja
      4. O aluno clica em confirmar
      5. Caso de Uso se encerra.

5.0 Fluxos Alternativos

  Não se aplica.

6.0 Fluxo de Excessão

      6.1 FE04 - Erro ao tentar trancar disciplina

      1. O aluno faz o login no sistema
      2. O aluno clica em trancar disciplina
      3. O aluno vê que o período de trancamento se encerrou.
      5. Caso de Uso se encerra.

7.0 Pós Condições

    7.1 O aluno estar desmatriculado de uma disciplina


## Caso de Uso : UC09 - Fazer logout do sistema <a name="UC09"></a>

FP09 - Fazer logout do sistema

1.0 Breve Descrição

Tem como objetivo realizar a saída da conta do usuário, isso só pode ser feito quando o usuário já estiver logado no sistema.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Ter acesso ao sistema e ser um aluno regular da unb

4.0  Fluxo Básico de Eventos

      1. O aluno faz o login no sistema
      2. O aluno clica em sair

5.0 Fluxos Alternativos

  Não se aplica

6.0 Fluxo de Excessão

  Não se aplica

7.0 Pós Condições

      7.1 O aluno está deslogado do sistema.


## Caso de Uso : UC10 - Visualizar histórico escolar <a name="UC10"></a>

FP10 - Visualizar histórico escolar

1.0 Breve Descrição

Esta funcionalidade é usada para visualizar o histórico escolar, onde pode ser encontradas informações sobre o seu desempenho no curso.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Ter acesso ao sistema e ser um aluno regular da unb

4.0  Fluxo Básico de Eventos

        1. O aluno faz o login no sistema
        2. Clica em "DADOS"
        3. Seleciona a opção histórico escolar
        4. O sistema irá apresentar o histórico escolar

5.0 Fluxos Alternativos

      5.1 FA07 - Impressão do histórico escolar

      1. O aluno faz o login no sistema
      2. Clica em "DADOS"
      3. Seleciona a opção histórico escolar
      4. Clica em "IMPRIMIR" que se encontra ao final da página

      5.2 FA08 - Ver informações sobre disciplinas já cursadas

      1. O aluno faz o login no sistema
      2. Clica em "DADOS"
      3. Seleciona a opção histórico escolar
      4. Clica na matéria que deseja ver as informações
      5. O sistema irá apresentar informações sobre a disciplina

6.0 Fluxo de Excessão

  Não se aplica

7.0 Pós Condições

      7.1 O Visualização do histórico escolar.


## Caso de Uso : UC11 - Visualizar IRA <a name="UC11"></a>

FP11 - Visualizar IRA

1.0 Breve Descrição

Esta funcionalidade é usada para visualizar Índice de Rendimento Acadêmico(IRA) do estudante.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.  

4.0  Fluxo Básico de Eventos

      1. O aluno faz o login no sistema
      2. Clica em "DADOS"
      3. Seleciona a opção quadro de resumo
      4. O sistema irá apresentar o IRA do aluno em um de suas tabelas estará o "Índ. Rend. Acad.".

5.0 Fluxos Alternativos

      Não se aplica

6.0 Fluxo de Excessão

  Não se aplica

7.0 Pós Condições

      7.1 O Visualização do Índice de Rendimento Acadêmico do aluno.



## Caso de Uso : UC12 - Retirar disciplina <a name="UC12"></a>

FP12 - Retirar disciplina

1.0 Breve Descrição

Esta funcionalidade permite que o aluno retire uma disciplina em que ele se matriculou.

2.0   Breve descrição dos atores

     2.1 Aluno

3.0 Pré Condições

O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.  

4.0  Fluxo Básico de Eventos

     1. O aluno faz o login no sistema
     2. Clica em "MATRÍCULA"
     3. Seleciona a opção retirar matrícula
     4. O sistema irá apresentar todas as matérias matriculadas
     5. Selecionar a/as matéria/as que deseja retirar
     6. Clicar em retirar que fica ao final da página
     7. Clicar confirmar na caixa de confirmação que irá aparecer

5.0 Fluxos Alternativos

Não se aplica

6.0 Fluxo de Excessão

     6.1 FE05 - Sistema se encontra fora do período de retirada de matrícula

     1. O aluno faz o login no sistema
     2. Clica em "MATRÍCULA"
     3. Seleciona a opção retirar matrícula
     4. O sistema irá apresentar a mensagem de que o sistema não se encontra no período de retirada de matrícula

     6.2 FE06 - Tentar retirar disciplina sem ter se matriculado

     1. O aluno faz o login no sistema
     2. Clica em "MATRÍCULA"
     3. Seleciona a opção retirar matrícula
     4. O sistema irá apresentar a mensagem falando que o aluno está matriculado em nenhuma disciplina

7.0 Pós Condições

     7.1 O aluno irá conseguir retirar a matrícula indesejada.


## Caso de Uso : UC13 - Visualizar Resultado da matrícula <a name="UC13"></a>

FP13 - Visualizar Resultado da matrícula

1.0 Breve Descrição

Esta funcionalidade permite que o aluno visualize o resultado das matrículas que ele efetuou.

2.0   Breve descrição dos atores

     2.1 Aluno

3.0 Pré Condições

O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.  

4.0  Fluxo Básico de Eventos

     1. O aluno faz o login no sistema
     2. Clica em "MATRÍCULA"
     3. Seleciona a opção "RESULTADO"
     4. O sistema irá apresentar o resultado, com todas as disciplinas que ocorreu a tentativa de se matricular.

5.0 Fluxos Alternativos

5.1 FA11 - Impressão do Resultado

      1. O aluno faz o login no sistema
      2. Clica em "MATRÍCULA"
      3. Seleciona a opção "RESULTADO"
      4. Clica em "IMPRIMIR", que se encontra no final da página

6.0 Fluxo de Excessão

  Não se aplica

7.0 Pós Condições

7.1 O aluno irá conseguir visualizar o resultado das suas tentativas de matrícula.

## UC14 - Visualizar Histórico Escolar <a name="UC14"></a>

FP14 - Visualizar Histórico Escolar

1.0 Breve Descrição

      Visualizar informações pessoais no histórico escolar.

2.0 Breve descrição dos atores

      Aluno

3.0 Pré-Condições

      Aluno deve ser cadastrado no sistema.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando a página é recarregada para área restrita a alunos.
      2. Aluno clica em "dados".
      3. Aluno clica em "Histórico Escolar".
      4. Página recarregada com informações pessoais do aluno.
      5. Fim do caso de uso.

5.0 Fluxos Alternativos

      Não se aplica.

6.0 Fluxo de Excessão

      Não se aplica.

7.0 Pós-Condições

      Não se aplica.

## UC15 - Visualizar Quadro Resumo <a name="UC15"></a>

FP15 - Visualizar Quadro Resumo

1.0 Breve Descrição

      Visualizar condição na universidade no quadro resumo.

2.0 Breve descrição dos atores

      Aluno

3.0 Pré-Condições

      Aluno deve ser cadastrado no sistema.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando a página é recarregada para área restrita a alunos.
      2. Aluno clica em "dados".
      3. Aluno clica em "Quadro Resumo".
      4. Página recarregada com informações pessoais do aluno.
      5. Fim do caso de uso.

5.0 Fluxos Alternativos

      Não se aplica.

6.0 Fluxo de Excessão

      Não se aplica.

7.0 Pós-Condições

      Não se aplica.

## UC16 - Selecionar Nível Superior <a name="UC16"></a>

FP16 - Selecionar Nível Superior

1.0 Breve Descrição

      Fornecer ao visitante os cursos e disciplinas do nível superior desejado.

2.0 Breve descrição dos atores

      2.1 Sistema
      2.2 Visitante

3.0 Pré-Condições

      Não se aplica.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando o Matrícula Web é acessado.
      2. Sistema informa níveis superiores ao visitante.
      3. Visitante seleciona o nível superior desejado.
      4. O nível superior selecionado foi graduação.
      5. Página recarregada com os cursos e as matérias do nível selecionado.
      6. Fim do caso de uso.

5.0 Fluxos Alternativos

      5.1. FA12 - Selecionar Pós-Graduação
            Se no passo 2 do fluxo principal o visitante selecionar pós-graduação, então

                  1. O nível superior selecionado foi pós-graduação.
                  2. O caso de uso retorna para o passo 4.

6.0 Fluxo de Excessão

      Não se aplica.

7.0 Pós-Condições

      Não se aplica.

## UC17 - Visualizar Curso <a name="UC17"></a>

FP17 - Visualizar Curso

1.0 Breve Descrição

      Fornecer ao visitante informações do curso desejado.

2.0 Breve descrição dos atores

      2.1 Sistema
      2.2 Visitante

3.0 Pré-Condições

      Não se aplica.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando o visitante seleciona o nível superior desejado.
      2. Sistema informa campi cadastrados ao visitante.
      3. Visitante seleciona o campus do curso desejado.
      4. Sistema informa curso cadastrados ao visitante.
      5. Visitante seleciona o curso desejado.
      6. Página recarregada com informações básicas de grau, créditos e permanência do curso.
      7. Fim do caso de uso.

5.0 Fluxos Alternativos

      Não se aplica.

6.0 Fluxo de Excessão

      Não se aplica.

7.0 Pós-Condições

      Não se aplica.

## UC18 - Realizar Login <a name="UC18"></a>

FP18 - Realizar Login

1.0 Breve Descrição

      Ir a área restrita a cadastrados.

2.0 Breve descrição dos atores

      2.1 Sistema
      2.2 Aluno

3.0 Pré-Condições

      Aluno deve ser cadastrado no sistema.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando o aluno seleciona o nível superior desejado.
      2. Aluno seleciona o botão entrar.
      3. Aluno informa suas credenciais.
      4. Aluno resolver o reCAPTCHA.
      5. Sistema confere credenciais.
      6. Página recarregada para área restrita a alunos.
      7. Fim do caso de uso.

5.0 Fluxos Alternativos

      5.1. FA13 - Recuperar Senha

            Se no passo 3 do fluxo principal o aluno esquecer a senha, então

                  1. Aluno informa seus dados.
                  2. Sistema informa senha cadastrada ao aluno.
                  3. O caso de uso retorna para o passo 1.

6.0 Fluxo de Excessão

      6.1. FE07 - reCAPTCHA Inválido

            Se no passo 4 do fluxo principal o aluno não resolver o reCAPTCHA, então

                  1. Sistema informa que o reCAPTCHA está inválido.
                  2. O caso de uso retorna para o passo 3.

7.0 Pós-Condições

      Não se aplica.

## Caso de Uso : UC19 - Confirmar cadastro no Matricula Web <a name="UC19"></a>

FP19 - Confirmar cadastro no Matricula Web

1.0 Breve Descrição

Tem como objetivo realizar primeiro login no matricula web.

2.0   Breve descrição dos atores

      2.1 Aluno
      2.2 Secretaria  

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve levar toda documentação solicitada na matrícula presencial;

      Secretaria deve cadastrar o aluno e gerar sua matrícula e senha.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno tenta logar no sistema pela primeira vez.

      1. Aluno aperta em Entrar(menu superior direito).
      2. Aluno insere a matrícula e senha informados pela secretaria.
      3. Aluno resolve o reCaptcha e clica no botão Entrar.
      4. Sistema apresenta opção para redefinir senha.
      5. Aluno informa informações necessárias para mudança de senha.
      6. Sistema apresenta mensagem de confirmação.
      7. Caso de uso se encerra

5.0 Fluxos Alternativos

      5.1 FA14 - Senha não redefinida

      Se no passo 4 do fluxo básico o aluno decide não redefinir sua senha neste momento, então

        1. Sistema segue apresentando mensagem de redefinição de senha.        
        2. O caso de uso se encerra.

6.0 Fluxo de Exceção

      6.1 FE08 - Erro ao realizar login

        1. Aluno insere matrícula ou senha erroneamente no momento do login.
        2. Aluno resolve reCaptcha.
        3. Aluno clica em entrar.
        4. Sistema apresenta erro avisando que o acesso do aluno foi negado ao sistema.
        5. Caso de Uso se Encerra.

      6.2 FE09 - Erro ao redefinir senha

        1. Aluno deixa de inserir algum dos campos ou não insere as informações corretamente.
        2. Sistema apresenta mensagem de erro dependendo do que o Aluno informou.
        3. Caso de Uso se Encerra.

7.0 Pós Condições

      7.1 O sistema salvar as alterações feitas pelo aluno.

## Caso de Uso : UC20 - Recuperar Senha <a name="UC20"></a>

FP20 - Recuperar senha no matrícula web

1.0 Breve Descrição

Tem como objetivo recuperar ou definir uma nova senha no matrícula web.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.

      Aluno deve possuir cadastro no sistema.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno entra na janela de login do sistema.

      1. Aluno aperta em Esqueci minha senha.
      2. Sistema redireciona aluno para [Solicitar senha](https://aluno.unb.br/solicitar-senha)
      3. Aluno fornece nome completo, matricula, RG e data de nascimento.
      4. Sistema informa email que a senha sera enviada e espera confirmação do Aluno.
      5. Aluno clica em "Sim, enviar senha para email alternativo".
      6. Sistema encaminha email com a senha do aluno.
      7. Caso de uso se encerra

5.0 Fluxos Alternativos

      5.1 FA15 - Alterar senha

      Se no passo 2 do fluxo básico o aluno decide ir para a opção Alterar Senha, então

        1. Sistema redireciona aluno para [Alterar senha](https://aluno.unb.br/alterar-senha)        
        2. Aluno fornece matricula, senha atual, nova senha e confirma nova senha,
        3. Aluno aperta em Enviar dados.
        4. Sistema apresenta mensagem de confirmação.
        5. Caso de uso se encerra.

      5.2 FA16 - Cancelar solicitação

      Se no passo 5 do fluxo básico o aluno decide cancelar a solicitação, então

        1. Sistema retorna aluno para [Solicitar senha](https://aluno.unb.br/solicitar-senha)
        2. Caso de uso se encerra.

6.0 Fluxo de Exceção

      6.1 FE10 - Erro ao informar dados

        1. Aluno não digita nome, RG, data de nascimento ou matrícula conforme salva no SAA.
        2. Sistema apresenta mensagem de erro dependendo da informação inserida erroneamente.
        5. Caso de Uso se Encerra.

      6.2 FE11 - Erro ao redefinir senha

        1. Aluno deixa de inserir algum dos campos ou não insere as informações corretamente.
        2. Sistema apresenta mensagem de erro dependendo do que o Aluno informou.
        3. Caso de Uso se Encerra.

7.0 Pós Condições

      7.1 O sistema deve enviar email com a senha atual do aluno, ou redefenir uma nova.

## Caso de Uso : UC21 - Editar Dados Pessoais <a name="UC21"></a>

FP21 - Editar dados pessoais no matrícula web

1.0 Breve Descrição

Tem como objetivo modificar dados pessoais no matricula web.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.

      Aluno deve estar logado no sistema.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno realiza login no sistema.

      1. Aluno aperta em Dados.
      2. Sistema seleciona no menu dropdown a opção de Dados Pessoais
      3. Aluno digita as informações que deseja alterar.
      4. Aluno clica em Enviar.
      5. Sistema apresenta a mensagem de "Registro alterado".
      6. Caso de uso se encerra

5.0 Fluxos Alternativos

     Não se aplica.

6.0 Fluxo de Exceção

      Não se aplica.

7.0 Pós Condições

      7.1 O sistema deve guardar as novas informações enviadas pelo aluno.

## Caso de Uso : UC22 - Imprimir Quadro Resumo <a name="UC22"></a>

FP22 - Imprimir quadro resumo do aluno no Matricula Web

1.0 Breve Descrição

	Tem como objetivo recuperar gerar versão para impressão do quadro resumo.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.

      Aluno deve estar logado no sistema.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno entra na janela de login do sistema.

      1. Aluno aperta em Dados.
      2. Sistema seleciona no menu dropdown a opção de Quadro Resumo
      3. Aluno clica na opção Imprimir.
      4. Caso de uso se encerra

5.0 Fluxos Alternativos

     Não se aplica.

6.0 Fluxo de Exceção

      Não se aplica.

7.0 Pós Condições

      7.1 O sistema deve abrir a página de impressão do sistema operacional.

## Caso de Uso : UC23-  Resolver reCaptcha <a name="UC23"></a>

FP23 - Resolver reCaptcha

1.0 Breve Descrição

Tem como objetivo comprovar para o matricula web que você não é um robô.

2.0   Breve descrição dos atores

      2.1 Visitante

3.0 Pré Condições

      Não se aplica.

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o visitante entra na janela de login do sistema.

      1. Visitante marca a opção "Não sou um robô".
      2. Sistema processa e exibe confirmação
      3. Caso de uso se encerra

5.0 Fluxos Alternativos

      5.1 FA17 - Selecionar opções

      Se após o passo 1 do fluxo básico o sistema apresentar um menu para selecionar as opções, então

        1. Visitante marca as alternativas pedidas pelo sistema     
        2. Visitante aperta em Verificar
        3. Sistema exibe confirmação.
        4. Caso de uso se encerra.

6.0 Fluxo de Exceção

      Não se aplica

7.0 Pós Condições

      7.1 O sistema deve permitir que o usuário faça o login.

## UC24 - Visualizar Disciplina <a name="UC24"></a>

FP24 - Visualizar Disciplina  

1.0 Breve Descrição

      Visualizar informações de uma disciplina específica.

2.0 Breve descrição dos atores

      2.1 Visitante
      2.2 Sistema

3.0 Pré-Condições

      Não se aplica.

4.0  Fluxo Principal de Eventos

      1. O caso de uso começa quando o visitante seleciona o nível superior desejado.
      2. Visitante aperta em "Oferta".
      3. Visitante seleciona o campus da disciplina desejada.
      4. Visitante seleciona o departamento da disciplina desejada.
      5. Visitante seleciona disciplina desejada.
      6. Página recarregada com informações da disciplina desejada.
      7. Fim do caso de uso.

5.0 Fluxos Alternativos

      5.1. FA18 - Visualizar Disciplina por meio da Busca

            Se no passo 2 do fluxo principal o visitante aperta na "Lupa", então

                  1. Visitante informa disciplina desejada a ser buscada.
                  2. Sistema informa disciplinas cadastradas com o nome informado ao visitante.
                  3. O caso de uso retorna para o passo 3.

      5.2. FA19 - Visualizar Disciplina por meio do Fluxo

            Se no passo 2 do fluxo principal o visitante aperta em "Curso", então

                  1. Sistema informa campi cadastrados ao visitante.
                  2. Visitante seleciona o campus do curso desejado.
                  3. Sistema informa curso cadastrados ao visitante.
                  4. Visitante seleciona o curso da disciplina desejada.
                  5. Página recarregada com informações básicas de grau, créditos e permanência do curso.
                  6. Visitante aperta em "Fluxo".
                  7. O caso de uso retorna para o passo 5.

      5.3. FA20 - Visualizar Disciplina por meio do Currículo

            Se no passo 2 do fluxo principal o visitante aperta em "Curso", então

                  1. Sistema informa campi cadastrados ao visitante.
                  2. Visitante seleciona o campus do curso desejado.
                  3. Sistema informa curso cadastrados ao visitante.
                  4. Visitante seleciona o curso da disciplina desejada.
                  5. Página recarregada com informações básicas de grau, créditos e permanência do curso.
                  6. Visitante aperta em "Currículo".
                  7. O caso de uso retorna para o passo 5.

6.0 Fluxo de Excessão

      Não se aplica.

7.0 Pós-Condições

      Não se aplica.
