# Agrupamento do Iris com K-Means e Optuna

Projeto de aprendizado não supervisionado que aplica o algoritmo K-Means para agrupar as flores do conjunto de dados Iris, com os hiperparâmetros otimizados pela biblioteca Optuna. As espécies reais são usadas apenas para avaliar os agrupamentos. Feito em Python com scikit-learn e Optuna.

## Etapas

- Carregamento e exploração do dataset Iris (direto do scikit-learn)
- Padronização dos atributos (StandardScaler)
- Otimização dos hiperparâmetros do K-Means com Optuna, maximizando o silhouette score
- Treinamento do K-Means com os melhores hiperparâmetros
- Avaliação com silhouette e Adjusted Rand Index, visualização dos clusters e comparação com as espécies reais

## Resultados e análise

Otimizando por silhouette, o Optuna encontrou o melhor agrupamento com **2 clusters** (silhouette ≈ 0,58), porque geometricamente a espécie Setosa fica claramente isolada enquanto Versicolor e Virginica se sobrepõem. No entanto, o dataset tem 3 espécies, e a comparação com as classes reais (Adjusted Rand Index ≈ 0,57) mostra que o agrupamento automático não reconstrói perfeitamente as três categorias. É uma lição típica do aprendizado não supervisionado: a métrica interna (silhouette) mede a separação geométrica dos grupos, que nem sempre corresponde às categorias reais do domínio.

## Tecnologias

- Python 3
- Pandas, NumPy, Matplotlib
- scikit-learn
- Optuna
- Jupyter Notebook

## Como rodar

1. Instale as dependências:

```bash
pip install pandas numpy matplotlib scikit-learn optuna notebook
```

2. Abra o notebook `clustering_iris.ipynb`, selecione o kernel Python e execute todas as células. O dataset Iris é carregado direto do scikit-learn, sem necessidade de arquivo externo.
