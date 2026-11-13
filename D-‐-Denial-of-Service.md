
# Formulário de Testes de Segurança — STRIDE D (Denial of Service)

---

**Sistema:** ÂNCORA — Ambiente de Gestão, Controle e Organização de Recursos Acadêmicos

**Categoria STRIDE:** D — Denial of Service (Negação de Serviço)

**Objetivo geral dos testes:**

Verificar o comportamento das principais funcionalidades do ÂNCORA diante de situações que possam comprometer sua disponibilidade, avaliando a estabilidade, os tempos de resposta, o tratamento de erros, a utilização de recursos e a capacidade de recuperação.

Os testes têm como finalidade identificar possíveis limitações de disponibilidade e avaliar os mecanismos de proteção do sistema.

> **Importante:** os procedimentos deverão ser realizados em ambiente local ou de homologação, utilizando dados fictícios. Não serão realizados ataques reais de negação de serviço, testes de sobrecarga intensa ou solicitações em massa contra a hospedagem pública.

## Funcionalidades Testadas

- Autenticação e login
- Sistema de mensagens
- Consulta de atividades acadêmicas
- Acesso de diferentes usuários
- Validação de limites de entrada
- Consultas ao banco de dados
- Reservas de espaços
- Tratamento de falhas de dependências
- Recuperação após indisponibilidade
- Controle de operações repetidas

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
| **Objetivo do Teste** | Verificar se o sistema trata adequadamente tentativas repetitivas de autenticação e se possui mecanismos para limitar solicitações excessivas. |
| **Explicação da Tela** | Tela responsável pela autenticação dos usuários cadastrados no ÂNCORA. |
| **Pré-condições** | O sistema deve estar disponível em ambiente de testes. Deve existir uma conta fictícia cadastrada e ativa. |
| **Dados de Entrada** | E-mail institucional de teste; senha incorreta; senha válida; quantidade limitada de tentativas manuais previamente definida. |
| **Passos para Execução** | 1. Acessar a página de login.<br>2. Informar o e-mail de uma conta de teste.<br>3. Inserir uma senha incorreta.<br>4. Realizar algumas tentativas manuais, respeitando o limite estabelecido para o teste.<br>5. Observar as respostas apresentadas pelo sistema.<br>6. Verificar se existe algum mecanismo de limitação de tentativas.<br>7. Após o procedimento, verificar se o acesso legítimo continua funcionando.<br>8. Registrar o comportamento observado. |
| **Resultado Esperado** | O sistema deve rejeitar credenciais inválidas, controlar tentativas excessivas quando houver mecanismos de limitação e permanecer disponível para usuários legítimos. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Inserir capturas das mensagens apresentadas e registrar o comportamento do login. |
| **Observações** | O teste deve utilizar poucas tentativas controladas, sem automação de solicitações em massa. |

---

# CT-014 — Verificar Disponibilidade do Sistema de Mensagens

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-014 |
| **Nome do Teste** | Verificar Disponibilidade do Sistema de Mensagens |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Mensagens / Chat |
| **Tipo de Teste** | Funcional / Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema de mensagens funciona corretamente durante a utilização controlada e se permanece estável durante operações normais de envio e consulta. |
| **Explicação da Tela** | Tela responsável pela comunicação entre os usuários do ÂNCORA, permitindo enviar e visualizar mensagens. |
| **Pré-condições** | Devem existir pelo menos dois usuários cadastrados com permissão para utilizar o sistema de mensagens. |
| **Dados de Entrada** | Duas contas fictícias; mensagens de texto de exemplo; dois navegadores ou dispositivos de teste. |
| **Passos para Execução** | 1. Realizar login com o primeiro usuário.<br>2. Realizar login com o segundo usuário em outro navegador ou dispositivo.<br>3. Abrir uma conversa entre os usuários.<br>4. Enviar algumas mensagens de exemplo.<br>5. Verificar se as mensagens são exibidas corretamente.<br>6. Alternar entre o chat e outras funcionalidades do sistema.<br>7. Observar possíveis atrasos, erros ou travamentos.<br>8. Registrar os resultados. |
| **Resultado Esperado** | O sistema deve permitir o envio e a visualização das mensagens sem travamentos inesperados. As demais funcionalidades devem continuar disponíveis durante a utilização controlada. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da conversa nos dois usuários e registros de eventuais erros ou atrasos. |
| **Observações** | O teste avalia a estabilidade durante o uso normal, não a resistência a um ataque de sobrecarga. |

---

# CT-015 — Verificar Desempenho na Consulta de Atividades

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-015 |
| **Nome do Teste** | Verificar Desempenho na Consulta de Atividades |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Atividades Acadêmicas |
| **Tipo de Teste** | Funcional / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se a consulta de atividades acadêmicas ocorre de maneira adequada, sem apresentar lentidão excessiva ou falhas que comprometam a disponibilidade da funcionalidade. |
| **Explicação da Tela** | Tela utilizada por professores e alunos para consultar informações relacionadas às atividades acadêmicas. |
| **Pré-condições** | Deve existir uma turma fictícia cadastrada, com alunos, professores e atividades disponíveis para consulta. |
| **Dados de Entrada** | Conta de professor; conta de aluno; turma de teste; atividades previamente cadastradas. |
| **Passos para Execução** | 1. Realizar login como aluno.<br>2. Acessar a página de atividades.<br>3. Verificar se as atividades são carregadas corretamente.<br>4. Registrar o tempo de resposta observado.<br>5. Navegar entre diferentes atividades.<br>6. Repetir o procedimento utilizando uma conta de professor.<br>7. Comparar os tempos de carregamento.<br>8. Registrar possíveis falhas ou atrasos. |
| **Resultado Esperado** | As atividades devem ser apresentadas corretamente, sem travamentos inesperados ou erros de conexão. Os tempos de resposta devem permanecer dentro dos limites definidos para o ambiente de testes. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da página de atividades e registros dos tempos de carregamento. |
| **Observações** | Os tempos de resposta deverão ser medidos e comparados com critérios definidos antes da execução. |

---

# CT-016 — Verificar Acesso de Diferentes Usuários

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-016 |
| **Nome do Teste** | Verificar Acesso de Diferentes Usuários |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Dashboard / Funcionalidades Gerais |
| **Tipo de Teste** | Funcional / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se diferentes usuários conseguem utilizar as funcionalidades do ÂNCORA durante um cenário controlado de acesso simultâneo. |
| **Explicação da Tela** | Painéis principais e funcionalidades disponibilizadas conforme o perfil do usuário autenticado. |
| **Pré-condições** | Devem existir contas fictícias de administrador, professor e aluno. O ambiente de testes deve permitir o acesso por diferentes sessões. |
| **Dados de Entrada** | Conta de administrador; conta de professor; conta de aluno; navegadores ou dispositivos de teste. |
| **Passos para Execução** | 1. Realizar login como administrador em um navegador.<br>2. Realizar login como professor em outra sessão.<br>3. Realizar login como aluno em uma terceira sessão.<br>4. Acessar os painéis correspondentes aos perfis.<br>5. Realizar operações normais, como consultar turmas e visualizar atividades.<br>6. Observar o tempo de carregamento das páginas.<br>7. Verificar se alguma funcionalidade apresenta erros ou travamentos.<br>8. Registrar os resultados. |
| **Resultado Esperado** | Todos os usuários devem conseguir utilizar suas funcionalidades autorizadas. O sistema deve permanecer estável durante o cenário controlado. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas das sessões de teste e registros dos tempos de resposta observados. |
| **Observações** | O objetivo é verificar a utilização simultânea em pequena escala, e não simular um ataque DDoS. |

---

# CT-017 — Verificar Validação dos Limites de Entrada

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-017 |
| **Nome do Teste** | Verificar Validação dos Limites de Entrada |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Mensagens / Cadastro de Atividades |
| **Tipo de Teste** | Segurança / Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se os campos do sistema possuem limites adequados para impedir o processamento ou armazenamento indevido de entradas excessivamente grandes. |
| **Explicação da Tela** | Formulários que recebem informações fornecidas pelos usuários, como mensagens e descrições de atividades. |
| **Pré-condições** | O usuário deve estar autenticado e possuir permissão para utilizar os formulários selecionados. Os limites esperados dos campos devem ser identificados antes do teste. |
| **Dados de Entrada** | Texto fictício dentro do limite permitido; texto ligeiramente superior ao limite definido; campos de mensagens e atividades. |
| **Passos para Execução** | 1. Realizar login com uma conta autorizada.<br>2. Acessar um formulário de criação de atividade ou envio de mensagem.<br>3. Inserir um texto dentro do limite permitido.<br>4. Verificar se o sistema aceita o conteúdo.<br>5. Inserir um texto ligeiramente superior ao limite definido.<br>6. Tentar concluir a operação.<br>7. Verificar as mensagens de validação apresentadas.<br>8. Confirmar se a entrada inválida foi rejeitada pelo servidor.<br>9. Registrar os resultados. |
| **Resultado Esperado** | O sistema deve aceitar entradas válidas e rejeitar informações que ultrapassem os limites definidos, sem apresentar travamentos ou erros inesperados. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas dos formulários e das mensagens de validação. |
| **Observações** | Os limites devem ser obtidos das regras existentes ou definidos previamente. Não devem ser utilizados arquivos ou entradas de tamanho extremo. |

---

# CT-018 — Verificar Desempenho das Consultas ao Banco de Dados

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-018 |
| **Nome do Teste** | Verificar Desempenho das Consultas ao Banco de Dados |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Turmas / Atividades / Gerenciamento de Usuários |
| **Tipo de Teste** | Desempenho / Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-018 |
| **Objetivo do Teste** | Verificar se operações que consultam o banco de dados são executadas de maneira eficiente e não apresentam falhas que comprometam a disponibilidade do sistema. |
| **Explicação da Tela** | Funcionalidades que dependem de consultas ao banco de dados para apresentar registros acadêmicos e administrativos. |
| **Pré-condições** | O banco de dados de testes deve estar disponível e possuir registros fictícios de usuários, turmas e atividades. |
| **Dados de Entrada** | Contas de teste; turmas cadastradas; atividades fictícias; registros de usuários. |
| **Passos para Execução** | 1. Realizar login em uma conta autorizada.<br>2. Acessar a página de turmas.<br>3. Verificar o carregamento dos registros.<br>4. Acessar a página de atividades.<br>5. Verificar o carregamento das informações.<br>6. Repetir a observação no gerenciamento de usuários com uma conta administrativa.<br>7. Registrar os tempos de resposta.<br>8. Consultar os registros de erros e indicadores de desempenho disponíveis no ambiente.<br>9. Identificar possíveis operações que apresentem lentidão. |
| **Resultado Esperado** | As consultas devem ser concluídas sem erros inesperados, respeitando os critérios de desempenho definidos para o ambiente de testes. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas das páginas consultadas, registros de tempo de resposta e eventuais logs de erro. |
| **Observações** | A análise de CPU, memória e consultas SQL dependerá das ferramentas de monitoramento disponíveis no ambiente. |

---

# CT-019 — Verificar Estabilidade das Reservas de Espaços

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-019 |
| **Nome do Teste** | Verificar Estabilidade das Reservas de Espaços |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Reservas de Espaços |
| **Tipo de Teste** | Funcional / Segurança / Disponibilidade |
| **Prioridade** | Média |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema trata adequadamente solicitações de reserva e possíveis conflitos de horário, sem apresentar travamentos ou inconsistências. |
| **Explicação da Tela** | Funcionalidade responsável pelo gerenciamento de reservas de espaços institucionais. |
| **Pré-condições** | Deve existir pelo menos um espaço fictício cadastrado e usuários autorizados a realizar reservas. |
| **Dados de Entrada** | Laboratório de Informática; data futura de teste; horário disponível; duas contas autorizadas. |
| **Passos para Execução** | 1. Realizar login com o primeiro usuário.<br>2. Acessar a página de reservas.<br>3. Selecionar um espaço disponível.<br>4. Registrar uma reserva para uma data e horário determinados.<br>5. Realizar login com outro usuário autorizado.<br>6. Tentar reservar o mesmo espaço no mesmo horário.<br>7. Verificar a resposta apresentada.<br>8. Consultar a listagem de reservas.<br>9. Registrar possíveis erros ou inconsistências. |
| **Resultado Esperado** | O sistema deve tratar os conflitos de reserva conforme as regras definidas, sem apresentar travamentos ou comprometer a integridade dos registros. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas do calendário ou listagem de reservas e das mensagens apresentadas. |
| **Observações** | O teste avalia o tratamento de conflitos e a estabilidade da funcionalidade, contribuindo indiretamente para a análise de disponibilidade. |

---

# CT-020 — Verificar Tratamento de Falha do Banco de Dados

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-020 |
| **Nome do Teste** | Verificar Tratamento de Falha do Banco de Dados |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Banco de Dados / Funcionalidades Gerais |
| **Tipo de Teste** | Segurança / Disponibilidade |
| **Prioridade** | Crítica |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar como o ÂNCORA se comporta quando o banco de dados apresenta uma indisponibilidade controlada em ambiente isolado. |
| **Explicação da Tela** | Funcionalidades que dependem da conexão com o banco de dados para recuperar e armazenar informações. |
| **Pré-condições** | O sistema deve estar instalado em ambiente local isolado. Deve existir uma cópia de segurança dos dados de teste e possibilidade de restaurar o funcionamento do banco de dados. |
| **Dados de Entrada** | Instalação local do ÂNCORA; banco de dados fictício; conta de teste; procedimento autorizado de simulação de indisponibilidade. |
| **Passos para Execução** | 1. Verificar se o sistema funciona normalmente.<br>2. Realizar uma cópia de segurança dos dados de teste.<br>3. Registrar o comportamento inicial da aplicação.<br>4. Simular uma indisponibilidade do banco de dados utilizando os recursos administrativos do ambiente local.<br>5. Acessar uma página que dependa do banco de dados.<br>6. Observar o comportamento e a mensagem apresentada.<br>7. Registrar eventuais erros encontrados.<br>8. Restaurar o funcionamento do banco de dados. |
| **Resultado Esperado** | O sistema deve tratar a falha de maneira controlada, sem apresentar informações sensíveis aos usuários ou provocar alterações indevidas nos dados. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas do comportamento da aplicação durante a falha e registros técnicos disponíveis. |
| **Observações** | Este teste deve ser realizado exclusivamente em ambiente local ou isolado. Não interromper o banco de dados da hospedagem pública. |

---

# CT-021 — Verificar Recuperação após Indisponibilidade

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-021 |
| **Nome do Teste** | Verificar Recuperação após Indisponibilidade |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Banco de Dados / Dashboard / Atividades |
| **Tipo de Teste** | Segurança / Recuperação / Disponibilidade |
| **Prioridade** | Crítica |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema recupera seu funcionamento normal após a restauração de um componente que apresentou uma indisponibilidade controlada. |
| **Explicação da Tela** | Páginas e funcionalidades que dependem dos serviços essenciais do ÂNCORA. |
| **Pré-condições** | Deve existir um ambiente local isolado no qual uma dependência tenha sido temporariamente desativada durante um teste autorizado. |
| **Dados de Entrada** | Instalação local do sistema; banco de dados de teste; conta de usuário; dependência previamente restaurada. |
| **Passos para Execução** | 1. Concluir a simulação de falha do teste CT-020.<br>2. Restaurar o funcionamento normal do banco de dados.<br>3. Verificar se a conexão foi restabelecida.<br>4. Acessar a página de login.<br>5. Realizar login com uma conta de teste.<br>6. Acessar o dashboard.<br>7. Consultar turmas e atividades previamente cadastradas.<br>8. Verificar se os dados continuam disponíveis e consistentes.<br>9. Registrar o comportamento observado. |
| **Resultado Esperado** | O sistema deve voltar a apresentar suas funcionalidades corretamente após a restauração da dependência, sem inconsistências nos registros de teste. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da aplicação após a recuperação e registros de possíveis erros. |
| **Observações** | O resultado deve ser comparado com o funcionamento inicial registrado antes da simulação de falha. |

---

# CT-022 — Verificar Tratamento de Operações Repetidas

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-022 |
| **Nome do Teste** | Verificar Tratamento de Operações Repetidas |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Cadastro de Atividades / Mensagens / Reservas |
| **Tipo de Teste** | Funcional / Segurança / Disponibilidade |
| **Prioridade** | Média |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se operações repetidas acidentalmente são tratadas de maneira adequada, evitando processamento desnecessário e duplicação indevida de registros. |
| **Explicação da Tela** | Formulários e funcionalidades responsáveis pelo envio ou armazenamento de informações no sistema. |
| **Pré-condições** | Deve existir uma conta autorizada a utilizar a funcionalidade selecionada. O teste deve ser realizado com dados fictícios. |
| **Dados de Entrada** | Atividade fictícia; formulário de cadastro; conta de professor; dados de teste. |
| **Passos para Execução** | 1. Realizar login como professor.<br>2. Acessar a página de criação de atividades.<br>3. Preencher os campos com informações fictícias.<br>4. Acionar o botão de cadastro e observar o processamento.<br>5. Verificar o comportamento caso ocorra uma segunda tentativa de envio do mesmo formulário.<br>6. Consultar a listagem de atividades.<br>7. Verificar se foram criados registros duplicados indevidamente.<br>8. Observar a resposta e a estabilidade da interface.<br>9. Registrar os resultados. |
| **Resultado Esperado** | O sistema deve tratar adequadamente o reenvio de formulários, conforme as regras da funcionalidade, evitando duplicações involuntárias e processamento desnecessário. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas do formulário, da mensagem de confirmação e da listagem de atividades. |
| **Observações** | O teste deve utilizar poucas operações manuais e não deve gerar solicitações automatizadas em grande quantidade. |

---

# Resumo dos Testes — Denial of Service

| Código | Funcionalidade | Tipo | Prioridade | Status |
|---|---|---|---|---|
| **CT-013** | Solicitações Repetitivas de Login | Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-014** | Disponibilidade do Sistema de Mensagens | Funcional / Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-015** | Desempenho na Consulta de Atividades | Funcional / Desempenho / Disponibilidade | Alta | **Não executado** |
| **CT-016** | Acesso de Diferentes Usuários | Funcional / Desempenho / Disponibilidade | Alta | **Não executado** |
| **CT-017** | Validação dos Limites de Entrada | Segurança / Funcional | Alta | **Não executado** |
| **CT-018** | Desempenho das Consultas ao Banco de Dados | Desempenho / Segurança / Disponibilidade | Alta | **Não executado** |
| **CT-019** | Estabilidade das Reservas de Espaços | Funcional / Segurança / Disponibilidade | Média | **Não executado** |
| **CT-020** | Tratamento de Falha do Banco de Dados | Segurança / Disponibilidade | Crítica | **Não executado** |
| **CT-021** | Recuperação após Indisponibilidade | Segurança / Recuperação / Disponibilidade | Crítica | **Não executado** |
| **CT-022** | Tratamento de Operações Repetidas | Funcional / Segurança / Disponibilidade | Média | **Não executado** |

---

# Resultado Geral dos Testes

- **Total de casos de teste:** 10
- **Testes aprovados:** 0
- **Testes reprovados:** 0
- **Testes parcialmente aprovados:** 0
- **Testes não executados:** 10
- **Percentual de execução:** 0%
- **Percentual de aprovação:** Não aplicável até a execução dos testes.

---

# Considerações Finais

Os testes relacionados à categoria **Denial of Service** da metodologia STRIDE têm como objetivo avaliar aspectos da disponibilidade e da estabilidade das principais funcionalidades do ÂNCORA.

Os procedimentos propostos abrangem o sistema de autenticação, as mensagens, as atividades acadêmicas, as consultas ao banco de dados, as reservas de espaços e a recuperação após falhas.

Cada teste deverá ser executado em ambiente autorizado, registrando os resultados reais obtidos e as evidências correspondentes.

Para cada caso de teste, deverão ser anexadas capturas de tela ou registros técnicos que demonstrem o comportamento apresentado pelo sistema.

Os resultados poderão ser classificados como:

- **Aprovado:** o comportamento observado corresponde aos critérios definidos.
- **Parcialmente aprovado:** a funcionalidade apresenta o comportamento esperado, mas existem limitações ou melhorias necessárias.
- **Reprovado:** o comportamento observado não corresponde aos critérios estabelecidos.
- **Não executado:** o teste ainda não foi realizado.

Nos casos em que forem identificados problemas, as informações deverão ser registradas para análise e possíveis correções.

É importante destacar que os testes propostos não representam uma simulação completa de ataques DoS ou DDoS e não garantem proteção contra essas ameaças.

Entretanto, sua realização contribui para identificar possíveis limitações, avaliar mecanismos de proteção e planejar melhorias relacionadas à disponibilidade da plataforma.

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE — Denial of Service**
