# PMA-GOV — Processo antes do projeto e fluxo orientado a eventos

**Status:** política proposta para revisão e homologação. **Escopo:** projetos que adotem explicitamente este protocolo.

## Princípio central
Primeiro definir o processo; depois automatizar o projeto. Um horário de polling não deve ser confundido com uma dependência real. Uma tarefa elegível pode avançar assim que houver evento, capacidade, autorização e critérios de entrada satisfeitos.

## Modelo de referência
Demanda → triagem → elegibilidade → fila priorizada → execução → evidência/artefato → revisão/CI → gate → entrega validada → aprendizado.

**Evento primário:** criação de tarefa elegível, liberação de dependência, conclusão de job, abertura/atualização de PR, conclusão de CI, revisão, aprovação ou expiração de prazo.

**Reconciliação periódica:** rotina de varredura para eventos perdidos, tarefas órfãs, SLAs vencidos e falhas de integração. Não substitui eventos quando um gatilho nativo confiável estiver disponível.

## Algoritmo de despacho (conceitual)
1. Receber evento autenticado; validar origem, assinatura quando aplicável e idempotency key.
2. Recuperar estado persistente; bloquear duplicidade e verificar se a tarefa já foi assumida/concluída.
3. Confirmar dependências, prioridades, autorização, escopo, custo, janela obrigatória e critérios de entrada.
4. Medir capacidade do recurso restritivo e WIP; selecionar a tarefa elegível de maior valor, sem prejudicar fairness e prazos críticos.
5. Reservar execução por lease com expiração, registrar responsável e emitir despacho para o agente que realmente ofereça gatilho suportado.
6. Persistir início, resultado, artefatos e evidências; marcar ENTREGUE, nunca VALIDADO automaticamente.
7. Acionar revisão/CI por evento; aplicar gates humanos para operações críticas.
8. Ao validar, liberar dependências descendentes e reavaliar a fila.
9. Se a integração não tiver gatilho nativo, manter tarefa PRONTA_AGUARDANDO_DISPARO e usar polling documentado, sem alegar tempo real.

## Tipos de espera
- **Dependência:** tarefa anterior ou insumo obrigatório não concluído.
- **Capacidade:** gargalo, WIP ou orçamento consumido.
- **Autorização:** gate ou consentimento pendente.
- **Agendamento obrigatório:** janela operacional ou limite nativo comprovado.
- **Latência artificial:** tarefa elegível e autorizada sem gatilho disponível ou configurado.

## Medição
Registrar `ready_at`, `dispatched_at`, `started_at`, `delivered_at`, `validated_at` e `blocked_at`, com origem e relógio consistente. Medir tempo pronto→despacho, execução, espera de revisão, tempo total, vazão validada, WIP e bloqueios por causa. Não impor metas numéricas antes de obter linha de base.

## Controles
Nenhum evento autoriza por si só merge, deploy, mudança de permissão, acesso à produção ou gasto. Eventos podem iniciar preparação e revisão permitidas; gates críticos exigem aprovação específica. Evitar loops entre agentes, duplicidade, tempestade de eventos e reprocessamento sem reconciliação.

## Implementação incremental
1. Mapear processo e dependências.
2. Inventariar gatilhos nativos por plataforma; distinguir suportado, não testado e indisponível.
3. Testar eventos em sandbox e comparar com polling.
4. Adotar filas com limites WIP, deduplicação e retry controlado.
5. Medir gargalo real; ajustar o ritmo de liberação segundo Tambor–Pulmão–Corda.
6. Submeter à revisão humana antes de ativar em projeto operacional.
