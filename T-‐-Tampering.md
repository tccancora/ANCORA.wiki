
# T — Tampering (Adulteração de Dados)

## 1. O que é Tampering?

O **Tampering**, ou **Adulteração de Dados**, é a segunda categoria da metodologia **STRIDE**, utilizada para identificar ameaças de segurança em sistemas computacionais.

Essa ameaça ocorre quando informações, arquivos, parâmetros ou registros são modificados de maneira não autorizada, comprometendo a integridade dos dados de um sistema.

A **integridade** é o princípio da segurança da informação que garante que os dados permaneçam corretos, completos e protegidos contra alterações indevidas.

Em aplicações web, o Tampering pode ocorrer quando um usuário manipula informações enviadas pelo navegador, modifica parâmetros de requisições ou explora falhas de validação e controle de acesso para alterar registros aos quais não deveria ter permissão.

---

## 2. Tampering no projeto ÂNCORA

O **ÂNCORA — Sistema de Gestão Acadêmica** é uma plataforma que permite o gerenciamento de informações acadêmicas e a comunicação entre diferentes usuários de uma instituição de ensino, incluindo administradores, professores, funcionários e alunos.

O sistema possui funcionalidades relacionadas ao gerenciamento de usuários, turmas, atividades, mensagens, notificações e reservas de espaços.

Nesse contexto, a adulteração de dados representa uma ameaça importante, pois a modificação não autorizada dessas informações pode comprometer a organização acadêmica e o funcionamento da plataforma.

Por exemplo, um aluno poderia tentar modificar os dados de uma atividade cadastrada por um professor, alterar informações de uma turma ou manipular identificadores enviados ao servidor para modificar registros pertencentes a outro usuário.

Da mesma forma, uma falha no controle de acesso poderia permitir que um usuário alterasse informações administrativas ou dados de outra instituição.

### 2.1. Possíveis ameaças identificadas

| Ameaça | Descrição |
|---|---|
| **Alteração indevida de atividades** | Um usuário tenta modificar o conteúdo ou as informações de uma atividade sem possuir autorização. |
| **Manipulação de turmas** | Um usuário tenta alterar informações de uma turma ou modificar sua associação com alunos e professores. |
| **Modificação de dados de usuários** | Um usuário tenta alterar informações pessoais ou permissões de outra conta. |
| **Manipulação de mensagens** | Tentativa de modificar o conteúdo ou os destinatários de mensagens de outros usuários. |
| **Alteração de reservas** | Tentativa de modificar uma reserva de espaço sem possuir a autorização necessária. |
| **Manipulação de parâmetros** | Alteração de identificadores ou outros valores enviados pelo navegador para tentar modificar registros não autorizados. |
| **Adulteração de dados institucionais** | Tentativa de modificar informações pertencentes a uma instituição sem possuir as permissões necessárias. |

> **Observação:** essas situações representam ameaças potenciais. A existência de uma ameaça não significa necessariamente que a vulnerabilidade correspondente esteja presente no ÂNCORA.

---

## 3. Possíveis impactos no sistema

Caso uma ameaça de Tampering seja explorada com sucesso, diferentes funcionalidades do ÂNCORA poderão ser comprometidas.

Entre as principais consequências estão:

- **Perda da integridade dos dados:** informações acadêmicas podem deixar de representar seus valores corretos.
- **Alteração indevida de atividades:** conteúdos, prazos ou informações cadastradas por professores podem ser modificados sem autorização.
- **Comprometimento das turmas:** associações entre alunos, professores e turmas podem ser alteradas indevidamente.
- **Modificação de informações pessoais:** dados de usuários podem ser modificados sem consentimento ou autorização.
- **Prejuízo à comunicação:** mensagens e informações compartilhadas entre os usuários podem ser comprometidas.
- **Problemas administrativos:** reservas e informações institucionais podem sofrer alterações indevidas.
- **Perda de confiabilidade:** os usuários podem deixar de confiar na precisão e na segurança das informações armazenadas pelo sistema.

---

## 4. Testes de segurança propostos

Para avaliar os riscos relacionados ao Tampering, podem ser realizados testes controlados nas funcionalidades responsáveis por cadastrar, consultar, atualizar e excluir informações no ÂNCORA.

| Teste | Procedimento | Resultado esperado |
|---|---|---|
| **Alteração de atividades** | Utilizar uma conta sem permissão para tentar modificar uma atividade pertencente a outro usuário. | O servidor deverá rejeitar a operação. |
| **Manipulação de identificadores** | Verificar se a alteração de identificadores enviados em uma requisição permite modificar registros de outros usuários. | A operação deverá ser autorizada somente quando o usuário possuir permissão sobre o registro. |
| **Modificação de turmas** | Tentar modificar informações de uma turma utilizando uma conta sem as permissões necessárias. | O sistema deverá impedir a alteração. |
| **Alteração de dados pessoais** | Verificar se um usuário consegue modificar informações protegidas de outra conta. | O servidor deverá permitir somente alterações autorizadas. |
| **Manipulação de mensagens** | Verificar se um usuário consegue modificar mensagens que não lhe pertencem. | A operação deverá ser bloqueada quando não houver autorização. |
| **Validação de entradas** | Enviar informações inválidas ou inesperadas aos campos de cadastro e edição. | O sistema deverá validar os dados e rejeitar entradas inadequadas. |
| **Integridade do banco de dados** | Verificar se operações inválidas podem gerar registros inconsistentes ou associações incorretas. | O banco de dados deverá preservar as regras de integridade definidas. |

### 4.1. Procedimentos para execução

Os testes deverão seguir as seguintes etapas:

1. **Preparação do ambiente:** utilizar uma instalação de testes do ÂNCORA e contas específicas para cada perfil de usuário.
2. **Identificação das funcionalidades:** localizar operações de cadastro, edição e exclusão de dados.
3. **Definição das permissões:** identificar quais perfis podem realizar cada operação.
4. **Execução dos testes:** verificar o comportamento do sistema diante de tentativas de alteração não autorizada.
5. **Registro dos resultados:** documentar os comportamentos observados e reunir evidências.
6. **Análise das vulnerabilidades:** identificar possíveis falhas de validação, autorização ou integridade.
7. **Validação das correções:** repetir os testes após a implementação das melhorias necessárias.

> **Importante:** os testes devem ser realizados em ambiente autorizado, preferencialmente com dados fictícios, para evitar alterações indevidas em informações reais.

---

## 5. Medidas de prevenção

Para reduzir os riscos de adulteração de dados, são recomendadas as seguintes medidas de segurança.

### 5.1. Validação de dados

- Validar as informações recebidas pelo servidor antes de processá-las.
- Verificar os tipos, formatos e limites dos valores enviados.
- Rejeitar entradas inválidas ou incompatíveis com as regras da aplicação.
- Não confiar exclusivamente nas validações realizadas pelo navegador.

### 5.2. Controle de acesso

- Verificar as permissões do usuário antes de permitir alterações.
- Garantir que cada usuário possa modificar somente os registros autorizados.
- Impedir que alunos alterem informações exclusivas de professores ou administradores.
- Verificar a associação entre usuários, turmas e instituições antes de executar operações.

### 5.3. Proteção do banco de dados

- Utilizar consultas SQL parametrizadas para reduzir riscos de injeção de SQL.
- Definir restrições de integridade e relacionamentos adequados entre as tabelas.
- Utilizar transações quando uma operação envolver múltiplas alterações que precisem ser consistentes.
- Conceder à aplicação somente as permissões de banco de dados necessárias para seu funcionamento.

### 5.4. Proteção das operações de atualização

- Verificar se o usuário autenticado possui autorização para editar ou excluir determinado registro.
- Não permitir que identificadores enviados pelo cliente sejam considerados prova suficiente de autorização.
- Impedir alterações não autorizadas em campos protegidos, como o perfil de acesso de um usuário.
- Validar os dados novamente no servidor antes de salvar as modificações.

### 5.5. Registro de alterações

- Registrar operações importantes de criação, atualização e exclusão.
- Armazenar informações relevantes, como usuário responsável, data, horário e tipo de operação.
- Proteger os registros de auditoria contra alterações não autorizadas.
- Utilizar os registros para auxiliar na investigação de incidentes e na identificação de alterações suspeitas.

### 5.6. Integridade e recuperação de dados

- Realizar cópias de segurança periódicas do banco de dados.
- Testar os procedimentos de restauração das cópias de segurança.
- Verificar a consistência dos registros após operações importantes.
- Planejar mecanismos de recuperação para situações em que informações sejam modificadas ou excluídas indevidamente.

---

## 6. Considerações finais

A análise de **Tampering** no ÂNCORA demonstra a importância de proteger a integridade das informações armazenadas e processadas pela plataforma.

Como o sistema gerencia dados acadêmicos e permite que diferentes perfis executem operações específicas, é fundamental garantir que as alterações sejam realizadas somente por usuários autorizados.

A aplicação da metodologia **STRIDE** permite identificar possíveis cenários de adulteração, planejar testes de segurança e estabelecer medidas preventivas relacionadas à validação de dados, ao controle de acesso e à proteção do banco de dados.

Dessa forma, o estudo de Tampering contribui para tornar o ÂNCORA mais confiável, preservando a integridade das informações e reduzindo os riscos de modificações não autorizadas.

---

## 7. Referências

- **Microsoft Learn.** Threat Modeling Tool — Threats. Disponível em: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats

- **OWASP.** Input Validation Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html

- **OWASP.** Authorization Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

- **OWASP.** SQL Injection Prevention Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE**
