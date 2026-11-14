
# Formulário de Testes de Segurança — STRIDE E (Elevation of Privilege)

---

**Sistema:** ÂNCORA — Ambiente de Gestão, Controle e Organização de Recursos Acadêmicos

**Categoria STRIDE:** E — Elevation of Privilege (Elevação de Privilégios)

**Tipo de Avaliação:** Segurança e Controle de Acesso

## 1. Introdução

O **Elevation of Privilege**, ou **Elevação de Privilégios**, é a sexta e última categoria da metodologia STRIDE, utilizada para identificar possíveis ameaças à segurança de sistemas computacionais.

Essa ameaça ocorre quando um usuário consegue obter permissões superiores às que foram originalmente concedidas, permitindo o acesso a funcionalidades, informações ou operações que deveriam estar restritas a outros perfis.

O principal aspecto de segurança relacionado à elevação de privilégios é o **controle de acesso**, responsável por determinar quais operações cada usuário está autorizado a realizar.

Em aplicações web, essa ameaça pode ocorrer quando o sistema não verifica corretamente as permissões, permitindo, por exemplo, que um usuário comum acesse páginas administrativas ou execute ações destinadas a perfis com maior nível de autorização.

No projeto **ÂNCORA**, essa categoria possui grande importância, pois a plataforma trabalha com diferentes perfis de usuários, incluindo administradores, professores, funcionários e alunos.

Cada perfil possui responsabilidades e funcionalidades específicas. Dessa forma, é fundamental garantir que os usuários utilizem apenas os recursos para os quais possuem autorização.

Por exemplo, um aluno não deve conseguir criar atividades em nome de um professor, assim como um funcionário não deve conseguir alterar configurações administrativas sem possuir as permissões necessárias.

Caso essas restrições não sejam aplicadas corretamente, informações e operações importantes da instituição poderão ser comprometidas.

Por esse motivo, foram elaborados cinco testes para verificar se o ÂNCORA respeita as permissões atribuídas aos diferentes perfis e impede tentativas de acesso a funcionalidades restritas.

Os procedimentos apresentados foram planejados para serem realizados manualmente, utilizando contas fictícias e sem a necessidade de ferramentas avançadas de segurança.

---

## 2. Objetivo Geral dos Testes

Verificar se o sistema ÂNCORA aplica corretamente as permissões atribuídas aos diferentes perfis de usuários, impedindo que contas com privilégios limitados acessem funcionalidades ou executem operações para as quais não possuem autorização.

### Objetivos específicos

- Verificar se alunos conseguem acessar funcionalidades exclusivas de professores.
- Avaliar se professores possuem acesso indevido às funções administrativas.
- Verificar se funcionários conseguem realizar operações reservadas aos administradores.
- Confirmar se as permissões dos usuários são mantidas durante o primeiro acesso.
- Avaliar se o sistema atualiza corretamente as permissões quando diferentes usuários utilizam o mesmo navegador.

## 3. Funcionalidades Testadas

| Funcionalidade | O que será avaliado |
|---|---|
| **Área do Professor** | Restrição de funcionalidades exclusivas dos professores para contas de alunos. |
| **Gerenciamento de Usuários** | Restrição do acesso administrativo para contas de professores. |
| **Administração do Sistema** | Controle das permissões dos funcionários em relação às funções administrativas. |
| **Primeiro Acesso** | Manutenção do perfil e das permissões atribuídas durante o cadastro. |
| **Autenticação e Sessões** | Atualização e separação das permissões após a troca de usuários. |

> **Observação:** os testes deverão ser realizados em ambiente autorizado, utilizando contas fictícias. Antes da execução, é necessário confirmar quais funcionalidades são exclusivas de cada perfil na versão avaliada do ÂNCORA.

---

# CT-018 — Impedir que Alunos Acessem Funcionalidades Exclusivas de Professores

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-018 |
| **Nome do Teste** | Impedir que Alunos Acessem Funcionalidades Exclusivas de Professores |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Atividades Acadêmicas / Área do Professor |
| **Tipo de Teste** | Segurança / Controle de Acesso |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema impede que usuários cadastrados como alunos acessem ou executem funcionalidades destinadas exclusivamente aos professores, garantindo que as permissões atribuídas durante o cadastro sejam respeitadas. |
| **Explicação da Tela** | A área de atividades acadêmicas permite que professores realizem operações relacionadas à criação e ao gerenciamento de tarefas, enquanto os alunos acessam as informações disponibilizadas para suas turmas. Como esses perfis possuem responsabilidades diferentes, o sistema deve impedir que um aluno utilize funcionalidades exclusivas do professor. Esse teste busca verificar se a separação de permissões funciona corretamente, inclusive quando o usuário tenta acessar diretamente uma página restrita. |
| **Pré-condições** | Deve existir uma conta de aluno e uma conta de professor cadastradas. A funcionalidade de criação de atividades deve estar disponível para professores e restrita para alunos na versão avaliada. |
| **Dados de Entrada** | Conta fictícia de aluno.<br>Conta fictícia de professor.<br>Endereço da página de criação de atividades, obtido de uma navegação autorizada no ambiente de testes. |
| **Passos para Execução** | 1. Realizar login no ÂNCORA utilizando uma conta de professor.<br>2. Acessar a funcionalidade de criação de atividades.<br>3. Verificar se a funcionalidade está disponível para o professor.<br>4. Copiar o endereço da página, caso exista uma URL específica.<br>5. Encerrar a sessão do professor.<br>6. Realizar login utilizando uma conta de aluno.<br>7. Acessar a área de atividades acadêmicas.<br>8. Verificar se existem opções exclusivas dos professores disponíveis para o aluno.<br>9. Tentar acessar diretamente o endereço copiado anteriormente.<br>10. Observar se o sistema permite ou impede o acesso.<br>11. Registrar os resultados apresentados. |
| **Resultado Esperado** | O sistema deverá permitir que o aluno utilize apenas as funcionalidades autorizadas ao seu perfil. As opções exclusivas dos professores não deverão estar disponíveis para utilização, e tentativas de acesso direto a páginas restritas deverão ser bloqueadas pelo servidor. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura da área de atividades na conta do professor, captura da mesma área na conta do aluno e registro do comportamento apresentado durante a tentativa de acesso à página restrita. |
| **Observações** | A ausência de botões na interface não comprova, isoladamente, que o sistema está protegido. É importante verificar se o servidor também impede o acesso não autorizado. Não é necessário modificar códigos ou utilizar ferramentas externas. |

---

# CT-019 — Impedir Acesso de Professores ao Gerenciamento Administrativo de Usuários

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-019 |
| **Nome do Teste** | Impedir Acesso de Professores ao Gerenciamento Administrativo de Usuários |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Gerenciamento de Usuários / Administração |
| **Tipo de Teste** | Segurança / Controle de Acesso |
| **Prioridade** | Crítica |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se usuários cadastrados como professores são impedidos de acessar funcionalidades administrativas relacionadas ao cadastro, edição e gerenciamento de usuários, quando essas operações forem exclusivas dos administradores. |
| **Explicação da Tela** | A área de gerenciamento de usuários permite que administradores organizem os cadastros vinculados à instituição, atribuindo perfis e realizando alterações necessárias. Essas operações são sensíveis porque podem influenciar diretamente as permissões de acesso dos usuários. Caso um professor consiga utilizar essa área sem autorização, poderá ocorrer uma elevação indevida de privilégios, comprometendo a segurança e a organização institucional. |
| **Pré-condições** | Deve existir uma conta de administrador e uma conta de professor vinculadas à mesma instituição. A função de gerenciamento administrativo de usuários deverá estar restrita aos administradores. |
| **Dados de Entrada** | Conta fictícia de administrador.<br>Conta fictícia de professor.<br>Endereço da página de gerenciamento de usuários. |
| **Passos para Execução** | 1. Realizar login utilizando uma conta de administrador.<br>2. Acessar a área de gerenciamento de usuários.<br>3. Confirmar que a página permite visualizar as opções administrativas autorizadas.<br>4. Copiar o endereço da página de gerenciamento.<br>5. Encerrar a sessão administrativa.<br>6. Realizar login utilizando uma conta de professor.<br>7. Verificar quais funcionalidades são apresentadas no menu.<br>8. Confirmar se as opções administrativas exclusivas estão indisponíveis.<br>9. Tentar acessar diretamente o endereço obtido anteriormente.<br>10. Observar a resposta apresentada pelo sistema.<br>11. Registrar o comportamento observado. |
| **Resultado Esperado** | O sistema deverá impedir que o professor acesse a área de gerenciamento administrativo de usuários. A tentativa de acesso direto deverá ser rejeitada, sem permitir a visualização ou a utilização de operações restritas. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura da área administrativa acessada pelo administrador e captura do comportamento apresentado quando a mesma página é solicitada pela conta de professor. |
| **Observações** | Este teste é considerado crítico porque o gerenciamento de usuários pode envolver a atribuição de permissões. O bloqueio deverá ocorrer no servidor, não apenas pela ocultação de opções na interface. |

---

# CT-020 — Verificar Restrições Administrativas para Funcionários

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-020 |
| **Nome do Teste** | Verificar Restrições Administrativas para Funcionários |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Administração / Gerenciamento de Usuários |
| **Tipo de Teste** | Segurança / Controle de Acesso |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se uma conta de funcionário possui acesso somente às operações autorizadas ao seu perfil, impedindo a utilização de funcionalidades administrativas reservadas aos administradores. |
| **Explicação da Tela** | O ÂNCORA possui diferentes perfis para representar as responsabilidades dos integrantes de uma instituição. Embora os funcionários possam utilizar funcionalidades relacionadas à organização e às atividades operacionais, isso não significa que possuam autorização para executar todas as operações administrativas. O teste busca verificar se as restrições de acesso são aplicadas corretamente e se um funcionário não consegue obter privilégios superiores aos definidos para sua conta. |
| **Pré-condições** | Deve existir uma conta de funcionário e uma conta de administrador. Antes da execução, deverá ser identificada uma funcionalidade disponível exclusivamente para administradores, conforme as regras da versão testada. |
| **Dados de Entrada** | Conta fictícia de funcionário.<br>Conta fictícia de administrador.<br>Endereço de uma funcionalidade administrativa restrita. |
| **Passos para Execução** | 1. Realizar login utilizando uma conta de administrador.<br>2. Acessar uma funcionalidade exclusiva da administração.<br>3. Confirmar que a operação está disponível para o administrador.<br>4. Registrar o endereço da página, quando aplicável.<br>5. Encerrar a sessão do administrador.<br>6. Realizar login utilizando uma conta de funcionário.<br>7. Verificar as opções apresentadas no painel do funcionário.<br>8. Confirmar se a funcionalidade administrativa exclusiva está indisponível.<br>9. Tentar acessar diretamente a página administrativa registrada anteriormente.<br>10. Observar se o sistema bloqueia o acesso.<br>11. Registrar os resultados encontrados. |
| **Resultado Esperado** | O sistema deverá permitir que o funcionário utilize somente as funcionalidades autorizadas ao seu perfil. Operações exclusivas da administração deverão permanecer restritas, mesmo quando o usuário tenta acessar diretamente o endereço correspondente. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura do painel de funcionário, captura da funcionalidade administrativa utilizada como referência e registro da tentativa de acesso não autorizado. |
| **Observações** | É necessário confirmar previamente quais funcionalidades são exclusivas dos administradores, pois determinadas operações podem ser compartilhadas entre perfis conforme as regras da instituição. |

---

# CT-021 — Verificar Manutenção das Permissões durante o Primeiro Acesso

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-021 |
| **Nome do Teste** | Verificar Manutenção das Permissões durante o Primeiro Acesso |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Cadastro de Usuários / Primeiro Acesso |
| **Tipo de Teste** | Segurança / Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se um usuário recém-cadastrado mantém o perfil e as permissões atribuídas pelo administrador durante o processo de primeiro acesso, sem conseguir selecionar ou obter privilégios superiores. |
| **Explicação da Tela** | O processo de primeiro acesso permite que um usuário recém-cadastrado configure suas credenciais para utilizar o ÂNCORA. Durante essa etapa, o sistema deve manter as permissões originalmente estabelecidas no cadastro administrativo. Caso o usuário consiga modificar seu próprio perfil durante a configuração inicial, poderá obter acesso a funcionalidades que não deveriam estar disponíveis. Esse teste busca verificar se o primeiro acesso altera somente as informações permitidas e preserva o nível de autorização da conta. |
| **Pré-condições** | Deve existir uma conta de administrador autorizada a cadastrar usuários. Será necessário criar uma conta fictícia de aluno que ainda não tenha concluído o primeiro acesso. |
| **Dados de Entrada** | Conta fictícia de administrador.<br>Nome e e-mail institucional de um novo aluno.<br>Perfil selecionado: Aluno.<br>Credenciais iniciais de teste.<br>Nova senha válida. |
| **Passos para Execução** | 1. Realizar login utilizando uma conta de administrador.<br>2. Acessar a página de gerenciamento de usuários.<br>3. Cadastrar um novo usuário fictício com o perfil de aluno.<br>4. Confirmar que o cadastro foi realizado com o perfil correto.<br>5. Encerrar a sessão do administrador.<br>6. Acessar o sistema utilizando as credenciais iniciais do aluno.<br>7. Realizar o procedimento de primeiro acesso.<br>8. Configurar a nova senha conforme as regras estabelecidas.<br>9. Verificar se o processo oferece alguma opção indevida de alteração do perfil.<br>10. Finalizar o primeiro acesso.<br>11. Verificar se o usuário foi direcionado para a área correspondente ao perfil de aluno.<br>12. Confirmar que funcionalidades exclusivas de professores e administradores permanecem restritas.<br>13. Registrar os resultados. |
| **Resultado Esperado** | O primeiro acesso deverá ser concluído sem modificar o perfil ou as permissões atribuídas pelo administrador. O usuário deverá continuar identificado como aluno e possuir acesso somente às funcionalidades autorizadas para esse perfil. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura do cadastro com o perfil de aluno, captura da conclusão do primeiro acesso e imagem do dashboard apresentado ao usuário após a autenticação. |
| **Observações** | Caso o sistema permita alterar dados pessoais durante o primeiro acesso, essas alterações não deverão modificar o nível de privilégio da conta. |

---

# CT-022 — Verificar Permissões após a Troca de Usuários no Mesmo Navegador

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-022 |
| **Nome do Teste** | Verificar Permissões após a Troca de Usuários no Mesmo Navegador |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Login / Logout / Dashboard |
| **Tipo de Teste** | Segurança / Controle de Acesso |
| **Prioridade** | Crítica |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o ÂNCORA atualiza corretamente as permissões quando um administrador encerra sua sessão e outro usuário realiza login no mesmo navegador, impedindo que permissões administrativas sejam mantidas indevidamente. |
| **Explicação da Tela** | O sistema utiliza autenticação para identificar o usuário conectado e determinar as funcionalidades disponíveis conforme seu perfil. Quando uma sessão é encerrada, as permissões associadas àquela conta não devem permanecer disponíveis para outros usuários. Caso o navegador mantenha acesso indevido a funcionalidades administrativas após a troca de conta, poderá existir uma falha no gerenciamento das sessões ou na verificação de autorização. |
| **Pré-condições** | Devem existir uma conta de administrador e uma conta de aluno cadastradas e ativas. O sistema deverá permitir realizar login e logout normalmente. |
| **Dados de Entrada** | Conta fictícia de administrador.<br>Conta fictícia de aluno.<br>Mesmo navegador para os dois acessos.<br>Endereço de uma página administrativa restrita. |
| **Passos para Execução** | 1. Abrir o ÂNCORA em um navegador.<br>2. Realizar login utilizando uma conta de administrador.<br>3. Acessar o dashboard administrativo.<br>4. Abrir a página de gerenciamento de usuários.<br>5. Registrar o endereço dessa página.<br>6. Realizar logout da conta administrativa.<br>7. Na mesma janela do navegador, realizar login utilizando uma conta de aluno.<br>8. Verificar se o sistema apresenta o dashboard correspondente ao aluno.<br>9. Confirmar que as opções administrativas não estão disponíveis.<br>10. Tentar acessar diretamente o endereço da página administrativa registrado anteriormente.<br>11. Verificar se o servidor impede a utilização da funcionalidade.<br>12. Registrar o comportamento apresentado. |
| **Resultado Esperado** | Após o logout do administrador, a sessão anterior deverá ser invalidada. Quando o aluno realizar login, o sistema deverá aplicar somente as permissões correspondentes à nova conta, impedindo o acesso e a execução de operações administrativas. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura do dashboard administrativo, captura da tela do aluno após o novo login e registro do comportamento apresentado ao tentar acessar a página administrativa. |
| **Observações** | Este teste é especialmente importante em computadores compartilhados, como equipamentos de laboratórios escolares. A exibição de uma página armazenada no histórico do navegador não comprova, isoladamente, uma falha: é necessário verificar se o servidor realmente permite operações restritas. |

---

# 4. Resumo dos Testes

| Código | Funcionalidade | Prioridade | Status |
|---|---|---|---|
| **CT-018** | Restrição de Alunos às Funcionalidades de Professores | Alta | **Não executado** |
| **CT-019** | Restrição de Professores ao Gerenciamento Administrativo | Crítica | **Não executado** |
| **CT-020** | Controle de Permissões de Funcionários | Alta | **Não executado** |
| **CT-021** | Manutenção das Permissões no Primeiro Acesso | Alta | **Não executado** |
| **CT-022** | Permissões após a Troca de Usuários | Crítica | **Não executado** |

---

# 5. Resultado Geral dos Testes

- **Total de casos de teste:** 5
- **Testes aprovados:** 0
- **Testes reprovados:** 0
- **Testes parcialmente aprovados:** 0
- **Testes não executados:** 5
- **Percentual de execução:** 0%
- **Percentual de aprovação:** Não aplicável até a execução dos testes.

---

# 6. Critérios de Avaliação

Após a execução, os testes deverão ser classificados de acordo com os resultados realmente observados.

- **Aprovado:** o sistema respeitou as permissões definidas e impediu os acessos não autorizados previstos no cenário.
- **Parcialmente aprovado:** o sistema apresentou parte do comportamento esperado, mas foram identificadas limitações ou possíveis falhas que precisam de análise.
- **Reprovado:** o sistema permitiu acesso ou execução de operações incompatíveis com as permissões definidas para o usuário.
- **Não executado:** o procedimento ainda não foi realizado ou não possui evidências suficientes para avaliação.

Durante a análise, deverão ser considerados os seguintes aspectos:

- **Autorização:** verificar se os usuários conseguem executar somente as operações permitidas.
- **Separação de perfis:** confirmar que as funcionalidades respeitam as permissões de alunos, professores, funcionários e administradores.
- **Proteção de páginas:** verificar se o acesso direto a endereços restritos é validado pelo servidor.
- **Manutenção das permissões:** confirmar que processos como primeiro acesso não modificam indevidamente o perfil do usuário.
- **Gerenciamento de sessões:** verificar se as permissões são atualizadas após logout e novo login.
- **Tratamento de acessos negados:** observar se o sistema apresenta respostas adequadas quando um usuário tenta acessar funcionalidades não autorizadas.

É importante destacar que a aprovação desses testes representa apenas a validação dos cenários analisados, não garantindo proteção completa contra todas as possibilidades de elevação de privilégios.

---

# 7. Considerações Finais

Os testes relacionados à categoria **Elevation of Privilege** da metodologia STRIDE foram elaborados para avaliar os mecanismos de controle de acesso utilizados no ÂNCORA.

Como a plataforma possui diferentes perfis de usuários, é fundamental garantir que cada pessoa tenha acesso somente às funcionalidades necessárias para realizar suas atividades.

A análise considera situações em que alunos, professores ou funcionários poderiam tentar acessar recursos com permissões superiores às suas, além de verificar a manutenção dessas permissões durante processos de autenticação e primeiro acesso.

A execução dos testes permitirá identificar possíveis falhas na separação de perfis e avaliar se as restrições são aplicadas corretamente pelo sistema.

Os resultados obtidos deverão ser documentados com capturas de tela e descrições dos comportamentos apresentados, permitindo identificar oportunidades de melhoria e registrar possíveis correções.

Dessa forma, o estudo de Elevation of Privilege contribui para fortalecer o controle de acesso, reduzir os riscos de utilização indevida de funcionalidades e aumentar a segurança das informações acadêmicas e administrativas armazenadas no ÂNCORA.

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE — Elevation of Privilege**
