# Runbook — Gui do Bosque

Última atualização: 22/12/2026.

## Infraestrutura

| Peça | Valor |
|---|---|
| Projeto Google Cloud | `gui-do-bosque` (número 624337272246), separado do projeto do Mapa |
| Conta de serviço | `gui-do-bosque@gui-do-bosque.iam.gserviceaccount.com` (papel `roles/aiplatform.user`) |
| Workload Identity | pool `github-pool`, provedor `github-provider`, condição `assertion.repository_owner_id == '179768467'` (organização Afro-Cebrap) |
| Repositórios autorizados | segregbr (ID 1225749243), por `attribute.repository_id` |
| Bucket privado | `gui-do-bosque-biblioteca` (biblioteca bruta; hoje sem uso pelo revisor) |
| GitHub App | secrets `GUI_BOT_APP_ID` e `GUI_BOT_PRIVATE_KEY`, nos repositórios revisados |
| Modelo | `gemini-3.1-pro-preview` (preview: pode ser descontinuado) |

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
3. Instalar o GitHub App do Gui no repositório e criar os secrets `GUI_BOT_APP_ID` e `GUI_BOT_PRIVATE_KEY`.
4. Escrever `knowledge/<repo>.md` neste repositório.
5. No repositório, criar `.github/workflows/gui_do_bosque.yml` chamando `review.yml` com `normas: <repo>`.

## Trocar o modelo

No workflow do repositório revisado, passar `model: <id do modelo>` em `with:`. Antes, testar no Cloud Shell:

```bash
python3 -c "from google import genai; c=genai.Client(vertexai=True,project='gui-do-bosque',location='global'); print(c.models.generate_content(model='<id>',contents='Responda só: ok').text)"
```

Atenção ao preço do modelo novo antes de trocar.

## Custos (estimativa de 22/12/2026)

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

## Diagnóstico rápido

| Onde falhou | Causa provável |
|---|---|
| Job "skipped" | O time `gui-do-bosque` não foi pedido como revisor |
| "Authenticate to Google Cloud": *rejected by the attribute condition* | Repositório fora da organização ou condição do provedor alterada |
| "Authenticate…": *getAccessToken denied* | Falta o passo 2 de "Adicionar um repositório" |
| "Run…": *404 / model not found* | Modelo descontinuado: trocar o modelo |
| "Generate GitHub App Token" | Chave do App trocada ou App desinstalado |
