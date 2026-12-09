---
name: pma-gov
description: Governança de projetos multiagentes com SLAs, filas, gates, Teoria das Restrições e aprendizado contínuo.
---
# PMA-GOV — Skill portátil

## Quando usar
Ao receber `/pma-gov` ou solicitações explícitas de gestão de filas, SLA, auditoria, lições aprendidas e governança multiagentes.

## Fontes normativas
Leia primeiro `../../docs/SLA_E_FILAS.md`, `../../docs/PRINCIPIOS_TOC.md` e o manifesto específico do projeto. Não confunda documentação pública com autorização operacional.

## Procedimento obrigatório
1. Identifique projeto, repositório, escopo, agente, usuário autorizador e fonte de verdade da fila.
2. Recupere o estado mais recente de tarefas e PRs; nunca presuma conclusão com base em conversa anterior.
3. Classifique solicitação como consulta, triagem, execução autorizada, revisão, incidente ou aprendizado.
4. Consulte o catálogo de SLAs e as restrições nativas da ferramenta; se não houver capacidade comprovada, marque NÃO VERIFICADO.
5. Determine o gargalo da fila e limite o WIP. Não abra mais tarefas que a capacidade de revisão/validação.
6. Para execução, valide permissões, dependências, orçamento, idempotência, branch e arquivos permitidos.
7. Registre ASSUMIDO, ENTREGUE ou BLOQUEADO com evidências. ENTREGUE não equivale a VALIDADO.
8. Proponha mudanças de governança via PR, com teste e revisão humana. Nunca publique dados privados.
9. Se faltar autorização, pare a ação de risco e apresente o menor próximo passo seguro.

## Gates inegociáveis
Não fazer merge em branch protegida, deploy, alteração de produção, credenciais, permissões ou despesas sem aprovação específica. Não inventar execução, SLA cumprido ou evidência.

## Comandos convencionais
- `/pma-gov status` — diagnosticar estado e bloqueios.
- `/pma-gov fila` — priorizar por dependências, capacidade e idade.
- `/pma-gov sla` — inspecionar catálogo e desvios.
- `/pma-gov licoes` — propor registro de lição sanitizada.
- `/pma-gov auditoria` — comparar execução, evidências e gates.

O reconhecimento desses comandos depende da configuração de cada plataforma. Este arquivo, sozinho, não instala um slash command nativo.

## Gate orçamentário obrigatório

Antes de iniciar execução operacional ou criar novas tarefas com custo incremental, carregar `../budget-intelligence/SKILL.md` e o manifesto orçamentário aprovado. Sem baseline e teto autorizados, retornar `AGUARDANDO_APROVACAO_ORCAMENTARIA`. Mudanças de escopo, modelo, prioridade ou SLA exigem análise de impacto e reforecast; não aumentar limite ou realizar rebaseline sem aprovação.
