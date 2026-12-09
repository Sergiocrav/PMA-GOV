# ANTHROPOS — Budget preditivo inicial (v0.1, NÃO APROVADO)

**Estado:** ESTIMATIVA HIPOTÉTICA para planejamento; **não é** medição do uso atual, cotação de fornecedores ou autorização de despesa. Baseline aprovada: **nenhuma**. Teto financeiro autorizado por este documento: **nenhum**.

## Unidade e escopo
Programa corporativo multiempresa ANTHROPOS, com fases F1 Fundação, F2 Persona Genesis, F3 Atlas Vivo, F4 Persona Intelligence, F5 Integrações/homologação. Projeção para trabalho **remanescente futuro**, ainda não desconta entregas históricas: conciliar backlog antes de aprovar.

Premissas de simulação: chamadas de IA por fase e médias de tokens de entrada/saída por chamada, sem cache e sem tarifas atribuídas. São hipóteses de dimensionamento, não dados históricos.

| Fase | Chamadas supostas | Input por chamada | Output por chamada | Input total | Output total | Tokens base |
|---|---:|---:|---:|---:|---:|---:|
| F1 | 32 | 12.000 | 3.500 | 384.000 | 112.000 | 496.000 |
| F2 | 55 | 18.000 | 5.500 | 990.000 | 302.500 | 1.292.500 |
| F3 | 45 | 14.000 | 4.500 | 630.000 | 202.500 | 832.500 |
| F4 | 70 | 22.000 | 6.500 | 1.540.000 | 455.000 | 1.995.000 |
| F5 | 48 | 16.000 | 5.000 | 768.000 | 240.000 | 1.008.000 |
| **Total** | **250** | — | — | **4.312.000** | **1.311.000** | **5.624.000** |

## Cenários de demanda
Para modelar variação de volume, contexto e retrabalho, aplicar fatores ilustrativos de 0,7 / 1,0 / 1,5 sobre os tokens base:

- **Baixo:** 3.936.800 tokens.
- **Base:** 5.624.000 tokens.
- **Alto:** 8.436.000 tokens.

Esses fatores não são intervalos estatísticos nem garantias de consumo. Contexto reutilizado, cache, ferramentas, reasoning, retries e faturamento específico podem alterar substancialmente os valores.

## Fórmula financeira (não precificada)
`Custo_API = Σ[(tokens_input / 1e6 × tarifa_input) + (tokens_output / 1e6 × tarifa_output) + cache + ferramentas + outros itens tarifados]`.

Separar por fornecedor, modelo, data de preço, plano contratado e unidade de cobrança. Para assinatura, medir **custo marginal** e **cota/capacidade**, sem converter artificialmente toda execução em custo por token. Para plataformas sem telemetria por tarefa, informar **REALIZADO_NAO_VERIFICADO**.

`Budget_total = custo_IA + CI + infraestrutura + ferramentas + revisão humana + contingência`.

**Contingência proposta para análise:** 20% do custo base calculado, não aprovada. Nenhum valor em R$ pode ser calculado de modo confiável sem tarifas vigentes, plano, uso incluído e câmbio aplicável.

## Projetado × realizado
| Campo | Estado inicial |
|---|---|
| Processo aprovado | PENDENTE |
| Baseline financeira | PENDENTE |
| Tokens projetados base | 5.624.000 (hipótese) |
| Tokens realizados atribuíveis | NÃO VERIFICADOS |
| Custo projetado em BRL | NÃO PRECIFICADO |
| Custo realizado em BRL | NÃO VERIFICADO |
| Compromissos futuros | NÃO VERIFICADOS |
| Saldo disponível | INDETERMINADO |
| GO para novos gastos | **NÃO** |

## Gatilhos de mudança
Toda alteração de escopo, empresa, quantidade de personas, fontes, modelo, número de chamadas, prioridade, SLA ou limite de WIP abre CHANGE REQUEST: orçamento antes/depois, tokens, custo, dependências, capacidade da restrição, prazo, riscos e decisão. A aprovação de processo não equivale à aprovação do budget.

## SLA financeiros propostos
- **SLA-BUD-01:** orçamento aprovado antes de qualquer execução com gasto incremental.
- **SLA-BUD-02:** registrar consumo e fonte de medição após cada entrega, se a plataforma permitir.
- **SLA-BUD-03:** reforecast antes de aceitar mudanças materiais.
- **SLA-BUD-04:** ao atingir teto ou prever EAC superior ao teto, suspender novos despachos que gerem custo incremental e escalar.
- **SLA-BUD-05:** revisão periódica do saldo, das cotas e do backlog elegível, sem confundir agendamento com dependência.

## Próximas evidências necessárias
1. Backlog remanescente real por fase e entregável, com dependências.
2. Lista de agentes/modelos e respectivos planos/limites.
3. Fontes de telemetria disponíveis (API, painel de uso, cota).
4. Tarifas verificadas e custos não-token.
5. Teto financeiro que a Direção deseja aprovar.
6. Critérios de GO/NO-GO para liberar o primeiro lote.

**Gate atual:** NO-GO para execução nova com gasto incremental; GO somente para revisão documental sem gasto incremental dentro das permissões existentes.
