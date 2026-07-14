# Iris K-Means

Clusterização do dataset clássico [Iris](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html) com o algoritmo **K-Means**, incluindo EDA, testes estatísticos, otimização de hiperparâmetros e visualização dos resultados.

Projeto da trilha de IA da Rocketseat.

## O que o notebook faz

O arquivo [`iris_clusterization.ipynb`](iris_clusterization.ipynb) percorre as seguintes etapas:

1. **Carregar dados** — importa o Iris via `sklearn.datasets.load_iris`
2. **EDA** — distribuição das classes e visualizações com Plotly
3. **Testes estatísticos** — Bartlett (homogeneidade de variâncias), Shapiro-Wilk (normalidade) e ANOVA (diferença entre médias dos grupos)
4. **Pré-processamento** — padronização das features numéricas com `StandardScaler`
5. **K-Means + Optuna** — busca em grade por `n_clusters` (3–10) e métrica de distância (`euclidean` / `minkowski`), maximizando o Silhouette Score
6. **Visualização** — scatter plots comparando os clusters encontrados com a variável `target` real

## Tecnologias

- Python 3.11
- pandas
- scikit-learn
- Plotly
- SciPy
- Pingouin
- Optuna

## Como executar

### Pré-requisitos

- Python 3.11+
- [pipenv](https://pipenv.pypa.io/) (opcional) ou `pip`

### Instalação

Com pip:

```bash
pip install pandas scikit-learn plotly scipy pingouin optuna jupyter
```

Ou com Pipenv (ambiente do projeto):

```bash
pipenv install pandas scikit-learn plotly scipy pingouin optuna jupyter
pipenv shell
```

### Abrir o notebook

```bash
jupyter notebook iris_clusterization.ipynb
```

Também é possível abrir e executar o notebook diretamente no Cursor / VS Code.

## Estrutura

```
iris_kmeans/
├── iris_clusterization.ipynb   # Análise completa
├── Pipfile
├── Pipfile.lock
└── README.md
```

## Dataset

O Iris possui 150 amostras e 4 features contínuas:

| Feature | Descrição |
|---------|-----------|
| `sepal length (cm)` | Comprimento da sépala |
| `sepal width (cm)` | Largura da sépala |
| `petal length (cm)` | Comprimento da pétala |
| `petal width (cm)` | Largura da pétala |

As 3 classes reais (`setosa`, `versicolor`, `virginica`) são usadas só para avaliação visual — o K-Means é treinado de forma não supervisionada, sem o `target`.

## Resultado esperado

A otimização com Optuna tende a selecionar **3 clusters**, alinhado às espécies reais do dataset. Os gráficos de pétalas e sépalas mostram que a partição gerada pelo K-Means fica bem próxima das classes originais.
