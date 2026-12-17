# People Analytics Dashboard

Painel interativo em Python e Streamlit para explorar indicadores de RH por departamento e cargo. É um projeto demonstrativo de portfólio.

## Prévia do painel

![Prévia ilustrativa dos indicadores de RH com dados fictícios](./people-analytics-preview.png)

*Prévia ilustrativa com dados fictícios. Para explorar o painel interativo, siga as instruções abaixo.*

## O que o painel mostra

- Colaboradores ativos, percentual de inativos, faltas, desempenho e satisfação.
- Distribuição de colaboradores por departamento e cargo.
- Filtros por departamento e gráficos interativos em Plotly.

## Como executar

```bash
git clone https://github.com/gildemardiniz/streamlit_rh_dashboard.git
cd streamlit_rh_dashboard
python -m pip install -r requirements.txt
streamlit run app.py
```

Além de Streamlit e Plotly, o projeto usa Pandas e NumPy.
