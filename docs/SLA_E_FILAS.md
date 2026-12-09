# Catálogo extensível de SLA e gestão de filas

**Status:** proposta, não mecanismo executável instalado.

## Classes

- **SLA nativo:** restrições e recursos próprios de cada plataforma, que precisam ser verificados na documentação vigente.
- **SLA de fila:** triagem, prioridade, tempo até assumir, dependências e WIP.
- **SLA de execução:** prazo, tentativas, timeouts e entrega de evidências.
- **SLA de revisão:** revisão de código, CI, qualidade e aceite.
- **SLA de governança:** autorização, segurança, custos e GO/NO-GO.
- **SLA de aprendizado:** incidente, causa, ação corretiva e revisão do padrão.

Cada SLA deve registrar ID, versão, proprietário, escopo, gatilho, métrica, meta, exceções, custo permitido, escalonamento e evidência. Metas não medidas são propostas, nunca garantias.

## Fila persistente

Estados recomendados: PENDENTE → ASSUMIDO → EM_EXECUCAO → ENTREGUE → VALIDADO. Exceções: BLOQUEADO, CANCELADO, EXPIRADO, AGUARDANDO_APROVACAO.

Cada tarefa tem ID único, responsável, prioridade, dependências, escopo de arquivos, branch, orçamento, critério de aceite e log de eventos. Evitar reexecução duplicada; tarefas interrompidas exigem reconciliação do estado antes de retry. O estado ENTREGUE não substitui VALIDADO.

## Antecipação

Datas são metas, não barreiras de início. Trabalhos seguintes podem ser preparados antes da data, dentro das permissões já existentes. Passagem formal de fase, merge, deploy, produção, segredos, mudanças de acesso e despesas exigem os gates e autorizações aplicáveis.

## Fluxo orientado a eventos e SLA de atravessamento

**Regra PMA-FLOW-001 — Evento antes do relógio.** Sempre que houver suporte nativo verificado, uma entrega ou mudança de estado aciona a próxima atividade elegível, sem esperar uma rodada periódica. Quando não houver, o polling é contingência documentada.

**Regra PMA-FLOW-002 — Sem dependência, sem espera artificial.** Tarefas independentes podem avançar em paralelo dentro dos limites de WIP, prioridade, capacidade e autorização. Não forçar ocupação de agentes em detrimento da restrição.

**Regra PMA-FLOW-003 — Agendamento para reconciliação.** Rotinas periódicas detectam eventos perdidos, tarefas órfãs, atrasos e bloqueios, sem criar reexecuções duplicadas.

**Regra PMA-FLOW-004 — SLA fim a fim.** Medir tempo de entrada até validação, separando execução, fila, revisão, dependência, autorização e falha de gatilho.

**Regra PMA-FLOW-005 — Capacidade e gates.** A restrição governa a liberação de trabalho; uma entrega não dispensa revisão, CI ou GO/NO-GO.

Ver [Processo antes do projeto](PROCESSO_ANTES_DO_PROJETO.md). A existência desta especificação não comprova integração operacional ou disparo em tempo real.
