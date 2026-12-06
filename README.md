# DBSCAN na prática: acidentes nas rodovias federais do RN

Mini-aula desenvolvida para a disciplina DCA3501 – Ciência de Dados, da UFRN, no semestre 2026.2. O [notebook](mini_aula_dbscan.ipynb) apresenta a intuição do DBSCAN, explora os dados da Polícia Rodoviária Federal (PRF) e investiga onde os acidentes registrados se concentram e como esses grupos mudam com o raio de vizinhança.

## Dados

O [CSV incluído no repositório](data/datatran2026.csv) é da série de acidentes de 2026 agrupados por ocorrência. Cada linha representa um acidente registrado. O recorte analisado reúne **1.266 ocorrências no Rio Grande do Norte**, de **1º de janeiro a 31 de outubro de 2026**. O agrupamento usa latitude e longitude. [Dados abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf) · [Dicionário de acidentes](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes)

## O que os experimentos mostram

- **Raio de vizinhança.** Com distância Haversine e `min_samples=5`, a cobertura subiu de **59,6%** com raio de 0,5 km para **71,0%** com 1 km e **80,9%** com 2 km. A ampliação do raio reuniu concentrações próximas na região de Natal e em Mossoró.
- **DBSCAN e K-Means.** Os dois métodos foram ajustados às mesmas 1.266 ocorrências em coordenadas projetadas em quilômetros e produziram 24 grupos cada. Nas mesmas 894 ocorrências agrupadas pelo DBSCAN projetado, a silhueta média foi **0,287** para o DBSCAN e **0,564** para o K-Means. A silhueta resume a coesão e a separação dos grupos nesse subconjunto.

As concentrações descrevem os registros da PRF no período. Estimar risco por trecho exigiria dados de exposição, como o volume de tráfego.

## Como reproduzir

O notebook foi executado com Python 3.14.8. No terminal, a partir da raiz do repositório, crie um ambiente virtual, instale as bibliotecas e abra o notebook.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy==2.5.5 pandas==3.1.1 matplotlib==3.11.2 scipy==1.18.1 scikit-learn==1.9.1 pyproj==3.8.0
jupyter lab mini_aula_dbscan.ipynb
```

No JupyterLab, selecione o kernel do ambiente e execute todas as células em ordem. O notebook lê o CSV em `data/datatran2026.csv` e exibe o SHA-256. Se baixar o arquivo novamente no portal da PRF, escolha a versão de 2026 **agrupada por ocorrência**, extraia o CSV para esse caminho e compare com o hash da cópia analisada.

```text
dfde72ae021a44b7f654f7c51a5d3c04ecff7f79ad3fa79bf615a6d63199d76b
```

## Licença

[GNU General Public License v3.0](LICENSE)
