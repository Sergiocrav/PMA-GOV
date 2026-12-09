# Lições aprendidas — Fluxo e tempos ociosos

**LL-FLOW-001 — Agendamento não é dependência.** Uma rotina disparada às 10h23 e revisão prevista às 10h40 podem criar espera por desenho do processo. Verificar se havia evento disponível, autorização e capacidade antes de classificá-la como desperdício.

**LL-FLOW-002 — Polling é contingência.** Preferir eventos nativos confiáveis para acionar tarefas elegíveis; manter varredura periódica para reconciliação e recuperação.

**LL-FLOW-003 — Entrega não é validação.** Um PR aberto ou teste relatado deve acionar revisão autorizada, não promover automaticamente a tarefa para VALIDADO.

**LL-FLOW-004 — Restrição governa o fluxo.** Evitar multiplicar tarefas em execução se a revisão/CI/homologação não consegue absorvê-las. Medir vazão de entregas validadas.

**LL-FLOW-005 — Autonomia limitada por gates.** Aceleração é permitida dentro do escopo concedido; custos, segurança e produção permanecem controlados.

Estas lições são generalizações operacionais, não prova de que um orquestrador orientado a eventos já esteja instalado.
