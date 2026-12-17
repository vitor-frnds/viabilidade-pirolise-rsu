# Viabilidade de usinas de pirólise seca de RSU em função do porte municipal

**Modelo de Monte Carlo aplicado a Sapucaia (RJ)**

Repositório do Trabalho de Conclusão de Curso (TCC) de **Vítor Fernandes Reis**,
Engenharia Computacional — Universidade Federal de Juiz de Fora (UFJF),
orientado pelo Prof. Dr. Leonardo Goliatt da Fonseca. Reúne o código-fonte
(Python), os scripts de análise e a monografia (LaTeX).

## Resumo

A coleta e o transporte de Resíduos Sólidos Urbanos (RSU) consomem de 40% a 60%
do orçamento municipal de limpeza urbana. Este trabalho estende um modelo de
otimização de rotas de coleta publicado para o município de Sapucaia (RJ), do
qual o autor e o orientador são coautores. A extensão calcula o custo
operacional além do combustível, caracteriza o resíduo coletado, discute as
tecnologias de destinação final e propõe um modelo de viabilidade de usina de
pirólise seca aplicável a qualquer município, propagando a incerteza por
simulação de Monte Carlo (N = 20.000 combinações de 33 parâmetros). A conclusão
central é que, para municípios de pequeno porte como Sapucaia, a pirólise seca
de RSU só se apresenta como alternativa em consórcio intermunicipal.

## Contexto e artigo-base

O trabalho parte do artigo publicado:

> Soares, S. C. S., **Reis, V. F.**, Bodini, M., Nikitin, N. O., Saporetti,
> C. M., & Goliatt, L. (2026). *A computational optimization approach to reduce
> emissions and fuel costs in waste collection services*. Latin American
> Transport Studies, 4, 100052. <https://doi.org/10.1016/j.latran.2026.100052>

O artigo compara a rota de coleta praticada em Sapucaia (reconstruída via
[OSRM](https://project-osrm.org/)) com uma rota otimizada via
[VROOM](https://github.com/VROOM-Project/vroom), estimando custo de combustível
e emissões de GEE (GHG Protocol). O código do artigo-base vive em um repositório
próprio: [OSRM-Sapucaia](https://github.com/) (MIT). Este TCC não refaz essa
modelagem — reaproveita as distâncias já calculadas e avança sobre três lacunas:

1. **Custo operacional multi-componente** (combustível + manutenção + pneus +
   depreciação), com preço de diesel atualizado;
2. **Classificação do resíduo coletado** por origem e composição gravimétrica;
3. **Compatibilidade tecnológica** da destinação final (pirólise, HTC,
   biodigestão, WtE, aterro) com a escala de geração do município, com o modelo
   de viabilidade da usina de pirólise seca como contribuição central.

## Estrutura do repositório

```
├── README.md
├── LICENSE
├── .gitignore
├── pyproject.toml            # dependências e configuração (uv)
├── uv.lock                   # lockfile do uv
├── app.py                    # interface Streamlit (k-CPP)
├── src/
│   └── wastecpp/             # pacote Python
│       ├── graph_io.py           # download da malha (OSMnx) + componente fortemente conexo
│       ├── points.py             # snap de lat/lon ao nó mais próximo
│       ├── mixed_to_directed.py  # arcos obrigatórios do grafo direcionado
│       ├── balancing.py          # balanceamento de grau (torna o grafo Euleriano)
│       ├── eulerian.py           # circuito Euleriano (Hierholzer)
│       ├── partition.py          # particionamento min-max em N rotas (k-CPP)
│       ├── pipeline.py           # orquestra as etapas acima
│       ├── viz.py                # mapa Folium com as rotas
│       ├── local_meshes.py       # malhas locais pré-baixadas
│       ├── osrm_stub.py          # ponto de extensão para OSRM
│       └── viabilidade_pirolise.py  # modelo de viabilidade da usina de pirólise
├── scripts/                  # scripts de análise e reprodução de resultados
│   ├── download_meshes.py
│   ├── recalculo_custos_sapucaia.py
│   ├── preparar_dados_pirolise.py
│   ├── monte_carlo_pirolise.py
│   └── sensibilidade_premissas.py
├── tests/                    # testes (pytest)
├── data/
│   └── pirolise/             # dados de entrada do modelo (CSVs pequenos)
│       ├── calibracao_km.csv
│       ├── kcpp_escala.csv
│       ├── sapucaia_vizinhos.csv
│       ├── snis_rs2022_municipios.csv
│       └── waw_composicao_paises.csv
└── monografia/               # monografia em LaTeX
    ├── TCC.tex               # arquivo principal
    ├── tcc_modelo.cls        # classe (template UFJF/COPPE)
    ├── referencias.bib       # bibliografia (BibTeX)
    ├── abreviacoes.tex
    ├── ficha-catalografica.pdf
    ├── TCC.pdf               # PDF compilado (versão final)
    ├── capitulos/
    │   ├── introducao.tex
    │   ├── objetivos.tex
    │   ├── referencial_teorico.tex
    │   ├── metodologia.tex
    │   ├── resultados.tex
    │   └── conclusao.tex
    └── figuras/              # figuras (PNG)
```

## Instalação

O projeto usa [`uv`](https://github.com/astral-sh/uv) para gerenciar
dependências (Python ≥ 3.11).

```bash
uv sync
```

## Executar a aplicação (Streamlit)

```bash
uv run streamlit run app.py
```

Na barra lateral: informe o nome do local (ex.: "Sapucaia, Rio de Janeiro,
Brasil"), carregue a malha, clique no mapa para definir garagem (1º clique) e
aterro (2º clique), escolha o número de caminhões e clique em "Otimizar rotas".

> Se o download da malha falhar com erro SSL/certificado
> (`CERTIFICATE_VERIFY_FAILED`), é normalmente um proxy corporativo ou antivírus
> com inspeção SSL. Em "Opções avançadas (rede/SSL)", informe o caminho do
> certificado raiz da empresa (mantém a verificação ligada) ou desligue a
> verificação SSL apenas se confiar na rede atual.

## Rodar os testes

```bash
uv run pytest              # unitários, rápidos, sem rede
uv run pytest -m slow      # integração fim-a-fim, requer internet (OSMnx/Overpass)
```

## Reproduzindo os resultados

Os resultados do TCC são reproduzíveis pelos scripts em `scripts/`:

```bash
uv run python scripts/recalculo_custos_sapucaia.py   # custo multi-componente (Parte 2)
uv run python scripts/preparar_dados_pirolise.py     # prepara entradas do modelo
uv run python scripts/monte_carlo_pirolise.py        # simulação de Monte Carlo (Parte 4)
uv run python scripts/sensibilidade_premissas.py     # análise de sensibilidade (tornado/Spearman)
```

As malhas viárias (`data/meshes/*.graphml`) são re-baixadas com
`scripts/download_meshes.py` e não são versionadas.

## Compilando a monografia (LaTeX)

A monografia usa `pdflatex` + `bibtex` (template UFJF baseado na classe COPPE):

```bash
cd monografia
export PATH="/Library/TeX/texbin:$PATH"   # macOS; ajuste para o seu TeX Live
pdflatex -interaction=nonstopmode -halt-on-error TCC.tex
bibtex TCC
pdflatex -interaction=nonstopmode -halt-on-error TCC.tex
pdflatex -interaction=nonstopmode -halt-on-error TCC.tex
```

## Fontes de dados

- Rota de coleta e distâncias: artigo-base (Soares et al., 2026), via OSRM + VROOM;
- Massa coletada: SNIS (Sistema Nacional de Informações sobre Saneamento), 2022;
- Preço do diesel: ANP (Painel dinâmico de preços de combustíveis);
- Composição do resíduo: Panorama ABRELPE e estudos de gravimetria de municípios de porte comparável.

## Licença

O código está licenciado sob a **MIT License** (mesma licença do repositório do
artigo-base). A monografia (`monografia/`) é de autoria de Vítor Fernandes Reis;
o template `tcc_modelo.cls` e os arquivos de estilo são do template oficial de
TCC da UFJF (COPPE/UFRJ), com licença própria.
