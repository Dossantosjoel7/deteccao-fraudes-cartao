# 🕵️‍♂️ Deteção de Fraude em Cartões de Crédito (Machine Learning)

Projeto de Estudo usando para o desafio da DIO.

## 📌 O Problema de Negócio
Instituições financeiras perdem milhões anualmente devido a transações fraudulentas. O grande desafio técnico é o extremo **desbalanceamento dos dados**: num universo de milhares de transações normais, apenas uma fração de segundo (0.17%) representa uma fraude.

O objetivo deste projeto foi construir um pipeline de Machine Learning capaz de isolar estas anomalias minimizando os Falsos Positivos (para não bloquear cartões de clientes inocentes).

## 🛠️ Tecnologias e Ferramentas Usadas
* **Linguagem:** Python
* **Ambiente:** Google Colab
* **Manipulação de Dados:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Regressão Logística), XGBoost
* **Balanceamento de Dados:** SMOTE
* **Explicabilidade da IA:** SHAP
* **Visualização:** Seaborn, Matplotlib

## 🧠 Solução e Metodologia
1. **Análise Exploratória:** Verificou-se que apenas 492 transações eram fraude num universo de mais de 284.000.
2. **Transformação e Pipeline:** A coluna `Amount` foi transformada (Logaritmo) e padronizada utilizando o `StandardScaler` dentro de um `Pipeline` para evitar vazamento de dados.
3. **Modelagem Base e Ajuste de Limiar:** Treinámos uma Regressão Logística e baixámos o limiar de decisão (Threshold) para 30% com o objetivo de priorizar a captura de fraudes (Recall).
4. **Modelo Avançado (XGBoost):** Implementámos o algoritmo XGBoost utilizando o parâmetro `scale_pos_weight` para lidar nativamente com o desbalanceamento, sem necessidade de dados sintéticos.
5. **Explicabilidade:** Utilizámos a biblioteca SHAP para "abrir a caixa preta" do modelo e explicar o peso de cada variável na decisão final de bloquear uma transação.

## 📊 Principais Resultados
* O modelo conseguiu atingir um excelente equilíbrio entre **Recall** (capacidade de apanhar as fraudes) e **Precision** (evitar falsos alarmes).
* O uso do XGBoost mostrou-se superior aos métodos tradicionais em dados severamente desbalanceados.

## 🚀 Como Executar o Projeto
O código completo com toda a análise e pipeline encontra-se no ficheiro notebook principal. 
Pode correr e testar este projeto diretamente no seu navegador acedendo a este link:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1FCCxbAGqUg3v7UOdxqmBCt5jmpQHsW8L?usp=drive_link)
