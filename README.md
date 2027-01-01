# 🏛️ pura.consti

Plataforma e pipeline de análise de dados voltado ao acompanhamento de propostas do Executivo federal, estruturando compromissos de planos de governo e cruzando-os automaticamente com a produção legislativa (PLs, PECs, MPs e Leis) por meio de **Processamento de Linguagem Natural (NLP)** clássico e estatístico — 100% local e determinístico.

---

## 🗺️ Arquitetura do Pipeline de Dados (ETL + NLP)

```mermaid
flowchart TD
    subgraph Fontes ["1. Coleta de Dados (Extração)"]
        A[Plano de Governo - TSE<br/>PDF] -->|pdfplumber| B[(Tabela Bruta:<br/>Textos do Plano)]
        C[API Dados Abertos<br/>Câmara e Senado] -->|requests / json| D[(Tabela Bruta:<br/>Leis e PLs)]
    end

    subgraph NLP ["2. Limpeza e Filtro de Propostas (Transformação)"]
        B -->|spaCy: Segmentação de Frases,<br/>Análise Gramatical e Lematização| E[Filtro de Verbos de Ação<br/>Separa Propostas de Retórica]
        E -->|pandas| F[(Tabela Limpa:<br/>Propostas Objetivas)]
    end

    subgraph Match ["3. Categorização e Cruzamento (Modelagem)"]
        F -->|scikit-learn:<br/>TF-IDF| G{Motor de Match<br/>Similaridade de Cosseno}
        D -->|scikit-learn:<br/>TF-IDF| G
        G -->|pandas| H[(Tabela Ponte:<br/>Proposta x Lei)]
        H -->|SQL / sqlite3| I[Cálculo de KPIs<br/>Status, % de Avanço e Tramitação]
    end

    subgraph Entrega ["4. Armazenamento e Visualização (Carga)"]
        I --> J[(Banco SQLite /<br/>Arquivos CSV e JSON)]
        J --> K[Site / Dashboard Interativo<br/>GitHub Pages ou Streamlit]
    end
```

---

## 🛠️ Stack Tecnológica por Etapa

| Etapa do Pipeline | Biblioteca / Ferramenta | Papel no Projeto |
| :--- | :--- | :--- |
| **1. Extração (PDF)** | **`pdfplumber`** | Leitura precisa do PDF oficial do plano de governo (TSE), preservando a ordem dos textos e removendo cabeçalhos/rodapés. |
| **1. Extração (APIs)** | **`requests`** | Consumo das APIs de Dados Abertos da Câmara dos Deputados e do Senado Federal para capturar ementas e tramitações. |
| **2. Limpeza e NLP** | **`spaCy`** (`pt_core_news_md`) | Quebra do texto em frases, remoção de *stopwords*, lematização (redução à raiz da palavra) e filtro sintático (verbos de ação) para separar propostas concretas de retórica política. |
| **3. Vetorização e Match** | **`scikit-learn`** | Aplicação de **TF-IDF** para medir a relevância estatística dos termos e **Similaridade de Cosseno** para categorizar temas e cruzar propostas com projetos de lei. |
| **4. Manipulação de Dados** | **`pandas`** | Estruturação em *DataFrames*, limpeza de duplicatas, cruzamento de tabelas (`merge`) e exportação para `.csv` e `.json`. |
| **5. Banco de Dados** | **`sqlite3` (SQL)** | Armazenamento relacional leve e consultas analíticas para geração de KPIs (ex: propostas por tema, taxa de avanço). |

---

## 🗄️ Modelagem dos Dados

O projeto segue um modelo relacional dividido em 3 tabelas principais:

1. **`propostas`:** `id_proposta`, `pagina`, `tema`, `texto_original`, `lemas_chave`
2. **`leis_e_pls`:** `id_lei`, `tipo` (PL, PEC, MP), `ementa`, `status_atual`, `data_ultima_atualizacao`
3. **`match_proposta_lei`:** `id_proposta`, `id_lei`, `score_similaridade` (0 a 1), `grau_aderencia`, `justificativa_analista`

---

## 📂 Estrutura do Repositório

```text
pura.consti/
├── data/
│   ├── raw/              # PDF original do TSE e JSONs brutos das APIs
│   └── processed/        # Tabelas limpas (.csv / .parquet) e banco .db
├── notebooks/            # Exploração de dados e testes de NLP (.ipynb)
├── scripts/              # Scripts Python de extração, limpeza e match (.py)
├── site/                 # Front-end / Dashboard interativo
├── .gitignore            # Ignora .venv/ e arquivos temporários
└── README.md
```

---

## 🚀 Como Executar Localmente

```bash
# 1. Clone o repositório
git clone [https://github.com/EnzoZanoti/pura.consti.git](https://github.com/EnzoZanoti/pura.consti.git)
cd pura.consti

# 2. Crie e ative o ambiente virtual (Windows / PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Instale as dependências
pip install pdfplumber pandas spacy scikit-learn requests

# 4. Baixe o modelo em português do spaCy
python -m spacy download pt_core_news_md
```
