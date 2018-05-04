Data | Versão | Descrição | Autor |
-- | -- | -- | --
17/04/2018 | 0.1 | Criação do documento | Adrianne Alves da Silva
17/04/2018 | 0.1 | Adição da estrutura inicial  | Adrianne Alves da Silva

# Universidade de Brasília

## Matrícula Web
## Especificação Suplementar


Matrícula Web | Versão:
 -- | --  
Especificação Suplementar | Data: 17/04/2018

### Histórico de Revisão

Data | Versão | Descrição | Autor |
-- | -- | -- | --
17/04/2018 | 0.1 | Criação do documento | Adrianne Alves da Silva
17/04/2018 | 0.1 | Adição da estrutura inicial  | Adrianne Alves da Silva

### Índice Analítico

.. | .. | página
-- | -- | --
1 | Introdução | 4
1.1 | Finalidade | 4
1.2 | Escopo | 4
1.3 | Definições, Acrônimos e Abreviações |4
1.4 | Referências | 4
1.5 | Visão Geral | 4
2 | Funcionalidade | 4
3 |	Usabilidade	 | 5
4 |	Confiabilidade |	5
5 |	Desempenho |	5
6 |	Suportabilidade |	6
7 |	Restrições de Design |	6
8 |	Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line |	6
9 |	Componentes Adquiridos |	6
10 |	Interfaces |	6
11 |	Requisitos de Licenciamento |	7
12 |	Observações Legais, de Copyright e Outras |	7
13 |	Padrões Aplicáveis

# Especificação Suplementar

1. Introdução

Esta especificação suplementar relata os requisitos do sistema que não estiveram presentes nas demais documentações elaboradas para o matrícula web. Seu foco principal é, por tanto, os requisitos não funcionais do sistema. Dentre estes estão incluídos requisitos de qualidade e segurança no aspecto da interação humano-computador.

Os principais requisitos abordados são de usabilidade, confiabilidade, desempenho, design, observações legais, compatibilidade e outros.

2 Finalidade

  Esta especificação suplementar tem como objetivo lidar com os requisitos não funcionais que não foram captados pelos casos de uso.

  1. Escopo

  Este artefato documenta requisitos não-funcionais a serem supridos pelo Matricula Web. Estes requisitos são funcionalidades não utilizaveis tais como segurança, usabilidade, confiabilidade e desempenho.

  1. Definições, Acrônimos e Abreviações

  [Esta subseção fornece as definições de todos os termos, acrônimos e abreviações necessárias à adequada interpretação da Especificação Suplementar. Essas informações podem ser fornecidas mediante referência ao Glossário do projeto.]

  1. Referências

  FUNPAR.Disponível em : <http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm>

2 Funcionalidade

  Tendo em vista a natureza desta documentação, os requisitos funcionais do sistema estão disponíveis no documento de Especificação suplementar, disponível nesta [wiki](https://github.com/Requisitos-Grupo1/MatriculaWeb/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso)

3 Usabilidade

  Esta seção inclui os requisitos não funcionais do matrícula web que estão relacionados com a usabilidade deste.

  3.1 RU01 - Tempo mínimo para a execução de uma atividade

    É preciso que o tempo de execução das atividades no matrícula web não ultrapassem o tempo de 1 minuto. Em caso deste tempo ser ultrapassado plataforma deve apresentar mensagem informando que o tempo de execução foi esgotado.

  3.2 RU02 - Recuperação à falhas

    É preciso que o sistema se recupere de possíveis falhas em pelo menos 50% dos casos.

  3.3 RU03 - Baixo número de erros na execução de uma tarefa

    Espera-se que o sistema apresente um número máximo de 3 erros por atividade desenvolvida pelo usuário.

  3.4 RU04 - Número pequeno de passos para realização de um processo

    Deve ser necessário o máximo de 10 passos para conseguir iniciar e finalizar uma tarefa no sistema.

  3.5 RU5 - Facilidade de Uso

    Espera-se que o sistema seja de fácil uso ao usuário, de modo que não seja preciso uso de documentação externa para execução das atividades.

4 Confiabilidade

  [Os requisitos de confiabilidade do sistema devem ser especificados aqui. Eis algumas sugestões:
  Disponibilidade – especifique a porcentagem de tempo disponível ( xx.xx%), as horas de uso, o acesso à manutenção, as operações de modo degradado, etc.
  Tempo Médio entre Falhas (MTBF) – normalmente especificado em horas, mas também poderá ser especificado em termos de dias, meses ou anos.
  Tempo Médio para Reparo (MTTR) – quanto tempo o sistema poderá ficar sem funcionar após uma falha?
  Exatidão – especifique a precisão (resolução) e exatidão (através de algum padrão conhecido) necessárias na saída dos sistemas.
  Taxa máxima de erros ou defeitos – geralmente expressa em termos de erros/KLOC (thousands of lines of code, milhares de linhas de código) ou de erros/ponto de função.
  Taxa de erros ou defeitos – categorizada em termos de erros de pouca, média ou muita importância: os requisitos devem definir o que se entende por erro “crítico”(por exemplo, perda total de dados ou total incapacidade de usar determinadas partes da funcionalidade do sistema).]

  4. <Requisito de Confiabilidade Um>
    [A descrição do requisito deve ser feita aqui.]

5 Desempenho
  [As características de desempenho do sistema devem ser descritas nesta seção. Inclua tempos de resposta específicos. Quando aplicável, faça referência, por nome, aos Casos de Uso relacionados.
  Tempo de resposta de uma transação (médio, máximo)
  Taxa de transferência (por exemplo, transações por segundo)
  Capacidade( por exemplo, o número de clientes ou de transações que o sistema pode acomodar)
  Modos de degradação (o modo aceitável de operação quando o sistema tiver sido degradado de alguma maneira)
  Uso de recursos: memória, disco, comunicações, etc]

  5. <Requisito de Desempenho Um>

    [A descrição do requisito deve ser feita aqui.]

6 Suportabilidade
  [Esta seção indica todos os requisitos que aprimorarão a suportabilidade ou manutenibilidade do sistema que está sendo criado, incluindo padrões de codificação, convenções de nomeação, bibliotecas de classes, acesso à manutenção e utilitários de manutenção.]
  6. <Requisito de Suportabilidade Um>
    [A descrição do requisito deve ser feita aqui.]

7 Restrições de Design

  [Esta seção deve indicar todas as restrições de design referentes ao sistema que está sendo criado. As restrições de design representam decisões de design que foram impostas e devem ser obedecidas. Entre os exemplos desse tipo de restrição estão linguagens de software, requisitos de processo de software, uso prescrito de ferramentas de desenvolvimento, restrições de design e de arquitetura, componentes comprados, bibliotecas de classes, etc.]

  7. <Restrição de Design Um>

    [A descrição do requisito deve ser feita aqui.]

8 Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line

  [Descreve os requisitos (se houver) de documentação de usuário on-line, sistemas de ajuda, observações sobre ajuda, etc.]

9 Componentes Adquiridos

  [Esta seção descreve todos os componentes adquiridos a serem usados no sistema, restrições de utilização ou de licenciamento aplicáveis e quaisquer padrões associados de compatibilidade/interoperabilidade ou de interface.]

10 Interfaces

  [Esta seção define as interfaces que devem ser suportadas pelo aplicativo. Ela deve conter especificidades, protocolos, portas e endereços lógicos adequados, entre outros, para que o software possa ser desenvolvido e verificado em relação aos requisitos de interface.]

  10. Interfaces do Usuário

    [Descreva as interfaces de usuário que deverão ser implementadas pelo software.]

  10. Interfaces de Hardware

  [Esta seção define todas as interfaces de hardware que devem ser suportadas pelo software, incluindo a estrutura lógica, os endereços físicos, o comportamento esperado, etc.]

  10. Interfaces de Software

  [Esta seção descreve as interfaces de software para outros componentes do sistema de software. Podem ser componentes adquiridos, componentes reutilizados de outro aplicativo ou componentes que estão sendo desenvolvidos para subsistemas fora do escopo desta SRS, mas com os quais esse aplicativo de software deve interagir.]

  10. Interfaces de Comunicação

  [Descreva todas as interfaces de comunicação com outros sistemas ou dispositivos como, por exemplo, redes locais, dispositivos seriais remotos, etc.]

11 Requisitos de Licenciamento

  [Esta seção define todos os requisitos de imposição de licenciamento ou outros requisitos de restrição de utilização que devem ser exibidos pelo software.]

12 Observações Legais, de Copyright e Outras

  [Esta seção descreve todos os avisos legais necessários, garantias, observações sobre direitos autorais, observações sobre patentes, logomarcas, marcas comerciais ou problemas de conformidade com logotipos referentes ao software.]

13 Padrões Aplicáveis

  [Esta seção descreve, por meio de referências, todos os padrões aplicáveis e as seções específicas desses padrões que se aplicam ao sistema que está sendo descrito. Entre esses padrões estão incluídos, por exemplo, padrões legais, de qualidade e reguladores, padrões de indústria referentes à usabilidade, interoperabilidade, internacionalização, compatibilidade com o sistema operacional, etc.]
