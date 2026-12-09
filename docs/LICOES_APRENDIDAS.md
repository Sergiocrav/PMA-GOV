# Registro público de lições aprendidas

Este arquivo recebe apenas lições **generalizadas e sanitizadas**, sem identificadores de clientes, incidentes confidenciais, segredos, dados pessoais ou logs brutos.

| ID | Lição | Evidência necessária para generalizar | Estado |
|---|---|---|---|
| LL-001 | Um disparo manual não prova que uma agenda automática funciona. | Registro de execução disparada por horário e identificador da tarefa. | Princípio de verificação |
| LL-002 | Acesso de leitura e comentários não implica permissão de push ou abertura de PR. | Teste isolado de cada operação permitida. | Princípio de verificação |
| LL-003 | Uma automação configurada pode estar inativa. | Verificação de estado e execução real. | Princípio de verificação |
| LL-004 | Entrega do agente não equivale a aprovação independente. | CI, revisão e gate registrados. | Princípio de governança |
| LL-005 | A capacidade da etapa mais restritiva limita a vazão sustentável. | Métricas de fluxo e WIP ao longo do tempo. | Hipótese operacional a medir |

## Modelo de inclusão

ID; data; projeto anonimizado; contexto; problema; hipótese causal; ação; resultado observado; evidência; limitações; aplicabilidade; risco; decisão; versão do protocolo que incorporou a lição.

Uma lição proposta não vira regra universal sem revisão, evidência e teste de portabilidade.
