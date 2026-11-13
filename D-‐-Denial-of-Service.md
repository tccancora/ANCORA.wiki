
# D — Denial of Service (Negação de Serviço)

## 1. O que é Denial of Service?

O **Denial of Service (DoS)**, ou **Negação de Serviço**, é a quinta categoria da metodologia **STRIDE**, desenvolvida pela Microsoft para identificar possíveis ameaças de segurança em sistemas computacionais.

Essa ameaça ocorre quando um sistema, servidor ou serviço fica indisponível ou apresenta dificuldades para atender às solicitações de usuários legítimos.

O principal princípio da segurança da informação relacionado ao Denial of Service é a **disponibilidade**, que busca garantir que sistemas e informações permaneçam acessíveis sempre que necessário.

Em aplicações web, essa ameaça pode ocorrer quando determinados recursos recebem solicitações excessivas, quando operações consomem recursos de maneira desproporcional ou quando falhas permitem comprometer o funcionamento de serviços essenciais.

Existem diferentes formas de negação de serviço, incluindo:

- **DoS (Denial of Service):** tentativa de comprometer a disponibilidade de um serviço, geralmente a partir de uma única origem.
- **DDoS (Distributed Denial of Service):** ataque distribuído no qual diversas origens participam da tentativa de sobrecarregar um serviço.
- **Esgotamento de recursos:** situações nas quais operações consomem excessivamente memória, processamento, conexões ou armazenamento.
- **Negação de serviço na aplicação:** exploração de funcionalidades que podem provocar lentidão, falhas ou indisponibilidade.

É importante destacar que nem toda lentidão representa um ataque de negação de serviço. Problemas de infraestrutura, programação ou configuração também podem prejudicar a disponibilidade de uma aplicação.

---

## 2. Denial of Service no projeto ÂNCORA

O **ÂNCORA — Sistema de Gestão Acadêmica** é uma plataforma que reúne diferentes funcionalidades utilizadas por administradores, professores, funcionários e alunos.

Entre suas principais funcionalidades estão:

- **Autenticação:** acesso ao sistema por meio de credenciais institucionais.
- **Gerenciamento de turmas:** organização de alunos e professores.
- **Atividades:** criação, edição e consulta de tarefas acadêmicas.
- **Mensagens:** comunicação entre usuários da plataforma.
- **Notificações:** apresentação de informações e atualizações importantes.
- **Reservas de espaços:** gerenciamento da utilização de ambientes institucionais.
- **Administração:** gerenciamento de usuários e informações da instituição.

Como essas funcionalidades dependem do funcionamento adequado do servidor e do banco de dados, problemas de disponibilidade podem comprometer a utilização do ÂNCORA.

Por exemplo, solicitações excessivas ao sistema de mensagens poderiam causar lentidão, dificultando a comunicação entre professores e alunos.

Outra situação seria o processamento inadequado de consultas ao banco de dados, fazendo com que páginas de atividades ou turmas apresentassem tempos de resposta elevados.

Por esse motivo, a análise de Denial of Service busca identificar pontos que possam comprometer a disponibilidade da aplicação.

### 2.1. Possíveis ameaças identificadas

| Ameaça | Descrição |
|---|---|
| **Excesso de solicitações de login** | Tentativas repetitivas de autenticação podem consumir recursos do servidor. |
| **Sobrecarga do sistema de mensagens** | Grande quantidade de operações de envio ou consulta de mensagens pode prejudicar o desempenho. |
| **Consultas excessivas ao banco de dados** | Operações pouco otimizadas podem consumir recursos de processamento e comprometer outras funcionalidades. |
| **Solicitações repetitivas de atividades** | Consultas frequentes ou processamento excessivo de atividades podem provocar lentidão. |
| **Esgotamento de conexões** | Recursos disponíveis para atender conexões podem se tornar insuficientes. |
| **Uso excessivo de armazenamento** | Falhas na limitação de dados enviados ou armazenados podem comprometer a capacidade disponível. |
| **Sobrecarga de notificações** | Processamento inadequado de notificações pode causar consumo excessivo de recursos. |
| **Falhas em serviços dependentes** | Indisponibilidade do banco de dados ou de outro componente essencial pode afetar o funcionamento da plataforma. |

> **Observação:** as situações apresentadas representam ameaças potenciais e não significam necessariamente que essas vulnerabilidades estejam presentes no ÂNCORA.

---

## 3. Possíveis impactos no sistema

Caso uma ameaça de Denial of Service seja explorada com sucesso, o funcionamento do ÂNCORA poderá ser prejudicado.

Entre as principais consequências estão:

- **Indisponibilidade da plataforma:** usuários podem ficar impossibilitados de acessar o sistema.
- **Lentidão nas funcionalidades:** páginas e operações podem apresentar tempos de resposta elevados.
- **Dificuldade de comunicação:** mensagens e notificações podem apresentar atrasos.
- **Interrupção de atividades acadêmicas:** alunos e professores podem enfrentar dificuldades para acessar tarefas.
- **Problemas administrativos:** operações de cadastro, gerenciamento e reservas podem ser prejudicadas.
- **Sobrecarga do banco de dados:** consultas e operações podem apresentar falhas ou interrupções.
- **Perda de confiabilidade:** usuários podem deixar de confiar na estabilidade e na disponibilidade do sistema.

---

## 4. Testes de segurança propostos

Para avaliar os riscos relacionados ao Denial of Service, serão propostos testes que permitam verificar o comportamento do ÂNCORA diante de situações controladas de utilização e possíveis falhas de disponibilidade.

O objetivo não é provocar a indisponibilidade do sistema, mas identificar limitações, verificar os mecanismos de proteção e observar como a plataforma se comporta quando determinados recursos são utilizados.

Os testes devem ser realizados preferencialmente em uma **instalação local ou ambiente de homologação**, utilizando dados fictícios e recursos previamente autorizados.

### 4.1. Preparação do ambiente de testes

Antes da execução, deverão ser consideradas as seguintes etapas:

1. **Definir o ambiente:** utilizar uma instalação de testes do ÂNCORA, separada da versão utilizada por usuários reais.
2. **Preparar o banco de dados:** cadastrar informações fictícias de alunos, professores, turmas e atividades.
3. **Criar contas de teste:** disponibilizar contas para os diferentes perfis de usuários.
4. **Registrar o funcionamento inicial:** observar o tempo de resposta das funcionalidades antes de realizar os testes.
5. **Definir limites de execução:** utilizar quantidades pequenas e controladas de operações, sem provocar sobrecarga intencional.
6. **Preparar o monitoramento:** acompanhar mensagens de erro, utilização de recursos e comportamento do banco de dados.
7. **Registrar evidências:** documentar resultados, capturas de tela e informações relevantes.

> **Importante:** testes de carga intensa, estresse ou simulações reais de DoS e DDoS não devem ser realizados no servidor público ou na hospedagem compartilhada do projeto. Sua execução exige infraestrutura isolada, limites definidos e autorização expressa dos responsáveis pelo ambiente.

### 4.2. Tabela de testes propostos

| ID | Teste | Objetivo | Resultado esperado |
|---|---|---|---|
| **D-01** | Solicitações repetitivas de login | Verificar a existência de mecanismos para controlar tentativas excessivas de autenticação. | O sistema deverá aplicar medidas de proteção adequadas sem comprometer o acesso de usuários legítimos. |
| **D-02** | Utilização do chat | Avaliar o comportamento do envio e da consulta de mensagens durante uso normal controlado. | As mensagens deverão ser processadas sem travamentos ou falhas inesperadas. |
| **D-03** | Consultas de atividades | Verificar o desempenho ao consultar atividades cadastradas. | As informações deverão ser apresentadas corretamente, sem consumo desproporcional de recursos. |
| **D-04** | Acesso de diferentes usuários | Avaliar o funcionamento com algumas contas de teste acessando a plataforma. | O sistema deverá permanecer funcional durante o uso controlado. |
| **D-05** | Limitação de dados enviados | Verificar se campos de entrada possuem restrições apropriadas. | Entradas acima dos limites definidos deverão ser rejeitadas com segurança. |
| **D-06** | Consultas ao banco de dados | Identificar operações que apresentem lentidão ou consumo elevado de recursos. | Consultas deverão ser executadas de maneira eficiente. |
| **D-07** | Reservas de espaços | Verificar o comportamento diante de tentativas normais de reserva de um mesmo espaço. | O sistema deverá tratar conflitos sem travamentos ou inconsistências. |
| **D-08** | Falha controlada de dependência | Avaliar o tratamento de uma indisponibilidade simulada do banco de dados em ambiente isolado. | O sistema deverá apresentar uma resposta controlada, sem expor informações sensíveis. |
| **D-09** | Recuperação após falhas | Verificar se as funcionalidades voltam a operar após a restauração de uma dependência. | A aplicação deverá recuperar seu funcionamento normal. |
| **D-10** | Operações repetidas | Verificar o comportamento de botões de cadastro ou envio quando acionados novamente. | O sistema deverá evitar processamento duplicado indevido e preservar a integridade dos registros. |

---

### 4.3. Detalhamento dos principais testes

#### Teste D-01 — Proteção contra solicitações repetitivas de login

**Objetivo:**

Verificar se o sistema possui mecanismos adequados para lidar com tentativas repetitivas de autenticação e evitar consumo desnecessário de recursos.

**Procedimento:**

1. Acessar a página de login em ambiente de testes.
2. Utilizar uma conta fictícia cadastrada para a avaliação.
3. Realizar algumas tentativas manuais de autenticação com credenciais incorretas, respeitando os limites previamente definidos.
4. Observar as respostas apresentadas pelo sistema.
5. Verificar se existem mecanismos de limitação ou outras proteções.
6. Confirmar se uma conta legítima continua conseguindo acessar a plataforma normalmente.
7. Registrar os resultados encontrados.

**Resultado esperado:**

- O sistema deverá rejeitar credenciais inválidas.
- Mecanismos de proteção, quando implementados, deverão funcionar adequadamente.
- O processamento não deverá apresentar falhas inesperadas.
- As medidas de segurança não deverão bloquear indevidamente usuários legítimos.

**Evidências sugeridas:**

- Capturas da tela de autenticação.
- Registro das respostas apresentadas.
- Descrição do comportamento observado.

---

#### Teste D-02 — Disponibilidade do sistema de mensagens

**Objetivo:**

Avaliar a estabilidade da funcionalidade de mensagens durante a utilização controlada por usuários autenticados.

**Procedimento:**

1. Acessar o ÂNCORA utilizando duas contas de teste.
2. Abrir uma conversa entre os usuários.
3. Enviar algumas mensagens de exemplo.
4. Verificar se as mensagens aparecem corretamente para os participantes.
5. Alternar entre a conversa e outras funcionalidades da plataforma.
6. Observar possíveis atrasos, erros ou travamentos.
7. Registrar o comportamento encontrado.

**Resultado esperado:**

- As mensagens deverão ser enviadas e recebidas corretamente.
- A interface deverá permanecer funcional.
- O sistema não deverá apresentar travamentos inesperados.
- Outras funcionalidades deverão continuar disponíveis.

**Evidências sugeridas:**

- Capturas de tela da conversa.
- Registro do tempo de resposta observado.
- Descrição de possíveis erros apresentados.

---

#### Teste D-03 — Desempenho na consulta de atividades

**Objetivo:**

Verificar se a consulta de atividades acadêmicas ocorre de maneira adequada e não provoca consumo excessivo de recursos.

**Procedimento:**

1. Preparar uma turma fictícia com atividades cadastradas.
2. Acessar a plataforma utilizando uma conta de aluno.
3. Abrir a página de atividades.
4. Verificar o tempo necessário para apresentar as informações.
5. Navegar entre diferentes atividades.
6. Repetir a observação utilizando uma conta de professor.
7. Comparar os resultados e registrar possíveis diferenças.

**Resultado esperado:**

- As atividades deverão ser apresentadas corretamente.
- A navegação deverá ocorrer sem travamentos.
- O sistema deverá executar as consultas dentro de limites aceitáveis definidos para o ambiente.
- Não deverão ocorrer erros inesperados de conexão com o banco de dados.

**Evidências sugeridas:**

- Capturas da página de atividades.
- Tempos de resposta observados.
- Registros de eventuais mensagens de erro.

---

#### Teste D-04 — Acesso de diferentes usuários

**Objetivo:**

Avaliar se o ÂNCORA permanece funcional quando diferentes perfis utilizam a plataforma em um cenário controlado.

**Procedimento:**

1. Preparar contas de aluno, professor e administrador.
2. Acessar o sistema em navegadores ou dispositivos de teste.
3. Realizar operações normais e autorizadas, como visualizar atividades, consultar turmas e acessar o painel administrativo.
4. Verificar o comportamento das páginas.
5. Observar se existem atrasos ou erros durante a utilização.
6. Comparar o comportamento com o funcionamento inicial do sistema.
7. Registrar os resultados.

**Resultado esperado:**

- Os usuários deverão acessar suas funcionalidades normalmente.
- A navegação deverá permanecer estável.
- O sistema não deverá apresentar falhas inesperadas durante o cenário controlado.
- As operações deverão respeitar as permissões de cada perfil.

**Evidências sugeridas:**

- Capturas das diferentes contas.
- Registro dos tempos de resposta.
- Descrição do funcionamento das páginas.

---

#### Teste D-05 — Validação de limites de entrada

**Objetivo:**

Verificar se os formulários e campos de entrada possuem limites adequados para evitar processamento ou armazenamento excessivo.

**Procedimento:**

1. Identificar campos de entrada, como mensagens e descrições de atividades.
2. Verificar os limites de tamanho definidos para cada campo.
3. Utilizar dados fictícios para testar os limites permitidos.
4. Verificar o comportamento diante de uma entrada ligeiramente superior ao limite estabelecido.
5. Observar se o sistema apresenta mensagens de validação adequadas.
6. Confirmar se entradas inválidas não são armazenadas.
7. Registrar os resultados.

**Resultado esperado:**

- Os campos deverão respeitar os limites definidos.
- Informações inválidas deverão ser rejeitadas.
- O servidor deverá validar os dados recebidos.
- A aplicação não deverá apresentar travamentos ou erros inesperados.

**Evidências sugeridas:**

- Capturas das mensagens de validação.
- Registros dos limites avaliados.
- Resultado do armazenamento dos dados.

---

#### Teste D-06 — Recuperação após indisponibilidade controlada

**Objetivo:**

Avaliar como o ÂNCORA reage quando uma dependência essencial apresenta uma falha e verificar sua recuperação após o restabelecimento do serviço.

**Procedimento:**

1. Preparar uma instalação local isolada do sistema.
2. Realizar uma cópia de segurança dos dados de teste.
3. Registrar o funcionamento normal da aplicação.
4. Simular, de forma controlada, a indisponibilidade de uma dependência utilizando os recursos administrativos do ambiente local.
5. Observar como a aplicação apresenta o erro.
6. Restaurar o funcionamento normal da dependência.
7. Acessar novamente as funcionalidades afetadas.
8. Verificar se o sistema voltou a funcionar corretamente.
9. Registrar os resultados.

**Resultado esperado:**

- O sistema deverá tratar a indisponibilidade de maneira controlada.
- Mensagens de erro não deverão revelar informações sensíveis.
- Após a restauração da dependência, as funcionalidades deverão voltar a funcionar.
- A aplicação não deverá apresentar inconsistências decorrentes do teste.

**Evidências sugeridas:**

- Captura do comportamento durante a falha.
- Captura da aplicação após a recuperação.
- Registro dos erros encontrados.
- Descrição das etapas necessárias para restabelecer o serviço.

---

### 4.4. Indicadores de avaliação

Além de verificar se as funcionalidades permanecem disponíveis, é importante observar alguns indicadores durante os testes.

| Indicador | O que avaliar |
|---|---|
| **Tempo de resposta** | Tempo necessário para que uma página ou operação apresente seu resultado. |
| **Disponibilidade** | Capacidade de acessar as funcionalidades durante os cenários controlados. |
| **Taxa de erros** | Quantidade de operações que apresentam falhas em relação às operações realizadas. |
| **Consumo de processamento** | Utilização de CPU durante as operações testadas, quando houver ferramentas de monitoramento disponíveis. |
| **Consumo de memória** | Utilização de memória pelos componentes da aplicação. |
| **Estabilidade do banco de dados** | Ocorrência de atrasos, erros ou interrupções durante consultas. |
| **Capacidade de recuperação** | Comportamento do sistema após a restauração de um componente que apresentou falha. |
| **Eficiência das proteções** | Funcionamento dos mecanismos de limitação e validação existentes. |

Os resultados devem ser comparados com o funcionamento inicial do sistema, considerando as características e limitações do ambiente utilizado.

Não existe um único tempo de resposta que determine se toda aplicação está protegida contra DoS. Os critérios de aceitação devem ser definidos de acordo com os requisitos e os recursos disponíveis.

---

### 4.5. Modelo de registro dos resultados

Para documentar os testes realizados, poderá ser utilizada a seguinte estrutura:

| Campo | Informação |
|---|---|
| **Identificador** | Código do teste, como D-01 ou D-02. |
| **Funcionalidade** | Parte do ÂNCORA que foi avaliada. |
| **Data** | Data de realização do teste. |
| **Ambiente** | Instalação local ou ambiente de homologação. |
| **Responsável** | Integrante responsável pela execução. |
| **Procedimento** | Resumo das etapas realizadas. |
| **Resultado esperado** | Comportamento considerado adequado. |
| **Resultado obtido** | Comportamento realmente observado. |
| **Situação** | Aprovado, reprovado, parcialmente aprovado ou não executado. |
| **Evidências** | Capturas de tela, medições e registros de erros. |
| **Observações** | Informações adicionais ou propostas de melhoria. |

### 4.6. Classificação dos resultados

Os testes poderão ser classificados da seguinte forma:

- **Aprovado:** o comportamento observado corresponde aos critérios definidos.
- **Parcialmente aprovado:** a funcionalidade apresenta o comportamento esperado, mas foram identificadas limitações ou melhorias necessárias.
- **Reprovado:** o comportamento observado não corresponde aos critérios estabelecidos.
- **Não executado:** o teste ainda não foi realizado.

> **Observação:** a aprovação desses testes não garante proteção completa contra ataques DoS ou DDoS. Os procedimentos propostos avaliam aspectos específicos de disponibilidade, validação e recuperação em ambiente controlado.

---

## 5. Medidas de prevenção

Para reduzir os riscos de Denial of Service, são recomendadas medidas relacionadas à disponibilidade, ao controle de solicitações e à utilização eficiente dos recursos do sistema.

### 5.1. Limitação de requisições

- Implementar mecanismos de limitação de solicitações, quando necessário.
- Controlar tentativas excessivas de autenticação.
- Aplicar limites apropriados às operações que consomem mais recursos.
- Evitar que mecanismos de proteção bloqueiem indevidamente usuários legítimos.
- Monitorar comportamentos anormais de utilização.

### 5.2. Otimização do banco de dados

- Utilizar consultas SQL eficientes.
- Criar índices adequados para consultas frequentes.
- Evitar o carregamento desnecessário de grandes quantidades de registros.
- Utilizar paginação quando apropriado.
- Monitorar consultas que apresentem tempos de execução elevados.

### 5.3. Proteção das funcionalidades

- Validar as informações recebidas pelo servidor.
- Estabelecer limites para o tamanho das entradas.
- Evitar o processamento duplicado de operações.
- Implementar mecanismos apropriados de controle de tempo de execução.
- Tratar erros de maneira controlada.

### 5.4. Gerenciamento de recursos

- Monitorar a utilização de CPU, memória e armazenamento.
- Verificar a disponibilidade dos serviços essenciais.
- Planejar a capacidade necessária para o funcionamento da aplicação.
- Evitar operações que mantenham recursos ocupados desnecessariamente.
- Avaliar as limitações da infraestrutura de hospedagem.

### 5.5. Monitoramento e registros

- Registrar erros relevantes para o diagnóstico de problemas.
- Acompanhar falhas de conexão com o banco de dados.
- Identificar alterações inesperadas nos tempos de resposta.
- Monitorar situações de utilização excessiva de recursos.
- Utilizar os registros para auxiliar na investigação de incidentes.

### 5.6. Recuperação e continuidade

- Manter cópias de segurança atualizadas.
- Planejar procedimentos de recuperação após falhas.
- Testar a restauração de componentes essenciais em ambiente controlado.
- Definir procedimentos para investigar problemas de disponibilidade.
- Considerar mecanismos de proteção e continuidade compatíveis com a infraestrutura utilizada.

---

## 6. Considerações finais

A análise de **Denial of Service** no ÂNCORA demonstra a importância de garantir a disponibilidade das funcionalidades oferecidas pela plataforma.

Por se tratar de um sistema de gestão acadêmica, problemas de disponibilidade podem comprometer a comunicação entre usuários, o acesso às atividades, o gerenciamento de turmas e a realização de operações administrativas.

A aplicação da metodologia **STRIDE** permite identificar possíveis ameaças relacionadas à indisponibilidade do sistema e planejar medidas que contribuam para sua prevenção.

Os testes propostos representam uma etapa importante dessa análise, pois permitem avaliar o comportamento das principais funcionalidades, identificar limitações de desempenho e verificar a capacidade de recuperação diante de determinadas falhas.

Além disso, o registro dos resultados possibilita acompanhar a evolução da segurança e documentar as melhorias realizadas ao longo do desenvolvimento.

Dessa forma, o estudo de Denial of Service contribui para o planejamento de um sistema acadêmico mais estável, confiável e preparado para atender às necessidades de seus usuários.

---

## 7. Referências

- **Microsoft Learn.** Threat Modeling Tool — Threats. Disponível em: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats

- **OWASP.** Denial of Service Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html

- **OWASP.** Web Security Testing Guide. Disponível em: https://owasp.org/www-project-web-security-testing-guide/

- **OWASP.** Bot Management and Anti-Automation Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Bot_Management_and_Anti-Automation_Cheat_Sheet.html

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE**
