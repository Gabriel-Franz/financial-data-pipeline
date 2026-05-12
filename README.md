# financial-data-pipeline
Data engineering pipeline for stock market analysis using Databricks, PySpark, SQL and Delta Lake.

### 📌 Objetivo do Projeto

Este projeto tem como objetivo construir um pipeline de dados em arquitetura multicamadas para processamento e análise de dados financeiros de ações do mercado utilizando:

**AAPL
MSFT
GOOG
AMZN**

O pipeline foi desenvolvido no Databricks utilizando PySpark e SQL para realizar ingestão, transformação, validação e modelagem analítica dos dados.

### 🏗 Arquitetura do Pipeline

    Yahoo Finance API
        ↓
    Bronze Layer
        ↓
    Silver Layer
        ↓
    Gold Layer


## **Bronze**

Camada responsável pela ingestão dos dados brutos via Yahoo Finance API.

## **Silver**

Camada responsável pela limpeza, padronização e validação dos dados.

Validações realizadas:
verificação de nulos
validação de duplicidades
validação de preços negativos
padronização de tipos de dados
documentação das colunas com metadata/comments


## **Gold**

Camada analítica responsável por gerar métricas e insights de negócio.

📊 Análises Desenvolvidas
Performance das ações
cálculo de retorno percentual diário
identificação da melhor e pior performance
análise de volume negociado
Volatilidade das ações
cálculo de volatilidade diária
identificação das ações mais voláteis
resumo analítico de volatilidade

### ⚙ Tecnologias Utilizadas
    Databricks
    PySpark
    SQL
    Delta Lake
    yfinance

### 🧠 Conceitos Aplicados
    arquitetura Bronze / Silver / Gold
    Window Functions
    modelagem analítica
    validação de qualidade dos dados
    Delta Tables
    agregações analíticas
    transformação de dados com PySpark
### 🔍 Exemplo de Window Function Utilizada
LAG(close) OVER (
    PARTITION BY ticker
    ORDER BY date
)

Utilizada para cálculo do retorno percentual diário das ações.

### 📈 Insight Obtido

Durante o período analisado, a ação da AMZN apresentou a maior volatilidade média diária entre as ações avaliadas.

### 📷 Exemplo de Visualização

Adicionar aqui o print do gráfico gerado no Databricks.

### 🚀 Próximos Passos

Evoluir o projeto adicionando:

Azure Data Factory
pipelines automatizados
integração com Data Lake
orquestração de workflows
monitoramento de pipelines

### 👨‍💻 Autor
### 
### Gabriel Franz

