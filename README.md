# Atividade Ponderada: predição de uma série temporal

## Dataset Utilizado
**Hourly Energy Consumption**
Link: https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption

## Notebook

É possível observar o código e resultado dos dois modelos no notebook presente neste repositório.

## Métricas de Erro Escolhidas

Para avaliar o desempenho dos modelos de previsão (LSTM e Prophet), foram utilizadas três métricas complementares:

### 1. RMSE (Root Mean Squared Error)

**Fórmula:**
$
RMSE = √(Σ(yi - ŷi)² / n)
$

**Características:**
- Penaliza erros maiores de forma mais severa devido ao termo quadrático
- Expressa o erro na mesma unidade da variável original (MW)
- Sensível a outliers

### 2. MAE (Mean Absolute Error)

**Fórmula:**
$
MAE = Σ|yi - ŷi| / n
$

**Características:**
- Menos sensível a outliers que o RMSE
- Interpretação mais intuitiva (média dos erros absolutos)
- Expressa o erro na mesma unidade da variável original (MW)

### 3. MAPE (Mean Absolute Percentage Error)

**Fórmula:**
$
MAPE = (100/n) × Σ|yi - ŷi| / |yi|
$

**Características:**
- Expressa o erro em termos percentuais
- Permite comparação entre diferentes escalas
- Fácil interpretação para stakeholders não-técnicos

---

## Justificativa da Escolha

### Por que usar múltiplas métricas?

Segundo **Hyndman & Koehler (2006)**, nenhuma métrica única é adequada para todas as situações. As três métricas escolhidas fornecem perspectivas complementares:

1. **RMSE** é a métrica primária porque:
   - É amplamente utilizada em previsão de demanda de energia (Hippert et al., 2001)
   - Penaliza fortemente grandes erros, o que é crítico no contexto de energia elétrica onde picos de erro podem causar problemas operacionais graves
   - É diferenciável, facilitando otimização de modelos

2. **MAE** complementa o RMSE porque:
   - Fornece uma medida mais robusta quando há outliers
   - Representa melhor o erro médio típico (Willmott & Matsuura, 2005)
   - Ajuda a identificar se os erros estão sendo dominados por poucos eventos extremos

3. **MAPE** é incluído porque:
   - Permite interpretação percentual facilmente comunicável
   - É scale-independent, útil para comparações relativas
   - Comum em relatórios gerenciais do setor de energia

## Referências

**Hippert, H. S., Pedreira, C. E., & Souza, R. C. (2001).** Neural networks for short-term load forecasting: A review and evaluation. *IEEE Transactions on Power Systems*, 16(1), 44-55.

**Hyndman, R. J., & Koehler, A. B. (2006).** Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22(4), 679-688.

**Willmott, C. J., & Matsuura, K. (2005).** Advantages of the mean absolute error (MAE) over the root mean square error (RMSE) in assessing average model performance. *Climate Research*, 30(1), 79-82.

---
