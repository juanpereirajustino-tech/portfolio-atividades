# Atividade 06 — Expectativa de Vida e Regressão Linear

## Objetivo

Desenvolver uma análise de dados utilizando Power BI, Microsoft Excel e Google Colab, explorando informações sobre expectativa de vida mundial e a relação entre horas de estudo e desempenho acadêmico.

## Ferramentas utilizadas

- **Power BI:** criação de dashboard para análise da expectativa de vida.
- **Microsoft Excel:** construção de gráfico de dispersão e cálculo da regressão linear.
- **Google Colab:** desenvolvimento e execução de modelo de regressão linear utilizando Python.
- **Python:** utilização das bibliotecas Pandas, NumPy, Matplotlib e Scikit-learn.

## Bases de dados

**1. Expectativa de vida mundial**

Fonte: Our World in Data.

https://ourworldindata.org/grapher/life-expectancy.csv

**2. Desempenho dos estudantes**

Fonte: Student Result Analysis — GitHub.

https://github.com/Sainathmudigonda/Student-Result-Analysis/blob/main/student_exam_scores.csv

## Desenvolvimento da atividade

### 1. Dashboard no Power BI

Foram desenvolvidas três visualizações:

- Evolução da expectativa de vida mundial ao longo dos anos.
- Comparação da expectativa de vida entre países no ano mais recente disponível.
- Evolução da expectativa de vida por continente.

### 2. Regressão linear no Excel

Foi elaborado um gráfico de dispersão relacionando as horas de estudo às notas dos estudantes.

Também foram calculados os parâmetros da regressão linear e o coeficiente de determinação R².

### 3. Modelo de regressão linear no Google Colab

Foi desenvolvido um modelo utilizando Python e a biblioteca Scikit-learn, com os mesmos dados utilizados no Excel.

O modelo foi utilizado para calcular a inclinação, o intercepto e o R², além de gerar uma representação gráfica da regressão.

## Resultados obtidos

| Indicador | Resultado |
|---|---:|
| Inclinação | 1,6341 |
| Intercepto | 23,6184 |
| R² | 0,6033 |
 
**Equação da regressão linear:**

y = 1,6341x + 23,6184

Os resultados indicaram uma associação positiva entre as horas de estudo e as notas dos estudantes.

O modelo apresentou R² de aproximadamente 60,33%, indicando que essa proporção da variação das notas é explicada pela relação linear com as horas de estudo.

## Comparação entre Excel e Google Colab

Os resultados obtidos nas duas ferramentas foram praticamente idênticos, demonstrando equivalência entre os modelos de regressão linear desenvolvidos.

## Estrutura do projeto

- `dados/` — arquivos CSV utilizados nas análises.
- `powerbi/` — arquivo do dashboard em Power BI.
- `excel/` — planilha com a análise de regressão linear.
- `google-colab/` — notebook Python.
- `imagens/` — capturas de tela dos gráficos e resultados.
- `documentacao/` — documento com as conclusões da atividade.

## Conclusão

A atividade possibilitou aplicar técnicas de análise e visualização de dados, além de desenvolver e comparar modelos de regressão linear em diferentes ferramentas.

O trabalho contribuiu para o aprendizado prático de Business Intelligence, estatística e programação aplicada à análise de dados.
