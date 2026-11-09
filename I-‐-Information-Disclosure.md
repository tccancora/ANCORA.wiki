
# I — Information Disclosure (Divulgação de Informações)

## 1. O que é Information Disclosure?

O **Information Disclosure**, ou **Divulgação de Informações**, é a quarta categoria da metodologia **STRIDE**, desenvolvida pela Microsoft para identificar ameaças de segurança em sistemas computacionais.

Essa ameaça ocorre quando informações que deveriam permanecer protegidas são acessadas, visualizadas ou divulgadas para pessoas que não possuem autorização.

O principal princípio de segurança relacionado ao Information Disclosure é a **confidencialidade**, que busca garantir que informações sejam acessadas exclusivamente por usuários ou sistemas autorizados.

Em aplicações web, essa ameaça pode ocorrer por falhas no controle de acesso, exposição de informações sensíveis em mensagens de erro, armazenamento inadequado de dados ou problemas na proteção das comunicações.

A divulgação indevida de informações pode comprometer a privacidade dos usuários e a segurança das instituições que utilizam o sistema.

---

## 2. Information Disclosure no projeto ÂNCORA

O **ÂNCORA — Sistema de Gestão Acadêmica** é uma plataforma destinada à organização e ao gerenciamento de informações acadêmicas, permitindo a interação entre administradores, professores, funcionários e alunos.

Durante sua utilização, o sistema armazena e processa diferentes categorias de informações, incluindo:

- **Dados cadastrais:** nomes, e-mails institucionais e outras informações utilizadas no cadastro dos usuários.
- **Informações acadêmicas:** turmas, atividades e associações entre alunos e professores.
- **Mensagens:** conteúdos compartilhados por meio da comunicação interna da plataforma.
- **Dados administrativos:** informações relacionadas ao gerenciamento de usuários e instituições.
- **Reservas de espaços:** registros relacionados à utilização dos ambientes institucionais.
- **Dados de autenticação:** informações necessárias para controlar o acesso às contas.

Nesse contexto, o Information Disclosure representa uma ameaça importante, pois o acesso indevido a essas informações pode comprometer a privacidade de alunos, professores, funcionários e administradores.

Por exemplo, um aluno poderia tentar acessar mensagens privadas trocadas entre outros usuários.

Da mesma forma, um professor de determinada instituição poderia tentar visualizar informações acadêmicas pertencentes a outra instituição cadastrada na plataforma.

Caso os mecanismos de segurança não realizem corretamente a verificação das permissões, informações restritas poderão ser expostas a pessoas não autorizadas.

### 2.1. Possíveis ameaças identificadas

| Ameaça | Descrição |
|---|---|
| **Acesso indevido a mensagens** | Um usuário tenta visualizar mensagens privadas pertencentes a outras pessoas. |
| **Exposição de dados pessoais** | Informações cadastrais são disponibilizadas para usuários sem autorização. |
| **Acesso entre instituições** | Um usuário tenta consultar informações pertencentes a outra instituição. |
| **Exposição de informações acadêmicas** | Dados de turmas e atividades restritas podem ser visualizados por usuários não autorizados. |
| **Divulgação de informações administrativas** | Usuários comuns tentam acessar informações destinadas exclusivamente à administração. |
| **Mensagens de erro detalhadas** | O sistema apresenta informações internas, como consultas SQL, caminhos de arquivos ou detalhes da configuração do servidor. |
| **Exposição de arquivos internos** | Arquivos de configuração, cópias de segurança ou documentos restritos tornam-se acessíveis indevidamente. |
| **Comunicação desprotegida** | Informações sensíveis podem ser expostas durante sua transmissão caso a comunicação não seja adequadamente protegida. |

> **Observação:** essas situações representam ameaças potenciais e não significam necessariamente que essas vulnerabilidades estejam presentes no ÂNCORA.

---

## 3. Possíveis impactos no sistema

Caso uma ameaça de Information Disclosure seja explorada com sucesso, diferentes informações armazenadas pelo ÂNCORA poderão ser comprometidas.

Entre as principais consequências estão:

- **Violação da privacidade:** exposição de informações pessoais pertencentes aos usuários.
- **Acesso indevido a mensagens:** visualização de conversas privadas sem autorização.
- **Exposição de dados acadêmicos:** divulgação de informações relacionadas a turmas, atividades e usuários.
- **Comprometimento institucional:** acesso a dados administrativos pertencentes a outras instituições.
- **Riscos à segurança das contas:** divulgação de informações que possam facilitar outros tipos de ataque.
- **Perda de confiabilidade:** diminuição da confiança dos usuários na proteção das informações armazenadas.
- **Possíveis consequências legais:** exposição de dados pessoais em desacordo com as obrigações aplicáveis de proteção de dados.

---

## 4. Testes de segurança propostos

Para avaliar os riscos relacionados ao Information Disclosure, podem ser realizados testes controlados nos mecanismos de acesso e proteção das informações do ÂNCORA.

| Teste | Procedimento | Resultado esperado |
|---|---|---|
| **Acesso a mensagens privadas** | Utilizar uma conta de teste para tentar visualizar mensagens pertencentes a outros usuários. | O sistema deverá impedir o acesso não autorizado. |
| **Isolamento entre instituições** | Utilizar contas de instituições diferentes para verificar a separação das informações. | Cada usuário deverá acessar apenas os dados autorizados para sua instituição. |
| **Acesso a informações administrativas** | Tentar consultar dados administrativos utilizando uma conta sem permissão. | O servidor deverá rejeitar a solicitação. |
| **Manipulação de identificadores** | Alterar identificadores em requisições de consulta para verificar a possibilidade de acessar registros de terceiros. | O sistema deverá verificar a autorização antes de retornar os dados. |
| **Exposição em mensagens de erro** | Provocar erros controlados utilizando entradas inválidas. | A aplicação não deverá revelar informações internas sensíveis. |
| **Proteção de arquivos** | Verificar se arquivos internos e cópias de segurança estão acessíveis publicamente. | Arquivos restritos deverão permanecer protegidos. |
| **Segurança da comunicação** | Verificar a utilização de HTTPS nas páginas que transmitem dados sensíveis. | A comunicação deverá ocorrer por conexões protegidas. |
| **Exposição de dados em respostas** | Inspecionar as respostas de funcionalidades autorizadas em ambiente de teste. | O servidor deverá retornar somente as informações necessárias e permitidas. |

### 4.1. Procedimentos para execução

Os testes deverão seguir as seguintes etapas:

1. **Preparação do ambiente:** utilizar uma instalação de testes do ÂNCORA com informações fictícias.
2. **Identificação das informações:** localizar funcionalidades que armazenam ou apresentam dados pessoais, acadêmicos e administrativos.
3. **Classificação dos dados:** identificar quais informações são públicas e quais exigem restrições de acesso.
4. **Execução dos testes:** verificar se usuários conseguem acessar informações sem autorização.
5. **Avaliação do isolamento:** testar a separação das informações entre diferentes contas, perfis e instituições.
6. **Verificação da exposição:** analisar mensagens de erro, respostas do servidor e possíveis arquivos acessíveis.
7. **Registro dos resultados:** documentar as situações encontradas e as possíveis vulnerabilidades.
8. **Validação das correções:** repetir os testes após a implementação das melhorias necessárias.

> **Importante:** todos os testes devem ser realizados em ambiente autorizado, utilizando contas e informações fictícias, sem tentar acessar dados reais de terceiros.

---

## 5. Medidas de prevenção

Para reduzir os riscos de divulgação indevida de informações, são recomendadas medidas relacionadas à proteção dos dados, ao controle de acesso e à segurança das comunicações.

### 5.1. Controle de acesso

- Verificar a identidade do usuário antes de permitir acesso a informações restritas.
- Validar as permissões no servidor.
- Impedir o acesso a dados pertencentes a usuários não autorizados.
- Restringir informações administrativas aos perfis correspondentes.
- Aplicar o princípio do menor privilégio.

### 5.2. Isolamento entre instituições

- Associar os registros à instituição correspondente, quando aplicável.
- Verificar a instituição do usuário autenticado antes de disponibilizar informações.
- Impedir consultas não autorizadas a dados pertencentes a outras instituições.
- Garantir que a separação dos dados seja aplicada no servidor e nas consultas ao banco de dados.
- Testar o isolamento utilizando contas vinculadas a instituições diferentes.

### 5.3. Proteção de informações pessoais

- Coletar apenas as informações necessárias para o funcionamento da plataforma.
- Restringir a visualização de dados pessoais conforme as permissões de cada perfil.
- Evitar a exposição desnecessária de informações em páginas e respostas do servidor.
- Proteger informações sensíveis armazenadas pelo sistema.
- Considerar os princípios da **Lei Geral de Proteção de Dados Pessoais (LGPD)** no tratamento das informações.

### 5.4. Segurança das comunicações

- Utilizar **HTTPS** para proteger a comunicação entre o navegador e o servidor.
- Evitar o envio de informações sensíveis em parâmetros de URL.
- Configurar corretamente os mecanismos de segurança das sessões.
- Impedir a transmissão desnecessária de credenciais e dados confidenciais.
- Verificar a proteção das comunicações utilizadas pelas funcionalidades do sistema.

### 5.5. Proteção contra exposição de erros

- Evitar a apresentação de mensagens de erro com informações técnicas sensíveis.
- Não divulgar consultas SQL completas aos usuários.
- Impedir a exposição de caminhos internos de arquivos e configurações.
- Registrar detalhes técnicos dos erros em mecanismos apropriados e protegidos.
- Apresentar mensagens compreensíveis sem revelar informações que possam comprometer a segurança.

### 5.6. Proteção do banco de dados

- Restringir o acesso ao banco de dados.
- Utilizar contas com as permissões necessárias para cada finalidade.
- Proteger credenciais e arquivos de configuração.
- Armazenar cópias de segurança em locais protegidos.
- Evitar a disponibilização pública de arquivos contendo informações institucionais ou pessoais.

### 5.7. Proteção das mensagens

- Permitir o acesso às conversas somente aos participantes autorizados.
- Verificar as permissões antes de apresentar o histórico de mensagens.
- Impedir que usuários consultem conversas de terceiros por meio da alteração de identificadores.
- Evitar a exposição desnecessária do conteúdo das mensagens em registros técnicos.
- Proteger as informações transmitidas durante a utilização do sistema de comunicação.

---

## 6. Considerações finais

A análise de **Information Disclosure** no ÂNCORA demonstra a importância de garantir a confidencialidade das informações armazenadas e processadas pela plataforma.

Considerando que o sistema reúne dados de alunos, professores, funcionários, administradores e diferentes instituições de ensino, a divulgação indevida dessas informações pode representar um risco significativo para a privacidade e a confiabilidade da aplicação.

A utilização da metodologia **STRIDE** permite identificar possíveis situações de exposição de dados, planejar testes de segurança e estabelecer medidas preventivas relacionadas ao controle de acesso, à proteção das comunicações e ao isolamento das informações.

Além disso, a análise contribui para o planejamento de práticas alinhadas à proteção de dados pessoais e aos princípios da LGPD.

Dessa forma, o estudo de Information Disclosure auxilia no desenvolvimento de um sistema acadêmico mais seguro, confiável e preparado para proteger a privacidade de seus usuários.

---

## 7. Referências

- **Microsoft Learn.** Threat Modeling Tool — Threats. Disponível em: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats

- **OWASP.** Authorization Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html

- **OWASP.** Cryptographic Storage Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

- **OWASP.** Error Handling Cheat Sheet. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html

- **BRASIL.** Lei nº 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais (LGPD). Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE**
