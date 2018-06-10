[Histórico de Versões](Históricos-de-Revisões#documentacaoSuplementar)

## Índice Analítico

  * 1 [Introdução](#introducao)
    * 1.1 [Finalidade](#finalidade)
    * 1.2 [Escopo](#escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#daa)
    * 1.4 [Referências](#referencias)
  * 2 [Funcionalidade](#funcionalidade)
  * 3 [Usabilidade](#usabilidade)
  * 4 [Confiabilidade](#confiabilidade)
  * 5 [Desempenho](#desempenho)
  * 6 [Suportabilidade](#suportabilidade)
  * 7 [Restrições de Design](#rd)
  * 8 [Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line](#rsaduo)
  * 9 [Componentes Adquiridos](#ca)
  * 10 [Interfaces](#interfaces)
    * 10.1 [Interfaces do Usuário](#iu)
    * 10.2 [Interfaces de Hardware](#ih)
    * 10.3 [Interfaces de Software](#is)
    * 10.4 [Interfaces de Comunicação](#ic)
  * 11 [Requisitos de Licenciamento](#rl)
  * 12 [Observações Legais, de Copyright e Outras](#olco)

## 1. Introdução <a name="introducao"></a>

Esta especificação suplementar relata os requisitos do sistema que não estiveram presentes nas demais documentações elaboradas para o matrícula web. Seu foco principal é, por tanto, os requisitos não funcionais do sistema. Dentre estes estão incluídos requisitos de qualidade e segurança no aspecto da interação humano-computador.

Os principais requisitos abordados são de usabilidade, confiabilidade, desempenho, design, observações legais, compatibilidade e outros.

### 1.1. Finalidade <a name="finalidade"></a>

Esta especificação suplementar tem como objetivo lidar com os requisitos não funcionais que não foram captados pelos casos de uso.

### 1.2. Escopo <a name="escopo"></a>

Este artefato documenta requisitos não-funcionais a serem supridos pelo Matricula Web. Estes requisitos são funcionalidades não utilizáveis tais como segurança, usabilidade, confiabilidade e desempenho.

### 1.3. Definições, Acrônimos e Abreviações <a name="daa"></a>

  * MW - Matrícula Web
  * SIGRA - Sistema de Informações Acadêmicas de Graduação
  * CPD - Centro de Processamento de Dados/ Centro de Informática
  * SAA - Secretaria de Administração Acadêmica
  * UC - Casos de Uso
  * FP - Fluxo Principal
  * FA - Fluxo Alternativo
  * FE - Fluxo de Exceção
  * RU - Requisitos de Usabilidade
  * RI - Requisitos de Interface
  * RD - Requisitos de Desempenho
  * RC - Requisitos de Confiabilidade
  * RU - Requisitos de Usabilidade

### 1.4. Referências <a name="referencias"></a>

  * FUNPAR: http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm, acessado em 17 de abril de 2018.

  * [2] Marca UnB: http://www.marca.unb.br, acessado em 05 de maio de 2018.

## 2. Funcionalidade <a name="funcionalidade"></a>

  Tendo em vista a natureza desta documentação, os requisitos funcionais do sistema estão disponíveis no documento de [Especificação dos Casos de Uso](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso).

## 3. Usabilidade <a name="usabilidade"></a>

ID<a name="tableUsabilidade"></a> | Título
-- | --
[RU01](#usabilidade01) | Tempo mínimo para a execução de uma atividade
[RU02](#usabilidade02) | Recuperação à falhas
[RU03](#usabilidade03) | Baixo número de erros na execução de uma tarefa
[RU04](#usabilidade04) | Número pequeno de passos para realização de um processo
[RU05](#usabilidade05) | Facilidade de Uso


  Esta seção inclui os requisitos não funcionais do matrícula web que estão relacionados com a usabilidade deste.

  * [RU01 - Tempo mínimo para a execução de uma atividade](#tableUsabilidade) <a name="usabilidade01"></a>

    É preciso que o tempo de execução das atividades no matrícula web não ultrapassem o tempo de 1 minuto. Em caso deste tempo ser ultrapassado plataforma deve apresentar mensagem informando que o tempo de execução foi esgotado.

  * [RU02 - Recuperação à falhas](#tableUsabilidade) <a name="usabilidade02"></a>

    É preciso que o sistema se recupere de possíveis falhas em pelo menos 50% dos casos.tableConfiabilidade)

  * [RU03 - Baixo número de erros na execução de uma tarefa](#tableUsabilidade) <a name="usabilidade03"></a>

    Espera-se que o sistema apresente um número máximo de 3 erros por atividade desenvolvida pelo usuário.

  * [RU04 - Número pequeno de passos para realização de um processo](#tableUsabilidade) <a name="usabilidade04"></a>

    Deve ser necessário o máximo de 10 passos para conseguir iniciar e finalizar uma tarefa no sistema.

  * [RU05 - Facilidade de Uso](#tableUsabilidade) <a name="usabilidade05"></a>

    Espera-se que o sistema seja de fácil uso ao usuário, de modo que não seja preciso uso de documentação externa para execução das atividades.

## 4. Confiabilidade <a name="confiabilidade"></a>

ID<a name="tableConfiabilidade"></a> | Título
-- | --
[RC01](#confiabilidade01) | Segurança
[RC02](#confiabilidade02) | Disponibilidade
[RC03](#confiabilidade03) | Tempo Médio entre Falhas (MTBF)
[RC04](#confiabilidade04) | Tempo Médio para Reparo (MTTR)
[RC05](#confiabilidade05) | Taxa de erros ou defeitos


  * [RC01 Segurança](#tableConfiabilidade) <a name="confiabilidade01"></a>

    Os dados de autenticação do usuário devem ser criptografados para serem guardados no banco de dados.

  * [RC02 Disponibilidade](#tableConfiabilidade) <a name="confiabilidade02"></a>

    O sistema deve permanecer disponível por todo o tempo, 24/7. Para isso, o servidor deve ficar em um ambiente preparado para tal, afim de evitar possíveis contra tempos.

    A manutenção deve ser feita em um período fora do horário de pico, pela madrugada, e fora do período de matrícula e ajustes, no início do semestre.

  * [RC03 Tempo Médio entre Falhas (MTBF)](#tableConfiabilidade) <a name="confiabilidade03"></a>

    O tempo médio entre falhas do sistema de ser de um mês.

  * [RC04 Tempo Médio para Reparo (MTTR)](#tableConfiabilidade) <a name="confiabilidade04"></a>

    O tempo médio de reparo de ser de um dia.

  * [RC05 Taxa de erros ou defeitos](#tableConfiabilidade) <a name="confiabilidade05"></a>

| Categoria | Erro |
| -- | --
| Pouca importância | Sistema demorar para responder.
| Média importância | Sistema ficar fora do ar fora do período de matrícula e ajustes.
| Muita importância | Perda total dos dados de autenticação.
| | Vazamento dos dados de autenticação.
| | Total incapacidade da funcionalidade de login.
| | Sistema ficar fora do ar no período de matrícula e ajustes.

## 5. Desempenho <a name="desempenho"></a>

ID<a name="tableDesempenho"></a> | Título
-- | --
[RD01](#desempenho01) | Otimização de acessos
[RD02](#desempenho02) | Tempo de processamento
[RD03](#desempenho03) | Tempo de resposta


  * [RD01 - Otimização de acessos](#tableDesempenho) <a name="desempenho01"></a>

  Devido o grande número de acessos durante o período de matrícula, o sistema deve utilizar um balanceamento de cargas para otimizar e garantir o acesso por todos os usuários.

  * [RD02 - Tempo de processamento](#tableDesempenho) <a name="desempenho02"></a>

  O sistema não deve ultrapassar 30 segundos para processar a requisição de uma atividade.

  * [RD03 - Tempo de resposta](#tableDesempenho) <a name="desempenho03"></a>

  O tempo de resposta de uma pesquisa no sistema não deve ultrapassar o prazo máximo de 1 minuto.

## 6. Suportabilidade <a name="suportabilidade"></a>

Modelo | Aparelho | Sistema Operacional |
-- | -- | --
iPhone | Qualquer Aparelho | iOS 1 ou Superior
iPad | Qualquer Aparelho | iOS 01 ou Superior
iPod | 5ª geração do iPod Touch ou superior | iOS 3.1.3 ou Superior
Android | Qualquer Aparelho | Android OS 1.0 ou Superior
Tablet Android | Qualquer Aparelho | Android OS 1.0 ou Superior
Mac | Qualquer Aparelho | MAC OS X 9.0 ou Superior
PC | Qualquer Aparelho | Windows 97 ou Superior e Qualquer distribuição Linux

O Matricula Web também funciona em diversos sistemas distintos como SmartTvs, Consoles e outros aparelhos desde que estes possuam acesso a algum navegador web.

## 7.  Restrições de Design <a name="rd"></a>

### 7.1. Processo de software

Deseja - se que o sistema seja desenvolvido utilizando a metodologia ágil de modo que cada incremento seja testado devidamente antes de ser incorporado.

### 7.2. Design

O sistema deve possuir um design intuitivo, utilizando um formato de posicionamento de informações claro e que facilite a visualização.

## 8. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line <a name="rsaduo"></a>

O sistema deve apresentar um componente de ajuda para cada funcionalidade, a fim de oferecer suporte às dúvidas do usuário, melhorando a navegabilidade.

## 9. Componentes Adquiridos <a name="ca"></a>

### 9.1. Componentes

Será utilizado o componente captcha para evitar spans, assim, será preciso uma chave de api fornecida pelo google.

### 9.2. Restrição de Uso

O sistema poderá ser utilizado por qualquer tipo de usuário, através do perfil de visitante.

### 9.3. compatibilidade

O sistema deve ser compatível com todos os navegadores existentes, a fim de permitir acesso através de diferentes dispositivos.

## 10. Interfaces <a name="interfaces"></a>

### 10.1. Interfaces do Usuário <a name="iu"></a>

ID<a name="tableInterface"></a> | Título
-- | --
[RI01](#interface01) | Tela Inicial
[RI02](#interface02) | Interface de login
[RI03](#interface03) | Interface pós-login
[RI04](#interface04) | Interface de Curso
[RI05](#interface05) | Interface de Oferta
[RI06](#interface06) | Interface de Matricula


  * [RI01 Tela Inicial](#tableInterface) <a name="interface01"></a>

    Permite que o usuário visualize as informações sobre as ofertas e sobre o curso, sem que o usuário faça o login, podendo selecionar a opção "Graduação" ou "Pós-Graduação".

  * [RI02 Interface de Login](#tableInterface) <a name="interface02"></a>

    Permite que o usuário acesse os seus dados que estão no sistema, também permitindo a recuperação de senha.

  * [RI03 Interface pós-login](#tableInterface) <a name="interface03"></a>

    Visualização de informações sobre o usuário, assim como, uma mensagem do SAA e opções para o usuário visualizar curso, oferta ou se matricular.

  * [RI04 Interface de Curso](#tableInterface) <a name="interface04"></a>

    Permite que o usuário verifique o fluxo e o currículo do curso que ele desejar.

  * [RI05 Interface de Oferta](#tableInterface) <a name="interface05"></a>

    Permite que o usuário veja as ofertas das disciplinas desejadas.

  * [RI06 Interface de matrícula](#tableInterface) <a name="interface06"></a>

    Permite que o usuário se matricule na matéria que ele desejar.

### 10.2. Interfaces de Hardware <a name="ih"></a>

  * Smartphone
  * Computador Desktop
  * Computador Notebook
  * Tablet

### 10.3. Interfaces de Software <a name="is"></a>

  O Matrícula Web possui integração com o site aluno.unb.br, para realizar a solicitação de uma nova senha.

### 10.4. Interfaces de Comunicação <a name="ic"></a>

  * Ethernet
  * Wi-Fi
  * Rede móvel

## 11. Requisitos de Licenciamento <a name="rl"></a>

  O Núcleo de Propriedade Intelectual, localizado no Centro de Apoio ao Desenvolvimento Tecnológico - CDT da universidade, é o órgão responsável pela gestão comercial da marca UnB. A utilização comercial da marca UnB sem autorização prévia é expressamente proibida e deve ser comunicada ao Núcleo de Propriedade Intelectual. Dessa forma, o software deve apresentar o Copyright da marca.

## 12. Observações Legais, de Copyright e Outras <a name="olco"></a>

  * Copyright © 2018 CPD - Centro de Informática

  * Copyright © 2016 Universidade de Brasília. Todos os direitos reservados.

  Reconhecida internacionalmente como instituição dedicada ao ensino, à pesquisa e à extensão, a Universidade de Brasília é marca associada à qualidade. Seu nome é um de seus principais patrimônios. A expressão Universidade de Brasília e a sigla UnB remetem a um dos maiores centros de formação superior do país e evocam uma instituição calcada no pioneirismo. Desta forma, a marca UnB representa muito mais que um sinal ou um grafismo. Figura, simbolicamente, os valores desta universidade.

  Consciente da importância de tal patrimônio, a UnB desenvolveu um novo manual de identidade visual, documentando as manifestações visuais de sua marca. Resultado de intenso trabalho de pesquisa e desenvolvimento, este projeto tem como principais objetivos a normatização do uso da marca UnB e a uniformização dos padrões de comunicação visual da universidade.

  Para que estes objetivos sejam alcançados, a UnB disponibiliza à comunidade universitária os meios adequados para a formação de agentes da marca UnB. Como resultado da aplicação das orientações contidas neste manual, espera-se uma percepção positiva da marca UnB.

  A Secretaria de Comunicação é o departamento responsável pela gestão de comunicação da marca UnB. Provedora de métodos e instrumentos que sustentam, protegem e valorizam a imagem da instituição, está à disposição para esclarecer dúvidas em relação à utilização da marca. Deve ser avisada sobre aplicações fora dos padrões especificados neste manual.

  A Fundação Universidade de Brasília é detentora exclusiva do uso e comercialização de suas marcas. Os registros protegem o símbolo (registro de marca figurativa) e os nomes UnB e Universidade de Brasília (registro de marca mista) [[2](#referencias)].
