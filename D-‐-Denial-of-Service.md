
# Formulário de Testes de Segurança — STRIDE D (Denial of Service)

---

**Sistema:** ÂNCORA — Ambiente de Gestão, Controle e Organização de Recursos Acadêmicos

**Categoria STRIDE:** D — Denial of Service (Negação de Serviço)

**Tipo de Avaliação:** Testes de Segurança, Disponibilidade e Desempenho

## Introdução

A categoria **Denial of Service (DoS)**, ou **Negação de Serviço**, corresponde à quinta ameaça da metodologia STRIDE e está diretamente relacionada ao princípio da disponibilidade da informação.

Essa ameaça ocorre quando um sistema ou serviço apresenta dificuldades para atender às solicitações legítimas de seus usuários, podendo sofrer lentidão excessiva, interrupções ou indisponibilidade.

No contexto do **ÂNCORA**, a disponibilidade é especialmente importante porque a plataforma reúne funcionalidades acadêmicas e administrativas utilizadas por alunos, professores, funcionários e administradores.

Uma falha que prejudique o funcionamento do servidor, do banco de dados ou de alguma funcionalidade essencial pode dificultar o acesso às atividades, a comunicação entre usuários e o gerenciamento das informações institucionais.

Por esse motivo, os testes apresentados nesta documentação foram planejados para avaliar possíveis situações que possam comprometer a estabilidade e a disponibilidade da aplicação.

Os procedimentos não têm como objetivo realizar ataques reais de negação de serviço, mas verificar, em condições controladas, como o ÂNCORA se comporta diante de diferentes situações de utilização e falhas.

## Objetivo Geral dos Testes

Verificar a disponibilidade e a estabilidade das principais funcionalidades do sistema ÂNCORA, identificando possíveis limitações de desempenho, problemas no processamento de solicitações e dificuldades na recuperação após falhas.

Os testes buscam avaliar:

- O comportamento da autenticação diante de tentativas repetitivas de acesso.
- A estabilidade do sistema de mensagens durante a comunicação entre usuários.
- O desempenho no carregamento e na consulta de atividades acadêmicas.
- A utilização da plataforma por diferentes usuários.
- A validação de informações recebidas pelos formulários.
- O desempenho das consultas realizadas ao banco de dados.
- O tratamento de falhas e a recuperação do funcionamento do sistema.

## Funcionalidades Testadas

- Login e autenticação.
- Sistema de mensagens.
- Consulta de atividades acadêmicas.
- Acesso simultâneo de usuários.
- Formulários e validação de entradas.
- Consultas ao banco de dados.
- Recuperação após indisponibilidade.

> **Importante:** os testes devem ser realizados em uma instalação local ou ambiente de homologação autorizado, com dados fictícios. Não devem ser executados testes de estresse, ataques DoS ou DDoS contra o site público ou serviços de hospedagem compartilhada.

---

# CT-013 — Verificar Proteção contra Solicitações Repetitivas de Login

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-013 |
| **Nome do Teste** | Verificar Proteção contra Solicitações Repetitivas de Login |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Login |
| **Tipo de Teste** | Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar como o sistema de autenticação do ÂNCORA se comporta diante de tentativas repetitivas de login, analisando se essas solicitações são processadas corretamente, se existem mecanismos para limitar tentativas excessivas e se a funcionalidade permanece disponível para usuários legítimos. |
| **Explicação da Tela** | A tela de login é responsável por permitir o acesso dos usuários ao sistema por meio de suas credenciais. Por ser uma das principais portas de entrada da plataforma, essa funcionalidade precisa permanecer estável e protegida. Solicitações excessivas de autenticação podem consumir recursos do servidor, principalmente quando envolvem verificações de senhas e consultas ao banco de dados. |
| **Pré-condições** | O sistema deve estar funcionando em ambiente de testes. Deve existir pelo menos uma conta fictícia cadastrada e ativa. O responsável deverá definir previamente um pequeno limite de tentativas manuais, sem comprometer o funcionamento do servidor. |
| **Dados de Entrada** | E-mail institucional de teste.<br>Senha incorreta.<br>Senha válida.<br>Quantidade limitada de tentativas manuais previamente definida. |
| **Passos para Execução** | 1. Acessar a página inicial do ÂNCORA.<br>2. Abrir a tela de login.<br>3. Informar o e-mail de uma conta de teste cadastrada.<br>4. Inserir uma senha incorreta.<br>5. Tentar realizar a autenticação e observar a mensagem apresentada.<br>6. Repetir manualmente o procedimento algumas vezes, respeitando os limites estabelecidos.<br>7. Verificar se o sistema apresenta algum mecanismo de limitação de tentativas ou outra proteção.<br>8. Observar se a página continua respondendo normalmente.<br>9. Verificar se uma conta legítima consegue acessar o sistema após o procedimento.<br>10. Registrar os resultados observados. |
| **Resultado Esperado** | O sistema deverá rejeitar todas as tentativas realizadas com credenciais inválidas, sem apresentar falhas inesperadas. Caso existam mecanismos de limitação de tentativas, eles deverão funcionar conforme as regras estabelecidas. A funcionalidade de autenticação deverá continuar disponível para usuários legítimos, sem travamentos ou interrupções decorrentes do teste controlado. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas de tela das mensagens apresentadas durante as tentativas de autenticação. Registro da existência ou ausência de mecanismos de limitação. Captura do funcionamento da página após o teste. |
| **Observações** | Caso não exista um mecanismo de limitação de tentativas, a necessidade de implementação poderá ser registrada como melhoria de segurança. O teste não deverá utilizar automação de requisições ou grandes quantidades de tentativas. |

---

# CT-014 — Verificar Estabilidade e Disponibilidade do Sistema de Mensagens

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-014 |
| **Nome do Teste** | Verificar Estabilidade e Disponibilidade do Sistema de Mensagens |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Mensagens / Chat |
| **Tipo de Teste** | Funcional / Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Avaliar o comportamento do sistema de mensagens durante a utilização controlada por diferentes usuários, verificando se as operações de envio e consulta são executadas corretamente e se a comunicação permanece disponível sem prejudicar outras funcionalidades da plataforma. |
| **Explicação da Tela** | O sistema de mensagens permite a comunicação entre os usuários do ÂNCORA, sendo uma das funcionalidades importantes para a interação acadêmica. Como o envio e a consulta de mensagens dependem de operações realizadas no servidor e no banco de dados, problemas de processamento podem causar atrasos, falhas no carregamento de conversas ou indisponibilidade temporária. Esse teste busca verificar a estabilidade da funcionalidade durante situações normais de utilização. |
| **Pré-condições** | Devem existir pelo menos duas contas fictícias cadastradas e autorizadas a utilizar o chat. As contas deverão ser acessadas em navegadores ou dispositivos diferentes, conectados ao mesmo ambiente de testes. |
| **Dados de Entrada** | Conta fictícia de professor.<br>Conta fictícia de aluno.<br>Mensagens curtas de exemplo.<br>Mensagens com conteúdo um pouco mais extenso, respeitando os limites do sistema. |
| **Passos para Execução** | 1. Realizar login com uma conta de professor.<br>2. Em outro navegador ou dispositivo, realizar login com uma conta de aluno.<br>3. Abrir uma conversa entre os usuários.<br>4. Enviar uma mensagem utilizando a conta do professor.<br>5. Verificar se a mensagem aparece corretamente para o aluno.<br>6. Responder utilizando a conta do aluno.<br>7. Repetir o envio de algumas mensagens, respeitando uma frequência normal de utilização.<br>8. Acessar outras funcionalidades enquanto a conversa permanece aberta.<br>9. Verificar se o histórico de mensagens é carregado corretamente.<br>10. Observar possíveis atrasos, erros ou travamentos.<br>11. Registrar os resultados obtidos. |
| **Resultado Esperado** | O sistema deverá permitir o envio, o recebimento e a consulta de mensagens sem apresentar erros inesperados. A interface deverá permanecer funcional e o histórico deverá ser apresentado corretamente. As demais funcionalidades do ÂNCORA deverão continuar acessíveis durante a execução do teste controlado. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas das conversas nas duas contas. Registro dos tempos de resposta observados e de possíveis mensagens de erro. Capturas de outras funcionalidades acessadas durante o teste. |
| **Observações** | O teste avalia a estabilidade do chat durante a utilização normal. Não demonstra, isoladamente, resistência a ataques de sobrecarga. Caso sejam encontrados atrasos significativos, deverá ser investigada sua relação com o servidor, o banco de dados ou a implementação da funcionalidade. |

---

# CT-015 — Verificar Desempenho no Carregamento de Atividades Acadêmicas

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-015 |
| **Nome do Teste** | Verificar Desempenho no Carregamento de Atividades Acadêmicas |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Atividades Acadêmicas |
| **Tipo de Teste** | Funcional / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o ÂNCORA consegue consultar e apresentar as atividades acadêmicas cadastradas sem apresentar lentidão excessiva, travamentos ou falhas de conexão, avaliando a disponibilidade dessa funcionalidade para alunos e professores. |
| **Explicação da Tela** | A página de atividades é responsável por apresentar informações acadêmicas cadastradas pelos professores e disponibilizadas aos alunos. O carregamento dessas informações depende de consultas ao banco de dados e do processamento realizado pela aplicação. Caso essas operações não sejam executadas de maneira eficiente, a consulta das atividades poderá apresentar lentidão, principalmente quando existir uma quantidade maior de registros. |
| **Pré-condições** | Deve existir pelo menos uma turma fictícia com alunos, professores e atividades cadastradas. O banco de dados deverá conter uma quantidade conhecida de registros, permitindo a comparação dos resultados. O ambiente deverá estar funcionando normalmente antes da execução. |
| **Dados de Entrada** | Conta fictícia de aluno.<br>Conta fictícia de professor.<br>Turma de teste.<br>Atividades previamente cadastradas com títulos, descrições e prazos. |
| **Passos para Execução** | 1. Acessar o sistema utilizando uma conta de aluno.<br>2. Abrir a página de atividades acadêmicas.<br>3. Observar o carregamento da listagem de atividades.<br>4. Registrar o tempo necessário para apresentar as informações.<br>5. Abrir uma atividade específica e verificar seus detalhes.<br>6. Retornar à listagem e consultar outras atividades.<br>7. Encerrar a sessão e realizar login como professor.<br>8. Acessar a mesma funcionalidade com o perfil de professor.<br>9. Verificar se as atividades são carregadas corretamente.<br>10. Comparar os tempos de resposta observados.<br>11. Registrar eventuais erros ou diferenças de desempenho. |
| **Resultado Esperado** | As atividades deverão ser carregadas e apresentadas corretamente para os usuários autorizados. O sistema não deverá apresentar travamentos, falhas de conexão ou atrasos incompatíveis com os critérios previamente definidos para o ambiente. A navegação entre atividades deverá permanecer funcional. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da listagem de atividades nos perfis de aluno e professor. Registro dos tempos de carregamento. Capturas de eventuais mensagens de erro. |
| **Observações** | Recomenda-se registrar a quantidade de atividades existentes na turma antes do teste. Caso seja identificada lentidão, será necessário verificar se ela ocorre no processamento da aplicação, nas consultas ao banco de dados ou nas condições do ambiente utilizado. |

---

# CT-016 — Verificar Disponibilidade durante o Acesso Simultâneo de Usuários

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-016 |
| **Nome do Teste** | Verificar Disponibilidade durante o Acesso Simultâneo de Usuários |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Dashboard / Funcionalidades Gerais |
| **Tipo de Teste** | Funcional / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Avaliar a estabilidade do ÂNCORA durante a utilização simultânea por diferentes perfis de usuários, verificando se o servidor e o banco de dados conseguem processar operações normais sem comprometer a disponibilidade das funcionalidades. |
| **Explicação da Tela** | O ÂNCORA foi desenvolvido para atender diferentes usuários de uma instituição de ensino. Dessa forma, é esperado que alunos, professores, funcionários e administradores possam utilizar a plataforma em períodos semelhantes. A existência de diferentes sessões ativas exige que o sistema consiga atender às solicitações de cada usuário sem interferências indevidas. Esse teste permite observar o funcionamento da aplicação em um cenário simples de utilização simultânea. |
| **Pré-condições** | Devem existir contas fictícias de diferentes perfis. O ambiente deverá permitir o acesso por pelo menos três sessões independentes. Os usuários deverão possuir informações e funcionalidades disponíveis para consulta. |
| **Dados de Entrada** | Conta de administrador.<br>Conta de professor.<br>Conta de aluno.<br>Três navegadores ou dispositivos de teste.<br>Turmas, atividades e usuários previamente cadastrados. |
| **Passos para Execução** | 1. Realizar login como administrador em um navegador.<br>2. Realizar login como professor em outro navegador ou sessão independente.<br>3. Realizar login como aluno em uma terceira sessão.<br>4. Acessar o dashboard de cada perfil.<br>5. Utilizar a conta administrativa para consultar os usuários cadastrados.<br>6. Utilizar a conta de professor para consultar turmas e atividades.<br>7. Utilizar a conta de aluno para visualizar suas atividades.<br>8. Realizar as operações durante um mesmo intervalo de tempo.<br>9. Observar o comportamento das páginas e os tempos de carregamento.<br>10. Verificar se alguma sessão apresenta travamentos, erros ou interrupções.<br>11. Registrar os resultados. |
| **Resultado Esperado** | Todos os usuários deverão conseguir utilizar as funcionalidades correspondentes aos seus perfis, sem que o acesso de uma conta prejudique indevidamente o funcionamento das demais. As páginas deverão permanecer disponíveis e as operações deverão ser processadas corretamente durante o cenário controlado. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas dos dashboards e das operações realizadas pelas contas. Registro dos tempos de carregamento e de eventuais falhas. |
| **Observações** | O teste utiliza um número pequeno de sessões e não representa uma avaliação completa de capacidade ou de resistência a DDoS. Seu objetivo é verificar o comportamento básico da aplicação durante a utilização simultânea. |

---

# CT-017 — Verificar Validação dos Limites de Entrada de Dados

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-017 |
| **Nome do Teste** | Verificar Validação dos Limites de Entrada de Dados |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Mensagens / Cadastro de Atividades |
| **Tipo de Teste** | Funcional / Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema possui mecanismos de validação capazes de impedir o processamento e o armazenamento de informações que ultrapassem os limites permitidos, reduzindo o risco de consumo excessivo de recursos. |
| **Explicação da Tela** | Diversas funcionalidades do ÂNCORA permitem que os usuários forneçam informações por meio de formulários, como o envio de mensagens e o cadastro de atividades. Caso essas entradas não sejam adequadamente validadas, o sistema poderá receber dados incompatíveis com os limites definidos, ocasionando erros de processamento, consumo desnecessário de memória ou problemas no banco de dados. O teste busca verificar se as restrições de entrada funcionam corretamente. |
| **Pré-condições** | O sistema deve estar disponível em ambiente de testes. Deve existir um usuário autorizado a acessar os formulários selecionados. Os limites esperados para os campos deverão ser identificados antes da execução. |
| **Dados de Entrada** | Mensagem fictícia com tamanho permitido.<br>Mensagem ligeiramente superior ao limite definido.<br>Descrição de atividade válida.<br>Descrição ligeiramente superior ao limite permitido. |
| **Passos para Execução** | 1. Realizar login com uma conta autorizada.<br>2. Acessar a funcionalidade de mensagens.<br>3. Inserir um texto que respeite os limites permitidos.<br>4. Enviar a mensagem e verificar se a operação é concluída.<br>5. Preparar um texto ligeiramente superior ao limite definido.<br>6. Tentar enviar o conteúdo e observar o comportamento do sistema.<br>7. Verificar se uma mensagem de validação é apresentada.<br>8. Acessar a funcionalidade de cadastro de atividades.<br>9. Repetir o procedimento no campo de descrição.<br>10. Confirmar se entradas inválidas foram rejeitadas pelo servidor.<br>11. Registrar os resultados. |
| **Resultado Esperado** | O sistema deverá aceitar informações que respeitem os limites estabelecidos e rejeitar entradas inválidas ou superiores aos limites definidos. A validação deverá ocorrer também no servidor, impedindo o armazenamento indevido de dados. As operações não deverão provocar travamentos ou erros inesperados. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas dos formulários utilizados, das mensagens de validação e dos resultados apresentados após as tentativas de envio. |
| **Observações** | Caso algum campo não possua limite definido, essa situação poderá ser registrada como oportunidade de melhoria. Não devem ser utilizadas entradas extremamente grandes com o objetivo de provocar esgotamento de memória ou armazenamento. |

---

# CT-018 — Verificar Desempenho e Estabilidade das Consultas ao Banco de Dados

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-018 |
| **Nome do Teste** | Verificar Desempenho e Estabilidade das Consultas ao Banco de Dados |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Banco de Dados / Turmas / Atividades / Gerenciamento de Usuários |
| **Tipo de Teste** | Segurança / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Avaliar o desempenho das funcionalidades que dependem de consultas ao banco de dados, identificando possíveis atrasos, falhas de conexão ou operações que consumam recursos de maneira desproporcional. |
| **Explicação da Tela** | O banco de dados MySQL é responsável pelo armazenamento de informações essenciais ao funcionamento do ÂNCORA, incluindo usuários, turmas, atividades e outros registros acadêmicos. Sempre que um usuário consulta essas informações, a aplicação precisa realizar operações para recuperar os dados correspondentes. Consultas pouco eficientes podem provocar lentidão e comprometer a disponibilidade do sistema, principalmente quando diferentes funcionalidades dependem do mesmo serviço. |
| **Pré-condições** | O banco de dados de testes deverá estar disponível e possuir informações fictícias previamente cadastradas. Será necessário utilizar contas autorizadas para acessar as funcionalidades selecionadas. O ambiente deverá permitir a observação dos tempos de resposta e, quando possível, de informações técnicas sobre o processamento. |
| **Dados de Entrada** | Conta administrativa de teste.<br>Conta de professor.<br>Usuários previamente cadastrados.<br>Turmas fictícias.<br>Atividades acadêmicas cadastradas. |
| **Passos para Execução** | 1. Verificar se o ambiente de testes está funcionando normalmente.<br>2. Realizar login com uma conta autorizada.<br>3. Acessar a página de turmas e observar o carregamento dos registros.<br>4. Registrar o tempo de resposta apresentado.<br>5. Acessar a página de atividades acadêmicas.<br>6. Observar se todas as informações são apresentadas corretamente.<br>7. Realizar login com uma conta administrativa.<br>8. Abrir a funcionalidade de gerenciamento de usuários.<br>9. Verificar o carregamento da listagem.<br>10. Registrar os tempos das operações realizadas.<br>11. Consultar registros de erros e indicadores disponíveis no ambiente.<br>12. Comparar os resultados e identificar possíveis problemas de desempenho. |
| **Resultado Esperado** | O sistema deverá executar as consultas necessárias sem apresentar falhas inesperadas ou interrupções de conexão. As informações deverão ser carregadas corretamente e os tempos de resposta deverão respeitar os critérios previamente definidos para o ambiente. Caso existam operações significativamente mais lentas, elas deverão ser identificadas para análise posterior. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas das funcionalidades consultadas, registros de tempo de resposta, eventuais mensagens de erro e informações de monitoramento disponíveis. |
| **Observações** | Recomenda-se registrar a quantidade de usuários, turmas e atividades cadastradas antes do teste. O objetivo é observar a eficiência das consultas em condições normais, sem executar solicitações excessivas ao banco de dados. |

---

# CT-019 — Verificar Tratamento de Falhas e Recuperação do Sistema

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-019 |
| **Nome do Teste** | Verificar Tratamento de Falhas e Recuperação do Sistema |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Banco de Dados / Dashboard / Funcionalidades Gerais |
| **Tipo de Teste** | Segurança / Recuperação / Disponibilidade |
| **Prioridade** | Crítica |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar como o ÂNCORA se comporta diante de uma indisponibilidade controlada de um serviço essencial e avaliar se a aplicação consegue recuperar seu funcionamento após a restauração desse serviço, sem comprometer os dados armazenados. |
| **Explicação da Tela** | O funcionamento do ÂNCORA depende de componentes essenciais, como o servidor da aplicação e o banco de dados MySQL. Quando um desses serviços apresenta falhas, determinadas funcionalidades podem deixar de responder ou apresentar mensagens de erro. Um sistema confiável deve tratar essas situações de maneira controlada e permitir a retomada das operações após o restabelecimento da infraestrutura. Esse teste busca analisar tanto o comportamento durante a falha quanto a recuperação posterior. |
| **Pré-condições** | O sistema deverá estar instalado em ambiente local ou isolado, com acesso administrativo aos serviços necessários. O banco de dados deverá conter informações fictícias e possuir uma cópia de segurança. O responsável deverá ter condições de restaurar o funcionamento do serviço antes de iniciar a simulação. |
| **Dados de Entrada** | Instalação local do ÂNCORA.<br>Banco de dados MySQL de teste.<br>Conta fictícia de usuário.<br>Turmas e atividades previamente cadastradas.<br>Procedimento autorizado para simular e restaurar uma indisponibilidade. |
| **Passos para Execução** | 1. Iniciar o ambiente local do ÂNCORA.<br>2. Verificar se o sistema está funcionando corretamente.<br>3. Realizar login utilizando uma conta de teste.<br>4. Consultar uma turma e uma atividade previamente cadastradas.<br>5. Registrar o funcionamento inicial e confirmar a existência de uma cópia de segurança.<br>6. Em ambiente isolado, simular uma indisponibilidade do banco de dados utilizando os controles administrativos locais.<br>7. Tentar acessar uma funcionalidade que dependa do serviço indisponível.<br>8. Observar a mensagem de erro ou o comportamento apresentado pela aplicação.<br>9. Registrar o resultado da tentativa de acesso.<br>10. Restaurar o funcionamento normal do banco de dados.<br>11. Acessar novamente o ÂNCORA.<br>12. Realizar login e consultar os mesmos registros utilizados inicialmente.<br>13. Verificar se as informações continuam disponíveis e consistentes.<br>14. Registrar os resultados e eventuais problemas encontrados. |
| **Resultado Esperado** | Durante a indisponibilidade controlada, o sistema deverá tratar a falha de maneira adequada, evitando a exposição de informações técnicas sensíveis ou alterações indevidas nos dados. Após a restauração do serviço, as funcionalidades deverão voltar a operar normalmente, permitindo o acesso aos registros existentes sem inconsistências decorrentes do procedimento. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas do funcionamento inicial, da mensagem apresentada durante a falha e do sistema após a recuperação. Registros dos erros identificados e da confirmação de integridade dos dados. |
| **Observações** | Este teste deverá ser executado exclusivamente em ambiente local ou isolado. Não deverá ser realizada qualquer interrupção no banco de dados ou nos serviços da hospedagem pública do ÂNCORA. |

---

# Resumo dos Testes — Denial of Service

| Código | Funcionalidade | Tipo | Prioridade | Status |
|---|---|---|---|---|
| **CT-013** | Solicitações Repetitivas de Login | Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-014** | Estabilidade do Sistema de Mensagens | Funcional / Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-015** | Desempenho das Atividades Acadêmicas | Funcional / Desempenho / Disponibilidade | Alta | **Não executado** |
| **CT-016** | Acesso Simultâneo de Usuários | Funcional / Desempenho / Disponibilidade | Alta | **Não executado** |
| **CT-017** | Validação dos Limites de Entrada | Funcional / Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-018** | Consultas ao Banco de Dados | Segurança / Desempenho / Disponibilidade | Alta | **Não executado** |
| **CT-019** | Tratamento de Falhas e Recuperação | Segurança / Recuperação / Disponibilidade | Crítica | **Não executado** |

---

# Resultado Geral dos Testes

- **Total de casos de teste:** 7
- **Testes aprovados:** 0
- **Testes reprovados:** 0
- **Testes parcialmente aprovados:** 0
- **Testes não executados:** 7
- **Percentual de execução:** 0%
- **Percentual de aprovação:** Não aplicável até a execução dos testes.

---

# Critérios de Avaliação

Os resultados deverão ser classificados conforme o comportamento observado durante a execução de cada teste.

- **Aprovado:** o sistema apresentou o comportamento esperado e atendeu aos critérios definidos.
- **Parcialmente aprovado:** o sistema apresentou o comportamento esperado em parte, mas foram identificadas limitações ou problemas que precisam ser analisados.
- **Reprovado:** o comportamento observado não correspondeu aos critérios definidos para o teste.
- **Não executado:** o teste ainda não foi realizado ou não possui evidências suficientes para sua avaliação.

Para avaliar o desempenho e a disponibilidade, também poderão ser observados:

- **Tempo de resposta:** intervalo necessário para o sistema apresentar o resultado de determinada operação.
- **Estabilidade:** capacidade de continuar funcionando sem travamentos ou falhas inesperadas.
- **Disponibilidade:** possibilidade de acessar as funcionalidades quando necessário.
- **Tratamento de erros:** comportamento apresentado diante de entradas inválidas ou falhas de serviços.
- **Recuperação:** capacidade de retomar o funcionamento após o restabelecimento de uma dependência.
- **Consumo de recursos:** utilização de processamento, memória e conexões, quando existirem ferramentas adequadas de monitoramento.

Os limites aceitáveis e os critérios específicos deverão ser definidos antes da execução, considerando as características do ambiente de testes.

---

# Considerações Finais

Os testes apresentados têm como objetivo avaliar aspectos da disponibilidade do **ÂNCORA — Sistema de Gestão Acadêmica**, utilizando como referência a categoria **Denial of Service** da metodologia STRIDE.

A análise considera funcionalidades essenciais para o funcionamento da plataforma, como autenticação, mensagens, atividades acadêmicas, gerenciamento de informações e conexão com o banco de dados.

A realização dos procedimentos permitirá observar o comportamento da aplicação em diferentes situações controladas, identificando possíveis limitações que possam afetar a experiência dos usuários e a continuidade das operações.

Além disso, os testes contribuirão para verificar se o sistema possui mecanismos adequados de validação, tratamento de erros e recuperação após falhas.

Para cada caso de teste, deverão ser registrados os resultados reais, acompanhados de evidências que permitam verificar o comportamento apresentado pela aplicação.

É importante destacar que esses procedimentos avaliam aspectos específicos de disponibilidade e estabilidade, não constituindo uma simulação completa de ataques DoS ou DDoS.

A aprovação dos testes não garante proteção absoluta contra essas ameaças, mas contribui para a identificação de pontos de melhoria e para o desenvolvimento de uma plataforma mais estável e confiável.

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE — Denial of Service**
