# 🗳️ Mineração de Dados Eleitorais 2026 — Deputados Federais da Região Norte

Pipeline de mineração de dados sobre **dados abertos do TSE**: análise descritiva, clusterização, regras de associação e detecção de anomalias aplicadas aos **925 candidatos a Deputado Federal** de AC, AM, AP, PA, RO, RR e TO.

> **Créditos:** o molde do pipeline (fases 0–4) foi proposto pelo **Prof. Rogério Lopes** na disciplina *Mineração de Dados Eleitorais 2026* (Pós-graduação, Senac DF). Este repositório contém a **adaptação ao recorte Região Norte** (UF como lista, comparação entre os 7 estados), o **desafio de gastos de campanha**, o relatório técnico e a apresentação, de autoria de **[SEU NOME]** e do grupo.

## 🎯 Pergunta de negócio

Existem **perfis socioeconômicos distintos** entre os candidatos? Que combinações de atributos andam juntas? Quem foge do padrão — da base inteira ou do próprio grupo?

## 🔬 Fases

| Fase | Notebook | O que faz |
|---|---|---|
| 0 | `00_preparacao_dados.ipynb` | Filtra cargo/UF, calcula patrimônio e idade, gera CSV limpo |
| 1 | `01_analise_descritiva.ipynb` | Distribuições, outliers, correlações, comparação entre estados |
| 2 | `02_clusterizacao.ipynb` | K-Means e Bisecting K-Means (k = 5) |
| 2b | `02_clusterizacao_outros.ipynb` | DBSCAN e hierárquico |
| 3 | `03_regras_associacao.ipynb` | Apriori (suporte, confiança, lift) + grafos interativos |
| Desafio | `desafio_gastos_campanha.ipynb` | Gasto de campanha como 4ª variável e faixas por quartil |
| 4 | `04_deteccao_anomalias.ipynb` | Isolation Forest global e por cluster |
| 5 | `05_apoio_apresentacao.ipynb` | Reproduz os números dos slides |

## 📈 Principais resultados

- **925 candidatos**: PA 262, AM 138, RO 132, RR 106, AC 102, TO 98, AP 89. Idade média 47,7 anos; **32,2% declararam patrimônio zero**; patrimônio mediano R$ 143.900.
- **5 clusters** (Bisecting K-Means): Prósperos (44,8%), Batalhadores (22,5%), Promissores (15,7%), Recém-chegados (9,9%) e Desassistidos (7,1%). A silhouette favorece k menores; k = 5 foi uma **escolha de negócio** assumida, trocando coesão estatística por granularidade interpretativa.
- **Regras de associação:** 85 itens; as de maior lift (~10) são "nasceu na UF X → concorre na UF X" (artefato discutido no notebook). Após discretizar em quartis, surgem regras como baixa escolaridade + sem patrimônio → *Recém-chegados* (lift 4,03).
- **Gasto de campanha:** correlação com patrimônio (log) de apenas **0,36**; 657 dos 925 candidatos contrataram despesas (mediana R$ 181.072).
- **Anomalias (Isolation Forest, contaminação 5%):** 47 perfis atípicos; **17** nos dois olhares (global e local), 30 só globais e 32 só locais.

## ⚖️ Nota ética e de uso

Os dados são **públicos** (TSE). "Atípico" aqui significa **raridade estatística de combinação de atributos** (ex.: baixa escolaridade com patrimônio alto), **não indício de irregularidade**. Os resultados não devem ser usados para acusar ou classificar pessoas.

## 🗂️ Estrutura

```
├── 00_ … 05_*.ipynb, desafio_gastos_campanha.ipynb
├── dados/      # dados do TSE (não versionados; ver dados/LEIA-ME.md)
├── docs/       # relatório técnico, passo a passo, apresentação, enunciado do desafio
├── grafo_regras_*.html   # grafos interativos das regras
└── requirements.txt
```

## ▶️ Como executar

```bash
git clone https://github.com/
[rafael-santos-232712]
/mineracao-dados-eleitorais-regiao-norte.git
cd mineracao-dados-eleitorais-regiao-norte
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install "mlxtend==0.23.1"   # versões mais novas mudaram association_rules
```

Baixe os dados do TSE (ver `dados/LEIA-ME.md`) e rode os notebooks **na ordem**: 00 → 01 → 02 → 02b → 03 → desafio → 04 → 05. No Colab, use a mesma instalação do `mlxtend`.

## 🛠️ Tecnologias

Python · pandas · scikit-learn · SciPy · mlxtend · pyvis · matplotlib · seaborn · Jupyter

## 📚 Fonte dos dados

Portal de Dados Abertos do TSE — Consulta de Candidatos, Bens de Candidatos e Prestação de Contas, Eleições 2026 (snapshot de 23/08/2026).
