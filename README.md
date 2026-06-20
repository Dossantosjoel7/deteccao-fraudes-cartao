# 🕵️‍♂️ Deteção de Fraude em Cartões de Crédito (Machine Learning)

Projeto de Estudo usando para o desafio da DIO.

## 📌 Contexto e Problema de Negócio

As instituições financeiras perdem milhões anualmente devido a transações fraudulentas. O grande desafio técnico deste projeto é o extremo desbalanceamento dos dados: num universo de centenas de milhares de transações, uma fração minúscula (0.17%) representa uma fraude real.

O objetivo deste projeto foi construir um pipeline de Machine Learning robusto, focado em isolar estas anomalias e maximizar a deteção de fraudes (Recall), minimizando simultaneamente os Falsos Positivos para evitar o bloqueio indevido de cartões de clientes legítimos.

## 🗂️ O Dataset

Fonte: Base de dados original de transações europeias (fornecida via Kaggle / TensorFlow).

Volume: +284.000 transações.

Características: 28 variáveis transformadas por PCA (V1 a V28) por motivos de privacidade, acompanhadas das variáveis originais Time (Tempo) e Amount (Valor da Transação).

Desbalanceamento: Apenas 492 fraudes (0.172%).

## 🛠️ Stack Tecnológico

Linguagem: Python

Ambiente: Google Colab

Manipulação e Visualização: Pandas, NumPy, Matplotlib, Seaborn

Machine Learning: Scikit-Learn (Regressão Logística, Pipelines), XGBoost

Explicabilidade de IA: SHAP

## 🧠 Arquitetura da Solução e Metodologia

O projeto foi desenvolvido seguindo as melhores práticas de Engenharia de Dados e Ciência de Dados:

Análise Exploratória (EDA): Identificação de distribuições fortemente assimétricas, especialmente na variável Amount, e confirmação matemática do desbalanceamento das classes.

Feature Engineering e Pipelines: * Aplicação de Transformação Logarítmica (np.log1p) para mitigar o impacto de outliers no valor das transações.

Utilização do StandardScaler integrado num Pipeline do Scikit-Learn para garantir a padronização dos dados e evitar o vazamento de dados (Data Leakage) entre os conjuntos de Treino e Teste.

Modelo Base e Ajuste de Limiar (Threshold): Treino de uma Regressão Logística. Em vez de utilizar o limiar padrão de 50%, a probabilidade de decisão foi reduzida para 30%, priorizando proativamente a captura de fraudes em detrimento da acurácia global.

Modelo Campeão (XGBoost): Implementação do algoritmo XGBoost utilizando o parâmetro scale_pos_weight. Esta abordagem lidou de forma nativa com o desbalanceamento, punindo severamente o algoritmo por falsos negativos, eliminando a necessidade de gerar dados sintéticos (como o SMOTE).

Explicabilidade da "Caixa Preta": Utilização da biblioteca SHAP (SHapley Additive exPlanations) para interpretar o modelo XGBoost, permitindo entender exatamente qual o peso numérico que cada variável teve na decisão de classificar uma transação específica como fraude.

## 📊 Impacto e Conclusões

A transição de um modelo base (focado em Acurácia) para um modelo otimizado (XGBoost focado em Recall) provou que o tratamento adequado de dados desbalanceados é o fator mais crítico em deteção de anomalias.

A utilização do SHAP permite que as decisões do modelo sejam auditáveis pela equipa de negócio ou de segurança, garantindo transparência no bloqueio de transações.


## 🚀 Como Executar o Projeto
O código completo com toda a análise e pipeline encontra-se no ficheiro notebook principal. 
Pode correr e testar este projeto diretamente no seu navegador acedendo a este link:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1FCCxbAGqUg3v7UOdxqmBCt5jmpQHsW8L?usp=drive_link)
