---
tipo: Plano
titulo: "Demo: primeiro ciclo de uso do template de governança"
status: CONCLUÍDO
criado: "2026-07-23 00:00"
concluido: "2026-07-23 14:48"
agentes:
  orquestrador: "Claude Sonnet 5"
  executor: "Claude Sonnet 5"
  auditor: null
autor_humano: "Anderson Henrique"
tarefas:
  - { desc: "Demonstrar o ciclo completo plano -> execução -> conclusão -> commit", status: concluido, data: "2026-07-23 14:48" }
relacionados: ["2026-07-23_1448_demo-onboarding-template_conversa-claude.md"]
news: []
---

# Plano — Demo: primeiro ciclo de uso do template de governança

> **Status**: ATIVO
> **O que é este documento**: Plano de demonstração criado para mostrar, na prática, o ciclo de vida de um plano de trabalho neste template (criação, execução, conclusão e commit validado pelo hook de governança).
> **Elaborado por**: Claude Sonnet 5
> **Por quê**: O autor humano pediu um exemplo real e didático de como usar o fluxo de governança do template recém-instalado.
> **Como usar**: Este arquivo é descartável — pode ser removido após a demonstração, ou mantido como primeiro registro real do projeto.

---

## 1. Mudanças Propostas

### Governança

*   **[NEW]** `9-vers/plan/2026-07-23_Plano_Demo_Onboarding.md` (este arquivo)
*   **[MODIFY]** `9-vers/plan/README.md` (adicionar linha no índice)
*   **[MODIFY]** `NEWS.md` (registrar a decisão)

---

## 2. Cronograma de Tarefas (Checklist)

- [ ] `[ ]` Criar plano com status ATIVO e registrar no índice
- [ ] `[ ]` Marcar como CONCLUÍDO no YAML e no índice
- [ ] `[ ]` Registrar em NEWS.md
- [ ] `[ ]` Commitar e validar com o hook `pre-commit`

---

## 3. Plano de Validação e Verificação

### Verificação Manual
- Rodar `git commit` e confirmar que o hook `hooks/pre-commit` (validate-governance.R) passa sem divergências de status.
