# DBSCAN na prática em acidentes nas rodovias federais do RN

A [mini-aula em Jupyter](mini_aula_dbscan.ipynb) investiga onde se concentram os acidentes registrados pela Polícia Rodoviária Federal (PRF) no Rio Grande do Norte e como essas concentrações mudam com o raio de vizinhança do DBSCAN. O notebook apresenta a intuição do algoritmo, a análise exploratória dos dados e uma comparação com K-Means.

Projeto de Maria Carolina de Sousa Soares para a disciplina DCA3501 – Ciência de Dados, UFRN, 2026.2.

## Resultados

- Com distância Haversine e `min_samples=5`, a parcela de ocorrências agrupadas subiu de **59,6%** com raio de 0,5 km para **71,0%** com 1 km e **80,9%** com 2 km. A ampliação do raio reuniu concentrações próximas na região de Natal e em Mossoró.
- No teste de 1,5 km, **79 ocorrências** antes classificadas como ruído passaram a integrar grupos. A cobertura subiu **6,24 pontos percentuais** em relação ao raio de 1 km.
- Em coordenadas projetadas em quilômetros, DBSCAN e K-Means produziram 24 grupos cada. Nas mesmas 894 ocorrências agrupadas pelo DBSCAN, a silhueta média foi **0,287** para o DBSCAN e **0,564** para o K-Means.

![Cobertura do DBSCAN para 1 km e 1,5 km, respectivamente 71,01% e 77,25%.](assets/cobertura_dbscan_eps.png)

As concentrações descrevem os registros da PRF no período. Estimar risco por trecho exigiria dados de exposição, como o volume de tráfego.

## Dados

O [CSV incluído no repositório](data/datatran2026.csv) pertence à série nacional de acidentes de 2026 agrupados por ocorrência. O recorte reúne **1.266 registros no RN**, de **1º de janeiro a 31 de outubro de 2026**. O agrupamento usa latitude e longitude. [Dados abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf) · [Dicionário de acidentes](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes)

O notebook verifica o SHA-256 para garantir que a cópia usada é a mesma da análise.

```text
dfde72ae021a44b7f654f7c51a5d3c04ecff7f79ad3fa79bf615a6d63199d76b
```

## Como reproduzir

### Google Colab

Baixe o [notebook](mini_aula_dbscan.ipynb) e envie o arquivo pelo menu **Arquivo → Fazer upload de notebook** no [Google Colab](https://colab.research.google.com/). Use **Ambiente de execução → Executar tudo**. O ambiente com CPU é suficiente. O notebook instala as bibliotecas ausentes e, se o CSV não estiver disponível localmente, baixa a [cópia da análise no Google Drive](https://drive.google.com/file/d/1QUPoYIccjOu-U-A2IBB02_43TLrtZEym/view?usp=sharing).

### JupyterLab

Clone ou baixe o repositório. A partir da raiz, crie um ambiente com Python 3.14. A análise foi reproduzida com a versão 3.14.8.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab mini_aula_dbscan.ipynb
```

No JupyterLab, use **Run → Run All Cells**. O notebook lê o CSV incluído no repositório em `data/datatran2026.csv`.

## Licença

O código do projeto usa a [GNU General Public License v3.0](LICENSE). A seção Dados identifica a origem do CSV.
