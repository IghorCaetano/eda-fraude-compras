# Capstone de Fraudes

Análise exploratória em Python (pandas, matplotlib, seaborn, scipy) de uma base de ~150 mil compras, em busca de padrões de fraude sem um alvo de investigação definido de antemão.

## O problema

Entender onde e como as fraudes se concentram na base de compras.

A apresentação com o resumo dos achados está em [`Capstone-Fraudes.pptx`](3.reports/figures/Capstone-Fraudes.pptx).

## Os dados

- `compras_marco.xlsx` — compras de março/2020, 76.961 registros.
- `compras_abril.csv` — compras de abril/2020, 73.289 registros.
- `documentos.json` — status de entrega de 3 documentos por compra (150.000 registros).

As três bases foram unificadas (`concat` + `merge`) em um único conjunto com 150.000 compras (após a remoção de 250 duplicatas) e 24 colunas (21 originais e 3 derivadas na limpeza), incluindo:

- `id_compra`, `data_compra`, `valor_compra`, `pais`, `produto`, `categoria_produto`
- `score_1` a `score_10` e `score_fraude_modelo` — scores pré-calculados de um modelo de risco já existente
- `entrega_doc_1`, `entrega_doc_2`, `entrega_doc_3` — se cada um dos 3 documentos foi entregue (1 = sim, 0 = não)
- `fraude` — variável alvo (1 = fraude, 0 = legítima)
- `pais_agrupado`, `dia_semana`, `hora_compra` — atributos derivados na limpeza

Os arquivos de dados não estão neste repositório (veja `.gitignore`) — são fornecidos pelo curso (UNIPDS) como base de exercício. Para rodar o projeto, coloque os arquivos originais em `1.data/raw/`.

## Etapas (notebooks)

| # | Notebook | O que faz |
|---|----------|-----------|
| 1 | `2.notebooks/1-carregamento-dados.ipynb` | Carrega as 3 bases (Excel, CSV, JSON) e unifica em `df_completo` |
| 2 | `2.notebooks/2-limpeza_dados.ipynb` | Corrige tipos, trata nulos e duplicatas, cria `pais_agrupado`, `dia_semana`, `hora_compra` |
| 3 | `2.notebooks/3-analise_univariada.ipynb` | Distribuição de valores, taxa de fraude, distribuição por país |
| 4 | `2.notebooks/4-analise_bivariada.ipynb` | Fraude por valor, por dia/hora, por entrega de documento e por país, correlação entre scores |
| 5 | `2.notebooks/5-teste_hipotese.ipynb` | Teste z para duas proporções: taxa de fraude na madrugada contra o resto do dia |

## Principais descobertas

- **O Brasil tem a maior taxa de fraude** (5,5%, frente a 3,7% na Argentina e 2,5% nos demais países agrupados): concentra 82,2% das fraudes com 74,4% das compras.
- **A taxa de fraude é mais alta na madrugada**: o pico de cada dia da semana ocorre às 2h ou às 3h e vai de 13,8% (domingo) a 27,4% (sexta, 3h), frente à taxa geral de 5%.
- **Essa diferença não é obra do acaso**: das 22h às 5h59, a taxa é de 9,0%, contra 4,6% no resto do dia. O teste de hipótese rejeitou a igualdade entre os dois períodos (p < 0,001), com diferença de 4,4 pontos percentuais (intervalo de 95%: 3,9 a 4,9). A empresa pode usar essa informação para refinar as suas ferramentas e os scores de predição de fraude.
- **O valor exposto à fraude é desproporcional ao volume**: só 5% das compras são fraude, mas isso representa R$ 547.271,12 — ticket médio de R$ 72,97, cerca de 74% maior que o ticket médio das compras legítimas (R$ 41,97).

## Como rodar

Este projeto usa [uv](https://docs.astral.sh/uv/) para gerenciar o ambiente.

```bash
git clone https://github.com/IghorCaetano/eda-fraude-compras.git
cd eda-fraude-compras

uv sync

# abrir os notebooks no VS Code e selecionar o kernel do .venv criado pelo uv
```

## Limitações e próximos passos

- A base é fornecida pelo curso para fins de exercício — os padrões encontrados não devem ser extrapolados para dados reais de produção.
- O recorte da madrugada no teste de hipótese foi escolhido depois de ver a taxa por hora nesta mesma base, o que favorece o resultado. Separando março e abril, a diferença se mantém nos dois meses.
- O modelo de risco existente (`score_fraude_modelo`) só foi comparado com a fraude real pela correlação (0,17) — avaliá-lo com métricas de classificação é o próximo passo natural quando o módulo de Machine Learning da pós começar.
- `score_4` e `score_10` têm correlação alta entre si (0,59) — pode valer investigar se carregam a mesma informação.
- Próximo passo: usar os padrões daqui como base para treinar e avaliar um modelo de classificação de fraude.
