# Pasta `dados/`

Coloque aqui os arquivos do TSE (Eleições 2026), **baixados manualmente pelo navegador** (o CDN do TSE bloqueia download automático):

- `consulta_cand_2026.zip` — cadastro de candidatos
- `bem_candidato_2026.zip` — bens declarados
- `prestacao_de_contas_eleitorais_candidatos_2026.zip` — despesas (~134 MB; usado só no desafio)

Fonte: <https://dadosabertos.tse.jus.br/>. Os zips **não são versionados** (ver `.gitignore`). Rode `00_preparacao_dados.ipynb` para gerar o CSV limpo.
