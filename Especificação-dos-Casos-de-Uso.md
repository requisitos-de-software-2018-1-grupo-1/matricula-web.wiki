[Histórico de Versões](Históricos-de-Revisões#especificacaoCasosUso)

## Índice Analítico <a name = "indiceespecificacao"></a>
  - 1 [Especificação dos Casos de Uso](#especificacao)
    - 1.1 [Metodologia](#metodologiaespecificacao)
    - 1.2 [Relação de Casos de Uso abordados](#table)
    - 1.3 [Especificação](#especificacao)
  - 2 [Referências](#especificacaoReferencias)

## 1 Especificação dos Casos de Uso <a name="especificacao"></a>

Consiste em um documento em que é feito o detalhamento dos casos de uso do sistema, de modo a contemplar os fluxos naturais e os fluxos alternativos decorrentes destes. Envolve descrição, atores, pré-condições e os fluxos, consistindo em uma maneira mais completa, no modelo tradicionais de relatar o funcionamento do sistema.

### 1.1 Metodologia <a name="metodologiaespecificacao"></a>

Para a elaboração desse documento a equipe utilizou os requisitos levantados e a relação dos casos de uso expressos no diagrama. Foram divididos entre todos os membros da equipe de maneira que cada pessoa colaborasse com uma parte do documento. Após a conclusão, um componente da equipe poderia revisar a parte realizada pelo outro e em casos de dúvidas reportar para o restante da equipe. Os casos de uso contemplados nesse documento estão relacionados na tabela abaixo.

[Retornar ao Índice](#indiceespecificacao)

### 1.2 Relação de Casos de Uso abordados

ID <a name="table"></a>| Título
-- | --
[UC01](#UC01) | Matricular em Disciplina
[UC02](#UC02) | Solicitar Diploma
[UC03](#UC03) | Trancar Matrícula Geral
[UC04](#UC04) | Visualizar Saldo do Restaurante Universitário
[UC05](#UC05) | Visualizar Oferta de Disciplinas
[UC06](#UC06) | Confirmar Lista de Espera
[UC07](#UC07) | Visualizar Dados
[UC08](#UC08) | Trancar Disciplina
[UC09](#UC09) | Realizar Logout do Sistema
[UC10](#UC10) | Visualizar Disciplina
[UC11](#UC11) | Visualizar IRA
[UC12](#UC12) | Retirar Disciplina
[UC13](#UC13) | Visualizar Resultado da Matrícula
[UC14](#UC14) | Visualizar Histórico Escolar
[UC15](#UC15) | Visualizar Quadro Resumo
[UC16](#UC16) | Selecionar Nível Superior
[UC17](#UC17) | Visualizar Curso
[UC18](#UC18) | Realizar Login do Sistema
[UC19](#UC19) | Confirmar Cadastro no MW
[UC20](#UC20) | Recuperar Senha
[UC21](#UC21) | Editar Dados Pessoais
[UC22](#UC22) | Imprimir Quadro Resumo
[UC23](#UC23) | Resolver _reCAPTCHA_

[Retornar ao Índice](#indiceespecificacao)

# 1.3 Especificação <a name="especificacao"></a>

## [UC01](#table) - Matricular em Disciplina <a name="UC01"></a>

### 1. Descrição

  * Tem como objetivo incluir uma disciplina na matrícula do aluno, para que este consiga cursá-la durante o semestre corrente.

### 2. Atores

  * Aluno
  * Coordenador

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Deve haver vaga nas turmas da disciplina de interesse;
  * Aluno deve estar logado no sistema.

[Retornar ao Índice](#indiceespecificacao)

### 4. Fluxo Principal

  4.1 FP01 - Matricular em Disciplina

  * O caso de uso começa quando o aluno decide se matricular em uma disciplina e realiza login na plataforma.

  1. Aluno acessa a opção matrícula vínculada. [\[FA02\]](#FA02)
  2. Aluno aperta em confirmar matrícula na matéria desejada. [\[FA01\]](#FA01) [\[FA04\]](#FA04)
  3. Aluno clica em enviar solicitação.
  4. Sistema apresenta mensagem de solicitação realizada com sucesso.
  5. O caso de uso se encerra. [\[FA03\]](#FA03)

### 5. Fluxos Alternativos

  5.1 FA01 <a name = "FA01"> - Recusar disciplina

  * Se no passo 2 do fluxo principal o aluno perceber que a disciplina desejada foi ofertada, mas não na turma que ele quer, então

  1. Aluno aperta em recusar matrícula na turma indesejada
  2. Aluno clica em enviar solicitação.
  3. Sistema apresenta mensagem de solicitação realizada com sucesso.
  4. O caso de uso se encerra.

[Retornar ao Índice](#indiceespecificacao)

  5.2 FA02 <a name = "FA02"> - Adicionar Disciplina

  * Se no passo 1 do fluxo principal o aluno perceber que a disciplina desejada não foi ofertada, então

  1. Aluno acessa a área Adicionar Disciplina
  2. Aluno Preenche os campos turma, código da disciplina e prioridade
  3. Aluno aperta em Adicionar Disciplina.
  4. Aluno aperta em Enviar Solicitação.
  5. Sistema apresenta mensagem de solicitação realizada com sucesso.
  6. Aluno acessa a opção Resultado e observa a matrícula na disciplina.

  5.3 FA03 <a name = "FA03"> - Entrar na lista de espera

  * Se no passo 5 o aluno observa que a matrícula não pôde ser concluída, então

  1. Aluno seleciona a opção confirmar lista de espera.
  2. Aluno consulta opção Resultado e observa que foi matriculado.

  5.4 FA04 <a name = "FA04"> - Matricular com o coordenador

  * Se no passo 2 aluno observa que não foi matriculado na disciplina que deseja, então

  1. Aluno visita a coordenação
  2. Coordenador vai em pesquisar
  3. Coordenador pesquisa por disciplinas
  4. Coordenador matricula o aluno através do SIGRA
  5. Aluno consulta Resultado e observa que foi matriculado.

[Retornar ao Índice](#indiceespecificacao)

### 6. Fluxo de Excessão

  6.1 FE01 <a name = "FE01"> - Erro ao solicitar Disciplina

  1. Aluno acessa a opção matrícula vínculada.
  2. Aluno aperta em confirmar matrícula na matéria desejada.
  3. Aluno clica em enviar solicitação.
  4. Sistema apresenta erro avisando que disciplina possui pré requisito não cumprido pelo aluno.
  5. Caso de Uso se Encerra.

### 7. Pós Condições

  * O sistema apresentar mensagem informando sucesso na matrícula do aluno.

[Retornar ao Índice](#indiceespecificacao)

## [UC02](#table) - Solicitar Diploma <a name="UC02"></a>

### 1. Descrição

  * Tem como objetivo fornecer ao aluno a possibilidade de solicitar o diploma por meio do sistema web.

### 2. Atores

  * Aluno
  * Secretaria

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve ser provável formando

### 4. Fluxo Principal

  4.1 FP02 - Solicitar Diploma

  * O caso de uso começa quando o aluno está em situação de possível formando e decide solicitar o seu diploma.

  1. Aluno acessa o menu Serviços;
  2. Aluno seleciona a opção solicitar diploma;
  3. Aluno envia solicitação;
  4. Sistema apresenta mensagem de solicitação realizada com sucesso.
  5. O caso de uso se encerra.

[Retornar ao Índice](#indiceespecificacao)

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  6.1 FE02 - Erro ao solicitar Diploma

  1. Aluno acessa o menu Serviços;
  2. Aluno seleciona a opção solicitar diploma;
  3. Sistema retorna mensagem de erro, pois aluno não é provável formando.
  4. Caso de Uso se Encerra.

### 7. Pós Condições

  * O sistema apresentar mensagem informando sucesso na solicitação de diploma.

## [UC03](#table) - Trancar Matrícula Geral <a name="UC03"></a>

### 1. Descrição

  * Objetiva desfazer vínculo do aluno com a universidade durante o semestre letivo.

[Retornar ao Índice](#indiceespecificacao)

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve estar logado no sistema.

### 4. Fluxo Principal

  4.1 FP03 - Trancar Matrícula Geral

  * O caso de uso começa quando o aluno decide se desvincular da universidade e realiza login na plataforma.

  1. Aluno acessa a opção matrícula;
  2. Aluno aperta em Trancamento Geral, aparecerá um botão com o mesmo nome;
  3. Aluno clica em Tracamento Geral;
  4. Sistema apresenta mensagem de Trancamento Realizado com sucesso.
  5. Caso de Uso se encerra.

[Retornar ao Índice](#indiceespecificacao)

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

  * O sistema apresentar mensagem informando sucesso no trancamento geral.

## [UC04](#table) - Visualizar Saldo do Restaurante Universitário <a name="UC04"></a>

### 1. Descrição

  * Responsável pelo acesso do aluno ao saldo disponível para refeições no R.U.

### 2. Atores

  * Aluno

[Retornar ao Índice](#indiceespecificacao)

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;

### 4. Fluxo Principal

  4.1 FP04 - Visualizar Saldo do Restaurante Universitário

  * O caso de uso começa quando o aluno decide visualizar o seu saldo do R.U e realiza login na plataforma.

  1. Aluno loga no sistema;
  2. Aluno vê o saldo no campo superior esquerdo, ao lado da foto;
  3. Caso de Uso se encerra.

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  6.1 FE03 - Erro ao tentar visualizar o saldo

  1. Aluno loga no sistema;
  2. Aluno não vê o saldo no campo superior esquerdo, ao lado da foto;
  2. Sistema substitui por mensagem "Visualizar Saldo"
  3. Caso de Uso se Encerra.

[Retornar ao Índice](#indiceespecificacao)

### 7. Pós Condições

  * O sistema apresentar o saldo disponível.

## [UC05](#table) - Visualizar Oferta de Disciplinas <a name="UC05"></a>

### 1. Descrição

  * Fornece a informações sobre as disciplinas que estão sendo ofertadas pela universidade.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve estar logado;

### 4. Fluxo Principal

  4.1 FP05 - Visualizar Oferta de Disciplinas

  * O caso de uso começa quando o aluno decide visualizar as disciplinas que estão sendo ofertadas na universidade.

  1. Aluno vai até a aba oferta
  2. Aluno seleciona um campus [\[FA05\]](#FA05)
  3. Aluno seleciona departamento [\[FA06\]](#FA06)
  4. Aluno visualiza disciplinas ofertadas.
  5. Caso de Uso se encerra.

[Retornar ao Índice](#indiceespecificacao)

### 5. Fluxos Alternativos

  5.1 FA05 <a name = "FA05"> - Pesquisar campus

  * Se no passo 2 do fluxo principal o aluno observar que há um grande número de campus, então

  1. Aluno vai até a aba oferta
  2. Aluno pesquisa por um campus
  3. Aluno seleciona um campus
  4. Aluno seleciona departamento [\[FA06\]](#FA06)
  5. Aluno visualiza disciplinas ofertadas.
  6. Caso de Uso se encerra.

  5.2 FA06 <a name = "FA06"> - Pesquisar departamento

  * Se no passo 3 do fluxo principal ou 4 fluxo alternativo [\[FA05\]](#FA05) o aluno observa que há um grande número de departamentos, então

  1. Aluno vai até a aba oferta
  2. Aluno seleciona um campus
  3. Aluno pesquisa por um departamento
  4. Aluno seleciona departamento
  5. Aluno visualiza disciplinas ofertadas.
  6. Caso de Uso se encerra.

### 6. Fluxo de Excessão

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

### 7. Pós Condições

  * O sistema apresentar a listagem das disciplinas ofertadas.

## [UC06](#table) - Confirmar Lista de Espera <a name="UC06"></a>

### 1. Descrição

  * Aluno solicitou matricula em determinada disciplina, mas após o período de matrícula ele não conseguiu ser matriculado pois as vagas acabaram. Então essa ação é para permanecer na lista de alunos que concorrem por uma vaga.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve estar logado;
  * Aluno precisa ter requisitado matricula na disciplina que não tem vaga;

[Retornar ao Índice](#indiceespecificacao)

### 4. Fluxo Principal

  4.1 FP06 - Confirmar lista de espera

  * O caso de uso começa quando o aluno decide confirmar sua presença na lista de espera para determinada disciplina que está sem vagas.

  1. O aluno faz o login no sistema
  2. O aluno clica em confirmar lista [\[FA07\]](#FA07)
  3. O aluno seleciona a disciplina
  4. O aluno clica em permanecer na lista
  5. Caso de Uso se encerra.

### 5. Fluxos Alternativos

  5.1 FA07 <a name = "FA07"> - Recusar fila de espera

  * Se no passo 2 o aluno quiser não confirmar o nome dele na fila de espera, ele pode seguir os seguintes:

  1. O aluno clica em recusar lista
  2. Caso de Uso se encerra.

[Retornar ao Índice](#indiceespecificacao)

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

  * O sistema inserir o aluno na fila de espera.

## [UC07](#table) - Visualizar dados <a name="UC07"></a>

### 1. Descrição

  * Aluno deseja conferir seus dados pessoais, tais como: email, telefone, nome, endereço, etc.

### 2. Atores

  * Aluno

[Retornar ao Índice](#indiceespecificacao)

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve estar logado;

### 4. Fluxo Principal

  4.1 FP07 - Visualizar dados

  * O caso de uso começa quando o aluno decide visualizar seus dados.

  1. O aluno faz o login no sistema
  2. O aluno clica em DADOS
  3. O aluno clica DADOS PESSOAIS
  4. Caso de Uso se encerra.

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

  * O aluno ter visualizado seus dados com sucesso.

[Retornar ao Índice](#indiceespecificacao)

## [UC08](#table) - Trancar disciplina <a name="UC08"></a>

### 1. Descrição

  * Aluno deseja se desvincular de uma disciplina pois não quer mais cursá-la.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve estar logado;
  * Aluno deve estar matriculado na disciplina que quer trancar;

### 4. Fluxo Principal

  4.1 FP08 - Visualizar dados

  * O caso de uso começa quando o aluno decide se desmatricular de uma disciplina.

  1. O aluno faz o login no sistema
  2. O aluno clica em trancar disciplina
  3. O aluno seleciona a disciplina que deseja
  4. O aluno clica em confirmar
  5. Caso de Uso se encerra.

### 5. Fluxos Alternativos

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

### 6. Fluxo de Excessão

  6.1 FE04 - Erro ao tentar trancar disciplina

  1. O aluno faz o login no sistema
  2. O aluno clica em trancar disciplina
  3. O aluno vê que o período de trancamento se encerrou.
  5. Caso de Uso se encerra.

### 7. Pós Condições

  * O aluno estará desmatriculado de uma disciplina

[Retornar ao Índice](#indiceespecificacao)

## [UC09](#table) - Realizar Logout do Sistema <a name="UC09"></a>

### 1. Descrição

  * Tem como objetivo realizar a saída da conta do usuário, isso só pode ser feito quando o usuário já estiver logado no sistema.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Ter acesso ao sistema e ser um aluno regular da UnB

### 4. Fluxo Principal

  4.1 FP09 - Realizar Logout do Sistema

  * O caso de uso começa quando o aluno decide sair do sistema.

  1. O aluno faz o login no sistema
  2. O aluno clica em sair

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

* O aluno está deslogado do sistema.

[Retornar ao Índice](#indiceespecificacao)

## [UC10](#table) - Visualizar Disciplina <a name="UC10"></a>

### 1. Descrição

  * Visualizar informações de uma disciplina específica.

### 2. Atores

  * Visitante

### 3. Pré-Condições

  * Não se aplica.

### 4. Fluxo Principal

  4.1 FP24 - Visualizar Disciplina

  * O caso de uso começa quando o visitante seleciona o nível superior desejado.

  1. Usuário aperta em "Oferta". [\[FA17\]](#FA17) [\[FA18\]](#FA18) [\[FA19\]](#FA19)
  2. Usuário seleciona o campus da disciplina desejada.
  3. Usuário seleciona o departamento da disciplina desejada.
  4. Usuário seleciona disciplina desejada.
  5. Página recarregada com informações da disciplina desejada.
  6. Fim do caso de uso.

### 5. Fluxos Alternativos

  5.1. FA17 <a name = "FA17"> - Visualizar Disciplina por meio da Busca

  * Se no passo 1 do fluxo principal o visitante aperta na "Lupa", então

  1. Usuário informa disciplina desejada a ser buscada.
  2. O sistema informa disciplinas cadastradas com o nome informado ao visitante.
  3. O caso de uso retorna para o passo 2.

  5.2. FA18 <a name = "FA18"> - Visualizar Disciplina por meio do Fluxo

  * Se no passo 1 do fluxo principal o visitante aperta em "Curso", então

  1. O sistema informa campi cadastrados ao visitante.
  2. Usuário seleciona o campus do curso desejado.
  3. O sistema informa curso cadastrados ao visitante.
  4. Usuário seleciona o curso da disciplina desejada.
  5. Página recarregada com informações básicas de grau, créditos e permanência do curso.
  6. Usuário aperta em "Fluxo".
  7. O caso de uso retorna para o passo 4.

  5.3. FA19 <a name = "FA19"> - Visualizar Disciplina por meio do Currículo

  * Se no passo 1 do fluxo principal o visitante aperta em "Curso", então

  1. O sistema informa campi cadastrados ao visitante.
  2. Usuário seleciona o campus do curso desejado.
  3. O sistema informa curso cadastrados ao visitante.
  4. Usuário seleciona o curso da disciplina desejada.
  5. Página recarregada com informações básicas de grau, créditos e permanência do curso.
  6. Usuário aperta em "Currículo".
  7. O caso de uso retorna para o passo 4.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC11](#table) - Visualizar IRA <a name="UC11"></a>

### 1. Descrição

  * Esta funcionalidade é usada para visualizar Índice de Rendimento Acadêmico (IRA) do estudante.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.

### 4. Fluxo Principal

  4.1 FP11 - Visualizar IRA

  * O caso de uso começa quando o aluno deseja visualizar seu IRA.

  1. O aluno faz o login no sistema
  2. Clica em "DADOS"
  3. Seleciona a opção quadro de resumo
  4. O sistema irá apresentar o IRA do aluno em um de suas tabelas estará o "Índice de Rendimento Acadêmico (IRA)".

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

  * O Visualização do Índice de Rendimento Acadêmico do aluno.

[Retornar ao Índice](#indiceespecificacao)

## [UC12](#table) - Retirar disciplina <a name="UC12"></a>

### 1. Descrição

  * Esta funcionalidade permite que o aluno retire uma disciplina em que ele se matriculou.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.

### 4. Fluxo Principal

  4.1 FP12 - Retirar disciplina

  * O caso de uso começa quando o aluno deseja retirar uma disciplina.

  1. O aluno faz o login no sistema
  2. Clica em "MATRÍCULA"
  3. Seleciona a opção retirar matrícula
  4. O sistema irá apresentar todas as matérias matriculadas
  5. Selecionar a/as matéria/as que deseja retirar
  6. Clicar em retirar que fica ao final da página
  7. Clicar confirmar na caixa de confirmação que irá aparecer

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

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

### 7. Pós Condições

  * O aluno irá conseguir retirar a matrícula indesejada.

[Retornar ao Índice](#indiceespecificacao)

## [UC13](#table) - Visualizar Resultado da matrícula <a name="UC13"></a>

### 1. Descrição

  * Esta funcionalidade permite que o aluno visualize o resultado das matrículas que ele efetuou.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * O aluno deve ter acesso ao sistema e ser uma aluno regular da UNB.

### 4. Fluxo Principal

  4.1 FP13 - Visualizar Resultado da matrícula

  * O caso de uso começa quando o aluno deseja visualizar o resultado de suas matrículas.

  1. O aluno faz o login no sistema
  2. Clica em "MATRÍCULA"
  3. Seleciona a opção "RESULTADO"
  4. O sistema irá apresentar o resultado, com todas as disciplinas que ocorreu a tentativa de se matricular. [\[FA10\]](#FA10)

### 5. Fluxos Alternativos

  5.1 FA10 <a name = "FA10"> - Impressão do Resultado

  * Se no passo 4 do fluxo principal o aluno decidir imprimir os resultados, então:

  1. Clica em "IMPRIMIR", que se encontra no final da página

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós Condições

  * O aluno irá conseguir visualizar o resultado das suas tentativas de matrícula.

[Retornar ao Índice](#indiceespecificacao)

## [UC14](#table) - Visualizar Histórico Escolar <a name="UC14"></a>

### 1. Descrição

  * Visualizar informações pessoais no histórico escolar.

### 2. Atores

  * Aluno

### 3. Pré-Condições

  * Aluno deve ser cadastrado no sistema.

### 4. Fluxo Principal

  4.1 FP14 - Visualizar Histórico Escolar

  * O caso de uso começa quando a página é recarregada para área restrita a alunos.

  1. Aluno clica em "dados".
  2. Aluno clica em "Histórico Escolar".
  3. Página recarregada com informações pessoais do aluno.
  4. Fim do caso de uso.

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC15](#table) - Visualizar Quadro Resumo <a name="UC15"></a>

### 1. Descrição

  * Visualizar condição na universidade no quadro resumo.

### 2. Atores

  * Aluno

### 3. Pré-Condições

  * Aluno deve ser cadastrado no sistema.

### 4. Fluxo Principal

  4.1 FP15 - Visualizar Quadro Resumo

  * O caso de uso começa quando a página é recarregada para área restrita a alunos.

  1. Aluno clica em "dados".
  2. Aluno clica em "Quadro Resumo".
  3. Página recarregada com informações pessoais do aluno.
  4. Fim do caso de uso.

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC16](#table) - Selecionar Nível Superior <a name="UC16"></a>

### 1. Descrição

  * Fornecer ao visitante os cursos e disciplinas do nível superior desejado.

### 2. Atores

  * Visitante

### 3. Pré-Condições

  * Não se aplica.

### 4. Fluxo Principal

  4.1 FP16 - Selecionar Nível Superior

  * O caso de uso começa quando o Matrícula Web é acessado.

  1. O sistema informa níveis superiores ao visitante. [\[FA11\]](#FA11)
  2. Usuário seleciona o nível superior desejado.
  3. O nível superior selecionado foi graduação.
  4. Página recarregada com os cursos e as matérias do nível selecionado.
  5. Fim do caso de uso.

### 5. Fluxos Alternativos

  5.1. FA11 <a name = "FA11"> - Selecionar Pós-Graduação

  * Se no passo 1 do fluxo principal o visitante selecionar pós-graduação, então

  1. O nível superior selecionado foi pós-graduação.
  2. O caso de uso retorna para o passo 3.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC17](#table) - Visualizar Curso <a name="UC17"></a>

### 1. Descrição

  * Fornecer ao visitante informações do curso desejado.

### 2. Atores

  * Visitante

### 3. Pré-Condições

  * Não se aplica.

### 4. Fluxo Principal

  4.1 FP17 - Visualizar Curso

  * O caso de uso começa quando o visitante seleciona o nível superior desejado.

  1. O sistema informa campi cadastrados ao visitante.
  2. Usuário seleciona o campus do curso desejado.
  3. O sistema informa curso cadastrados ao visitante.
  4. Usuário seleciona o curso desejado.
  5. Página recarregada com informações básicas de grau, créditos e permanência do curso.
  6. Fim do caso de uso.

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Excessão

  * Não se aplica.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC18](#table) - Realizar Login do Sistema <a name="UC18"></a>

### 1. Descrição

  * Ir a área restrita a cadastrados.

### 2. Atores

  * Aluno

### 3. Pré-Condições

  * Aluno deve ser cadastrado no sistema.

### 4. Fluxo Principal

  4.1 FP18 - Realizar Login do Sistema

  * O caso de uso começa quando o aluno seleciona o nível superior desejado.

  1. Aluno seleciona o botão entrar.
  2. Aluno informa suas credenciais. [\[FA12\]](#FA12)
  3. Aluno resolver o _reCAPTCHA_.
  4. O sistema confere credenciais.
  5. Página recarregada para área restrita a alunos.
  6. Fim do caso de uso.

### 5. Fluxos Alternativos

  5.1. FA12 <a name = "FA12"> - Recuperar Senha

  * Se no passo 2 do fluxo principal o aluno esquecer a senha, então

  1. Aluno informa seus dados.
  2. Sistema informa senha cadastrada ao aluno.
  3. O caso de uso retorna para o passo 1.

### 6. Fluxo de Excessão

  6.1. FE07 - _reCAPTCHA_ Inválido

  * Se no passo 3 do fluxo principal o aluno não resolver o _reCAPTCHA_, então

  1. Sistema informa que o _reCAPTCHA_ está inválido.
  2. O caso de uso retorna para o passo 2.

### 7. Pós-Condições

  * Não se aplica.

[Retornar ao Índice](#indiceespecificacao)

## [UC19](#table) - Confirmar cadastro no Matricula Web <a name="UC19"></a>

### 1. Descrição

  * Tem como objetivo realizar primeiro login no matricula web.

### 2. Atores

  * Aluno
  * Secretaria

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição;
  * Aluno deve levar toda documentação solicitada na matrícula presencial;
  * Secretaria deve cadastrar o aluno e gerar sua matrícula e senha.

### 4. Fluxo Principal

  4.1 FP19 - Confirmar cadastro no Matricula Web

  * O caso de uso começa quando o aluno tenta logar no sistema pela primeira vez.

  1. Aluno aperta em Entrar(menu superior direito).
  2. Aluno insere a matrícula e senha informados pela secretaria.
  3. Aluno resolve o _reCAPTCHA_ e clica no botão Entrar.
  4. Sistema apresenta opção para redefinir senha. [\[FA13\]](#FA13)
  5. Aluno informa informações necessárias para mudança de senha.
  6. Sistema apresenta mensagem de confirmação.
  7. Caso de uso se encerra

### 5. Fluxos Alternativos

  5.1 FA13 <a name = "FA13"> - Senha não redefinida

  * Se no passo 4 do fluxo principal o aluno decidir não redefinir sua senha neste momento, então

  1. Sistema segue apresentando mensagem de redefinição de senha.
  2. O caso de uso se encerra.

### 6. Fluxo de Exceção

  6.1 FE08 - Erro ao realizar login

  1. Aluno insere matrícula ou senha erroneamente no momento do login.
  2. Aluno resolve _reCAPTCHA_.
  3. Aluno clica em entrar.
  4. Sistema apresenta erro avisando que o acesso do aluno foi negado ao sistema.
  5. Caso de Uso se Encerra.

  6.2 FE09 - Erro ao redefinir senha

  1. Aluno deixa de inserir algum dos campos ou não insere as informações corretamente.
  2. Sistema apresenta mensagem de erro dependendo do que o Aluno informou.
  3. Caso de Uso se Encerra.

### 7. Pós Condições

  * O sistema salvar as alterações feitas pelo aluno.

[Retornar ao Índice](#indiceespecificacao)

## [UC20](#table) - Recuperar Senha <a name="UC20"></a>

### 1. Descrição

  * Tem como objetivo recuperar ou definir uma nova senha no matrícula web.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.
  * Aluno deve possuir cadastro no sistema.

### 4. Fluxo Principal

  4.1 FP20 - Recuperar senha no matrícula web

  * O caso de uso começa quando o aluno entra na janela de login do sistema.

  1. Aluno aperta em Esqueci minha senha.
  2. Sistema redireciona aluno para https://aluno.unb.br/solicitar-senha. [\[FA14\]](#FA14)
  3. Aluno fornece nome completo, matricula, RG e data de nascimento.
  4. Sistema informa email que a senha será enviada e espera confirmação do Aluno.
  5. Aluno clica em "Sim, enviar senha para email alternativo". [\[FA15\]](#FA15)
  6. Sistema encaminha email com a senha do aluno.
  7. Caso de uso se encerra

### 5. Fluxos Alternativos

  5.1 FA14 <a name = "FA14"> - Alterar senha

  * Se no passo 2 do fluxo principal o aluno decidir ir para a opção Alterar Senha, então

  1. Sistema redireciona aluno para https://aluno.unb.br/alterar-senha.
  2. Aluno fornece matricula, senha atual, nova senha e confirma nova senha.
  3. Aluno aperta em Enviar dados.
  4. Sistema apresenta mensagem de confirmação.
  5. Caso de uso se encerra.

  5.2 FA15 <a name = "FA15"> - Cancelar solicitação

  * Se no passo 5 do fluxo principal o aluno decidir cancelar a solicitação, então

  1. Sistema retorna aluno para https://aluno.unb.br/solicitar-senha.
  2. Caso de uso se encerra.

### 6. Fluxo de Exceção

  6.1 FE10 - Erro ao informar dados

  1. Aluno não digita nome, RG, data de nascimento ou matrícula conforme salva no SAA.
  2. Sistema apresenta mensagem de erro dependendo da informação inserida erroneamente.
  5. Caso de Uso se Encerra.

  6.2 FE11 - Erro ao redefinir senha

  1. Aluno deixa de inserir algum dos campos ou não insere as informações corretamente.
  2. Sistema apresenta mensagem de erro dependendo do que o Aluno informou.
  3. Caso de Uso se Encerra.

### 7. Pós Condições

  * O sistema deve enviar email com a senha atual do aluno, ou redefenir uma nova.

[Retornar ao Índice](#indiceespecificacao)

## [UC21](#table) - Editar Dados Pessoais <a name="UC21"></a>

### 1. Descrição

  * Tem como objetivo modificar dados pessoais no matricula web.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.
  * Aluno deve estar logado no sistema.

### 4. Fluxo Principal

  4.1 FP21 - Editar dados pessoais no matrícula web

  * O caso de uso começa quando o aluno realiza login no sistema.

  1. Aluno aperta em Dados.
  2. Sistema seleciona no menu _dropdown_ a opção de Dados Pessoais
  3. Aluno digita as informações que deseja alterar.
  4. Aluno clica em Enviar.
  5. Sistema apresenta a mensagem de "Registro alterado".
  6. Caso de uso se encerra

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Exceção

  * Não se aplica.

### 7. Pós Condições

  * O sistema deve guardar as novas informações enviadas pelo aluno.

[Retornar ao Índice](#indiceespecificacao)

## [UC22](#table) - Imprimir Quadro Resumo <a name="UC22"></a>

### 1. Descrição

  * Tem como objetivo recuperar gerar versão para impressão do quadro resumo.

### 2. Atores

  * Aluno

### 3. Pré Condições

  * Aluno deve possuir vínculo de graduação ou pós graduação com a instituição.
  * Aluno deve estar logado no sistema.

### 4. Fluxo Principal

  4.1 FP22 - Imprimir quadro resumo do aluno no Matricula Web

  * O caso de uso começa quando o aluno entra na janela de login do sistema.

  1. Aluno aperta em Dados.
  2. Sistema seleciona no menu _dropdown_ a opção de Quadro Resumo
  3. Aluno clica na opção Imprimir.
  4. Caso de uso se encerra

### 5. Fluxos Alternativos

  * Não se aplica.

### 6. Fluxo de Exceção

  * Não se aplica.

### 7. Pós Condições

  * O sistema deve abrir a página de impressão do sistema operacional.

[Retornar ao Índice](#indiceespecificacao)

## [UC23](#table) - Resolver _reCAPTCHA_ <a name="UC23"></a>

### 1. Descrição

  * Tem como objetivo comprovar para o matricula web que você não é um robô.

### 2. Atores

  * Visitante

### 3. Pré Condições

  * Não se aplica.

### 4. Fluxo Principal

  4.1 FP23 - Resolver _reCAPTCHA_

  * O caso de uso começa quando o visitante entra na janela de login do sistema.

  1. Visitante marca a opção "Não sou um robô". [\[FA16\]](#FA16)
  2. Sistema processa e exibe confirmação
  3. Caso de uso se encerra

### 5. Fluxos Alternativos

  5.1 FA16 <a name = "FA16"> - Selecionar opções

  Se após o passo 1 do fluxo principal o sistema apresentar um menu para selecionar as opções, então

  1. Visitante marca as alternativas pedidas pelo sistema
  2. Visitante aperta em Verificar
  3. Sistema exibe confirmação.
  4. Caso de uso se encerra.

### 6. Fluxo de Exceção

  * Não se aplica.

### 7. Pós Condições

  * O sistema deve permitir que o usuário faça o login.

[Retornar ao Índice](#indiceespecificacao)

## 2 Referências <a name="especificacaoReferencias"></a>

* [1] SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 13. 2018. 40 slides. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.
