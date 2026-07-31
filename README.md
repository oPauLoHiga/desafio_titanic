# Desafio Titanic — Kaggle

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Titanic-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/competitions/titanic)

Projeto de análise de dados e aprendizado de máquina desenvolvido para a competição **[Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)**, do Kaggle.

O objetivo é prever quais passageiros sobreviveram ao naufrágio a partir de informações como sexo, idade, classe do bilhete, tarifa e composição familiar. O projeto percorre todo o fluxo de uma solução de classificação supervisionada: análise exploratória, tratamento dos dados, engenharia de atributos, comparação de modelos e geração do arquivo de submissão.

## Resultados

Os modelos foram avaliados por validação cruzada com 5 folds, utilizando acurácia como métrica.

| Modelo | Acurácia média | Desvio padrão |
|---|---:|---:|
| **Regressão Logística** | **0,8227** | 0,0289 |
| Árvore de Decisão | 0,8081 | 0,0263 |
| Random Forest | 0,7969 | 0,0291 |

O modelo selecionado foi a **Regressão Logística**. Após o treinamento com todo o conjunto de dados, a solução obteve **0,77272 de Public Score no Kaggle**.

## Etapas do projeto

1. Carregamento e compreensão dos dados;
2. análise de valores ausentes;
3. análise exploratória da sobrevivência por sexo, classe e faixa etária;
4. imputação de valores ausentes;
5. criação de novos atributos;
6. codificação das variáveis categóricas;
7. treinamento e comparação de três modelos;
8. seleção do melhor modelo por validação cruzada;
9. geração do arquivo `submission.csv`.

## Engenharia de atributos

Além das variáveis originais, foram criados atributos para representar melhor o perfil de cada passageiro:

- `Title`: tratamento social extraído do nome, com agrupamento de títulos raros;
- `FamilySize`: número total de familiares a bordo;
- `IsAlone`: indicação de que o passageiro viajava sozinho.

Os valores ausentes de `Age` e `Fare` foram preenchidos com a mediana, enquanto `Embarked` foi preenchido com a moda. A coluna `Cabin` não foi utilizada na modelagem devido à grande quantidade de dados ausentes.

## Tecnologias utilizadas

- Python;
- Jupyter Notebook;
- NumPy e pandas;
- Matplotlib e Seaborn;
- scikit-learn.

## Estrutura do repositório

```text
DesafioTitanic/
├── desafio_kaggle_titanic.ipynb  # Análise exploratória e modelagem
├── train.csv                     # Dados de treinamento
├── titanic_test.csv              # Dados para previsão
├── submission.csv                # Submissão gerada pelo modelo
├── Relatorio_Tecnico_Titanic.docx
└── README.md
```

## Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/oPauLoHiga/DesafioTitanic.git
cd DesafioTitanic
```

### 2. Crie e ative um ambiente virtual

No Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

No Linux ou macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Abra o notebook

```bash
jupyter notebook desafio_kaggle_titanic.ipynb
```

Execute as células em ordem. Ao final, o arquivo `submission.csv` será gerado com as colunas exigidas pelo Kaggle:

```text
PassengerId,Survived
892,0
893,1
894,0
```

## Possíveis melhorias

- Otimizar hiperparâmetros com `GridSearchCV` ou `RandomizedSearchCV`;
- testar outros algoritmos de classificação;
- criar novos atributos a partir de bilhete, cabine e sobrenome;
- avaliar métricas adicionais, como precisão, recall, F1-score e matriz de confusão;
- organizar o pré-processamento com `Pipeline` e `ColumnTransformer`.

## Autor

Desenvolvido por [Paulo Higa](https://github.com/oPauLoHiga).
