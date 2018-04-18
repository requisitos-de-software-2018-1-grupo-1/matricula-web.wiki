Data | Versão | Descrição | Autor |
-- | -- | -- | --
17/04/2018 | 0.1 | Criação do documento | Adrianne Alves da Silva
17/04/2018 | 0.1 | Adição da estrutura inicial  | Adrianne Alves da Silva
17/04/2018 | 0.11 | Adição do caso de uso US01 | Adrianne Alves da Silva
17/04/2018 | 0.12 | Adição do caso de uso US02 | Adrianne Alves da Silva
17/04/2018 | 0.13 | Adição do caso de uso US03 | Adrianne Alves da Silva
17/04/2018 | 0.14 | Adição do caso de uso US04 | Adrianne Alves da Silva
17/04/2018 | 0.15 | Adição do caso de uso US05 | Adrianne Alves da Silva

# Matrícula Web

## Caso de Uso : UC01 -  Matricular em Disciplina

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

      5.1 FA02 - Recusar disciplina

      Se no passo 2 do fluxo básico o aluno percebe que a disciplina desejada foi ofertada, mas não na turma que ele quer, então

        1. Aluno aperta em recusar matrícula na turma indesejada
        2. Aluno clica em enviar solicitação.
        3. Sistema apresenta mensagem de solicitação realizada com sucesso.
        4. O caso de uso se encerra.

      5.2 FA03 - Adicionar Disciplina

      Se no passo 1 do fluxo básico o aluno percebe que a disciplina desejada não foi ofertada, então

        1. Aluno acessa a área Adicionar Disciplina
        2. Aluno Preenche os campos turma, código da disciplina e prioridade
        3. Aluno aperta em Adicionar Disciplina.
        4. Aluno aperta em Enviar Solicitação.
        5. Sistema apresenta mensagem de solicitação realizada com sucesso.
        6. Aluno acessa a opção Resultado e observa a matrícula na disciplina.

      5.3 FA04 - Entrar na lista de espera

      Se no passo 6 o aluno observa que a matrícula não pôde ser concluída, então

        1. Aluno seleciona a opção confirmar lista de espera.
        2. Aluno consulta opção Resultado e observa que foi matriculado.

      5.4 FA05 - Matricular com o coordenador

      Se no passo 2 aluno observa que não foi matriculado na disciplina que deseja, então

        1. Aluno visita a coordenação
        2. Coordenador vai em pesquisar
        3. Coordenador pesquisa por disciplinas
        4. Coordenador matricula o aluno através do SIGRA
        5. Aluno consulta Resultado e observa que foi matriculado.

6.0 Fluxo de Excessão

      6.1 FE06 - Erro ao solicitar Disciplina

        1. Aluno acessa a opção matrícula vínculada.
        2. Aluno aperta em confirmar matrícula na matéria desejada.
        3. Aluno clica em enviar solicitação.
        4. Sistema apresenta erro avisando que disciplina possui pré requisito não cumprido pelo aluno.
        5. Caso de Uso se Encerra.

7.0 Pós Condições

      8.1 O sistema apresentar mensagem informando sucesso na matrícula do aluno.

## Caso de Uso : UC02 - Solicitar Diploma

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

      6.1 FE07 - Erro ao solicitar Diploma

        1. Aluno acessa o menu Serviços;
        2. Aluno seleciona a opção solicitar diploma;
        3. Sistema retorna mensagem de erro, pois aluno não é provável formando.
        4. Caso de Uso se Encerra.

7.0 Pós Condições

      7.1 O sistema apresentar mensagem informando sucesso na solicitação de diploma.

## Caso de Uso : UC03 -  Trancar Matrícula Geral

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

8.0 Pós Condições

      8.1 O sistema apresentar mensagem informando sucesso no trancamento geral.


## Caso de Uso : UC04 -  Visualizar Saldo do Restaurante Universitário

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

    6.1 FE07 - Erro ao tentar visualizar o saldo

      1. Aluno loga no sistema;
      2. Aluno não vê o saldo no campo superior esquerdo, ao lado da foto;
      2. Sistema substitui por mensagem "Visualizar Saldo"
      3. Caso de Uso se Encerra.

7.0 Pós Condições

    7.1 O sistema apresentar o saldo disponível.

## Caso de Uso : UC05 -  Visualizar Oferta de Disciplinas

FP05 - Confirmar lista de espera

1.0 Breve Descrição

Ação para permanecer na lista de alunos que concorrem por uma vaga em determinada disciplina.

2.0   Breve descrição dos atores

      2.1 Aluno

3.0 Pré Condições

      Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

      Aluno deve estar logado;

      Aluno precisa ter requisitado matricula na disciplina que não tem vaga;

4.0  Fluxo Básico de Eventos

      O caso de Uso começa quando o aluno decide confirmar sua presença na lista de espera para determinada disciplina que está sem vagas.


      1. Aluno vai até a aba oferta
      2. Aluno seleciona um campus
      3. Aluno seleciona departamento
      4. Aluno visualiza disciplinas ofertadas.      
      5. Caso de Uso se encerra.

5.0 Fluxos Alternativos

    5.1 FA06 - Pesquisar campus

    Se no passo 2 do Fluxo básico o aluno observa que há um grande número de campus, então

      1. Aluno vai até a aba oferta
      2. Aluno pesquisa por um campus
      3. Aluno seleciona um campus
      4. Aluno seleciona departamento
      5. Aluno visualiza disciplinas ofertadas.      
      5. Caso de Uso se encerra.

    5.2 FA07 - Pesquisar departamento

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

      5.1 FA02 - Recusar disciplina

      Se no passo 2 do fluxo básico o aluno percebe que a disciplina desejada foi ofertada, mas não na turma que ele quer, então

        1. Aluno aperta em recusar matrícula na turma indesejada
        2. Aluno clica em enviar solicitação.
        3. Sistema apresenta mensagem de solicitação realizada com sucesso.
        4. O caso de uso se encerra.

      5.2 FA03 - Adicionar Disciplina

      Se no passo 1 do fluxo básico o aluno percebe que a disciplina desejada não foi ofertada, então

        1. Aluno acessa a área Adicionar Disciplina
        2. Aluno Preenche os campos turma, código da disciplina e prioridade
        3. Aluno aperta em Adicionar Disciplina.
        4. Aluno aperta em Enviar Solicitação.
        5. Sistema apresenta mensagem de solicitação realizada com sucesso.
        6. Aluno acessa a opção Resultado e observa a matrícula na disciplina.

      5.3 FA04 - Entrar na lista de espera

      Se no passo 6 o aluno observa que a matrícula não pôde ser concluída, então

        1. Aluno seleciona a opção confirmar lista de espera.
        2. Aluno consulta opção Resultado e observa que foi matriculado.

      5.4 FA05 - Matricular com o coordenador

      Se no passo 2 aluno observa que não foi matriculado na disciplina que deseja, então

        1. Aluno visita a coordenação
        2. Coordenador vai em pesquisar
        3. Coordenador pesquisa por disciplinas
        4. Coordenador matricula o aluno através do SIGRA
        5. Aluno consulta Resultado e observa que foi matriculado.

6.0 Fluxo de Excessão

      6.1 FE06 - Erro ao solicitar Disciplina

        1. Aluno acessa a opção matrícula vínculada.
        2. Aluno aperta em confirmar matrícula na matéria desejada.
        3. Aluno clica em enviar solicitação.
        4. Sistema apresenta erro avisando que disciplina possui pré requisito não cumprido pelo aluno.
        5. Caso de Uso se Encerra.

7.0 Pós Condições
