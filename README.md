# InsightFlow Analytics

Projeto de estudo em Python dividido em duas partes: um **motor de extração** que coleta dados da web e uma **vitrine** em Streamlit que transforma o CSV em um painel de análise.

> Desenvolvido 100% pelo celular, no pyramIDE.

## Problema

Coletar dados de páginas web e analisar o resultado costuma exigir duas rotinas separadas: extrair, limpar e só depois visualizar. O InsightFlow junta esse fluxo em um projeto pequeno e reproduzível: scraping paginado, CSV limpo e painel de leitura rápida.

## Como funciona

1. **`scrape.py`** percorre as páginas de [quotes.toscrape.com](https://quotes.toscrape.com) (site feito para praticar scraping), extrai autor, texto e tags de cada citação e salva tudo em CSV.
2. **`app.py`** lê o CSV (upload ou arquivo local) e exibe métricas, destaques e a tabela de dados.

## Recursos

- Paginação automática, parando quando não há mais botão "next"
- Pausa entre requisições para não sobrecarregar o servidor
- Remoção de duplicatas e CSV com acentos corretos no Excel
- Painel com total de citações, autores e tags mais frequentes
- Seleção de colunas e upload de outros CSVs
- Leitura com fallback de encoding (utf-8 / latin1)

## Tecnologias

Python · requests · BeautifulSoup · pandas · Streamlit

## Como executar

```bash
pip install requests beautifulsoup4 pandas streamlit
python scrape.py         # gera o CSV
streamlit run app.py     # abre o painel
```

O painel espera o arquivo `dados_raspados.csv` na mesma pasta (ou use o upload na barra lateral).

## Estrutura

```
├── scrape.py            # motor de extração
├── app.py               # painel Streamlit
├── dados_raspados.csv   # saída de exemplo
└── README.md
```

## Próximos passos

- Busca por texto e filtro por autor
- Gráficos de frequência
- Botão para atualizar os dados dentro do painel

## Aviso

Projeto com fins educacionais, usando um site criado para prática de scraping. Respeite os termos de uso e o ritmo de acesso de qualquer site coletado.

https://github.com/user-attachments/assets/8b2ec424-37fa-492e-abed-246f7200d7a0
