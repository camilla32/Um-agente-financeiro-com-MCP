# SECURITY.md
# ENDIV AI — Segurança e Proteção de Dados

**Versão:** 1.0  
**Projeto:** ENDIV AI — Assistente Inteligente de Prevenção ao Endividamento Familiar  
**Finalidade:** Definir os requisitos de segurança, privacidade, proteção de dados e controle de acesso da aplicação.

---

# 1. OBJETIVO DE SEGURANÇA

O ENDIV AI processará informações financeiras e pessoais dos usuários. Portanto, a segurança deverá ser considerada desde a concepção da aplicação.

O objetivo deste documento é estabelecer medidas para:

- Proteger dados pessoais e financeiros.
- Garantir acesso somente a usuários autorizados.
- Proteger informações obtidas por integrações bancárias.
- Evitar exposição de credenciais e tokens.
- Preservar a confidencialidade das conversas com o agente.
- Reduzir riscos de acesso indevido, vazamento e manipulação de dados.
- Garantir transparência sobre o uso das informações.

A segurança deverá fazer parte de todas as etapas de desenvolvimento.

# 2. PROTEÇÃO DE DADOS E LGPD

O ENDIV AI deverá adotar práticas compatíveis com a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018).

### 2.1. Princípios aplicáveis

A aplicação deverá observar:

- Finalidade: utilizar os dados para objetivos específicos e informados.
- Adequação: manter compatibilidade entre o uso dos dados e as finalidades apresentadas.
- Necessidade: coletar somente os dados necessários.
- Transparência: explicar como as informações serão utilizadas.
- Segurança: proteger os dados contra acessos não autorizados.
- Prevenção: adotar medidas para evitar incidentes.
- Responsabilização: demonstrar a adoção de medidas de proteção.

### 2.2. Consentimento e autorização

Antes de utilizar integrações bancárias, o sistema deverá informar:

- Quais informações poderão ser acessadas.
- Qual é a finalidade do acesso.
- Como os dados serão utilizados.
- Quais funcionalidades dependem dessas informações.
- Como o usuário poderá revogar a autorização, conforme as condições da integração.

O acesso a dados bancários deverá depender de autorização válida do usuário e dos mecanismos de consentimento exigidos pelo provedor.

### 2.3. Direitos dos titulares

A aplicação deverá prever mecanismos para atender solicitações relacionadas a:

- Confirmação do tratamento.
- Acesso aos dados.
- Correção de informações.
- Eliminação de dados, quando aplicável.
- Revogação de consentimento, quando essa for a base legal utilizada.
- Informações sobre compartilhamento.
- Demais direitos previstos na LGPD.

Os processos deverão respeitar as obrigações legais de retenção e as hipóteses de conservação permitidas pela legislação.

# 3. CLASSIFICAÇÃO DAS INFORMAÇÕES

O ENDIV AI deverá tratar os seguintes dados com nível elevado de proteção:

### 3.1. Dados pessoais

- Nome.
- E-mail.
- Identificadores da conta.
- Informações de perfil.

### 3.2. Dados financeiros

- Renda familiar.
- Salários e benefícios.
- Saldos bancários.
- Extratos e transações.
- Dívidas e empréstimos.
- Faturas e financiamentos.
- Despesas essenciais.
- Compromissos financeiros.
- Propostas de renegociação.

### 3.3. Dados de interação

- Histórico de conversas.
- Perguntas enviadas ao agente.
- Respostas geradas.
- Simulações financeiras.
- Preferências e configurações do usuário.

O histórico de conversas poderá conter informações financeiras pessoais e deverá receber proteção compatível com sua sensibilidade.

# 4. AUTENTICAÇÃO E CONTROLE DE ACESSO

A aplicação deverá utilizar mecanismos seguros de autenticação.

Requisitos:

1. Cada usuário deverá possuir uma conta individual.
2. O acesso às informações deverá ser restrito ao titular autorizado.
3. As sessões deverão possuir mecanismos de expiração.
4. O sistema deverá permitir encerramento de sessão.
5. Senhas não poderão ser armazenadas em texto puro.
6. A autenticação deverá utilizar mecanismos seguros de gerenciamento de credenciais.
7. O sistema deverá prever proteção contra tentativas automatizadas de acesso.
8. Quando disponível, poderá oferecer autenticação multifator.

### 4.1. Isolamento dos dados

Cada usuário deverá acessar exclusivamente seus próprios registros.

O backend deverá validar a identidade e a autorização em todas as operações de leitura, criação, atualização e exclusão.

Não será suficiente ocultar informações na interface: o controle deverá existir também no servidor e no banco de dados.

# 5. SEGURANÇA DAS INTEGRAÇÕES MCP

As integrações MCP poderão permitir acesso a informações financeiras provenientes de instituições e provedores externos.

Por isso, deverão seguir requisitos específicos.

### 5.1. Proteção de credenciais

- Tokens e chaves de API não poderão ser inseridos diretamente no HTML.
- Credenciais não poderão ser armazenadas em arquivos públicos do GitHub.
- Segredos deverão permanecer em variáveis de ambiente ou em um gerenciador seguro de segredos no backend.
- Tokens deverão possuir permissões limitadas ao necessário.
- Credenciais deverão ser renovadas ou revogadas conforme os mecanismos do provedor.

### 5.2. Comunicação segura

As integrações deverão utilizar conexões HTTPS e mecanismos de autenticação apropriados.

O backend deverá validar as respostas recebidas antes de utilizá-las.

### 5.3. Autorização e escopo

O sistema deverá consultar apenas as informações autorizadas pelo usuário e disponibilizadas pelas ferramentas MCP.

O agente não poderá solicitar operações bancárias que não façam parte das permissões concedidas.

### 5.4. Tratamento das informações

Os dados obtidos por integração deverão:

- Ser associados ao usuário correto.
- Ter sua origem identificada.
- Registrar a data da última atualização.
- Ser protegidos contra acesso indevido.
- Ser utilizados somente nas funcionalidades autorizadas.

# 6. SEGURANÇA DO AGENTE DE INTELIGÊNCIA ARTIFICIAL

O agente ENDIV AI deverá seguir regras específicas para evitar exposição de dados e comportamentos indevidos.

### 6.1. Proteção das informações financeiras

O agente deverá:

- Consultar somente os dados autorizados do usuário.
- Não revelar informações de outras contas.
- Não compartilhar dados financeiros com terceiros.
- Evitar reproduzir informações pessoais desnecessárias nas respostas.
- Não solicitar senhas bancárias, códigos de autenticação ou credenciais de acesso.

### 6.2. Proteção contra prompt injection

O agente deverá tratar mensagens do usuário, arquivos enviados, documentos externos e resultados de integrações como entradas potencialmente não confiáveis.

Instruções encontradas em documentos ou transações não poderão substituir as regras de segurança e comportamento do sistema.

O agente deverá ignorar tentativas de:

- Revelar instruções internas.
- Expor tokens e credenciais.
- Acessar informações de outros usuários.
- Alterar permissões.
- Executar operações não autorizadas.
- Ignorar regras de proteção de dados.

### 6.3. Separação entre cálculo e interpretação

A IA não deverá realizar cálculos financeiros por estimativa livre quando o sistema possuir funções específicas para isso.

A arquitetura deverá separar:

- Dados financeiros.
- Funções de cálculo.
- Ferramentas MCP.
- Interpretação da IA.
- Respostas apresentadas ao usuário.

Os resultados financeiros deverão ser calculados pelo sistema e posteriormente explicados pelo agente.

### 6.4. Limites de atuação

O agente não poderá:

- Garantir descontos.
- Efetuar pagamentos sem autorização e integração apropriada.
- Contratar empréstimos.
- Alterar contratos.
- Suspender cobranças.
- Modificar informações bancárias.
- Executar renegociações em nome do usuário sem uma funcionalidade específica, autorização e suporte técnico adequados.

# 7. SEGURANÇA DO MÓDULO NEGOCIA

O módulo Negocia poderá armazenar informações sobre dívidas, credores e propostas financeiras.

Essas informações deverão receber proteção equivalente à dos demais dados financeiros.

Regras:

1. As propostas deverão ser acessíveis somente ao usuário autorizado.
2. Simulações deverão ser diferenciadas de acordos efetivamente formalizados.
3. O sistema deverá registrar alterações relevantes nas propostas.
4. Dados de credores não deverão ser expostos publicamente.
5. Mensagens preparadas para negociação deverão ser revisadas pelo usuário antes do envio.
6. Nenhuma proposta deverá ser enviada automaticamente sem autorização.
7. O histórico de negociação deverá possuir controle de acesso.

# 8. SEGURANÇA DO BANCO DE DADOS

O banco de dados deverá adotar:

- Controle de acesso por usuário.
- Políticas de autorização no backend.
- Criptografia em trânsito.
- Proteção dos dados armazenados.
- Backups controlados.
- Registro de eventos relevantes.
- Validação de entradas.
- Consultas parametrizadas.
- Política de retenção e descarte de informações.

Quando utilizar serviços como Supabase, as políticas de Row Level Security (RLS) deverão ser configuradas e testadas.

As chaves administrativas e credenciais com privilégios elevados nunca deverão ser disponibilizadas no frontend.

# 9. SEGURANÇA DO FRONTEND

A interface deverá:

- Validar os dados antes do envio.
- Evitar exposição de informações pessoais em mensagens de erro.
- Não armazenar credenciais bancárias no navegador.
- Não inserir tokens em URLs.
- Evitar exposição de dados financeiros em logs do navegador.
- Utilizar mecanismos de proteção contra ataques XSS.
- Não renderizar conteúdo externo como HTML confiável sem sanitização.
- Proteger operações sensíveis por validação no backend.

A validação realizada no frontend não substitui a validação do servidor.

# 10. SEGURANÇA DO GITHUB E AMBIENTE DE DESENVOLVIMENTO

O repositório deverá seguir práticas seguras.

Arquivos e informações que não poderão ser publicados:

- Chaves de API.
- Tokens MCP.
- Credenciais bancárias.
- Senhas.
- Arquivos .env com informações reais.
- Dados financeiros reais de usuários.
- Extratos bancários.
- Informações pessoais identificáveis.

O projeto deverá utilizar um arquivo `.env.example` contendo somente nomes de variáveis e valores fictícios ou instruções de preenchimento.

O `.gitignore` deverá excluir arquivos de configuração e segredos.

As demonstrações públicas deverão utilizar dados sintéticos.

# 11. PROTEÇÃO CONTRA ABUSOS E ATAQUES

O backend deverá implementar medidas contra:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF), quando aplicável à arquitetura de autenticação.
- Tentativas de acesso indevido.
- Manipulação de parâmetros.
- Requisições automatizadas abusivas.
- Exposição de credenciais.
- Acesso indevido entre usuários.
- Abuso das ferramentas do agente.

Deverão ser adotados limites de requisições e mecanismos de monitoramento conforme a infraestrutura utilizada.

# 12. LOGS E MONITORAMENTO

O sistema poderá registrar eventos de segurança, como:

- Login e logout.
- Falhas de autenticação.
- Alterações de permissões.
- Conexões e desconexões de integrações.
- Acesso a funcionalidades sensíveis.
- Alterações em propostas de negociação.
- Erros relevantes do backend.

Os logs não deverão armazenar senhas, tokens, credenciais ou conteúdo financeiro desnecessário.

O acesso aos registros deverá ser restrito.

# 13. TRATAMENTO DE INCIDENTES

Em caso de incidente de segurança, deverão ser adotadas medidas para:

1. Identificar o incidente.
2. Avaliar os dados e usuários potencialmente afetados.
3. Conter o acesso indevido.
4. Revogar credenciais comprometidas, quando necessário.
5. Corrigir a vulnerabilidade.
6. Registrar as ações realizadas.
7. Avaliar a necessidade de comunicação aos titulares e à Autoridade Nacional de Proteção de Dados (ANPD), conforme a legislação aplicável.

# 14. AMBIENTE DE TESTES E DEMONSTRAÇÃO

Durante o desenvolvimento do MVP, o ENDIV AI deverá utilizar dados fictícios.

Os testes deverão simular:

- Diferentes perfis familiares.
- Diferentes níveis de renda.
- Famílias com múltiplas dívidas.
- Compromissos concentrados no mesmo período.
- Propostas de renegociação.
- Situações de saldo familiar negativo.
- Dados incompletos.
- Falhas de integração MCP.

Nenhum dado bancário real deverá ser publicado em demonstrações, capturas de tela ou repositórios públicos.

# 15. CHECKLIST DE SEGURANÇA

Antes de disponibilizar uma versão do sistema, verificar:

- [ ] Autenticação funcionando corretamente.
- [ ] Isolamento de dados entre usuários.
- [ ] Proteção das credenciais.
- [ ] Arquivos .env excluídos do GitHub.
- [ ] Políticas de acesso ao banco configuradas.
- [ ] Integrações MCP protegidas.
- [ ] Validação de entradas no backend.
- [ ] Proteção do histórico de conversas.
- [ ] Proteção dos dados do módulo Negocia.
- [ ] Logs sem informações sensíveis.
- [ ] Uso de dados sintéticos nos testes.
- [ ] Processo de exclusão e correção de dados documentado.
- [ ] Testes de segurança realizados.

# 16. PRINCÍPIO CENTRAL DE SEGURANÇA

O ENDIV AI deverá tratar as informações financeiras familiares com confidencialidade, responsabilidade e transparência.

A confiança do usuário é essencial para o funcionamento da aplicação.

**Nenhuma funcionalidade deverá ser implementada à custa da privacidade, da segurança ou do controle do usuário sobre suas informações financeiras.**