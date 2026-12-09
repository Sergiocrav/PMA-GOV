# PMA-GOV — Teoria das Restrições (TOC)

**Status:** proposta metodológica v1.3, sujeita a revisão comunitária.

Referência conceitual: Eliyahu M. Goldratt, *The Goal (A Meta)*. Os dois pilares abaixo são uma **adaptação gerencial do PMA-GOV**, não citações literais da obra.

## Dois pilares

1. **Processo antes do projeto:** mapear demanda, fluxo, papéis, entradas, saídas, dependências, SLAs, evidências e gates antes de automatizar.
2. **A restrição governa a vazão sustentável da fila:** otimizar o fluxo de ponta a ponta, não a utilização local de cada agente.

## Cinco passos de focalização

Identificar a restrição → explorá-la → subordinar as demais atividades → elevar sua capacidade (com autorização quando houver custos ou riscos) → reavaliar a restrição.

## Tambor–Pulmão–Corda

- **Tambor:** cadência determinada pela restrição real.
- **Pulmão:** reserva limitada de trabalho pronto para proteger a restrição.
- **Corda:** controlar a liberação de novas tarefas conforme a capacidade do sistema.

## Métricas mínimas

Vazão concluída e validada, tempo de atravessamento, trabalho em andamento (WIP), envelhecimento por estado, bloqueios, retrabalho e cumprimento de SLAs. Gates de segurança e autorização humana não podem ser contornados em nome da vazão.
