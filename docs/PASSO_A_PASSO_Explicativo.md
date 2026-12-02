# Passo a Passo Explicativo — Mineração de Dados Eleitorais 2026
## Recorte: Deputados Federais da Região Norte (AC, AM, AP, PA, RO, RR, TO)

**Autora:** Patricia Lima · **Disciplina:** Mineração de Dados Eleitorais (Prof. Rogério Lopes)
**Fonte:** Portal de Dados Abertos do TSE — Eleições 2026 · **Snapshot TSE:** 23/08/2026
**Universo analisado:** 925 candidatos a Deputado Federal nos 7 estados do Norte

---

## Visão geral: como os notebooks se encadeiam

O projeto é um **pipeline** — cada fase usa o resultado da anterior. A **Fase 0** baixa e prepara os dados e salva um dataset limpo (`dados/candidatos_DEPUTADO_FEDERAL_NORTE_2026.csv`); todas as fases seguintes leem esse mesmo arquivo. A ordem é:

**00 → 01 → 02 → 02b → 03 → desafio → 04**

Uma única célula de configuração no topo de cada notebook define o recorte (cargo = Deputado Federal, UF = os 7 estados do Norte). Como o trabalho é uma *região* (7 UFs), a variável `UF` foi estendida para aceitar uma **lista** de siglas, e as seções de comparação "por UF" (que no molde original só rodavam na visão Brasil) passam a comparar os sete estados entre si.

Ferramentas (versões fixadas para reprodutibilidade e compatibilidade com o Colab): numpy 1.26.4, pandas 2.2.3, scikit-learn 1.5.2, scipy 1.13.1, matplotlib/seaborn, **mlxtend 0.23.1** (Apriori) e **pyvis 0.3.2** (grafos).

---

## 00 — Preparação dos dados (`00_preparacao_dados.ipynb`)

**O que faz:** transforma os arquivos brutos do TSE num dataset limpo, com uma linha por candidato.

Passo a passo:
1. **Configuração** — define `CARGO = "DEPUTADO FEDERAL"`, `UF = ["AC","AM","AP","PA","RO","RR","TO"]`, `ANO_ELEICAO = 2026`.
2. **Conferir e descompactar** os dois zips do TSE (`consulta_cand_2026.zip` e `bem_candidato_2026.zip`) que já vêm versionados em `dados/`.
3. **Filtrar** os candidatos pelo cargo e pelas 7 UFs (via `.isin(...)`); para cada candidato, mantém-se o turno mais avançado.
4. **Patrimônio** — cada bem declarado é classificado em categorias (móveis, imóveis, renda fixa/variável, dinheiro, outros), somado em `Total_Bens` e transformado em `Total_Bens_Log` (`log1p`, para comprimir a cauda de valores altíssimos).
5. **Idade** — calculada na data da eleição; remove idades inválidas usando a idade mínima constitucional do cargo (**21 anos** para Deputado Federal).
6. **Salvar** o dataset limpo em `dados/`.

**Resultado:** **925 candidatos** (2 removidos por idade inválida). Distribuição por UF: PA 262, AM 138, RO 132, RR 106, AC 102, TO 98, AP 89.

---

## 01 — Análise descritiva (`01_analise_descritiva.ipynb`)

**O que faz:** conhece os dados "por conta própria", antes de qualquer modelo — distribuições, outliers, proporções e relações.

Seções:
1. **Raio-x da tabela** — tamanho, tipos de coluna e valores ausentes.
2. **Variáveis numéricas** — histogramas, boxplots e quantificação de outliers pela regra do IQR.
3. **Variáveis categóricas** — contagens e proporções (partido, gênero, cor/raça, escolaridade, estado civil).
4. **Dispersão e correlação** — heatmap de correlação e gráficos par a par.
5. **Cruzamentos** — ex.: patrimônio por gênero, por raça, por escolaridade.
6. **Comparação entre UFs** — como os 7 estados diferem em nº de candidatos, idade média, patrimônio e % feminino.

**Retrato do recorte:** idade média **47,7 anos** (21 a 85); **32%** declararam **patrimônio zero**; patrimônio mediano **R$ 143.900** (muito assimétrico, máximo ~R$ 78 mi); escolaridade concentrada em Superior Completo (544) e Médio Completo (202); gênero 560 M / 365 F; cor/raça predominante Parda (489).

---

## 02 — Clusterização (`02_clusterizacao.ipynb`)

**Pergunta:** existem perfis distintos de candidatos combinando **idade, escolaridade e patrimônio**?

O notebook percorre três abordagens:
1. **K-Means Versão 1** — primeira tentativa, com a escolaridade no código bruto do TSE.
2. **K-Means Versão 2** — escolaridade convertida em "anos de estudo" (tratamento correto de variável ordinal), escolhendo `k` por quatro métricas (cotovelo/WCSS, silhouette, Davies-Bouldin, Calinski-Harabasz).
3. **Bisecting K-Means** — implementação manual que começa com todos juntos e vai dividindo em 2; **é o resultado oficial**, fixado em **k = 5**.

Cada abordagem traz **radar** (perfil médio de cada grupo nas 3 variáveis), **dispersões**, **pizzas** de composição demográfica, **ficha técnica** e um **heatmap de desvios** (quanto cada grupo se afasta da média geral).

**Sobre o k = 5:** as métricas favorecem k menores (a silhouette cai suavemente até ~0,41 em k=5), mas fixamos **5** de propósito, para uma **segmentação socioeconômica mais fina** — uma escolha de negócio, assumida e documentada.

**Os cinco clusters (Bisecting k=5), nomeados por perfil socioeconômico:**

| Nome | Nº (%) | Patrimônio (mediana) | Escolaridade | Idade |
|---|---|---|---|---|
| **Prósperos** | 414 (44,8%) | R$ 581 mil | Superior | 49,8 |
| **Batalhadores** | 208 (22,5%) | R$ 240 mil | Médio | 48,7 |
| **Promissores** | 145 (15,7%) | R$ 0 | Superior | 47,6 |
| **Recém-chegados** | 92 (9,9%) | R$ 0 | Médio | 32,6 (mais jovens) |
| **Desassistidos** | 66 (7,1%) | R$ 0 | Fundamental | 52,4 |

> Os grupos do **K-Means (V1 e V2)** também recebem nomes próprios. Como o K-Means divide os prósperos **por idade** (mais velhos = *Prósperos*; mais jovens = *Jovens prósperos – Herdeiros*) e não isola o grupo de baixa escolaridade, seus nomes diferem levemente dos do Bisecting — cada partição reflete o que aquele algoritmo enxergou.

---

## 02b — DBSCAN e Hierárquico (`02_clusterizacao_outros.ipynb`)

**O que faz:** aplica dois algoritmos alternativos sobre a mesma base, para comparar com o K-Means.

1. **Baseline K-Means (k=5)** — só para ter uma referência de silhouette.
2. **DBSCAN** — baseado em densidade; escolhe `eps` pelo gráfico de k-distância e separa "ruído" (pontos que não pertencem a nenhum grupo denso).
3. **Hierárquico (Ward, k=5)** — dendrograma + corte em 5 grupos.
4. **Comparação final** — tabela de silhouette e tabelas cruzadas entre os três algoritmos.

Todos os grupos são nomeados pelo **mesmo vocabulário socioeconômico** (função única de nomeação por perfil), mantendo apenas o **"Ruído"** do DBSCAN e sufixos quando um perfil se repete (ex.: `Desassistidos (2)`).

**Achado importante:** o **DBSCAN é o pior ajuste** aqui — silhouette **0,207** (contra ~0,37 do K-Means), fragmentando a base em ~10 bolsões pequenos + 16% de ruído. Já K-Means, Hierárquico e Bisecting concordam numa leitura de ~5 perfis — sinal de que a estrutura de 5 grupos é real.

---

## 03 — Regras de associação (`03_regras_associacao.ipynb`)

**Pergunta:** que combinações de atributos aparecem juntas com mais frequência que o acaso — em especial, o que caracteriza cada cluster?

Passo a passo:
1. **Reconstrói os clusters** nomeados da Fase 2 (Bisecting k=5).
2. **Monta a "cesta"** — cada candidato vira uma cesta e cada valor de variável categórica vira um item, via one-hot (`SG_PARTIDO=PT`, `DS_GENERO=FEMININO`, `cluster=Prósperos`, …). Resultado: **925 cestas × 87 itens**.
3. **Apriori** encontra os itemsets frequentes e gera regras `A → B` com três métricas: **suporte** (quão comum), **confiança** (quão certeira) e **lift** (quão acima do acaso).
4. **Cuidado metodológico** — suporte pequeno infla o lift; por isso as regras são filtradas por suporte mínimo e olhadas por **maior lift dentro de cada cluster** (senão o grupo majoritário domina a tabela).
5. **Duas visões:** "o que prediz o cluster" (consequente = cluster) e "o que caracteriza quem já é de um cluster" (antecedente = cluster), cada uma exportada como **grafo interativo**.

Observação: as regras de maior lift são, como esperado, do tipo `SG_UF_NASCIMENTO=XX → SG_UF=XX` (candidato concorre no estado onde nasceu) — o próprio notebook discute isso como artefato a filtrar.

---

## Desafio — Gastos de campanha e faixas por quartil (`desafio_gastos_campanha.ipynb`)

**Parte 1 — gasto de campanha como 4ª variável.**
- **Fonte:** conjunto "Prestação de Contas Eleitorais 2026" (sistema IDC), baixado manualmente (o CDN do TSE bloqueia download automatizado) e colocado em `dados/`.
- **Escolha da métrica:** usamos **despesas contratadas** (`VR_DESPESA_CONTRATADA`), porque é a única que traz a chave `SQ_CANDIDATO` para juntar à base; as *despesas pagas* não têm essa chave.
- **Agregação:** soma por candidato → `Total_Gasto_Campanha` e `Total_Gasto_Campanha_Log`. Quem não tem registro = **gasto zero** (a declaração é obrigatória).
- **Cobertura:** 657 dos 925 gastaram algo; mediana de quem gastou ≈ R$ 181 mil.
- **Resposta:** a correlação entre patrimônio (log) e gasto (log) é de apenas **0,36** — gasto de campanha é uma **dimensão distinta** do patrimônio pessoal. Incluindo-o como 4ª variável, a silhouette do K-Means sobe de **0,365 → 0,419**: o eixo "estrutura de campanha" não é redundante.

**Parte 2 — faixas por quartil.**
- Cada variável numérica-driver vira uma versão categórica em quartis (`_Faixa`), para o Apriori poder usá-la como item.
- **Cuidado documentado:** patrimônio e gasto têm muitos empates em **zero**, então `pd.qcut` colapsa faixas (IDADE → 4 faixas; ANOS_ESTUDO → 2; Total_Bens_Log → 3; Total_Gasto_Campanha_Log → 3).
- **Resultado:** regras novas que só existem com a discretização, ex.: *"ANOS_ESTUDO=Q1 + Total_Bens=Q1 → cluster=Recém-chegados"* (lift ≈ 4).

---

## Fase 4 — Detecção de anomalias (`04_deteccao_anomalias.ipynb`)

**O que faz:** ao contrário da Fase 2, **não** remove outliers — as anomalias são o alvo. Usa o algoritmo **Isolation Forest**, que em vez de procurar grupos (como o K-Means) procura diretamente **quem é fácil de "isolar" do resto**: pontos atípicos ficam separados do bloco principal com poucos cortes aleatórios. A fase responde a **duas perguntas diferentes**:

1. **Anomalia global** — esse candidato foge do padrão de toda a base (os 925), não importa o cluster?
2. **Anomalia local (dentro do cluster)** — esse candidato foge do padrão do **próprio grupo**? Alguém pode ser comum na base inteira e ainda assim se destacar dentro do seu cluster.

**Passos do notebook:**

1. **Reconstrói os 5 clusters da Fase 2** (Bisecting K-Means, k=5, mesma semente) para o notebook rodar sozinho.
2. **Como o Isolation Forest funciona** — uma demonstração didática com dados fictícios, inclusive o desenho das partições de **uma única árvore de isolamento** (mostra que pontos atípicos são isolados nos primeiros cortes).
3. **Varredura de `contamination`** — testa vários cortes (2%, 3%, 5%, 8%, `auto`) para escolher quantos candidatos sinalizar; fixa **`contamination=0.05`** (o `auto` marcaria 32% da base, exagerado).
4. **Isolation Forest global** — roda na base inteira e sinaliza **47 candidatos atípicos (5,1%)**; lista os principais e mostra onde caem, em gráficos **2D e 3D interativos** (biblioteca `plotly`, gira/dá zoom dentro do próprio notebook).
5. **Isolation Forest por cluster** — re-padroniza **cada cluster com sua própria média e desvio** (`StandardScaler` por grupo) e roda um Isolation Forest separado por cluster, com piso de 2 candidatos e teto de 50% do grupo. Assim a pergunta vira "isso é estranho **para um Próspero**?", não "para a base toda?". Traz um 3D interativo com **filtro por cluster** (menu suspenso).
6. **Comparação global × por cluster** (tabela cruzada).

**Resultados:** com `contamination=0.05`, o Isolation Forest global marca **47 atípicos** — em geral **combinações raras**: baixa escolaridade (rara numa base majoritariamente superior) e, sobretudo, **baixa escolaridade + patrimônio alto**. A comparação global × por cluster mostra que as duas perguntas **não são a mesma**: **17** candidatos são atípicos nos dois olhares, **30** só na visão global, e **32** só **dentro do próprio cluster** — esses 32 passariam despercebidos numa análise global, mas destoam do seu grupo (ex.: o mais velho entre os Recém-chegados, ou o de maior patrimônio entre os Prósperos).

---

## Os arquivos HTML (grafos interativos das regras)

A Fase 3 gera **dois grafos interativos** (biblioteca `pyvis`), abertos em qualquer navegador:

- **`grafo_regras_cluster.html`** — "o que prediz o cluster". Cada **nó** é um item (`SG_PARTIDO=NOVO`, `cluster=Prósperos`, …); cada **aresta** é uma regra apontando para o cluster. Os nós de cluster ficam **destacados em vermelho**. A **espessura da aresta** é a confiança; passe o mouse para ver confiança, lift e nº de candidatos. Mostra os **5 clusters**.
- **`grafo_regras_antecedente_fixo.html`** — o inverso: parte de cada cluster e mostra o que ele "prediz".

Dois ajustes garantem que funcionem na sua máquina: os grafos são gravados em **UTF-8** (não quebram no Windows com os acentos dos nomes) e o grafo de cluster passou a incluir **todos os cinco grupos** (antes um corte de 20 regras deixava o "Recém-chegados" de fora).

> Dica: se abrir o HTML pelo VS Code e ele aparecer em branco, abra o arquivo direto no navegador (duplo clique) — o conteúdo é o mesmo.

---

## Como rodar

- **Colab (recomendado):** subir a pasta para o Google Drive, montar o Drive e `%cd` para a pasta do projeto; rodar `!pip install -q "mlxtend==0.23.1"` antes das Fases 3 e do desafio (o `plotly` da Fase 4 já vem no Colab).
- **Local (VS Code):** criar o `.venv` a partir do `requirements.txt` (já inclui o `plotly` da Fase 4), registrar o kernel e usar sempre caminhos **relativos** (`dados/...`).
- **Ordem:** 00 → 01 → 02 → 02b → 03 → desafio → 04. Como o CSV da Fase 0 já está salvo, dá para abrir as fases seguintes direto.

---

## Resumo dos cinco perfis (glossário)

- **Prósperos** — têm patrimônio e ensino superior; os mais estabelecidos.
- **Batalhadores** — têm algum patrimônio, mas escolaridade de ensino médio.
- **Promissores** — sem patrimônio declarado, porém com ensino superior.
- **Recém-chegados** — os mais jovens, sem patrimônio, ensino médio.
- **Desassistidos** — menor escolaridade (fundamental), sem patrimônio, mais velhos.

*Relatório gerado a partir da execução dos notebooks; os números conferem com as saídas gravadas em cada `.ipynb`.*
