# ✈️ Flight Analytics — Pipeline ETL e Análise de Atrasos de Voos

Pipeline completo de **Engenharia e Análise de Dados** desenvolvido em Python para extração, limpeza, transformação, carga em banco relacional (SQLite) e análise exploratória de registros de voos.

O projeto nasceu como um script em Python puro e foi refatorado para uma arquitetura modular utilizando **pandas** e **SQL**, ganhando legibilidade, desempenho vetorizado e separação clara de responsabilidades.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **pandas** — manipulação, limpeza e transformação tabular
* **SQLite (`sqlite3`)** — persistência relacional e consultas analíticas
* **Git / GitHub** — controle de versão

---

## 📁 Arquitetura do Projeto

```text
flight-analytics-main/
├── data/
│   └── csv/
│       ├── raw/
│       │   └── flights_raw.csv        # Dados brutos originais (imutáveis)
│       └── processed/
│           └── flights_limpo.csv      # Dados tratados e padronizados
├── database/
│   └── flights.db                     # Banco de dados SQLite gerado pelo pipeline
├── src/
│   ├── extract.py                     # Extração dos dados brutos (CSV -> DataFrame)
│   ├── clean_datas.py                 # Tratamento de nulos, duplicatas e inconsistências
│   ├── transform.py                   # Regras de negócio e criação de colunas derivadas
│   ├── load.py                        # Carga dos dados tratados no SQLite
│   ├── sql_queries.py                 # Consultas SQL analíticas (agregações e rankings)
│   ├── analyzer.py                    # Geração de estatísticas e indicadores de atraso
│   └── main.py                        # Orquestrador principal do pipeline ETL
├── tests/
│   └── test_statistics.py             # Estrutura para testes unitários das métricas
├── requirements.txt                   # Dependências do projeto
└── README.md
```

---

## ⚙️ Como o Pipeline Funciona

1. **Extract (`src/extract.py`):** Lê a base bruta em `data/csv/raw/flights_raw.csv` e carrega os registros em memória.
2. **Clean & Transform (`src/clean_datas.py` e `src/transform.py`):** Higieniza valores ausentes ou inválidos, padroniza formatos, aplica regras de negócio e exporta a base limpa para `data/csv/processed/flights_limpo.csv`.
3. **Load (`src/load.py`):** Persiste os dados tratados nas tabelas do banco relacional `database/flights.db`.
4. **Analyze (`src/sql_queries.py` e `src/analyzer.py`):** Executa consultas SQL e análises estatísticas para identificar padrões operacionais, como **companhias aéreas e aeroportos com maior índice e tempo médio de atrasos**.

---

## 🚀 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Pedro-Ani-Lucas/flight-analytics.git
   cd flight-analytics
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # Linux/macOS:
   source venv/bin/activate
   # Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o pipeline completo:**
   ```bash
   python src/main.py
   ```

---

## 📌 Próximos Passos

* Implementar a suíte de testes automatizados em `tests/test_statistics.py` utilizando `pytest`.
* Adicionar visualização gráfica (dashboards/relatórios) a partir das consultas geradas no SQLite.

---

## 👤 Autor

**Pedro Lucas Pereira da Silva**  
[LinkedIn](https://www.linkedin.com/in/pedrolucastech/)
