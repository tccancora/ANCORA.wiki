
# R — Repudiation (Repúdio de Ações)

## 1. O que é Repudiation?

O **Repudiation**, ou **Repúdio de Ações**, é a terceira categoria da metodologia **STRIDE**, desenvolvida pela Microsoft para identificar possíveis ameaças de segurança em sistemas computacionais.

Essa ameaça ocorre quando um usuário realiza determinada operação e posteriormente nega sua participação, especialmente quando o sistema não possui mecanismos suficientes para registrar e comprovar o ocorrido.

O principal conceito de segurança relacionado ao Repudiation é o **não repúdio**, que busca fornecer evidências confiáveis sobre a realização de determinadas ações.

Em aplicações web, essa ameaça pode ocorrer quando não existem registros adequados das operações realizadas, quando os logs podem ser modificados indevidamente ou quando não é possível relacionar uma ação ao usuário responsável.

A ausência desses mecanismos dificulta a identificação de incidentes, a investigação de alterações suspeitas e a responsabilização pelas operações realizadas na plataforma.

---

## 2. Repudiation no projeto ÂNCORA

O **ÂNCORA — Sistema de Gestão Acadêmica** é uma plataforma destinada ao gerenciamento de informações acadêmicas e à comunicação entre administradores, professores, funcionários e alunos.

O sistema possui funcionalidades que permitem realizar diferentes operações, como:

- **Administradores:** cadastro, edição e gerenciamento de usuários e informações institucionais.
- **Professores:** criação e gerenciamento de atividades, organização de turmas e comunicação com alunos.
- **Funcionários:** utilização de funcionalidades operacionais de acordo com suas permissões.
- **Alunos:** visualização de atividades, participação em turmas e comunicação com outros usuários.

Nesse contexto, o Repudiation representa uma ameaça importante, pois determinadas ações podem impactar diretamente a organização acadêmica e o funcionamento da instituição.

Por exemplo, um professor poderia excluir uma atividade e posteriormente negar que realizou essa operação.

Da mesma forma, um administrador poderia modificar informações de um usuário, enquanto um funcionário poderia cancelar uma reserva de espaço e negar sua participação.

Caso o sistema não possua registros confiáveis dessas operações, poderá ser difícil identificar o responsável e esclarecer o ocorrido.

### 2.1. Possíveis ameaças identificadas

| Ameaça | Descrição |
|---|---|
| **Negação de exclusão de atividades** | Um professor exclui uma atividade e posteriormente nega ter realizado a operação. |
| **Negação de alterações administrativas** | Um administrador modifica informações de usuários e nega sua responsabilidade. |
| **Negação de cancelamento de reservas** | Um usuário cancela uma reserva de espaço e posteriormente afirma não ter realizado a ação. |
| **Ausência de registros de operações** | O sistema não armazena informações suficientes para identificar quem realizou determinada alteração. |
| **Manipulação de registros de auditoria** | Um usuário tenta modificar ou excluir registros que poderiam comprovar determinada operação. |
| **Falta de identificação do responsável** | Uma operação é registrada sem informações suficientes para associá-la ao usuário autenticado. |
| **Inconsistência nos horários** | Registros apresentam horários incorretos, dificultando a reconstrução de acontecimentos. |

> **Observação:** as situações apresentadas representam ameaças potenciais e não significam necessariamente que essas vulnerabilidades estejam presentes no ÂNCORA.

---

## 3. Possíveis impactos no sistema

Caso uma ameaça de Repudiation seja explorada, diferentes funcionalidades do ÂNCORA poderão ser afetadas.

Entre as principais consequências estão:

- **Dificuldade de responsabilização:** impossibilidade de identificar com segurança quem realizou determinada operação.
- **Conflitos entre usuários:** divergências sobre alterações realizadas em atividades, mensagens ou informações institucionais.
- **Comprometimento administrativo:** dificuldade para investigar modificações realizadas em contas e permissões.
- **Ausência de rastreabilidade:** impossibilidade de reconstruir a sequência de operações relacionadas a determinado incidente.
- **Prejuízo à confiabilidade:** diminuição da confiança nas informações e nos registros apresentados pelo sistema.
- **Dificuldade na investigação de incidentes:** falta de evidências suficientes para identificar a origem de determinadas alterações.

---

## 4. Testes de segurança propostos

Para avaliar possíveis riscos relacionados ao Repudiation, podem ser realizados testes controlados nos mecanismos de registro e rastreamento das operações do ÂNCORA.

| Teste | Procedimento | Resultado esperado |
|---|---|---|
| **Registro de criação de atividades** | Criar uma atividade utilizando uma conta de professor e verificar os registros disponíveis. | O sistema deverá registrar informações suficientes para identificar a operação e seu responsável. |
| **Registro de exclusão** | Excluir um registro de teste e verificar se existem evidências da operação. | A exclusão deverá ser registrada quando estiver incluída nas operações auditadas. |
| **Identificação do usuário** | Realizar operações utilizando diferentes contas de teste. | Cada registro deverá identificar corretamente a conta responsável. |
| **Registro de horários** | Realizar operações em momentos diferentes e conferir os horários registrados. | Os registros deverão apresentar informações temporais consistentes. |
| **Proteção dos logs** | Verificar se um usuário comum consegue alterar ou excluir registros de auditoria. | O acesso de modificação deverá ser impedido. |
| **Alterações administrativas** | Modificar informações de um usuário utilizando uma conta administrativa de teste. | A operação deverá gerar um registro de auditoria apropriado. |
| **Registro de reservas** | Criar e cancelar uma reserva de teste. | O sistema deverá permitir rastrear as operações consideradas relevantes. |

### 4.1. Procedimentos para execução

Os testes deverão seguir as seguintes etapas:

1. **Preparação do ambiente:** utilizar uma instalação de testes do ÂNCORA com contas específicas para cada perfil.
2. **Identificação das operações:** selecionar funcionalidades que realizem alterações importantes nos dados.
3. **Execução das ações:** realizar operações de criação, edição e exclusão utilizando contas autorizadas.
4. **Verificação dos registros:** analisar as informações armazenadas sobre cada operação.
5. **Análise da rastreabilidade:** verificar se os registros permitem identificar o responsável e o momento da ação.
6. **Avaliação da proteção:** verificar se usuários sem autorização conseguem modificar registros de auditoria.
7. **Documentação dos resultados:** registrar os comportamentos observados e as possíveis falhas identificadas.

> **Importante:** os testes devem ser realizados em ambiente autorizado e utilizando informações fictícias, evitando comprometer dados reais da instituição.

---

## 5. Medidas de prevenção

Para reduzir os riscos relacionados ao Repudiation, são recomendadas medidas que contribuam para o registro e a rastreabilidade das operações realizadas no sistema.

### 5.1. Implementação de logs de auditoria

- Registrar operações relevantes realizadas pelos usuários.
- Armazenar informações sobre criação, edição e exclusão de registros importantes.
- Identificar o usuário responsável por cada operação.
- Registrar a data e o horário dos acontecimentos.
- Diferenciar operações bem-sucedidas de tentativas rejeitadas quando necessário.

### 5.2. Identificação das operações

- Associar cada registro de auditoria ao usuário autenticado.
- Registrar o tipo de operação realizada.
- Identificar o recurso ou registro afetado.
- Armazenar informações suficientes para auxiliar na investigação de incidentes.
- Evitar o registro desnecessário de informações pessoais ou sensíveis.

### 5.3. Proteção dos registros

- Restringir o acesso aos logs de auditoria.
- Impedir que usuários comuns possam modificar ou excluir registros.
- Armazenar os registros de maneira protegida.
- Implementar mecanismos para detectar alterações não autorizadas.
- Estabelecer políticas adequadas de armazenamento e retenção dos registros.

### 5.4. Controle de acesso

- Garantir que somente usuários autorizados executem operações administrativas.
- Validar permissões no servidor antes de permitir alterações.
- Associar cada operação à sessão autenticada correspondente.
- Impedir que usuários alterem a identificação do responsável por determinada ação.

### 5.5. Consistência dos registros

- Utilizar uma referência de horário confiável para registrar os acontecimentos.
- Padronizar o formato das informações armazenadas.
- Manter a sequência temporal das operações.
- Garantir que os registros sejam suficientemente detalhados para auxiliar nas investigações.

### 5.6. Monitoramento e investigação

- Avaliar registros relacionados a operações importantes.
- Identificar comportamentos suspeitos ou alterações inesperadas.
- Utilizar os registros para auxiliar na análise de incidentes.
- Documentar as ocorrências e as medidas adotadas para sua resolução.

> **Observação:** registros de auditoria contribuem para a rastreabilidade, mas não garantem, isoladamente, o não repúdio absoluto. A confiabilidade das evidências também depende da segurança da autenticação, da proteção dos logs e da integridade das informações registradas.

---

## 6. Considerações finais

A análise de **Repudiation** no ÂNCORA demonstra a importância de manter registros confiáveis sobre as operações realizadas pelos usuários.

Considerando que a plataforma permite a criação, edição e exclusão de informações acadêmicas, é importante que determinadas ações possam ser rastreadas e associadas aos responsáveis.

A aplicação da metodologia **STRIDE** auxilia na identificação de situações em que a ausência de registros ou mecanismos de auditoria pode comprometer a confiabilidade do sistema.

Dessa forma, o estudo de Repudiation contribui para o planejamento de mecanismos de auditoria, monitoramento e rastreabilidade, fortalecendo a segurança e a transparência das operações realizadas no ÂNCORA.

---

## 7. Referências

- **Microsoft Learn.** Threat Modeling Tool — Threats. Disponível em: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats

- **OWASP.** Logging Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html

- **OWASP.** Authentication Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE**
