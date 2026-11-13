
# Formulário de Testes de Segurança — STRIDE D (Denial of Service)

---

**Sistema:** ÂNCORA — Ambiente de Gestão, Controle e Organização de Recursos Acadêmicos

**Categoria STRIDE:** D — Denial of Service (Negação de Serviço)

**Tipo de Avaliação:** Segurança, Disponibilidade e Desempenho

## 1. Introdução

O **Denial of Service (DoS)**, ou **Negação de Serviço**, é a quinta categoria da metodologia STRIDE, utilizada para identificar possíveis ameaças à segurança de sistemas computacionais.

Essa ameaça ocorre quando um sistema apresenta dificuldades para atender às solicitações dos usuários, podendo sofrer lentidão, falhas ou até mesmo ficar temporariamente indisponível.

O principal princípio de segurança relacionado ao DoS é a **disponibilidade**, que busca garantir que os serviços e informações permaneçam acessíveis aos usuários sempre que necessário.

No projeto **ÂNCORA**, a disponibilidade é fundamental, pois a plataforma reúne diferentes funcionalidades utilizadas por alunos, professores, funcionários e administradores.

Por exemplo, uma falha no sistema de mensagens pode prejudicar a comunicação entre professores e alunos. Da mesma forma, problemas no carregamento de atividades podem impedir que estudantes consultem informações acadêmicas importantes.

Por esse motivo, foram elaborados cinco testes para analisar aspectos básicos da estabilidade e da disponibilidade do ÂNCORA.

Os procedimentos foram planejados para serem executados manualmente, sem a necessidade de conhecimentos avançados ou ferramentas específicas de testes de segurança.

É importante destacar que os testes apresentados avaliam o comportamento do sistema em situações normais e controladas. Eles não simulam ataques reais de negação de serviço e, portanto, não comprovam resistência a DoS ou DDoS.

---

## 2. Objetivo Geral dos Testes

Verificar se as principais funcionalidades do ÂNCORA permanecem disponíveis e apresentam comportamento adequado durante situações simples de utilização, identificando possíveis falhas, atrasos ou limitações que possam comprometer o funcionamento da plataforma.

### Objetivos específicos

- Verificar o comportamento da autenticação diante de tentativas repetidas de login.
- Avaliar a estabilidade do sistema de mensagens durante uma conversa.
- Analisar o carregamento das atividades acadêmicas.
- Verificar o funcionamento da plataforma com dois usuários conectados.
- Avaliar se os formulários tratam adequadamente entradas que ultrapassam os limites permitidos.

## 3. Funcionalidades Testadas

| Funcionalidade | O que será avaliado |
|---|---|
| **Login** | Comportamento diante de algumas tentativas inválidas de autenticação. |
| **Mensagens** | Funcionamento e estabilidade durante a comunicação entre usuários. |
| **Atividades** | Carregamento e apresentação das informações acadêmicas. |
| **Acesso de usuários** | Funcionamento do sistema com duas contas conectadas. |
| **Formulários** | Validação de entradas e tratamento de informações acima dos limites definidos. |

> **Observação:** os testes deverão ser realizados preferencialmente na versão local ou em um ambiente de testes autorizado, utilizando contas e informações fictícias.

---

# CT-013 — Verificar o Comportamento do Login após Tentativas Incorretas

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-013 |
| **Nome do Teste** | Verificar o Comportamento do Login após Tentativas Incorretas |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Login |
| **Tipo de Teste** | Segurança / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se a funcionalidade de autenticação permanece estável após algumas tentativas de acesso com credenciais incorretas, observando também a existência de mecanismos que possam limitar solicitações repetitivas. |
| **Explicação da Tela** | A tela de login é responsável por autenticar os usuários e permitir o acesso às funcionalidades do ÂNCORA. Como toda tentativa de autenticação precisa ser processada pelo sistema, uma quantidade excessiva de solicitações pode representar um risco para a disponibilidade. Neste teste, será observado como a aplicação responde a algumas tentativas incorretas, sem realizar qualquer procedimento de sobrecarga. |
| **Pré-condições** | O sistema deve estar funcionando normalmente e deve existir uma conta de teste cadastrada com credenciais conhecidas. |
| **Dados de Entrada** | E-mail institucional de teste.<br>Senha incorreta.<br>Senha correta. |
| **Passos para Execução** | 1. Abrir a página de login do ÂNCORA.<br>2. Informar o e-mail de uma conta cadastrada.<br>3. Digitar uma senha incorreta e tentar entrar.<br>4. Repetir a tentativa incorreta mais duas vezes, manualmente.<br>5. Observar as mensagens apresentadas pelo sistema.<br>6. Verificar se existe alguma limitação de tentativas.<br>7. Após o procedimento, verificar se o login legítimo continua funcionando conforme as regras de segurança configuradas.<br>8. Registrar os resultados. |
| **Resultado Esperado** | O sistema deve rejeitar as credenciais incorretas, apresentar mensagens adequadas e permanecer estável. Caso exista algum mecanismo de limitação de tentativas, seu comportamento deverá ser verificado. O acesso legítimo deverá continuar possível conforme as regras de autenticação estabelecidas. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Captura da mensagem apresentada após uma tentativa incorreta e registro do comportamento observado após as tentativas. |
| **Observações** | A ausência de limitação de tentativas poderá ser registrada como oportunidade de melhoria. Este teste não avalia a resistência do servidor a grandes quantidades de solicitações. |

---

# CT-014 — Verificar a Estabilidade do Sistema de Mensagens

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-014 |
| **Nome do Teste** | Verificar a Estabilidade do Sistema de Mensagens |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Mensagens / Chat |
| **Tipo de Teste** | Funcional / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o sistema de mensagens permanece disponível e funciona corretamente durante uma conversa entre dois usuários, sem apresentar travamentos, atrasos excessivos ou erros inesperados. |
| **Explicação da Tela** | A funcionalidade de mensagens é responsável pela comunicação entre os usuários do ÂNCORA. Como as conversas dependem do processamento e armazenamento de informações, problemas no funcionamento dessa ferramenta podem prejudicar a comunicação acadêmica. O teste busca avaliar se as mensagens são enviadas e apresentadas corretamente durante uma utilização simples e controlada. |
| **Pré-condições** | Devem existir dois usuários cadastrados com permissão para conversar entre si. É necessário utilizar dois navegadores ou dispositivos para acessar as contas. |
| **Dados de Entrada** | Conta fictícia de professor.<br>Conta fictícia de aluno.<br>Mensagens de exemplo, como "Bom dia, professor!" e "A atividade já está disponível". |
| **Passos para Execução** | 1. Realizar login com uma conta de professor.<br>2. Em outro navegador ou dispositivo, realizar login com uma conta de aluno.<br>3. Abrir uma conversa entre os usuários.<br>4. Enviar uma mensagem utilizando a conta do professor.<br>5. Verificar se a mensagem aparece para o aluno.<br>6. Responder utilizando a conta do aluno.<br>7. Trocar mais algumas mensagens normalmente.<br>8. Verificar se a conversa continua funcionando e se o histórico permanece disponível.<br>9. Registrar os resultados. |
| **Resultado Esperado** | O sistema deve permitir o envio e a visualização das mensagens sem apresentar travamentos ou falhas inesperadas. As mensagens devem aparecer corretamente para os participantes, e a funcionalidade deve permanecer disponível durante a conversa. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da conversa nas duas contas, mostrando as mensagens enviadas e recebidas. |
| **Observações** | Caso alguma mensagem apresente atraso ou não seja exibida corretamente, o comportamento deverá ser registrado para investigação. O teste não envolve o envio excessivo de mensagens. |

---

# CT-015 — Verificar o Carregamento das Atividades Acadêmicas

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-015 |
| **Nome do Teste** | Verificar o Carregamento das Atividades Acadêmicas |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Atividades Acadêmicas |
| **Tipo de Teste** | Funcional / Desempenho / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se a página de atividades acadêmicas carrega corretamente as informações cadastradas, mantendo a funcionalidade disponível e sem apresentar lentidão excessiva ou erros durante a navegação. |
| **Explicação da Tela** | A página de atividades é utilizada pelos alunos para consultar tarefas acadêmicas e pelos professores para acompanhar as atividades cadastradas. O carregamento dessas informações depende da comunicação entre a aplicação e o banco de dados. Caso ocorram problemas nesse processo, os usuários poderão enfrentar dificuldades para acessar conteúdos importantes. Por isso, o teste busca analisar a estabilidade do carregamento e da navegação nessa funcionalidade. |
| **Pré-condições** | Deve existir pelo menos uma turma cadastrada com atividades disponíveis. O usuário utilizado no teste deve possuir permissão para visualizar essas atividades. |
| **Dados de Entrada** | Conta fictícia de aluno.<br>Turma cadastrada.<br>Três ou mais atividades fictícias disponíveis para consulta. |
| **Passos para Execução** | 1. Realizar login com uma conta de aluno.<br>2. Acessar a página de atividades acadêmicas.<br>3. Verificar se a listagem aparece corretamente.<br>4. Abrir uma atividade para visualizar suas informações.<br>5. Retornar à listagem principal.<br>6. Acessar outras atividades cadastradas.<br>7. Observar se as páginas carregam sem erros ou travamentos.<br>8. Registrar eventuais atrasos e o comportamento apresentado. |
| **Resultado Esperado** | O sistema deve apresentar corretamente as atividades cadastradas, permitindo sua consulta sem travamentos ou erros inesperados. Os tempos de carregamento devem ser compatíveis com os critérios de desempenho definidos para o ambiente de teste. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas da listagem de atividades e da visualização de uma atividade específica, acompanhadas do registro de possíveis atrasos. |
| **Observações** | Caso o carregamento apresente lentidão, deverá ser verificado se o problema está relacionado à conexão, ao servidor ou às consultas realizadas pelo sistema. |

---

# CT-016 — Verificar o Funcionamento com Dois Usuários Conectados

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-016 |
| **Nome do Teste** | Verificar o Funcionamento com Dois Usuários Conectados |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Dashboard / Funcionalidades Gerais |
| **Tipo de Teste** | Funcional / Disponibilidade |
| **Prioridade** | Alta |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se o ÂNCORA permanece disponível quando dois usuários acessam a plataforma ao mesmo tempo, utilizando funcionalidades diferentes sem que a operação de uma conta prejudique indevidamente o funcionamento da outra. |
| **Explicação da Tela** | O ÂNCORA foi desenvolvido para atender diferentes perfis de usuários dentro de instituições de ensino. Durante sua utilização, é esperado que várias pessoas estejam conectadas à plataforma em períodos semelhantes. Embora o acesso simultâneo seja uma situação normal, problemas no gerenciamento de sessões ou no processamento de solicitações podem prejudicar a estabilidade. Este teste busca observar o funcionamento básico do sistema com duas contas conectadas. |
| **Pré-condições** | Devem existir pelo menos duas contas cadastradas, preferencialmente de perfis diferentes. Os acessos deverão ser realizados em navegadores, sessões independentes ou dispositivos distintos. |
| **Dados de Entrada** | Conta fictícia de professor.<br>Conta fictícia de aluno.<br>Dois navegadores ou dispositivos.<br>Turmas e atividades disponíveis para consulta. |
| **Passos para Execução** | 1. Abrir o ÂNCORA em um computador ou navegador.<br>2. Realizar login com a conta do professor.<br>3. Abrir o sistema em outro navegador ou dispositivo.<br>4. Realizar login com a conta do aluno.<br>5. Na conta do professor, acessar a página de turmas.<br>6. Na conta do aluno, acessar a página de atividades.<br>7. Navegar normalmente pelas funcionalidades em ambas as contas.<br>8. Verificar se os dois usuários conseguem continuar utilizando o sistema.<br>9. Registrar possíveis erros, atrasos ou desconexões. |
| **Resultado Esperado** | O sistema deve permitir que as duas contas utilizem suas funcionalidades normalmente, mantendo as sessões independentes e as páginas disponíveis, sem travamentos ou interrupções inesperadas. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas das duas sessões conectadas, mostrando o acesso às funcionalidades correspondentes a cada perfil. |
| **Observações** | Esse teste avalia apenas o acesso simultâneo básico. Para analisar a capacidade de atender grandes quantidades de usuários, seriam necessários testes de carga específicos em ambiente apropriado. |

---

# CT-017 — Verificar Limites de Texto nos Formulários

## Informações Gerais do Teste

| Campo | Valor |
|---|---|
| **Código do Teste** | CT-017 |
| **Nome do Teste** | Verificar Limites de Texto nos Formulários |
| **Responsável** | A definir |
| **Data do Teste** | A preencher |
| **Versão do Sistema** | A preencher |
| **Módulo/Tela** | Cadastro de Atividades / Mensagens |
| **Tipo de Teste** | Segurança / Funcional / Disponibilidade |
| **Prioridade** | Média |

## Descrição do Cenário

| Campo | Valor |
|---|---|
| **Objetivo do Teste** | Verificar se os formulários do ÂNCORA respeitam os limites definidos para os campos de texto, impedindo o envio ou armazenamento de informações acima do tamanho permitido e evitando processamento desnecessário. |
| **Explicação da Tela** | O sistema possui campos que permitem aos usuários escrever mensagens e cadastrar descrições de atividades. Essas informações precisam ser validadas antes de serem armazenadas no banco de dados. Caso os campos não possuam limites adequados, entradas excessivamente grandes podem provocar erros de armazenamento ou consumo desnecessário de recursos. O teste busca verificar o comportamento dos formulários diante de textos válidos e de entradas que ultrapassem ligeiramente os limites estabelecidos. |
| **Pré-condições** | Deve existir uma conta autorizada a cadastrar atividades ou enviar mensagens. Os limites dos campos que serão avaliados devem ser conhecidos antes da execução. |
| **Dados de Entrada** | Conta fictícia de professor.<br>Descrição de atividade dentro do limite permitido.<br>Descrição ligeiramente superior ao limite definido. |
| **Passos para Execução** | 1. Realizar login com uma conta de professor.<br>2. Acessar a página de cadastro de atividades.<br>3. Preencher o formulário utilizando informações válidas.<br>4. Inserir uma descrição dentro do limite permitido.<br>5. Salvar a atividade e verificar o resultado.<br>6. Abrir novamente o formulário de cadastro.<br>7. Inserir uma descrição ligeiramente superior ao limite permitido.<br>8. Tentar salvar a atividade.<br>9. Observar se o sistema apresenta uma mensagem de validação.<br>10. Verificar se a entrada inválida foi rejeitada corretamente.<br>11. Registrar o comportamento observado. |
| **Resultado Esperado** | O sistema deve permitir o cadastro de atividades com informações válidas e impedir o armazenamento de dados que ultrapassem os limites estabelecidos. As mensagens de validação devem ser adequadas, e a aplicação não deve apresentar travamentos ou erros inesperados. |
| **Resultado Obtido** | A preencher após a execução. |
| **Status** | **Não executado.** |
| **Evidências** | Capturas do formulário preenchido corretamente e da mensagem apresentada ao tentar inserir informações acima do limite permitido. |
| **Observações** | Caso não exista um limite definido para o campo, a situação deverá ser documentada para avaliação. O teste não deve utilizar textos extremamente grandes ou tentar esgotar os recursos do servidor. |

---

# 4. Resumo dos Testes

| Código | Funcionalidade | Prioridade | Status |
|---|---|---|---|
| **CT-013** | Login com Tentativas Incorretas | Alta | **Não executado** |
| **CT-014** | Estabilidade do Sistema de Mensagens | Alta | **Não executado** |
| **CT-015** | Carregamento das Atividades Acadêmicas | Alta | **Não executado** |
| **CT-016** | Acesso com Dois Usuários Conectados | Alta | **Não executado** |
| **CT-017** | Limites de Texto nos Formulários | Média | **Não executado** |

---

# 5. Resultado Geral dos Testes

- **Total de casos de teste:** 5
- **Testes aprovados:** 0
- **Testes reprovados:** 0
- **Testes não executados:** 5
- **Percentual de execução:** 0%
- **Percentual de aprovação:** Não aplicável até a execução dos testes.

---

# 6. Critérios de Avaliação

Após a execução, cada teste deverá ser classificado de acordo com o comportamento apresentado pelo sistema.

- **Aprovado:** o comportamento observado corresponde aos resultados esperados e aos critérios previamente definidos.
- **Parcialmente aprovado:** o sistema funciona, mas apresenta alguma limitação ou comportamento que precisa ser corrigido.
- **Reprovado:** o sistema não apresenta o comportamento esperado.
- **Não executado:** o procedimento ainda não foi realizado.

É importante registrar o resultado obtido de maneira objetiva, informando o que aconteceu durante a execução.

Quando possível, deverão ser utilizadas capturas de tela para comprovar os resultados.

A aprovação dos cinco testes demonstra apenas que os cenários avaliados apresentaram comportamento adequado. Ela não garante proteção completa contra ameaças de negação de serviço.

---

# 7. Considerações Finais

Os testes relacionados à categoria **Denial of Service** da metodologia STRIDE foram elaborados para avaliar aspectos básicos da estabilidade e da disponibilidade do ÂNCORA.

A análise considera funcionalidades utilizadas frequentemente pelos usuários, como autenticação, mensagens, atividades acadêmicas e formulários.

A execução desses procedimentos permitirá verificar se o sistema apresenta comportamentos inesperados durante situações simples de utilização e identificar possíveis limitações que mereçam atenção.

Além disso, os resultados obtidos poderão ser utilizados como referência para futuras melhorias relacionadas ao desempenho, à validação de dados e à proteção dos recursos da plataforma.

Por se tratarem de testes controlados e de baixa complexidade, os procedimentos não simulam ataques reais de DoS ou DDoS. Entretanto, contribuem para a documentação inicial dos mecanismos de disponibilidade e para a identificação de situações que possam comprometer o funcionamento do sistema.

Dessa forma, a aplicação da metodologia STRIDE contribui para o desenvolvimento de um sistema acadêmico mais estável, seguro e confiável.

---

**Projeto ÂNCORA — Sistema de Gestão Acadêmica**

**Documentação de Segurança | Modelagem de Ameaças STRIDE — Denial of Service**
