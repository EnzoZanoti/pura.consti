# pura.consti
```mermaid
flowchart TD
    subgraph Fontes ["1. Coleta de Dados (Extração)"]
        A[Plano de Governo - TSE] -->|Extração Manual ou Python| B[(Tabela: Propostas)]
        C[API Dados Abertos<br/>Câmara e Senado] -->|Script Python / Requests| D[(Tabela: Leis e PLs)]
    end

    subgraph Analise ["2. Tratamento e Cruzamento (Transformação)"]
        B --> E{Motor de Match}
        D --> E
        E -->|Filtro por Tema, Palavras-chave<br/>ou Similaridade de Texto| F[(Tabela Ponte:<br/>Proposta x Lei)]
        F --> G[Cálculo de KPIs<br/>Status, % de Avanço, Tempo de Tramitação]
    end

    subgraph Portfolio ["3. Visualização (Entrega)"]
        G --> H[Arquivos JSON / CSV<br/>ou Banco SQLite]
        H --> I[Site / Dashboard Interativo<br/>GitHub Pages ou Streamlit]
    end
'''
