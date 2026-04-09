# Análise de Sobrevivência no Titanic

Análise exploratória e modelo preditivo de sobrevivência no naufrágio do Titanic (1912).

## Objetivo

Identificar quais fatores (sexo, classe social, idade, tarifa) mais influenciaram a sobrevivência dos passageiros, e construir um modelo de classificação capaz de prever quem sobreviveria com base nesses atributos.

## Técnicas Utilizadas

- **Pré-processamento:** remoção de colunas irrelevantes, imputação de nulos (média/moda), remoção de outliers com Z-score
- **Feature Engineering:** criação da variável `FamilySize` (SibSp + Parch + 1)
- **Análise Exploratória:** visualizações com Matplotlib e Seaborn (histogramas, KDE, heatmap, gráficos de barras e pizza)
- **Modelagem:** Regressão Logística com scikit-learn (~80% de acurácia)

## Principais Descobertas

- Mulheres sobreviveram a uma taxa ~4x maior que homens (74% vs 19%)
- Passageiros de 1ª classe tiveram acesso prioritário aos botes salva-vidas
- Tarifas mais altas (proxy de status socioeconômico) correlacionam positivamente com sobrevivência
- O modelo preditivo atingiu ~80% de acurácia com apenas 6 variáveis

## Como Executar

```bash
pip install pandas matplotlib seaborn numpy scipy scikit-learn
jupyter notebook titanic_analysis.ipynb
```

## Dataset

[Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) — Kaggle

## Stack

Python · Pandas · Matplotlib · Seaborn · Scikit-learn · SciPy
