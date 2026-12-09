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
