# Portfólio — Lucas Vagula

Portfólio pessoal de Analista de Dados: sobre, stack técnica, projetos, experiência e contato.

**Site:** https://vagulaa.github.io

## Projetos em destaque

- **Análise da carteira de garantias:** relatório gerencial no estilo Power BI, recriado com dados fictícios ([ver dashboard](https://vagulaa.github.io/garantias/)).
- **Análise de crédito Corporate:** relatório de 3 páginas (carteira, balanços, crédito e risco), recriado com dados fictícios ([ver dashboard](https://vagulaa.github.io/capacita/)).
- **Dashboard de salários na área de dados:** Streamlit, pandas e Plotly ([repositório](https://github.com/VagulaA/Imers-o-Alura-Python)).
- **Bem-Estar+:** app mobile em React Native, feito como TCC ([repositório](https://github.com/VagulaA/Bem-Estar)).
- **CRM Analytics:** central de mensuração de jornadas de CRM (BigQuery, SQL); versão demo com dados fictícios ([ver dashboard](https://vagulaa.github.io/crm/)).
- **Pipeline ETL e dashboard gerencial:** Python, SQL Server, SSIS e Power BI.

## Tecnologias do site

HTML, CSS e JavaScript puros, com Three.js para o gráfico 3D da página inicial e Chart.js no dashboard de garantias. Não precisa de build: os arquivos são servidos direto pelo GitHub Pages.

## Estrutura

```
index.html            # portfólio
garantias/index.html  # dashboard de garantias (dados fictícios)
capacita/index.html   # dashboard de crédito Corporate (dados fictícios)
crm/index.html        # CRM Analytics, versão demo (dados fictícios)
```

## Rodar localmente

Abra o `index.html` no navegador ou, na pasta do projeto:

```bash
python -m http.server 8000
```

e acesse `http://localhost:8000`.
