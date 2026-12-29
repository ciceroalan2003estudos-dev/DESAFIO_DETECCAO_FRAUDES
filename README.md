# Detecção de Fraudes em Cartões de Crédito

Este projeto foi desenvolvido como uma atividade de estudo da disciplina de Ciência de Dados. A ideia é praticar algumas etapas de Machine Learning utilizando Python no Google Colab.

## Objetivo

O objetivo é testar modelos que consigam identificar transações fraudulentas em cartões de crédito.

Na coluna `Class`:
- `0` representa uma transação normal;
- `1` representa uma transação fraudulenta.

A base é desbalanceada, pois existem muito mais transações normais do que fraudes. Por esse motivo, além da acurácia, o projeto observa principalmente precisão, recall e F1-score da classe fraude.

## Base de dados

A base é carregada diretamente pelo notebook através do link:

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O arquivo CSV não precisa ser enviado para o GitHub.

## O que foi feito

1. Carregamento e visualização dos dados com Pandas.
2. Verificação da proporção entre transações normais e fraudes.
3. Criação da coluna `Amount_log` com `np.log1p`.
4. Separação dos dados em treino e teste usando `stratify`.
5. Treinamento de Regressão Logística, Random Forest e XGBoost.
6. Comparação dos modelos usando precisão, recall, F1-score e outras métricas.
7. Visualização das curvas ROC e Precision-Recall.
8. Ajuste do Random Forest com GridSearchCV, usando recall como critério.
9. Comparação dos limites de decisão 0,5 e 0,3.
10. Visualização da importância das variáveis e uso do SHAP.

## Como executar

1. Acesse o Google Colab: https://colab.research.google.com/
2. Faça upload do arquivo `Deteccao_de_fraudes_iniciante.ipynb`.
3. Execute as células na ordem.
4. Aguarde o carregamento da base e o treinamento dos modelos.
5. Depois da execução, salve o notebook com as tabelas e os gráficos gerados.

## Resultados

Os resultados de precisão, recall e F1-score devem ser consultados na tabela gerada pelo próprio notebook após a execução. Eles não foram preenchidos antecipadamente porque dependem da execução dos modelos.

## Aprendizado

Com esta atividade, pratiquei análise de dados, preparação de variáveis, treinamento de modelos de classificação e avaliação de um problema desbalanceado. Também tive um primeiro contato com a explicabilidade de modelos utilizando importância das variáveis e SHAP.

## Observação

Este é um projeto acadêmico e de aprendizagem. O modelo não deve ser utilizado sozinho para tomar decisões reais sobre transações financeiras.
