# Changelog

## 1.1.1 — 22/12/2026
- Normas do segregbr: regra das RIDEs corrigida (nome e tipo usam expressões diferentes, de propósito). Evita um falso positivo visto na primeira revisão com o `gemini-3.5-flash`.
- Runbook: histórico de versões da infraestrutura.

## 1.1.0 — 22/12/2026
- Backend padrão passa a ser a API do Gemini com chave, na camada gratuita (`backend: api`), com o modelo `gemini-3.5-flash`.
- Vertex AI mantido como alternativa paga (`backend: vertex`); sem troca automática para o modo pago.
- Sem `GEMINI_API_KEY`, a execução falha antes de chamar qualquer modelo.

## 1.0.0 — 22/12/2026
- Repositório próprio do Gui do Bosque, separado do segregbr.
- Workflow reutilizável de revisão (`review.yml`).
- Projeto Google Cloud próprio (`gui-do-bosque`), com Workload Identity sem chaves.
- Revisor lê só as normas escritas à mão (`knowledge/segregbr.md`); o resumo automático do Drive foi removido.
- Novo formato de parecer: achados com arquivo, linhas, gravidade e sugestão; sem veredito de aprovação.
- Construção da base de conhecimento movida para `legacy/`, sem workflow (desativada por custo).
