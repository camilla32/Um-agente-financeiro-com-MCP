# MÓDULO — MEU ORÇAMENTO
## ENDIV AI — Assistente Inteligente de Prevenção ao Endividamento Familiar

### 1. Objetivo do módulo

O módulo **Meu Orçamento** permitirá que o usuário visualize a situação financeira da família, acompanhe as modalidades de crédito utilizadas, identifique o comprometimento da renda e saiba quanto dinheiro permanece disponível após o pagamento das dívidas e das demais despesas mensais.

O objetivo é transformar informações financeiras em indicadores simples, permitindo que o ENDIV AI identifique situações de atenção e ajude a família a tomar decisões preventivas.

### 2. Visão geral do orçamento familiar

O painel deverá apresentar:

- Renda familiar mensal total.
- Total das dívidas em aberto.
- Total das parcelas mensais das dívidas.
- Despesas essenciais e demais despesas.
- Renda disponível após o pagamento das dívidas.
- Saldo familiar estimado após todas as despesas.
- Percentual de comprometimento da renda.

### 3. Modalidades de endividamento

O usuário poderá cadastrar e acompanhar suas dívidas por modalidade:

| Modalidade | Informações |
|---|---|
| Cartão de crédito | Saldo devedor, fatura e pagamento mensal |
| Financiamento imobiliário | Saldo devedor e parcela mensal |
| Financiamento de veículos | Saldo devedor e parcela mensal |
| Crédito pessoal | Saldo devedor, juros e parcela |
| Crédito consignado | Saldo devedor e desconto mensal |
| Carnês e crediários | Saldo devedor e parcelas |
| Cheque especial | Valor utilizado e encargos conhecidos |
| Outras dívidas | Descrição e valores |

Cada dívida deverá permitir o registro de:
- Instituição ou credor.
- Modalidade.
- Saldo devedor atual.
- Valor da parcela mensal ou pagamento previsto.
- Taxa de juros, quando conhecida.
- Data de vencimento.
- Quantidade de parcelas restantes, quando aplicável.
- Situação: em dia, atrasada ou quitada.
- Origem da informação: integração MCP ou cadastro manual.

### 4. Indicadores financeiros e cálculos automáticos

O sistema deverá calcular automaticamente os seguintes indicadores:

**4.1. Total de dívidas**

Representa a soma dos saldos devedores de todas as dívidas cadastradas.

Fórmula:

Total de dívidas = soma dos saldos devedores individuais.

**4.2. Total das parcelas mensais**

Representa a soma dos compromissos mensais relacionados às dívidas.

Fórmula:

Total das parcelas = soma das parcelas mensais de todas as dívidas.

O sistema deverá evitar contabilizar duas vezes uma mesma obrigação, especialmente quando ela também aparecer no histórico de transações bancárias.

**4.3. Renda disponível após o pagamento das dívidas**

Mostra quanto da renda familiar permanece depois de considerar as parcelas mensais dos compromissos financeiros.

Fórmula:

Renda disponível após dívidas = renda familiar mensal − total das parcelas mensais das dívidas.

**4.4. Percentual de comprometimento da renda**

Indica quanto da renda familiar está comprometida com o pagamento das dívidas.

Fórmula:

Percentual de comprometimento = (total das parcelas mensais ÷ renda familiar mensal) × 100.

**4.5. Saldo familiar estimado**

Mostra quanto dinheiro permanece depois de descontar as parcelas das dívidas e as demais despesas familiares registradas.

Fórmula:

Saldo familiar estimado = renda familiar mensal − parcelas mensais das dívidas − demais despesas mensais.

As parcelas das dívidas não poderão ser contabilizadas novamente dentro das demais despesas.

### 5. Apresentação visual dos indicadores

A interface deverá apresentar os valores de maneira organizada e intuitiva.

Exemplo ilustrativo:

| Indicador | Valor |
|---|---:|
| Renda familiar mensal | R$ 5.000,00 |
| Total das dívidas em aberto | R$ 35.000,00 |
| Total das parcelas mensais | R$ 2.300,00 |
| Renda disponível após dívidas | R$ 2.700,00 |
| Outras despesas familiares | R$ 1.800,00 |
| Saldo familiar estimado | R$ 900,00 |

O painel deverá destacar visualmente:

- **Renda familiar:** valor total recebido mensalmente pela família.
- **Total das dívidas:** valor ainda devido aos credores.
- **Parcelas mensais:** compromissos financeiros que precisam ser pagos no mês.
- **Renda após dívidas:** valor restante depois das parcelas.
- **Saldo familiar estimado:** valor restante depois de todas as despesas registradas.

Os valores deverão ser atualizados automaticamente quando o usuário inserir, alterar ou quitar uma dívida, modificar a renda ou atualizar suas despesas.

### 6. Radar estatístico do endividamento

O módulo poderá apresentar um painel complementar com dados estatísticos sobre as modalidades de endividamento das famílias brasileiras ou de uma região específica.

Exemplo de indicadores de referência fornecidos pelo usuário:

| Modalidade | Percentual informado |
|---|---:|
| Cartão de crédito | 80,3% |
| Financiamento imobiliário | 16,7% |
| Financiamento de veículos | 11,7% |
| Crédito pessoal | 11,1% |
| Crédito consignado | 6,2% |
| Carnês | 4,8% |

**Regras de apresentação:**

- Os percentuais representam a incidência de cada modalidade na pesquisa de referência, não a participação de cada dívida no total devido.
- Os percentuais não precisam somar 100%, pois uma família pode possuir mais de uma modalidade de dívida.
- Cada conjunto de dados deverá apresentar fonte, instituição responsável, período e abrangência geográfica.
- Os dados deverão ser atualizados somente quando houver uma fonte verificável.
- Os números da pesquisa não deverão ser confundidos com os dados financeiros individuais do usuário.

### 7. Análise inteligente do orçamento pelo agente

O ENDIV AI deverá analisar os dados registrados e responder perguntas como:

- Quanto da renda familiar está comprometida com dívidas?
- Quanto sobra da renda depois do pagamento das parcelas?
- Quanto sobra depois de todas as despesas registradas?
- Qual é o valor total das dívidas da família?
- Quais modalidades representam os maiores compromissos mensais?
- Existem parcelas próximas do vencimento?
- Estamos gastando mais do que recebemos?
- Quais despesas podem ser revistas?
- Como podemos reorganizar nosso orçamento?

O agente deverá apresentar explicações em linguagem simples, com sugestões práticas e sem julgamentos.

### 8. Regras de cálculo e segurança das informações

1. Os cálculos financeiros deverão ser realizados por funções determinísticas do sistema, e não estimados livremente pela IA.
2. A IA será responsável por interpretar os resultados, explicar os indicadores e apresentar orientações.
3. O saldo devedor total não poderá ser subtraído diretamente da renda mensal para calcular o dinheiro disponível.
4. Para calcular a renda após dívidas, deverão ser utilizadas as parcelas e os pagamentos mensais previstos.
5. Para calcular o saldo familiar estimado, deverão ser consideradas também as demais despesas registradas.
6. O sistema deverá impedir a duplicidade de despesas e parcelas.
7. Se a renda familiar não estiver informada ou for igual a zero, os indicadores percentuais não deverão ser calculados.
8. Se houver informações incompletas, o agente deverá informar que o resultado é parcial.
9. O sistema deverá identificar a origem dos dados: integração MCP, cadastro manual ou cálculo do próprio sistema.
10. Os valores simulados deverão ser identificados como simulações, sem serem confundidos com dados reais.

### 9. Diferencial do módulo

O diferencial do Meu Orçamento é não se limitar ao registro de receitas e despesas.

O ENDIV AI deverá conectar renda, dívidas, parcelas e despesas para mostrar a situação financeira familiar de forma integrada.

Com isso, o usuário poderá compreender não apenas quanto deve, mas também quanto de sua renda está comprometida, quanto ainda possui disponível e quais mudanças podem ajudar a recuperar o equilíbrio financeiro.