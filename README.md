# DemandForecast AI — Product Demand Forecasting

[![CI](https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml)

Compare statistical baselines and supervised machine learning to anticipate monthly product demand.

**Business use case:** Inventory planning, replenishment analysis and demand visibility.

## What is implemented

Time-based features, promotion indicators, three historical lags and a three-period moving average; linear regression and random forest compared against a moving-average baseline using MAE and RMSE.

**Stack:** Python, Pandas, scikit-learn, SQLite, SQL.

## Run locally

From the repository root, with an activated Python virtual environment:

```bash
pip install -r requirements.txt
python scripts/generate_data.py
python src/forecast.py
python -m unittest discover -s tests -v
```


**Scope and limitations:** The temporal test uses observed prior demand; this is not a validated multi-month recursive production forecast. Synthetic demonstration data.

[Leia a documentação em português](#português-brasil)

---

## Português (Brasil)

# DemandForecast AI

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Forecasting-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-Models-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-Analytics-4479A1">
  <a href="https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml/badge.svg"></a>
</p>


[![CI](https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/demandforecast-ai/actions/workflows/ci.yml)

Projeto de **previsão de demanda mensal** que compara um baseline simples com modelos supervisionados usando features temporais, lags e média móvel.

## 🎯 Objetivo

Avaliar se modelos de Machine Learning conseguem superar um baseline de média móvel em um cenário de demanda por produto.

## 🛠️ Stack

**Python · Pandas · scikit-learn · SQLite · SQL**

## ⚙️ Feature engineering

O pipeline cria:

- mês do ano;
- índice temporal;
- indicador de promoção;
- `lag_1`, `lag_2` e `lag_3`;
- média móvel dos 3 períodos anteriores.

A separação entre treino e teste respeita a ordem temporal dos dados.

## 📊 Resultados atuais

| Modelo | MAE | RMSE |
|---|---:|---:|
| Linear Regression | **63,49** | **79,47** |
| Random Forest | 80,57 | 95,92 |
| Moving Average 3 | 134,54 | 161,36 |

Neste conjunto, a **Regressão Linear** apresentou o menor erro absoluto médio e superou o baseline de média móvel.

> Os dados são sintéticos e foram criados para estudo e demonstração técnica.

## 📂 Estrutura

```text
demandforecast-ai/
├── data/
│   ├── raw/
│   └── output/
├── scripts/generate_data.py
├── sql/analysis.sql
├── src/forecast.py
├── tests/test_forecast.py
├── requirements.txt
└── README.md
```

## ▶️ Como executar

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/generate_data.py
python src/forecast.py
```

Saídas em `data/output/`:

- `metrics.csv`
- `predictions.csv`
- `forecast.db`

### Testes

```bash
python -m unittest discover -s tests -v
```

## 🧠 O que este projeto demonstra

- séries temporais e prevenção de leakage;
- criação de lags e médias móveis;
- comparação contra baseline;
- avaliação com MAE e RMSE;
- persistência de previsões e métricas em SQLite.

## ⚠️ Limitações

O projeto não utiliza modelos específicos de séries temporais, intervalos de confiança, variáveis externas complexas ou backtesting em múltiplas janelas. A proposta é demonstrar uma abordagem simples, reproduzível e comparável.

---

Desenvolvido por **Eduardo de Toledo Dias**.

[Portfólio](https://dudxzz-25.github.io/portfolio-web/) · [GitHub](https://github.com/dudxzz-25) · [LinkedIn](https://www.linkedin.com/in/eduardo-de-toledo-dias-880b9834b/)

## Qualidade e limitações operacionais

As features de lag são calculadas por produto com valores anteriores. A avaliação usa valores reais dos meses anteriores dentro do período de teste: representa previsão de um passo com histórico atualizado, não previsão recursiva de oito meses. Faça backtesting temporal antes de decisões de estoque.
