# Runbook — Gui do Bosque

Última atualização: 22/12/2026 (v1.1.0: API gratuita).

## Infraestrutura

| Peça | Valor |
|---|---|
| Projeto Google Cloud | `gui-do-bosque` (número 624337272246), separado do projeto do Mapa |
| Conta de serviço | `gui-do-bosque@gui-do-bosque.iam.gserviceaccount.com` (papel `roles/aiplatform.user`) |
| Workload Identity | pool `github-pool`, provedor `github-provider`, condição `assertion.repository_owner_id == '179768467'` (organização Afro-Cebrap) |
| Repositórios autorizados | segregbr (ID 1225749243), por `attribute.repository_id` |
| Bucket privado | `gui-do-bosque-biblioteca` (biblioteca bruta; hoje sem uso pelo revisor) |
| GitHub App | secrets `GUI_BOT_APP_ID` e `GUI_BOT_PRIVATE_KEY`, nos repositórios revisados |
| Modelo e backend | `gemini-3.5-flash` pela API do Gemini, camada gratuita (`backend: api`, padrão). O Vertex AI (`backend: vertex`, pago) fica como alternativa. |
| Chave da API | secret `GEMINI_API_KEY` no repositório revisado. A chave é de um projeto do AI Studio **sem faturamento**: se o projeto tiver faturamento, a chave cai na camada paga. |

O Workload Identity e as contas de serviço do Gui são de responsabilidade do Afro. Nenhum Terraform de fornecedor deve mexer neles.

## Adicionar um repositório para revisão

1. Pegar o ID do repositório: `curl -sL https://api.github.com/repos/Afro-Cebrap/<repo> | grep '"id"' | head -1`
2. No Cloud Shell (projeto `gui-do-bosque`):
   ```bash
   gcloud iam service-accounts add-iam-policy-binding \
     gui-do-bosque@gui-do-bosque.iam.gserviceaccount.com \
     --role=roles/iam.workloadIdentityUser \
     --member="principalSet://iam.googleapis.com/projects/624337272246/locations/global/workloadIdentityPools/github-pool/attribute.repository_id/<ID>"
   ```
3. Instalar o GitHub App do Gui no repositório e criar os secrets `GUI_BOT_APP_ID`, `GUI_BOT_PRIVATE_KEY` e `GEMINI_API_KEY`. (O passo 2 só é necessário no modo `vertex`.)
4. Escrever `knowledge/<repo>.md` neste repositório.
5. No repositório, criar `.github/workflows/gui_do_bosque.yml` chamando `review.yml` com `normas: <repo>`.

## Trocar o modelo ou o backend

No workflow do repositório revisado, em `with:`, passar `model: <id>` e, se for o caso, `backend: vertex`. Antes, testar com a chave:

```bash
python3 -c "from google import genai; c=genai.Client(api_key='SUA_CHAVE'); print(c.models.generate_content(model='<id>',contents='Responda só: ok').text)"
```

Só modelos com camada gratuita mantêm o custo zero (conferir em ai.google.dev/gemini-api/docs/pricing). O `gemini-3.1-pro-preview` não tem camada gratuita. Na camada gratuita, o Google pode usar o que é enviado para melhorar os produtos; aqui o código revisado e as normas já são públicos.

## Custos (estimativa de 22/12/2026)

- **Modo padrão (`backend: api`, `gemini-3.5-flash`, camada gratuita): custo zero**, dentro dos limites de uso da camada gratuita (ver aistudio.google.com/rate-limit). Acima do limite, a chamada falha; não é cobrada.
- Os itens abaixo valem para o modo pago (`backend: vertex`).
- Referência no Vertex para modelos Pro preview: US$ 2 por milhão de tokens de entrada e US$ 12 por milhão de saída (até 200 mil tokens de entrada por chamada).
- Revisão de um PR típico: cerca de US$ 0,10. Revisão do `src/` inteiro (disparo manual): cerca de US$ 0,20–0,30.
- Construção antiga da base de conhecimento (`legacy/`): cerca de US$ 5–10 por execução, porque relê a biblioteca inteira (~2 milhões de tokens). **Está desativada e sem workflow. Não reativar sem decisão de orçamento.**
- Só requisições com sucesso são cobradas.
- Há um orçamento com alertas (50%, 90%, 100%) no projeto. Alertas não cortam o gasto.

## Caminhos para custo zero (a avaliar)

- **Camada gratuita da API do Gemini (AI Studio):** sem custo para modelos Flash, com limite de uso; exige uma chave fixa como secret; o Google pode usar os dados enviados, o que pesa pouco aqui porque o código revisado já é público. Modelos Pro não estão na camada gratuita.
- **GitHub Models:** modelos acessíveis de dentro do GitHub Actions com o próprio token do workflow, com cota gratuita para uso leve. Verificar a cota e os modelos disponíveis antes.
- **Modelo aberto em máquina própria:** um runner do GitHub hospedado num computador da equipe, com Ollama. Custo zero de uso, porém mais lento e com revisões mais fracas.
- **Créditos:** programas de créditos do Google Cloud para organizações sem fins lucrativos ou de pesquisa cobrem o gasto sem mudar a arquitetura.
- **Base de conhecimento barata:** construir só quando os documentos mudarem, com modelo Flash e só sobre os textos do projeto (não a biblioteca inteira).

## Histórico da infraestrutura

| Período | Como funcionava |
|---|---|
| até jun/2026 | Dentro do segregbr; API do Gemini com chave (AI Studio, camada gratuita), `gemini-2.5-flash` |
| jun–set/2026 | Dentro do segregbr; Vertex AI no projeto `mapa-da-segregacao`, `gemini-3.1-pro-preview`; resumo semanal do Drive (`guidelines_cache.md`) |
| set–dez/2026 | Parado: o WIF do projeto do Mapa passou a recusar o segregbr (*rejected by the attribute condition*) |
| 22/12/2026 | Repositório próprio; projeto `gui-do-bosque`; normas escritas à mão no lugar do resumo; volta à camada gratuita com `gemini-3.5-flash`; faturamento do projeto `gui-do-bosque` desligado |

## Diagnóstico rápido

| Onde falhou | Causa provável |
|---|---|
| Job "skipped" | O time `gui-do-bosque` não foi pedido como revisor |
| "Authenticate to Google Cloud": *rejected by the attribute condition* | Repositório fora da organização ou condição do provedor alterada |
| "Authenticate…": *getAccessToken denied* | Falta o passo 2 de "Adicionar um repositório" |
| "Run…": *404 / model not found* | Modelo descontinuado: trocar o modelo |
| "Run…": *GEMINI_API_KEY não está definido* | Falta o secret no repositório revisado |
| "Run…": *429 / quota / RESOURCE_EXHAUSTED* | Limite da camada gratuita atingido: esperar ou reduzir o tamanho da revisão |
| "Generate GitHub App Token" | Chave do App trocada ou App desinstalado |
