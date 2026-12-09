---
name: budget-intelligence
description: Estimar tokens e custos de times de IA, registrar baseline aprovada, acompanhar realizado e reforecast de mudanças, filas e SLA.
---
# PMA-GOV — Budget Intelligence

## Regra de entrada
Não iniciar execução operacional sem processo aprovado, escopo, estimativa, limite financeiro e autorização explícita. Preparação e simulações sem gasto incremental são permitidas no escopo autorizado.

## Procedimento
1. Ler o manifesto do projeto e o processo aprovado; identificar entregáveis, atividades, dependências, agente/modelo, plataforma, unidade de cobrança, frequência, volume e limites contratuais.
2. Separar **tokens previstos** (input, output, cached, reasoning quando mensurável) de **custo previsto** e de **cota de plano**. Não presumir que assinatura equivale a preço por token ou que tokens internos são observáveis.
3. Para cada tarefa, estimar chamadas × tokens de entrada/saída por chamada × retries, revisões, testes, overhead de contexto e probabilidade de retrabalho. Construir cenário baixo, base e alto com premissas explícitas e intervalo de confiança apenas se houver dados para calibrá-lo.
4. Aplicar preços oficiais vigentes quando verificáveis, por modalidade e modelo, registrando fonte, data, moeda e câmbio. Se não houver tarifa aplicável, marcar CUSTO_NAO_PRECIFICAVEL; nunca inventar valor.
5. Acrescentar custos não-token: ferramentas, execução, armazenamento, CI, agentes, infraestrutura e impostos quando relevantes; evitar dupla contagem.
6. Registrar baseline: versão, orçamento por fase/agente, contingência, teto, alçadas, gatilhos de alerta e aprovação. Sem baseline aprovada: status NAO_AUTORIZADO.
7. Durante execução, coletar uso real somente de fontes disponíveis; separar realizado medido de estimado, consumo incluído em plano de cobrança incremental e compromissos futuros.
8. Calcular variação: realizado − orçamento proporcional ao avanço; custo estimado ao concluir (EAC), custo restante (ETC) e desvio previsto (VAC), declarando método e limitações.
9. Toda mudança de escopo, agente, modelo, tarifa, SLA, prioridade ou dependência cria uma solicitação de mudança com impacto em tokens, custo, prazo, WIP, gargalo e fila. Rebaseline somente após aprovação.
10. Se projeção exceder teto, interromper **novos despachos com gasto incremental** e escalar; não cancelar tarefas já em andamento sem política de segurança e recuperação.

## Controles
Nunca habilitar billing, elevar limite, comprar créditos, mudar assinatura ou acionar API paga sem aprovação específica. Sem acesso a telemetria, registrar REALIZADO_NAO_VERIFICADO. Preservar confidencialidade de prompts, chaves e dados de clientes.

## Saída mínima
ID do orçamento, versão, status do processo, cenário baixo/base/alto, tokens por modalidade, custo por plataforma, contingência, teto, saldo, compromissos, desvios, reforecast, riscos e decisão GO/NO-GO.
