# ANTHROPOS — Processo BPMN e governança (proposta v0.1)

**Status:** modelo proposto para aprovação, não processo homologado nem autorização de execução. **Referência operacional:** Issue #10 do repositório privado ANTHROPOS; não copiar dados privados para este repositório público.

## Participantes (raias)
- **Direção:** aprova processo, baseline orçamentária, mudanças materiais e gates de produção.
- **PMA-GOV / Orquestração:** recebe demandas, mantém fila, verifica capacidade, orçamento, dependências, eventos e SLA.
- **Equipe IA (Claude/Cursor/ChatGPT):** executa tarefas delimitadas e registra evidências.
- **Qualidade / Segurança:** revisa CI, LGPD, critérios de aceite e evidências independentemente.
- **Finanças / Budget Intelligence:** projeta consumo, concilia realizado, sinaliza desvios e solicita reforecast.

## BPMN — representação de leitura
```mermaid
flowchart TD
 A((Demanda)) --> B[Classificar: empresa, Atlas, produto, correção]
 B --> C[Desenhar processo, escopo, dependências e SLA]
 C --> D{Processo aprovado?}
 D -- Não --> C
 D -- Sim --> E[Budget Intelligence: cenários e teto]
 E --> F{Budget aprovado?}
 F -- Não --> E
 F -- Sim --> G[Registrar baseline e tarefas na fila]
 G --> H{Dependências, WIP, capacidade e gates OK?}
 H -- Não --> I[Esperar evento ou reconciliar por polling]
 I --> H
 H -- Sim --> J[Despachar agente autorizado]
 J --> K[Registrar tokens, custos e evidências]
 K --> L{Mudança material ou EAC acima do teto?}
 L -- Sim --> M[Impacto em orçamento, fila e SLA]
 M --> N{Rebaseline aprovada?}
 N -- Não --> O[Bloquear novos despachos com custo]
 O --> I
 N -- Sim --> G
 L -- Não --> P[CI, revisão independente e aceite]
 P --> Q{Validado?}
 Q -- Não --> R[Retrabalho controlado no orçamento]
 R --> H
 Q -- Sim --> S{Publicação exige gate humano?}
 S -- Sim --> T{Autorizada?}
 T -- Não --> U[Aguardar aprovação]
 U --> T
 T -- Sim --> V[Publicar e monitorar]
 S -- Não --> V
 V --> W[Conciliar realizado, registrar lições e liberar dependentes]
 W --> X((Encerrar ou novo ciclo))
```

## Subprocessos
**SP1 — Intake:** identificar empresa, produto, tipo de estudo, fontes, responsáveis, privacidade e prioridade.  
**SP2 — Desenho:** metodologia, requisitos, jornada, personas, RBAC, dados e entregáveis.  
**SP3 — Budget:** estimar tokens, cotas, preços, custo de ferramentas, retrabalho, contingência e cenários.  
**SP4 — Execução:** fila persistente, eventos, idempotência, lease, WIP e rastreabilidade.  
**SP5 — Validação:** revisão técnica, testes, segurança, metodologia e critérios de aceite.  
**SP6 — Publicação:** aprovação explícita de merge/deploy/produção, publicação, operação e rollback.  
**SP7 — Aprendizado:** projetado × realizado, reforecast, análise da restrição e atualização de SLAs.

## SLA e eventos
- **SLA-PROC:** tempo de análise e aprovação do processo.
- **SLA-BUD:** tempo para estimativa e decisão de orçamento.
- **SLA-DISPATCH:** tempo pronto→despacho, separado por bloqueio real e falha de gatilho.
- **SLA-EXEC:** tempo e custo da execução.
- **SLA-REVIEW:** espera e duração de CI/revisão.
- **SLA-CHANGE:** tempo de análise de mudança, reforecast e reaprovação.
- **SLA-FIN:** atualização de consumo, desvios e teto.
- **SLA-VALID:** tempo total demanda→entrega validada.

Não fixar metas numéricas sem linha de base. Eventos acionam elegibilidade, não concedem permissões; polling é contingência.

## Gates
**G-PROC:** processo aprovado. **G-BUD:** baseline/teto aprovados. **G-EXEC:** capacidade, escopo e custo disponível. **G-VAL:** evidência/CI/revisão. **G-PROD:** autorização específica de publicação. **G-CHANGE:** mudança material aprovada.

## ANTHROPOS — aplicação às fases
F1 Fundação e homologação; F2 Persona Genesis; F3 Atlas Vivo; F4 Persona Intelligence; F5 Integrações. Esta estrutura é uma hipótese de planejamento para estimativa; verificar roadmap e estado real antes de aprovar escopo. A entrega F1-002/PR #14 não constitui validação de toda a F1.
