# PMA-GOV — Orçamento preditivo e controle projetado × realizado

**Status:** especificação proposta, não medidor conectado nem autorização de gasto.

## Gate BUDGET-G0
O processo precisa estar aprovado antes de se orçar a execução. Para iniciar: orçamento baseline aprovado, fonte de preço/cota verificada, teto e reserva, alçada de autorização, critérios de bloqueio, rastreabilidade por tarefa e SLA financeiro.

## Fórmulas conceituais
- Tokens previstos por tarefa = número de chamadas × (entrada + saída + overhead) × fator de retrabalho e repetição, com componentes separados e premissas.
- Custo API previsto = Σ(input tokens / 1e6 × preço input + output tokens / 1e6 × preço output + demais modalidades tarifadas). Incluir cache, ferramentas e preços específicos quando aplicáveis.
- Orçamento autorizado = baseline + contingência aprovada, respeitando teto máximo.
- Desvio realizado = custo medido − orçamento proporcional ao avanço; comparar custo total previsto (EAC) à baseline para avaliar desvio ao término.
- EAC = realizado + ETC estimado, com método explícito; VAC = baseline − EAC.

## Estrutura de registro
Projeto, fase, tarefa, responsável, provedor, modelo, modo de cobrança (API/assinatura/cota/crédito), versão de preço, tokens input/output/cache previstos e medidos, chamadas, retries, custo incremental, compromissos, limites, contingência, status e fonte de evidência.

## Cenários e gatilhos
Cenários baixo, base e alto devem considerar volume de contexto, iterações, taxa de falhas, revisão humana, mudanças de modelo e ampliação de escopo. Novas regras de SLA podem alterar frequência de chamadas e WIP; registrar impacto antes da ativação.

Alertas sugeridos para configuração por projeto (não limites universais): 70%, 85% e 100% do teto autorizado, além de EAC maior que baseline ou alteração material de escopo. No teto, bloquear novos despachos com gasto incremental até revisão.

## Gestão integrada de mudanças
Cada solicitação de mudança informa: origem, justificativa, alteração de escopo, novas tarefas, dependências, prioridade, tokens, custo, prazo, capacidade da restrição, WIP, SLA impactado, cenário antes/depois, risco e decisão. Mudanças não aprovadas não substituem baseline.

## Limitações
Não confundir tokens com custo efetivo; assinaturas e limites nativos podem não fornecer telemetria por tarefa. Sem dados de uso e preços atuais, previsões são hipóteses, não faturamento comprovado. Não usar preço fictício em relatórios executivos.
