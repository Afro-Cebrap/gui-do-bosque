# Gui do Bosque 🌳

Agente de IA do Afro-Dados (Afro-Cebrap). Hoje ele revisa código: quando é pedido como revisor num pull request, lê os arquivos R alterados e publica um parecer técnico e metodológico, apoiado nas normas do projeto.

O parecer é de apoio. A decisão sobre cada PR é sempre da equipe.

## Como funciona

- O repositório revisado tem um workflow curto que chama `.github/workflows/review.yml` deste repositório.
- O revisor lê só as normas do repositório revisado, em `knowledge/<nome>.md` (hoje: `knowledge/segregbr.md`). As normas são escritas à mão pela equipe e prevalecem sobre o conhecimento geral do modelo.
- O modelo roda no Vertex AI, no projeto Google Cloud `gui-do-bosque`, com autenticação sem chaves (Workload Identity Federation).
- O comentário no PR é publicado pelo GitHub App do Gui.

## Como usar num repositório

1. Pedir o time `gui-do-bosque` como revisor do PR.
2. Para um teste sem PR: **Actions › Gui do Bosque Code Reviewer › Run workflow**. A revisão aparece no log, no passo "Print Review to Logs".

## Estrutura

```
.github/workflows/review.yml   workflow reutilizável (revisão)
src/gui_bot_script.py          revisor
knowledge/segregbr.md          normas do segregbr
docs/runbook.md                operação: acessos, custos, troca de modelo
legacy/                        construção antiga da base de conhecimento (desativada, sem workflow)
```

## Custo

Cada revisão chama um modelo pago do Vertex AI (centavos de dólar por PR). Ver `docs/runbook.md`.

## Licença

MIT.
