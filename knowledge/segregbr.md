# Normas do revisor — Gui do Bosque

Versão 1.2 · 23/12/2026 · mantido à mão pela equipe (não é gerado automaticamente).
Estas normas são a única base de conhecimento do revisor e prevalecem sobre o conhecimento geral do modelo e sobre a literatura.

## 1. O que o segregbr é hoje

- Compêndio de pesquisa em R (ainda não é um pacote) que gera os índices do Mapa da Segregação a partir de `geobr` e `censobr`, para 2010 e 2022.
- Arquitetura medallion: `data/1_bronze`, `data/2_silver`, `data/3_gold`, em parquet. Ambiente fixado com `renv`.
- **Pipeline dos índices:** `src/01_geo_br.R` (setores, municípios, RMs) → `src/02_population.R` (população por cor/raça) → `src/03_mvp_segregation_indices.R`, com as funções em `src/utils/utils_segregation.R`. Saídas na gold:
  - `sf_segregation_indices_<ano>.parquet` (anual, com bairro, distrito e subdistrito);
  - `sf_segregation_indices_all_years.parquet` (todos os anos; o `main.R` tira as colunas de bairro, distrito e subdistrito).
  - Cada município e cada RM tem uma linha com `code_tract == "Total"`, que guarda o índice da unidade; as outras linhas são setores.
- **Funções do Panorama e da imprensa:** `src/utils/utils_panorama.R` (só funções: indicadores derivados, figuras, tabelas, agregação por bairro). Os relatórios `reports/panorama_01.Rmd` e `reports/comms_2026_q4.Rmd` chamam essas funções e leem a gold.
- Índices do pipeline:
  - D multigrupo (Reardon), normalizado pelo índice de Gini–Simpson (I);
  - H de Theil (entropia);
  - exposição e isolamento: branca × negra (pp), branca × amarela, branca × indígena;
  - composição por cor/raça.
- Indicadores derivados em `utils_panorama.R`, calculados a partir das linhas "Total" da gold:
  - Razão de Variância (V);
  - decomposição do H por RM (núcleo, demais municípios, entre municípios);
  - decomposição aninhada do V nacional (regiões → estados → municípios → setores);
  - rankings;
  - marcas ‡ e †;
  - agregação de setores por bairro, distrito ou região administrativa.
- Os índices são a-espaciais por decisão de projeto nesta versão.
- O revisor lê só arquivos `.R`. Os `.Rmd` de `reports/` não são revisados.

## 2. Fora do escopo atual: não cobrar

Estes temas são trabalho futuro decidido pela equipe. O revisor não deve tratá-los como problema do PR. Pode citá-los, no máximo, em uma linha cada no bloco "Fora do escopo atual" do parecer, e só se o código do PR tocar diretamente no assunto.

- Índices espaciais (kernels, matrizes de vizinhança W, Reardon & O'Sullivan), MAUP e análise multiescala.
- Compatibilização de setores entre 2010 e 2022.
- Correções de viés para unidades e grupos pequenos (autocontato, Carrington & Troske, modelos hierárquicos): tema em aberto.
- Centralização, acessibilidade, LISA, quociente locacional, D de dois grupos.
- Levar o V e as decomposições para o pipeline, a gold ou a plataforma: hoje eles existem só em `utils_panorama.R`, por decisão.
- Integração contínua (CI) e bloqueio de merge: ainda não existem no repositório.
- Transformar o compêndio em pacote (funções exportadas, `DESCRIPTION`, documentação roxygen).
- Banco de dados, API e plataforma: ficam em outro repositório (`mapa_da_segregacao`).

## 3. Decisões travadas (seguir, não discutir)

- O D é o índice principal. Rankings de lugares mais e menos segregados usam o D. O H é usado só na decomposição metropolitana, sem ranking por H.
- O código implementa o D multigrupo. O TD e o apêndice apresentam o D binário por razões didáticas. A diferença é conhecida e documentada, não é erro. No D multigrupo não vale a leitura "x% precisariam se mudar".
- Na formulação de diferença de médias: D = Ȳx − Ȳy, sem fator 2; G = 2(Ȳx − Ȳy).
- O índice V chama-se "Razão de Variância (V)". Não usar "índice de separação" nem "S". O V é complementar ao D, e V ≤ D sempre.
- O valor de um setor censitário é a **contribuição** do setor para o índice da unidade (município ou RM), não um índice do setor. As contribuições somam o índice da unidade. Setores de RM aparecem duas vezes (`unit_type` = muni e metro).
- D e H usam cinco grupos (branca, preta, parda, amarela, indígena), para permitir ver pretos e pardos separados. As conclusões tratam de negros = pretos + pardos (`pp`), conforme o Estatuto da Igualdade Racial.
- Percentuais de composição usam como denominador a população das cinco categorias (`n_total`).
- Alvos da cidade-teste para os testes de fórmula: D = 0,4800; G = 0,6400; V = 0,3200; H = 0,2599; R = 0,1934.
- RIDEs: no nome da RM, `REGEX_RIDE_NAME` = `"\\bride\\b"`; no campo de tipo (`type`), `REGEX_RIDE_TYPE` = `"^(raide|ride)"`, de propósito, para pegar também "RAIDE". As duas regras ficam em `src/utils/constants.R` e devem ser usadas sempre com `ignore_case = TRUE`. Comparação sensível a maiúsculas já falhou em silêncio: apontar só se faltar `ignore_case = TRUE`.
- Panorama:
  - municípios com 100 mil habitantes ou mais;
  - "grandes RMs" = 1 milhão ou mais;
  - † = RM com menos de 100 mil habitantes;
  - ‡ = RM com ao menos um município com 10% ou mais de moradores autodeclarados indígenas.

  Os limiares ficam em `mds_config()`, não espalhados no código.
- Bairros, distritos e regiões administrativas são comparados com a cidade pela **composição** (diferença de pontos em % de brancos ou de negros e a razão "vezes"), não pela contribuição ao D ou ao V, que depende do tamanho da área. São Paulo usa distritos; Brasília, regiões administrativas; Goiânia, unidades territoriais.

## 4. Convenção do V (como está implementada)

- No código e na nota metodológica: V = `iso_pp_pp − exp_branca_pp`, com as cinco categorias no denominador da exposição e do isolamento (convenção total).
- A forma clássica de dois grupos, (Pxx − Px)/(1 − Px), dá valores próximos, mas não idênticos, onde há amarelos e indígenas. O TD e o apêndice usam a forma clássica.
- A equipe ainda não registrou a convenção como decisão travada. O revisor **não deve pedir troca de convenção**. Deve apontar como erro qualquer mistura de convenções no código, por exemplo:
  - um V calculado com denominador de dois grupos ao lado de outro com cinco;
  - uma decomposição que não soma o V total.
- A contribuição centrada do setor ao V, `(pp_i/N_pp − br_i/N_br) × (p_i − P_cidade)`, soma o V da cidade. Isso vale para a convenção total.

## 5. Convenções de código

- Caminhos sempre com `here()`. Nunca caminhos absolutos.
- `src/utils/utils_*.R` contém só funções: nada lê dados, desenha ou salva ao ser carregado com `source()`. Os scripts numerados e os relatórios chamam essas funções.
- Em `utils_panorama.R`, figuras e tabelas recebem tudo pelos argumentos (`pd`, tabela de setores, tabela de áreas) e não leem objetos globais. Configurações só por `mds_config()` / `options(mds.config = ...)`.
- Comentários em inglês, e mantidos. Cabeçalhos de seção do RStudio (`# Section ----`). Rótulos de figuras e tabelas em português.
- tidyverse. O pipeline usa `%>%` e `utils_panorama.R` usa `|>`: os dois são aceitos; não exigir troca.
- `sandbox/` não é revisado.

## 6. Débitos conhecidos (não repetir a cada PR)

A equipe já conhece estes pontos e eles estão no inventário de débitos técnicos. Só apontar se o PR **alterar essas linhas** ou **criar um caso novo do mesmo tipo**:

- `coalesce(.x, 0)` nas contagens em `utils_segregation.R` (valores suprimidos por sigilo viram zero; a nota metodológica descreve o comportamento atual).
- `coalesce` para 0 em `iso_*`, `exp_*` e `index_h` não calculáveis.
- Linha "Total" duplicada de Porto Velho na gold, hoje descartada na leitura (`read_indicators()` avisa e descarta).
- Diferença de colunas entre a gold anual e a de todos os anos (bairros).
- Tolerância de 2% no teste de população nacional.
- Testes fora da pasta padrão (`tests/tests/`) e sem CI.

## 7. O que verificar sempre (em ordem de prioridade)

1. **NA e sigilo.** Uso novo de `coalesce(.x, 0)` em contagens ou índices. Preferir NA explícito e uma regra documentada.
2. **Divisão por zero.** Um resultado não calculável não pode virar 0. Deve ficar NA, com o motivo registrado.
3. **Joins, filtros e duplicatas.** Junções ou filtros que perdem ou duplicam setores, municípios ou RMs. Em especial:
   - misturar linhas "Total" com linhas de setor;
   - esquecer o filtro de `year` ou de `unit_type`;
   - somar setores de RM duas vezes.

   Pedir conferência de contagens antes e depois.
4. **Fórmulas.** Conferir contra as seções 3 e 4 e contra os alvos da cidade-teste. As decomposições devem somar o total, como `decompose_h_metro()` já checa com `stopifnot()`. Fórmula nova ou alterada precisa de teste. Uma fórmula duplicada entre `utils_segregation.R` e `utils_panorama.R` deve dar o mesmo resultado.
5. **Limiares e números fixos.** Limiares de população, critérios ‡ e †, anos e códigos IBGE escritos no meio do código, fora de `mds_config()` ou de uma constante nomeada.
6. **Tolerâncias de teste.** Tolerância larga esconde erro. Pedir justificativa.
7. **Reprodutibilidade.** Saídas identificadas por ano e versão dos dados; nada que dependa de arquivo local fora do repositório; leitura da gold pelo caminho de `mds_config()`.
8. **Testes.** Função nova ou alterada deve ter teste com `testthat`, inclusive em `utils_panorama.R`.
