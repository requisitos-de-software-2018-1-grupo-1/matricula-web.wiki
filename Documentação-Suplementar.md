## Histórico de Revisão

Data | Versão | Descrição | Autor |
-- | -- | -- | --
17/04/2018 | 0.0 | Criação do documento | Adrianne Alves
17/04/2018 | 0.1 | Adição da estrutura inicial  | Adrianne Alves
04/05/2018 | 0.2 | Adição de Introdução, Referências, Funcionalidade e Usabilidade | Adrianne Alves
04/05/2018 | 0.3 | Correção do índice | Vinícius Cantuária
04/05/2018 | 0.4 | Adição de Definições, Acrônimos e Abreviações | Vinícius Cantuária
04/05/2018 | 0.5 | Adição de tags | Vinícius Cantuária

# Universidade de Brasília

## Matrícula Web
## Especificação Suplementar

Matrícula Web | Versão:
 -- | --  
Especificação Suplementar | Data: 17/04/2018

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
  * 13 [Padrões Aplicáveis](#pa)

## 1 Introdução <a name="introducao"></a>

Esta especificação suplementar relata os requisitos do sistema que não estiveram presentes nas demais documentações elaboradas para o matrícula web. Seu foco principal é, por tanto, os requisitos não funcionais do sistema. Dentre estes estão incluídos requisitos de qualidade e segurança no aspecto da interação humano-computador.

Os principais requisitos abordados são de usabilidade, confiabilidade, desempenho, design, observações legais, compatibilidade e outros.

### 1.1 Finalidade <a name="finalidade"></a>

Esta especificação suplementar tem como objetivo lidar com os requisitos não funcionais que não foram captados pelos casos de uso.

### 1.2 Escopo <a name="escopo"></a>

  Este artefato documenta requisitos não-funcionais a serem supridos pelo Matricula Web. Estes requisitos são funcionalidades não utilizáveis tais como segurança, usabilidade, confiabilidade e desempenho.

### 1.3 Definições, Acrônimos e Abreviações <a name="daa"></a>

  * MW - Matrícula Web
  * SIGRA - Sistema de Informações Acadêmicas de Graduação
  * CPD - Centro de Processamento de Dados/ Centro de Informática
  * SAA - Secretaria de Administração Acadêmica
  * UC - Casos de Uso
  * FP - Fluxo Principal
  * FA - Fluxo Alternativo
  * FE - Fluxo de Exceção

### 1.4 Referências <a name="referencias"></a>

  FUNPAR.Disponível em : <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm>

## 2 Funcionalidade <a name="funcionalidade"></a>

  Tendo em vista a natureza desta documentação, os requisitos funcionais do sistema estão disponíveis no documento de Especificação suplementar, disponível nesta [wiki](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso)

## 3 Usabilidade <a name="usabilidade"></a>

  Esta seção inclui os requisitos não funcionais do matrícula web que estão relacionados com a usabilidade deste.

  * RU01 - Tempo mínimo para a execução de uma atividade

    É preciso que o tempo de execução das atividades no matrícula web não ultrapassem o tempo de 1 minuto. Em caso deste tempo ser ultrapassado plataforma deve apresentar mensagem informando que o tempo de execução foi esgotado.

  * RU02 - Recuperação à falhas

    É preciso que o sistema se recupere de possíveis falhas em pelo menos 50% dos casos.

  * RU03 - Baixo número de erros na execução de uma tarefa

    Espera-se que o sistema apresente um número máximo de 3 erros por atividade desenvolvida pelo usuário.

  * RU04 - Número pequeno de passos para realização de um processo

    Deve ser necessário o máximo de 10 passos para conseguir iniciar e finalizar uma tarefa no sistema.

  * RU5 - Facilidade de Uso

    Espera-se que o sistema seja de fácil uso ao usuário, de modo que não seja preciso uso de documentação externa para execução das atividades.

## 4 Confiabilidade <a name="confiabilidade"></a>

  [Os requisitos de confiabilidade do sistema devem ser especificados aqui. Eis algumas sugestões:
  Disponibilidade – especifique a porcentagem de tempo disponível ( xx.xx%), as horas de uso, o acesso à manutenção, as operações de modo degradado, etc.
  Tempo Médio entre Falhas (MTBF) – normalmente especificado em horas, mas também poderá ser especificado em termos de dias, meses ou anos.
  Tempo Médio para Reparo (MTTR) – quanto tempo o sistema poderá ficar sem funcionar após uma falha?
  Exatidão – especifique a precisão (resolução) e exatidão (através de algum padrão conhecido) necessárias na saída dos sistemas.
  Taxa máxima de erros ou defeitos – geralmente expressa em termos de erros/KLOC (thousands of lines of code, milhares de linhas de código) ou de erros/ponto de função.
  Taxa de erros ou defeitos – categorizada em termos de erros de pouca, média ou muita importância: os requisitos devem definir o que se entende por erro “crítico”(por exemplo, perda total de dados ou total incapacidade de usar determinadas partes da funcionalidade do sistema).]

  4. <Requisito de Confiabilidade Um>
    [A descrição do requisito deve ser feita aqui.]

## 5 Desempenho <a name="desempenho"></a>

  [As características de desempenho do sistema devem ser descritas nesta seção. Inclua tempos de resposta específicos. Quando aplicável, faça referência, por nome, aos Casos de Uso relacionados.
  Tempo de resposta de uma transação (médio, máximo)
  Taxa de transferência (por exemplo, transações por segundo)
  Capacidade( por exemplo, o número de clientes ou de transações que o sistema pode acomodar)
  Modos de degradação (o modo aceitável de operação quando o sistema tiver sido degradado de alguma maneira)
  Uso de recursos: memória, disco, comunicações, etc]

  5. <Requisito de Desempenho Um>

    [A descrição do requisito deve ser feita aqui.]

## 6 Suportabilidade <a name="suportabilidade"></a>

  [Esta seção indica todos os requisitos que aprimorarão a suportabilidade ou manutenibilidade do sistema que está sendo criado, incluindo padrões de codificação, convenções de nomeação, bibliotecas de classes, acesso à manutenção e utilitários de manutenção.]
  6. <Requisito de Suportabilidade Um>
    [A descrição do requisito deve ser feita aqui.]

## 7 Restrições de Design <a name="rd"></a>

  [Esta seção deve indicar todas as restrições de design referentes ao sistema que está sendo criado. As restrições de design representam decisões de design que foram impostas e devem ser obedecidas. Entre os exemplos desse tipo de restrição estão linguagens de software, requisitos de processo de software, uso prescrito de ferramentas de desenvolvimento, restrições de design e de arquitetura, componentes comprados, bibliotecas de classes, etc.]

  7. <Restrição de Design Um>

    [A descrição do requisito deve ser feita aqui.]

## 8 Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line <a name="rsaduo"></a>

  [Descreve os requisitos (se houver) de documentação de usuário on-line, sistemas de ajuda, observações sobre ajuda, etc.]

## 9 Componentes Adquiridos <a name="ca"></a>

  [Esta seção descreve todos os componentes adquiridos a serem usados no sistema, restrições de utilização ou de licenciamento aplicáveis e quaisquer padrões associados de compatibilidade/interoperabilidade ou de interface.]

## 10 Interfaces <a name="interfaces"></a>

  [Esta seção define as interfaces que devem ser suportadas pelo aplicativo. Ela deve conter especificidades, protocolos, portas e endereços lógicos adequados, entre outros, para que o software possa ser desenvolvido e verificado em relação aos requisitos de interface.]

### 10.1 Interfaces do Usuário <a name="iu"></a>

  [Descreva as interfaces de usuário que deverão ser implementadas pelo software.]

### 10.2 Interfaces de Hardware <a name="ih"></a>

  [Esta seção define todas as interfaces de hardware que devem ser suportadas pelo software, incluindo a estrutura lógica, os endereços físicos, o comportamento esperado, etc.]

### 10.3 Interfaces de Software <a name="is"></a>

  [Esta seção descreve as interfaces de software para outros componentes do sistema de software. Podem ser componentes adquiridos, componentes reutilizados de outro aplicativo ou componentes que estão sendo desenvolvidos para subsistemas fora do escopo desta SRS, mas com os quais esse aplicativo de software deve interagir.]

### 10.4 Interfaces de Comunicação <a name="ic"></a>

  [Descreva todas as interfaces de comunicação com outros sistemas ou dispositivos como, por exemplo, redes locais, dispositivos seriais remotos, etc.]

## 11 Requisitos de Licenciamento <a name="rl"></a>

  [Esta seção define todos os requisitos de imposição de licenciamento ou outros requisitos de restrição de utilização que devem ser exibidos pelo software.]

## 12 Observações Legais, de Copyright e Outras <a name="olco"></a>

  [Esta seção descreve todos os avisos legais necessários, garantias, observações sobre direitos autorais, observações sobre patentes, logomarcas, marcas comerciais ou problemas de conformidade com logotipos referentes ao software.]

## 13 Padrões Aplicáveis <a name="pa"></a>

  [Esta seção descreve, por meio de referências, todos os padrões aplicáveis e as seções específicas desses padrões que se aplicam ao sistema que está sendo descrito. Entre esses padrões estão incluídos, por exemplo, padrões legais, de qualidade e reguladores, padrões de indústria referentes à usabilidade, interoperabilidade, internacionalização, compatibilidade com o sistema operacional, etc.]
