# Projeto Final – Análise de Dados de Viagens a Serviço

## Sobre o Projeto

Este projeto foi desenvolvido como requisito de avaliação da disciplina de **Análise de Dados**.

O objetivo foi construir um pipeline de ETL para extração, tratamento, modelagem e análise de dados de viagens a serviço da Administração Pública Federal, aplicando boas práticas de organização dos dados, modelagem relacional e geração de informações para apoio à tomada de decisão.

Os dados foram armazenados em um banco de dados PostgreSQL seguindo a Arquitetura Medalhão (Raw, Silver e Gold), permitindo a realização de análises exploratórias e a construção de visualizações baseadas em perguntas de negócio.

---

# Objetivos

* Automatizar a extração dos dados disponibilizados em arquivo compactado (.zip);
* Realizar o tratamento e a padronização dos dados;
* Modelar o banco de dados utilizando boas práticas de integridade referencial;
* Construir um pipeline ETL organizado e reutilizável;
* Desenvolver consultas analíticas para responder perguntas de negócio;
* Produzir visualizações que auxiliem na interpretação dos resultados.

---

# Tecnologias Utilizadas

* Python
* PostgreSQL
* SQLAlchemy
* Pandas
* Matplotlib
* Jupyter Notebook
* python-dotenv
* Git
* GitHub

---

# Arquitetura da Solução

O projeto foi estruturado seguindo a Arquitetura Medalhão, composta por três camadas.

## Camada Raw

Responsável pelo armazenamento dos dados exatamente como foram extraídos da fonte original.

Nesta etapa foram realizadas:

* extração automatizada dos arquivos;
* leitura do arquivo compactado (.zip);
* carga dos dados originais no banco de dados.

---

## Camada Silver

Responsável pela limpeza, padronização e modelagem dos dados.

Foram aplicadas as seguintes transformações:

* tratamento de valores nulos;
* conversão de tipos de dados;
* padronização de datas;
* tratamento de valores monetários;
* criação das tabelas relacionais;
* definição de chaves primárias (PK);
* definição de chaves estrangeiras (FK);
* aplicação de restrições (constraints) para garantir a integridade dos dados.

---

## Camada Gold

Responsável pela consolidação das informações utilizadas nas análises.

As consultas analíticas utilizam operações como:

* JOIN;
* GROUP BY;
* SUM;
* AVG;
* COUNT;
* ORDER BY.

Essa camada fornece a base para responder às perguntas de negócio propostas.

---

# Estrutura do Projeto

```text
projeto-final-analise-dados/

├── README.md
├── requirements.txt
├── .gitignore
│
├── sql/
│   └── 0_criar_banco.sql
│
├── scripts/
│   ├── 1_extrair.py
│   └── 2_transformar.py
│
├── notebooks/
│   └── 3_analise.ipynb
│
├── data/
│   ├── Viagem.csv
│   ├── Trecho.csv
│   ├── Pagamento.csv
│   └── Passagem.csv
│
└── images/
```

---

# Pipeline ETL

O processamento dos dados segue as etapas abaixo:

1. Criação da estrutura do banco de dados.
2. Extração automatizada dos arquivos.
3. Carga da camada Raw.
4. Limpeza e transformação dos dados.
5. Carga da camada Silver.
6. Construção da camada Gold.
7. Análise dos dados e geração de visualizações.

---

# Perguntas de Negócio

Durante a análise foram respondidas as seguintes questões:

* Quais órgãos apresentaram os maiores gastos com viagens?
* Quais destinos possuem maior custo médio?
* Qual foi a viagem de maior duração?
* Qual o valor médio por tipo de pagamento?
* Qual meio de transporte foi mais utilizado?
* Quais estados receberam maior número de viagens?
* Quais órgãos concentraram o maior volume de pagamentos?

As consultas SQL, os gráficos e as interpretações detalhadas encontram-se no notebook **3_analise.ipynb**.

---

# Principais Resultados

A análise dos dados permitiu identificar padrões relacionados aos gastos com viagens, meios de transporte utilizados, distribuição geográfica dos deslocamentos e comportamento dos pagamentos.

Os resultados demonstram como a aplicação de técnicas de ETL e modelagem de dados possibilita transformar dados brutos em informações úteis para análise e apoio à tomada de decisão.

---

# Como Executar o Projeto

## 1. Clone o repositório

```bash
git clone https://github.com/carolinecunha-coder/projeto-final-analise-dados.git
```

## 2. Crie um ambiente virtual

```bash
python -m venv venv
```

## 3. Instale as dependências

```bash
pip install -r requirements.txt
```

## 4. Configure o arquivo `.env`

Informe os parâmetros de conexão com o PostgreSQL.

## 5. Execute o projeto

1. Execute o script `0_criar_banco.sql`.
2. Execute `1_extrair.py`.
3. Execute `2_transformar.py`.
4. Abra o notebook `3_analise.ipynb` para realizar as análises.

---

# Visualizações

O projeto apresenta visualizações desenvolvidas a partir da camada Gold, permitindo identificar padrões e tendências dos dados analisados.

Os gráficos possuem títulos, identificação dos eixos e representam os resultados das principais consultas analíticas realizadas.

---

# Melhorias Futuras

* Automatizar o pipeline completo.
* Implementar testes automatizados.
* Containerizar a aplicação com Docker.
* Desenvolver dashboards interativos utilizando Power BI ou Streamlit.
* Automatizar a atualização periódica dos dados.

---

# Autora

**Caroline de Souza Cunha Lopes**

Projeto desenvolvido como requisito da disciplina **Análise de Dados**, aplicando conceitos de ETL, modelagem relacional, SQL, Python e análise exploratória de dados para transformar dados operacionais em informações úteis para apoio à tomada de decisão.




