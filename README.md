# Time Series Forecasting - Jena Climate Dataset

Este repositório contém o notebook **`TimeSeries.ipynb`**, que realiza previsão de séries temporais utilizando o **Jena Climate Dataset**.  

## Dataset

O dataset contém medições meteorológicas coletadas a cada 10 minutos em Jena, Alemanha, incluindo:  

- Temperatura (`T (degC)`)  
- Umidade, pressão, vento, entre outras variáveis climáticas  

🔗 [Link do dataset no Kaggle](https://www.kaggle.com/datasets/mnassrib/jena-climate)

## Objetivo

Comparar a performance de dois modelos de previsão de séries temporais:  

1. **Prophet** (modelo estatístico)  
2. **LSTM** (rede neural recorrente)  

## Pré-processamento

- Conversão da coluna de datas para `datetime`  
- Seleção da variável alvo `T (degC)`  
- Normalização da variável para o modelo LSTM  
- Criação de janelas de tempo (sequências) para LSTM  

## Resultados

A métrica utilizada foi **RMSE (Root Mean Squared Error)**:

| Modelo   | RMSE (°C) |
|----------|------------|
| Prophet  | 12.247     |
| LSTM     | 0.207      |

O **LSTM** apresentou desempenho significativamente melhor que o Prophet neste dataset, devido à capacidade de capturar dependências temporais complexas.

## Como usar

1. Abra o notebook **`TimeSeries.ipynb`** na raiz do repositório.  
2. Execute as células em ordem para reproduzir os resultados.  

## Referências

- [Prophet — Forecasting Time Series Data](https://towardsdatascience.com/forecasting-time-series-data-with-prophet-2f6cc7a5f0f0)  
- [Understanding LSTM Networks — Colah’s Blog](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)  
- [Time Series Forecasting with LSTM — Medium](https://towardsdatascience.com/time-series-forecasting-with-lstm-2f2b6a9a34a7)

