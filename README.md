# Telecom X: previsão de evasão de clientes (churn)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Almeidadp/Challenge_TelecomX_2/blob/main/Challenge_TelecomX_2_BR_.ipynb)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-classificação-F7931E?logo=scikitlearn&logoColor=white)
![Licença](https://img.shields.io/badge/licença-MIT-lightgrey)

Modelos de classificação supervisionada para identificar os clientes com maior risco de cancelar o serviço na
Telecom X, operadora fictícia do desafio Alura ONE (Oracle Next Education). Esta é a **etapa 2** do desafio: parte
da base tratada na [etapa 1](https://github.com/Almeidadp/challenge-TelecomX-Alura) e compara quatro algoritmos
para apoiar ações de retenção.

---

## Resumo dos resultados

| Indicador | Valor |
|---|---|
| Clientes analisados | **7.032** |
| Taxa de evasão na base | **26,6%** (1.869 clientes) |
| Divisão treino/teste | 80% / 20%, estratificada (1.407 clientes no teste) |
| Melhor modelo | **Regressão Logística** |
| Acurácia do melhor modelo | 0,80 |
| Recall da classe "cancelou" | 0,52 |

### Comparação dos modelos (conjunto de teste)

| Modelo | Acurácia | Precisão | Recall | F1-score |
|---|---|---|---|---|
| **Regressão Logística** | **0,800** | **0,654** | **0,521** | **0,580** |
| Random Forest | 0,790 | 0,643 | 0,468 | 0,542 |
| KNN (k = 5) | 0,757 | 0,547 | 0,495 | 0,520 |
| Árvore de Decisão | 0,726 | 0,486 | 0,505 | 0,495 |

Precisão, recall e F1 referem-se à classe positiva (cliente que cancelou).

## Principais achados

- A **Regressão Logística** teve o melhor equilíbrio entre as métricas e ainda permite interpretar o peso de cada
  variável, o que a torna a opção mais útil para orientar ações de negócio.
- Todos os modelos acertam bem quem permanece, mas detectam só cerca de metade dos clientes que cancelam
  (recall de 0,47 a 0,52). Para retenção, esse é o ponto a melhorar.
- As variáveis com maior peso na evasão foram o **tempo de contrato** (clientes recentes cancelam mais), o
  **valor mensal**, o **tipo de contrato** e a **forma de pagamento**.
- A busca de hiperparâmetros do Random Forest (GridSearchCV, validação cruzada de 5 partes) chegou a F1 de 0,58,
  sem superar a Regressão Logística.

## Metodologia

1. **Preparação dos dados**: remoção de identificadores e colunas redundantes, exclusão de registros sem a
   variável-alvo, conversão de variáveis binárias e *one-hot encoding* das categóricas.
2. **Seleção de variáveis**: exclusão de pares com correlação acima de 0,95 (por exemplo, as várias colunas
   "sem serviço de internet").
3. **Desbalanceamento**: teste de *random oversampling*, *random undersampling* e SMOTE (biblioteca
   imbalanced-learn).
4. **Padronização**: `StandardScaler` aplicado às variáveis contínuas para os modelos sensíveis à escala
   (Regressão Logística e KNN).
5. **Modelagem**: Regressão Logística, KNN, Árvore de Decisão e Random Forest, com divisão estratificada 80/20.
6. **Avaliação**: matriz de confusão, acurácia, precisão, recall, F1, curva ROC e importância das variáveis pelos
   coeficientes da Regressão Logística.

## Limitações e próximos passos

- A base é fictícia, criada para fins didáticos.
- O recall da classe minoritária ainda é baixo. Próximos passos: ajustar o limiar de decisão, usar `class_weight`,
  validação cruzada estratificada em todos os modelos e testar algoritmos de *boosting* (XGBoost, LightGBM).

## Tecnologias

Python · pandas · NumPy · scikit-learn · imbalanced-learn · Matplotlib · Seaborn · Jupyter

## Estrutura do repositório

    Challenge_TelecomX_2/
    ├── Challenge_TelecomX_2_BR_.ipynb   notebook com a análise completa
    ├── dados_tratados.csv               base tratada na etapa 1
    ├── LICENSE
    └── README.md

## Como reproduzir

1. Abra o notebook no Colab pelo botão no topo desta página (ou clone o repositório).
2. Carregue o arquivo `dados_tratados.csv` deste repositório na célula de leitura dos dados.
3. Execute as células em ordem.

## Autor

**Danilo Pelaes de Almeida**<br>
Biólogo (CRBio-02) · Mestre em Ciências Ambientais · Doutorando em Biodiversidade Tropical (UNIFAP)

[LinkedIn](https://www.linkedin.com/in/danilo-almeida-00107b64) · [Currículo Lattes](https://busca-cv-lattes.cnpq.br/curriculo/6018543704629753) · danilopelaes@gmail.com
