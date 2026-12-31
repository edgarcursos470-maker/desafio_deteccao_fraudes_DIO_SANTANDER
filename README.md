# Detecção de Fraudes em Cartões de Crédito

Projeto do desafio da DIO para identificar transações fraudulentas em cartões de crédito, com foco em avaliar corretamente a classe rara e tornar os resultados interpretáveis.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/SHAP-Interpretability-5A45FF)](https://shap.readthedocs.io/)

## Notebook

Abra o notebook diretamente no Google Colab:

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edgarcursos470-maker/desafio_deteccao_fraudes_DIO_SANTANDER/blob/main/deteccao_de_anomalias_em_trasacoes_py.ipynb)

No Colab, execute as células do notebook em ordem. A base `creditcard.csv` é carregada diretamente da URL pública `https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`.

> **Dataset:** o arquivo CSV não está versionado neste repositório. Além de ser obtido pela URL acima durante a execução, sua ausência evita ultrapassar o limite de 100 MB por arquivo do GitHub.

## Problema: classificação extremamente desbalanceada

A distribuição da base é de **99,8273% de transações normais (Classe 0)** e apenas **0,1727% de fraudes (Classe 1)**. Nesse cenário, a acurácia isolada é enganosa: um classificador que prevê “não é fraude” para todas as transações alcançaria aproximadamente **99,83% de acurácia**, mas não detectaria nenhuma fraude.

Por isso, a avaliação prioriza as métricas da Classe 1:

- **Recall:** proporção de fraudes reais detectadas.
- **Precisão:** proporção dos alertas de fraude que realmente são fraudes; ajuda a dimensionar falsos positivos e bloqueios indevidos.
- **F1-Score:** equilíbrio entre precisão e recall.
- **PR-AUC:** área sob a curva Precisão-Recall, especialmente informativa em bases muito desbalanceadas.

## Preparação dos dados e metodologia

- A variável `Amount` é transformada em `Amount_log` com `np.log1p(df["Amount"])`, suavizando sua cauda longa.
- `StandardScaler` é usado em `Time` (`Scaled_Time`) e `Amount_log` (`Scaled_Amount`). Na versão unificada, o scaler é ajustado somente no conjunto de treino e depois aplicado ao teste, evitando *data leakage*.
- As colunas originais redundantes `Time`, `Amount` e `Amount_log` são removidas após a transformação.
- A divisão treino/teste é estratificada (`stratify=y`) e usa `random_state=42`.
- Os experimentos de Undersampling e Oversampling (SMOTE) usam o split inicial, com 30% para teste (`y_test`, 148 fraudes). A comparação unificada de modelos e o `GridSearchCV` usam o split de 20% para teste (`y_test_new`, 98 fraudes). Portanto, os resultados desses grupos foram obtidos em splits diferentes.

## Comparação dos modelos

Resultados para a **Classe 1 (fraude)**:

| Modelo | Recall (Fraude) | Precisão (Fraude) | F1-Score (Fraude) | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression Balanced | 0.9184 | 0.0602 | 0.1129 | 0.9712 | 0.7113 |
| Random Forest Balanced | 0.7347 | 0.9600 | 0.8324 | 0.9478 | 0.8434 |
| Random Forest Undersampling | 0.8851 | 0.0675 | 0.1255 | 0.9770 | 0.6861 |
| Random Forest Oversampling (SMOTE) | 0.7905 | 0.8478 | 0.8182 | 0.9560 | 0.8299 |
| XGBoost Balanced | 0.8265 | 0.8901 | 0.8571 | 0.9692 | 0.8727 |
| XGBoost Otimizado (Limiar 0.30) | 1.0000 | 0.0017 | 0.0034 | 0.9616 | 0.6693 |

Na avaliação prática de negócio, o **XGBoost Balanced** é o melhor resultado geral: combina **F1-Score de 0.8571** com a maior **PR-AUC de 0.8727**, mantendo precisão de 0.8901 e recall de 0.8265.

## GridSearchCV e limiar de decisão

O `GridSearchCV` foi executado com `StratifiedKFold`, 3 folds e `scoring='recall'`. Os parâmetros selecionados foram:

```python
{
    'xgb_learning_rate': 0.01,
    'xgb_max_depth': 3,
    'xgb_n_estimators': 50
}
```

| Limiar | Precisão | Recall | F1-Score |
| :---: | :---: | :---: | :---: |
| 0.50 | 0.0558 | 0.8980 | 0.1051 |
| 0.30 | 0.0017 | 1.0000 | 0.0034 |

Otimizar exclusivamente por `recall` favoreceu um modelo conservador/raso, com baixa profundidade e poucas árvores. Reduzir o limiar para `0.30` tornou a classificação tão permissiva que praticamente todas as transações passaram a ser marcadas como fraude. A precisão resultante, 0.0017, iguala aproximadamente a prevalência natural de fraudes na base (0,17%): o recall perfeito, nesse caso, vem acompanhado de uma quantidade inviável de falsos positivos e de um F1-Score muito baixo.

Para uso real, é mais adequado considerar o **XGBoost Balanced** ou otimizar a busca por `average_precision` (PR-AUC) ou `f1`, em vez de maximizar recall isoladamente. O limiar também deve refletir o custo operacional de falsos positivos e fraudes não detectadas.

## Explicabilidade com SHAP

A análise usa `shap.TreeExplainer` em uma amostra de 1000 transações do conjunto de teste: `X_test_new.iloc[:1000]`.

- **Visão global (`summary_plot`):** as variáveis derivadas da PCA **V14, V4, V12 e V10** tiveram maior peso na detecção, seguidas por **V20, V1, V8** e `Scaled_Amount`.
- **Auditoria individual (`waterfall`):** a explicação local da transação fraudulenta de índice original **77348**, na posição **840** da amostra, apresentou saída **`f(x) = 0.826`**.

## Diferenciais em relação à aula base

- Visualização do desbalanceamento com `countplot` e eixo Y em escala logarítmica (`plt.yscale('log')`).
- Comparação de reamostragem com `imbalanced-learn`: `RandomUnderSampler` e `SMOTE`.
- Cálculo explícito de `scale_pos_weight` para o XGBoost a partir da razão real entre as classes no treino.
- Curva Precisão-Recall comparativa, sobrepondo Regressão Logística, Random Forest e XGBoost.
- Análise SHAP global (`summary_plot`) e explicação local (`waterfall`).

## Estrutura do repositório

```text
.
├── README.md
└── deteccao_de_anomalias_em_trasacoes_py.ipynb
```

O dataset `creditcard.csv` é baixado durante a execução e não faz parte dos arquivos versionados do projeto.
