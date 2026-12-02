# Relatório Técnico — Mineração de Dados Eleitorais 2026
## Recorte: Deputados Federais da Região Norte (AC, AM, AP, PA, RO, RR, TO)

**Autora:** Patricia Lima · **Disciplina/Projeto:** Prof. Rogério Lopes — "Mineração de Dados Eleitorais 2026"
**Fonte dos dados:** Portal de Dados Abertos do TSE — Eleições 2026 · **Snapshot TSE:** 23/08/2026 19:30:42
**Data de execução:** 20/09/2026

---

## 1. Objetivo e escopo

O projeto replica, para o recorte deste trabalho, o pipeline de mineração de dados que o professor publicou no nível **Brasil / Governador**. O recorte definido foi **cargo Deputado Federal** na **Região Norte** — os sete estados **AC, AM, AP, PA, RO, RR e TO**.

O escopo executado foi **completo**:

- **Fases 0 a 3** do pipeline original (preparação, análise descritiva, clusterização e regras de associação), adaptadas e reexecutadas para o recorte;
- o **desafio complementar** `desafio_gastos_campanha.md` (Partes 1 e 2);
- a **Fase 4 — detecção de anomalias** (Isolation Forest global e por cluster), adaptada ao recorte a partir do notebook do professor.

Todos os notebooks foram executados de ponta a ponta, sem erros, e as saídas (tabelas, gráficos, grafos) foram gravadas dentro dos próprios `.ipynb`.

---

## 2. Ambiente e ferramentas

O trabalho foi executado num ambiente Python isolado, com versões **fixadas** para garantir reprodutibilidade e compatibilidade com o Google Colab (evitando versões muito novas que quebram parte do código):

| Biblioteca | Versão usada | Observação |
|---|---|---|
| numpy | 1.26.4 | |
| pandas | 2.2.3 | |
| scikit-learn | 1.5.2 | K-Means, DBSCAN, IsolationForest |
| scipy | 1.13.1 | clusterização hierárquica |
| matplotlib / seaborn | 3.9.2 / 0.13.2 | gráficos |
| mlxtend | **0.23.1** | Apriori e regras de associação |
| pyvis | 0.3.2 | grafos interativos das regras |

> **Aviso de compatibilidade (importante para o Colab):** as versões mais recentes do `mlxtend` (0.23.2+) mudaram a assinatura de `association_rules`, que passou a exigir o argumento `num_itemsets` — isso **quebra** as Fases 3 e o desafio como estão escritos. Se for rodar no Colab, execute antes das Fases 3/desafio: `!pip install -q "mlxtend==0.23.1"`.

---

## 3. Dados utilizados

Três conjuntos do TSE (todos baixados manualmente pelo navegador, porque o CDN do TSE bloqueia downloads automatizados via firewall Akamai):

1. **`consulta_cand_2026.zip`** — cadastro de candidatos (já estava em `dados/`).
2. **`bem_candidato_2026.zip`** — bens declarados (já estava em `dados/`).
3. **`prestacao_de_contas_eleitorais_candidatos_2026.zip`** — prestação de contas/gastos de campanha (**baixado durante este trabalho** e colocado em `dados/`; ~134 MB), necessário para o desafio.

Todos os arquivos internos são CSV com separador `;`, codificação `latin-1`, e valores monetários no formato brasileiro (`1.234,56`).

---

## 4. Adaptação do molde do professor ao recorte regional

O molde original prevê **uma única UF** (`UF = "SP"`) ou **Brasil inteiro** (`UF = None`). Como este recorte é uma **região com 7 UFs**, foi necessário estender a configuração — de forma documentada e mínima — em todos os notebooks:

- **Variável `UF` como lista.** Passou a aceitar `UF = ["AC","AM","AP","PA","RO","RR","TO"]`. O filtro de candidatos deixou de ser `df['SG_UF'] == UF` e virou `df['SG_UF'].isin(ufs_recorte)`, aceitando tanto string quanto lista.
- **Rótulo do arquivo.** Introduzido `NOME_RECORTE = "NORTE"`; o nome do dataset salvo/lido virou `candidatos_DEPUTADO_FEDERAL_NORTE_2026.csv`. A lógica de nome ficou: `'BRASIL' se UF is None; NOME_RECORTE se UF é lista; a própria sigla se UF é uma string`.
- **Seções "por UF".** No molde, as comparações entre estados só rodavam na visão Brasil (`if UF is None`). Criou-se a variável `mostrar_por_uf = (UF is None) or (é lista com mais de uma UF)` e as seções passaram a rodar também para a região — comparando os 7 estados do Norte entre si.
- **Cesta do Apriori (Fase 3).** Pela mesma lógica, `SG_UF` volta a ser um item da cesta quando há mais de uma UF (na visão de uma única UF ela não discriminaria nada).

Nenhuma outra linha de método foi alterada: os algoritmos, sementes (`SEMENTE = 42`) e critérios permanecem os do professor.

---

## 5. Passo a passo por fase

### Fase 0 — Preparação dos dados (`00_preparacao_dados.ipynb`)

1. Conferência e descompactação dos zips do TSE.
2. Filtro por **cargo = Deputado Federal** e pelas **7 UFs** do Norte; para cada candidato, mantém-se o turno mais avançado.
3. Cálculo do **patrimônio** por candidato: cada bem é classificado em categorias (móveis, imóveis, renda fixa/variável, dinheiro, outros), somado em `Total_Bens` e transformado em `Total_Bens_Log` (`log1p`).
4. Cálculo da **idade** na data da eleição e remoção de idades inválidas usando a idade mínima constitucional do cargo (**21 anos** para Deputado Federal).
5. Gravação do dataset limpo.

**Resultado:** **925 candidatos** (2 removidos por idade inválida, de 927). Distribuição por UF: **PA 262, AM 138, RO 132, RR 106, AC 102, TO 98, AP 89**.

### Fase 1 — Análise descritiva (`01_analise_descritiva.ipynb`)

Exploração sem viés: valores ausentes, distribuições e outliers das variáveis numéricas (boxplots + regra do IQR), contagens das categóricas, correlações e dispersões, e comparação entre os 7 estados.

**Retrato do recorte:** idade média **47,7 anos** (21 a 85); **32,2%** declararam **patrimônio zero**; patrimônio mediano **R$ 143.900** (distribuição muito assimétrica, máximo ~R$ 78 mi). Escolaridade concentrada em **Superior Completo (544)** e **Ensino Médio Completo (202)**. Gênero: **560 M / 365 F**. Cor/raça: **Parda 489, Branca 302, Preta 103, Indígena 26, Amarela 5**.

### Fase 2 — Clusterização (`02_clusterizacao.ipynb`)

Combinando **idade, escolaridade (anos de estudo) e patrimônio (log)**:

- **Versão 1 (K-Means, escolaridade como código bruto)** e **Versão 2 (K-Means, escolaridade convertida em anos de estudo)**, escolhendo `k` por cotovelo + silhouette + Davies-Bouldin + Calinski-Harabasz.
- **Bisecting K-Means** (implementação manual, critério de inércia média), adotado como **resultado oficial** com **k = 5**.

**Métricas de silhouette:** a silhouette favorece k menores (k=2 → 0,556; k=3 → 0,444; k=5 → 0,414). Ainda assim adotou-se **k = 5**, a pedido, para uma **segmentação socioeconômica mais fina** — trocando um pouco de coesão estatística por maior granularidade interpretativa.

**Os cinco clusters (Bisecting k=5), nomeados por perfil socioeconômico** (patrimônio + escolaridade, os dois eixos que os separam):

| Cluster | Nome | Nº (%) | Idade | Escolaridade | Patrimônio (mediana) |
|---|---|---|---|---|---|
| A | **Prósperos** (patrimônio + superior) | 414 (44,8%) | 49,8 | Superior (~16) | R$ 581.180 |
| B | **Batalhadores** (patrimônio + médio) | 208 (22,5%) | 48,7 | Médio (~10) | R$ 240.050 |
| C | **Promissores** (sem bens + superior) | 145 (15,7%) | 47,6 | Superior (~16) | R$ 0 |
| D | **Recém-chegados** (jovens, sem bens) | 92 (9,9%) | 32,6 | Médio (~11) | R$ 0 |
| E | **Desassistidos** (sem bens + fundamental) | 66 (7,1%) | 52,4 | Fundamental (~8) | R$ 0 |

O k=5 divide o bloco *com patrimônio* por escolaridade (A/B) e o bloco *sem patrimônio* em escolarizados (C), jovens (D) e baixa escolaridade (E). As Versões 1 e 2 do K-Means (partições alternativas) também receberam **nomes próprios por perfil** nos notebooks; como o K-Means divide os *prósperos* por idade (veteranos × jovens) em vez de isolar o grupo de baixa escolaridade, seus nomes diferem levemente dos do Bisecting — o que está documentado no notebook.

### Fase 2b — DBSCAN e hierárquico (`02_clusterizacao_outros.ipynb`)

Dois algoritmos alternativos sobre a mesma base, para comparar com o K-Means: **DBSCAN** (com `eps` sugerido pelo gráfico de k-distância) e **clusterização hierárquica** (dendrograma). Servem de contraste — DBSCAN separa núcleo denso de "ruído"; o hierárquico mostra a estrutura de aninhamento.

### Fase 3 — Regras de associação (`03_regras_associacao.ipynb`)

Cada candidato vira uma "cesta" de atributos categóricos (partido, gênero, escolaridade, estado civil, cor/raça, UF de nascimento, **UF** e o **cluster** da Fase 2 (5 grupos)). Aplicou-se **Apriori** e geraram-se regras `A → B` com suporte, confiança e lift.

**Cesta:** 925 candidatos × **85 itens**. As regras de maior lift são, como esperado, do tipo `SG_UF_NASCIMENTO=XX → SG_UF=XX` (lift ~10) — candidato concorre no estado onde nasceu — fenômeno que o próprio notebook discute como artefato a filtrar. Foram geradas também as visões "o que prediz o cluster" e "o que caracteriza quem já é de um cluster", exportadas como grafos interativos (`grafo_regras_cluster.html`, `grafo_regras_antecedente_fixo.html`).

### Desafio — Gastos de campanha e faixas por quartil (`desafio_gastos_campanha.ipynb`)

**Parte 1 — gasto de campanha como 4ª variável.**

- **Escolha da métrica (contratadas × pagas):** inspecionando as colunas, `despesas_contratadas_*` traz a chave **`SQ_CANDIDATO`** (a mesma da Fase 0), enquanto `despesas_pagas_*` **não** traz essa chave (só `SQ_PRESTADOR_CONTAS`). Por isso usou-se **despesas contratadas** — é a única que se junta diretamente à base por candidato, e representa o compromisso financeiro já assumido pela campanha.
- **Agregação:** somou-se `VR_DESPESA_CONTRATADA` por `SQ_CANDIDATO` (dos 7 estados) → `Total_Gasto_Campanha` e `Total_Gasto_Campanha_Log`.
- **Tratamento de ausências:** candidato **sem registro** de despesa = **gasto zero** (a declaração é obrigatória, então ausência = ainda não contratou), tratado com `fillna(0)` e documentado.
- **Cobertura:** **657 dos 925** candidatos gastaram algo (>0); mediana de quem gastou: **R$ 181.072**.

**Resposta da Parte 1:** a correlação entre patrimônio (log) e gasto de campanha (log) é de apenas **0,36** — positiva, mas fraca. **Gasto de campanha é uma dimensão distinta do patrimônio pessoal.** Os grupos com patrimônio (**Prósperos** e **Batalhadores**) gastam mais, mas **não são os únicos**: há candidatos dos três grupos sem patrimônio declarado que contrataram despesas relevantes. Ao incluir o gasto como 4ª variável, a **silhouette sobe de 0,365 (3 variáveis) para 0,419 (4 variáveis)** e os grupos se reorganizam parcialmente — ou seja, o eixo "estrutura de campanha" **não é redundante** com os outros três.

**Parte 2 — faixas por quartil.** Criaram-se versões categóricas (`_Faixa`, quartis Q1–Q4) de cada variável numérica-driver, para que o Apriori possa usá-las como itens.

- **Cuidado documentado com empates:** `pd.qcut` com rótulos fixos **quebra** quando muitos valores repetidos (zeros) colapsam quartis. Usou-se geração dinâmica de rótulos conforme o número real de faixas. Resultado: **IDADE → 4 faixas; ANOS_ESTUDO → 2; Total_Bens_Log → 3; Total_Gasto_Campanha_Log → 3** (as duas últimas colapsam pelos muitos zeros).
- **Regra nova (só possível após a discretização):** ex. `ANOS_ESTUDO_Faixa=Q1 + Total_Bens_Log_Faixa=Q1 → cluster=Recém-chegados` (lift **4,03**), e regras ligando o quartil mais alto de gasto de campanha a **Prósperos**.

### Fase 4 — Detecção de anomalias (`04_deteccao_anomalias.ipynb`)

Diferente da Fase 2, **não** se removem outliers (as anomalias são o alvo). Usa-se o **Isolation Forest** sobre idade, escolaridade e patrimônio (log), respondendo a **duas perguntas distintas**:

- **anomalia global** — foge do padrão de toda a base (925)?
- **anomalia local** — foge do padrão do **próprio cluster**?

Etapas: (i) reconstrução dos 5 clusters da Fase 2 (Bisecting k=5); (ii) demonstração didática do algoritmo, incluindo o desenho das partições de uma única árvore de isolamento; (iii) **varredura de `contamination`** (2%–8% e `auto`) para calibrar o corte, fixado em **5%**; (iv) **Isolation Forest global** (`contamination=0.05`, 200 árvores); (v) **Isolation Forest por cluster**, com `StandardScaler` reajustado **dentro de cada grupo** (piso de 2 candidatos, teto de 50%); (vi) gráficos **3D interativos** (`plotly`) com filtro por cluster.

**Resultados:** o modelo global sinaliza **47 candidatos atípicos (5,1%)** — em geral **combinações raras**: baixa escolaridade (rara numa base majoritariamente de nível superior) e, sobretudo, **baixa escolaridade + patrimônio alto** (ex.: ensino fundamental com patrimônio na casa dos milhões).

**Global × local:** a tabela cruzada mostra que as duas perguntas não coincidem — **17** candidatos são atípicos nos dois olhares, **30** apenas na visão global e **32** apenas **dentro do próprio cluster**. Esses 32 passariam despercebidos numa análise global, mas destoam do grupo a que pertencem (ex.: o de maior patrimônio entre os Prósperos, ou o mais velho entre os Recém-chegados) — evidência de que anomalia local é uma lente complementar, não redundante.

---

## 6. Decisões de analista (para defesa do trabalho)

Três escolhas foram feitas com julgamento e estão justificadas nos notebooks — convém revisá-las:

1. **k = 5 no Bisecting** (definido a pedido, para segmentação socioeconômica mais fina): a silhouette favorece k menores, então troca-se coesão estatística por granularidade interpretativa — é uma escolha de negócio, assumida explicitamente.
2. **Despesas contratadas** (não pagas) como medida de gasto — única com `SQ_CANDIDATO` para o join.
3. **Parâmetros da Fase 4** (contaminação 5%, escolhida por varredura; Isolation Forest global e por cluster) — ajustáveis conforme o rigor desejado.

---

## 7. Como reproduzir

- **Local (VS Code):** criar o `.venv` a partir do `requirements.txt`, registrar o kernel e abrir os notebooks na pasta do projeto (usar caminhos **relativos**, ex. `dados/consulta_cand_2026.zip`).
- **Colab:** abrir cada notebook; rodar `!pip install -q "mlxtend==0.23.1"` antes das Fases 3 e do desafio.
- Ordem: 00 → 01 → 02 → 02b → 03 → desafio → 04. Cada fase lê o CSV salvo pela Fase 0.

---

## 8. Arquivos entregues (na pasta do projeto)

- `00_preparacao_dados.ipynb`, `01_analise_descritiva.ipynb`, `02_clusterizacao.ipynb`, `02_clusterizacao_outros.ipynb`, `03_regras_associacao.ipynb` — Fases 0–3 adaptadas e executadas.
- `desafio_gastos_campanha.ipynb` — desafio (Partes 1 e 2), executado.
- `04_deteccao_anomalias.ipynb` — Fase 4 (Isolation Forest global e por cluster), executada.
- `grafo_regras_cluster.html`, `grafo_regras_antecedente_fixo.html` — grafos interativos das regras.
- `dados/candidatos_DEPUTADO_FEDERAL_NORTE_2026.csv` — dataset "congelado" do recorte.
- `dados/prestacao_de_contas_eleitorais_candidatos_2026.zip` — dados de gasto de campanha (para o desafio).

---

## 9. Limitações e próximos passos

- A coluna de **resultado da eleição** (`DS_SIT_TOT_TURNO`) ainda vem toda nula (a eleição não ocorreu). As seções que preveem "ser eleito" já estão prontas e passarão a rodar quando a Fase 0 for reexecutada com o resultado oficial.
- A régua de outliers por IQR (herdada da Fase 2) **não remove ninguém** neste recorte, porque ~32% de patrimônios zero alargam o IQR — comportamento esperado, apenas registrado.
- **Próximo passo natural:** incluir `Total_Gasto_Campanha_Log` como 4ª dimensão também na Fase 4 (anomalias de *gasto de campanha* são alvo clássico de fiscalização).

---

*Relatório gerado automaticamente a partir da execução dos notebooks; os números conferem com as saídas gravadas em cada `.ipynb`.*
