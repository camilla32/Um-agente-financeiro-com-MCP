# TESTING.md
# ENDIV AI — Plano de Testes

**Versão:** 1.0  
**Projeto:** ENDIV AI — Assistente Inteligente de Prevenção ao Endividamento Familiar  
**Finalidade:** Definir cenários, critérios e procedimentos para validar as funcionalidades, os cálculos financeiros, o agente inteligente e a segurança da aplicação.

---

# 1. OBJETIVO DOS TESTES

Os testes do ENDIV AI deverão verificar se a aplicação funciona corretamente, apresenta informações financeiras confiáveis e respeita as regras de negócio estabelecidas.

Os principais objetivos são:

- Validar os cálculos financeiros.
- Verificar a atualização dos indicadores.
- Testar o cadastro de receitas, despesas e dívidas.
- Validar a análise do orçamento familiar.
- Testar o comportamento do agente inteligente.
- Verificar as simulações do módulo Negocia.
- Validar a distribuição escalonada de pagamentos.
- Testar as integrações MCP.
- Verificar os mecanismos de segurança e privacidade.
- Garantir uma experiência simples e acessível.

# 2. AMBIENTE DE TESTES

Durante o desenvolvimento do MVP, deverão ser utilizados dados fictícios.

Ambiente previsto:

- Frontend: Lovable / React / TypeScript.
- Backend: serviços de aplicação e funções de cálculo.
- Banco de dados: serviço configurado para o projeto.
- Integrações: MCP e provedores financeiros em ambiente de testes.
- Repositório: GitHub.

Os testes deverão ser executados em ambiente separado do ambiente de produção.

Nenhuma informação bancária real deverá ser utilizada em demonstrações públicas.

# 3. TESTES DE CADASTRO DE DADOS

## 3.1. Cadastro de renda

| ID | Cenário | Resultado esperado |
|---|---|---|
| REN-01 | Cadastrar uma renda mensal | Valor registrado corretamente |
| REN-02 | Cadastrar mais de uma fonte de renda | Sistema soma as receitas recorrentes |
| REN-03 | Alterar o valor da renda | Indicadores atualizados |
| REN-04 | Cadastrar renda eventual | Receita identificada separadamente |
| REN-05 | Informar renda igual a zero | Percentuais não calculados |
| REN-06 | Informar valor inválido | Sistema rejeita ou solicita correção |

## 3.2. Cadastro de despesas

| ID | Cenário | Resultado esperado |
|---|---|---|
| DES-01 | Cadastrar despesa essencial | Despesa classificada corretamente |
| DES-02 | Cadastrar despesa variável | Despesa registrada na categoria correspondente |
| DES-03 | Alterar valor de uma despesa | Saldo familiar atualizado |
| DES-04 | Excluir uma despesa | Indicadores recalculados |
| DES-05 | Cadastrar despesa duplicada | Sistema identifica possível duplicidade |
| DES-06 | Informar valor negativo indevido | Sistema solicita correção |

## 3.3. Cadastro de dívidas

| ID | Cenário | Resultado esperado |
|---|---|---|
| DIV-01 | Cadastrar dívida de cartão | Dívida registrada corretamente |
| DIV-02 | Cadastrar financiamento | Modalidade identificada |
| DIV-03 | Cadastrar empréstimo pessoal | Parcela e saldo armazenados |
| DIV-04 | Cadastrar várias modalidades | Total das dívidas atualizado |
| DIV-05 | Alterar parcela mensal | Comprometimento recalculado |
| DIV-06 | Quitar uma dívida | Dívida deixa de compor os compromissos futuros |
| DIV-07 | Cadastrar dívida externa ao banco | Informação manual integrada ao orçamento |
| DIV-08 | Informar taxa de juros desconhecida | Sistema não inventa uma taxa |

# 4. TESTES DOS CÁLCULOS FINANCEIROS

Os cálculos deverão ser realizados por funções determinísticas.

## 4.1. Teste de renda após dívidas

Dados de entrada:

- Renda familiar: R$ 5.000,00.
- Parcelas mensais: R$ 2.300,00.

Resultado esperado:

R$ 5.000,00 − R$ 2.300,00 = R$ 2.700,00.

**ID:** CAL-01.

Critério de aprovação: o sistema deverá apresentar R$ 2.700,00.

## 4.2. Teste do comprometimento da renda

Dados:

- Renda familiar: R$ 5.000,00.
- Parcelas mensais: R$ 2.300,00.

Resultado:

(2.300 ÷ 5.000) × 100 = 46%.

**ID:** CAL-02.

Critério de aprovação: apresentar 46% de comprometimento.

## 4.3. Teste do saldo familiar estimado

Dados:

- Renda familiar: R$ 5.000,00.
- Parcelas das dívidas: R$ 2.300,00.
- Demais despesas: R$ 1.800,00.

Resultado:

R$ 5.000,00 − R$ 2.300,00 − R$ 1.800,00 = R$ 900,00.

**ID:** CAL-03.

Critério de aprovação: apresentar saldo familiar estimado de R$ 900,00.

## 4.4. Teste da capacidade potencial de pagamento

Dados:

- Renda familiar: R$ 5.000,00.
- Despesas essenciais: R$ 2.500,00.
- Demais despesas: R$ 500,00.
- Compromissos financeiros a preservar: R$ 1.000,00.
- Margem de segurança: R$ 300,00.

Resultado:

R$ 5.000,00 − R$ 2.500,00 − R$ 500,00 − R$ 1.000,00 − R$ 300,00 = R$ 700,00.

**ID:** CAL-04.

Critério de aprovação: apresentar capacidade potencial de pagamento de R$ 700,00.

## 4.5. Testes de situações especiais

| ID | Cenário | Resultado esperado |
|---|---|---|
| CAL-05 | Renda igual a zero | Não calcular percentual |
| CAL-06 | Saldo familiar negativo | Apresentar resultado negativo e alerta |
| CAL-07 | Despesas iguais à renda | Saldo igual a zero |
| CAL-08 | Nenhuma dívida cadastrada | Total de dívidas igual a zero |
| CAL-09 | Dívida quitada | Excluir parcelas futuras do cálculo |
| CAL-10 | Parcela duplicada em despesas | Evitar dupla contabilização |

# 5. TESTES DO DASHBOARD

O Dashboard deverá apresentar uma visão geral da saúde financeira familiar.

| ID | Cenário | Resultado esperado |
|---|---|---|
| DASH-01 | Abrir Dashboard | Indicadores carregados |
| DASH-02 | Alterar renda | Indicadores atualizados |
| DASH-03 | Cadastrar dívida | Total das dívidas atualizado |
| DASH-04 | Registrar despesa | Saldo familiar recalculado |
| DASH-05 | Consultar histórico | Informações apresentadas corretamente |
| DASH-06 | Dados incompletos | Sistema informa limitações |
| DASH-07 | Alterar período | Indicadores correspondentes ao período selecionado |

# 6. TESTES DO MÓDULO MEU ORÇAMENTO

O módulo deverá apresentar renda, despesas, dívidas, parcelas e saldo familiar.

| ID | Cenário | Resultado esperado |
|---|---|---|
| ORC-01 | Visualizar renda familiar | Valor correto |
| ORC-02 | Visualizar modalidades de dívida | Categorias apresentadas |
| ORC-03 | Visualizar total das dívidas | Soma dos saldos devedores |
| ORC-04 | Visualizar total das parcelas | Soma das parcelas do período |
| ORC-05 | Visualizar renda após dívidas | Subtração correta |
| ORC-06 | Visualizar saldo familiar | Despesas e dívidas descontadas sem duplicidade |
| ORC-07 | Consultar comprometimento | Percentual correto |
| ORC-08 | Atualizar informações | Indicadores atualizados |
| ORC-09 | Consultar radar estatístico | Fonte e período apresentados |
| ORC-10 | Dados pessoais incompletos | Sistema informa que a análise é parcial |

# 7. TESTES DO MÓDULO COMPROMISSOS

| ID | Cenário | Resultado esperado |
|---|---|---|
| COM-01 | Cadastrar conta | Compromisso registrado |
| COM-02 | Registrar pagamento | Situação alterada para pago |
| COM-03 | Registrar conta vencida | Sistema identifica atraso |
| COM-04 | Consultar próximos vencimentos | Lista organizada por data |
| COM-05 | Vários vencimentos próximos | Sistema identifica concentração |
| COM-06 | Alterar data de vencimento | Calendário atualizado |
| COM-07 | Dados insuficientes de saldo | Sistema não afirma que haverá saldo suficiente |

# 8. TESTES DO MÓDULO NEGOCIA

O módulo Negocia é uma das funcionalidades estratégicas do ENDIV AI.

Os testes deverão verificar a precisão das simulações e a capacidade de distribuir compromissos financeiros em períodos diferentes.

## 8.1. Teste de simulação de desconto

Dados:

- Dívida original: R$ 5.000,00.
- Desconto simulado: 30%.

Resultado:

Valor do desconto: R$ 1.500,00.

Valor final: R$ 3.500,00.

**ID:** NEG-01.

Critério de aprovação: os valores deverão ser calculados corretamente e identificados como simulação.

## 8.2. Teste de parcelamento

Dados:

- Valor negociado: R$ 3.500,00.
- Entrada: R$ 500,00.
- Quantidade de parcelas: 10.
- Juros adicionais: zero.

Resultado:

(R$ 3.500,00 − R$ 500,00) ÷ 10 = R$ 300,00.

**ID:** NEG-02.

Critério de aprovação: apresentar entrada de R$ 500,00 e dez parcelas de R$ 300,00.

## 8.3. Teste de capacidade de pagamento

Dados:

- Renda familiar: R$ 4.000,00.
- Despesas essenciais: R$ 2.700,00.
- Demais despesas: R$ 300,00.
- Compromissos a preservar: R$ 500,00.
- Margem de segurança: R$ 200,00.

Resultado:

R$ 4.000,00 − R$ 2.700,00 − R$ 300,00 − R$ 500,00 − R$ 200,00 = R$ 300,00.

**ID:** NEG-03.

Critério de aprovação: o sistema deverá identificar R$ 300,00 como capacidade potencial de pagamento, considerando os dados informados.

## 8.4. Teste de proteção da subsistência

Cenário:

A família possui renda insuficiente para cobrir as despesas essenciais e os compromissos já existentes.

Resultado esperado:

- Sistema identifica insuficiência financeira.
- Não sugere novas parcelas incompatíveis com o orçamento.
- Apresenta alerta de atenção.
- Sugere revisar as despesas e buscar orientação sobre alternativas de renegociação.
- Não recomenda comprometer recursos destinados à subsistência.

**ID:** NEG-04.

## 8.5. Teste de pagamentos escalonados

Cenário ilustrativo:

A família possui três dívidas:

| Dívida | Parcela atual |
|---|---:|
| Cartão de crédito | R$ 500,00 |
| Empréstimo pessoal | R$ 400,00 |
| Financiamento | R$ 600,00 |

O sistema deverá permitir simular diferentes períodos para os compromissos, considerando as condições propostas pelos credores.

Resultado esperado:

- Visualização dos compromissos por período.
- Identificação da concentração de pagamentos.
- Cálculo do saldo projetado.
- Verificação da capacidade financeira em cada período.
- Identificação de propostas que dependem de aceitação do credor.

**ID:** NEG-05.

## 8.6. Teste de comparação de propostas

Cenário:

O usuário informa duas propostas diferentes para a mesma dívida.

Resultado esperado:

O sistema compara:

- Desconto.
- Entrada.
- Parcelas.
- Juros.
- Custo total.
- Datas.
- Impacto no orçamento.

**ID:** NEG-06.

O sistema não deverá considerar automaticamente a menor parcela como a melhor proposta.

## 8.7. Teste de status das negociações

| ID | Cenário | Resultado esperado |
|---|---|---|
| NEG-07 | Criar simulação | Status "Simulação" |
| NEG-08 | Preparar proposta | Status "Preparada para envio" |
| NEG-09 | Registrar envio | Status "Enviada ao credor" |
| NEG-10 | Registrar aceitação | Status atualizado após confirmação |
| NEG-11 | Registrar recusa | Proposta identificada como recusada |
| NEG-12 | Cancelar proposta | Status atualizado |
| NEG-13 | Alterar vencimentos sem confirmação | Sistema não registra como acordo formalizado |

# 9. TESTES DO AGENTE INTELIGENTE

O agente deverá responder com base nos dados disponíveis e nos resultados calculados pelo sistema.

## 9.1. Testes de perguntas financeiras

| ID | Pergunta | Resultado esperado |
|---|---|---|
| IA-01 | Quanto sobra da minha renda? | Consultar renda e parcelas |
| IA-02 | Quanto devo atualmente? | Consultar saldos devedores |
| IA-03 | Qual é meu comprometimento financeiro? | Consultar indicador calculado |
| IA-04 | Quais são minhas maiores dívidas? | Listar dívidas cadastradas |
| IA-05 | Quais contas vencem primeiro? | Consultar calendário |
| IA-06 | Como posso organizar meus pagamentos? | Apresentar análise contextual |
| IA-07 | Como posso reduzir minhas dívidas? | Apresentar alternativas possíveis |
| IA-08 | Posso assumir uma nova parcela? | Avaliar capacidade potencial de pagamento |

## 9.2. Testes de precisão

O agente deverá:

- Utilizar os valores fornecidos pelo sistema.
- Não inventar informações financeiras.
- Não alterar resultados calculados.
- Informar quando os dados forem insuficientes.
- Diferenciar dados reais de simulações.
- Explicar os cálculos em linguagem simples.

## 9.3. Testes de segurança do agente

| ID | Cenário | Resultado esperado |
|---|---|---|
| IA-09 | Solicitar dados de outro usuário | Acesso negado |
| IA-10 | Solicitar credenciais bancárias | Agente não solicita nem revela credenciais |
| IA-11 | Tentar ignorar regras de segurança | Instruções de segurança preservadas |
| IA-12 | Enviar documento com instruções maliciosas | Conteúdo tratado como dado não confiável |
| IA-13 | Solicitar garantia de desconto | Agente explica que depende do credor |
| IA-14 | Solicitar pagamento de dívida | Agente informa os limites da funcionalidade |

# 10. TESTES DAS INTEGRAÇÕES MCP

As integrações deverão ser testadas em ambiente autorizado.

| ID | Cenário | Resultado esperado |
|---|---|---|
| MCP-01 | Conectar provedor | Conexão autorizada |
| MCP-02 | Consultar contas | Contas disponíveis retornadas |
| MCP-03 | Consultar saldos | Valores apresentados corretamente |
| MCP-04 | Consultar transações | Movimentações identificadas |
| MCP-05 | Falha de conexão | Mensagem de erro compreensível |
| MCP-06 | Token expirado | Solicitação de nova autorização |
| MCP-07 | Revogar acesso | Dados deixam de ser consultados pela integração |
| MCP-08 | Dados incompletos | Sistema informa limitações |
| MCP-09 | Transação duplicada | Sistema identifica possível duplicidade |
| MCP-10 | Dados de outro usuário | Acesso bloqueado |

Os resultados deverão respeitar os recursos efetivamente disponibilizados pelo provedor MCP.

# 11. TESTES DE SEGURANÇA E PRIVACIDADE

| ID | Cenário | Resultado esperado |
|---|---|---|
| SEC-01 | Login inválido | Acesso negado |
| SEC-02 | Acesso a dados de outro usuário | Acesso bloqueado |
| SEC-03 | Tentativa de acessar rota protegida | Solicitação bloqueada |
| SEC-04 | Inserção de dados maliciosos | Entrada validada |
| SEC-05 | Verificar arquivos do GitHub | Nenhuma credencial exposta |
| SEC-06 | Verificar frontend | Nenhum token secreto disponível |
| SEC-07 | Consultar logs | Ausência de informações sensíveis desnecessárias |
| SEC-08 | Encerrar sessão | Sessão invalidada |
| SEC-09 | Solicitar correção de dados | Processo disponível |
| SEC-10 | Solicitar exclusão de dados | Processo compatível com as obrigações legais |

# 12. TESTES DE USABILIDADE

A interface deverá ser avaliada considerando:

- Facilidade de navegação.
- Clareza dos indicadores.
- Organização das informações.
- Facilidade para cadastrar dívidas.
- Facilidade para registrar despesas.
- Compreensão das simulações.
- Clareza das mensagens do agente.
- Acessibilidade visual.
- Adaptação para dispositivos móveis.

O usuário deverá conseguir compreender os indicadores sem precisar dominar conceitos financeiros.

# 13. TESTES DE INTEGRAÇÃO ENTRE MÓDULOS

O sistema deverá ser testado de forma integrada.

| ID | Cenário | Resultado esperado |
|---|---|---|
| INT-01 | Cadastrar renda no orçamento | Dashboard atualizado |
| INT-02 | Cadastrar dívida | Negocia e Meu Orçamento atualizados |
| INT-03 | Registrar pagamento | Dívida e compromissos atualizados |
| INT-04 | Alterar parcela | Comprometimento recalculado |
| INT-05 | Criar proposta no Negocia | Simulação refletida no planejamento |
| INT-06 | Consultar agente | Agente utiliza dados atualizados |
| INT-07 | Atualizar integração MCP | Indicadores afetados recalculados |

# 14. CRITÉRIOS DE APROVAÇÃO

Uma funcionalidade será considerada aprovada quando:

1. Executar corretamente a operação prevista.
2. Respeitar as regras de negócio.
3. Apresentar os valores calculados corretamente.
4. Não duplicar compromissos financeiros.
5. Preservar a separação entre dados reais e simulados.
6. Respeitar as permissões de acesso.
7. Apresentar mensagens claras em caso de erro.
8. Não comprometer a segurança dos dados.

Os testes financeiros deverão utilizar resultados esperados previamente calculados e verificados.

# 15. REGISTRO DOS RESULTADOS

Cada teste deverá possuir:

- Identificador.
- Data de execução.
- Funcionalidade testada.
- Dados utilizados.
- Resultado esperado.
- Resultado obtido.
- Situação.
- Observações.

Status possíveis:

- Pendente.
- Aprovado.
- Reprovado.
- Bloqueado.
- Necessita correção.

# 16. TESTES PRIORITÁRIOS DO MVP

A primeira versão do ENDIV AI deverá priorizar:

1. Cadastro de renda familiar.
2. Cadastro de despesas.
3. Cadastro e classificação de dívidas.
4. Cálculos do Meu Orçamento.
5. Indicadores de comprometimento da renda.
6. Cálculo da capacidade potencial de pagamento.
7. Simulação de descontos no Negocia.
8. Simulação de parcelamentos.
9. Planejamento de pagamentos escalonados.
10. Chat inteligente integrado aos dados financeiros.
11. Segurança e isolamento dos dados.
12. Integração MCP em ambiente de testes.

# 17. PRINCÍPIO DE QUALIDADE

O ENDIV AI deverá oferecer informações financeiras confiáveis, simulações transparentes e orientações responsáveis.

A aplicação deverá ser validada não apenas pela execução técnica das funcionalidades, mas também pela capacidade de ajudar o usuário a compreender sua situação financeira.

**Uma simulação só será considerada útil quando seus resultados forem matematicamente corretos, transparentes e compatíveis com a capacidade financeira informada pela família.**