# Conclusões — Expectativa de Vida e Regressão Linear

## 1. Objetivo da atividade

Esta atividade teve como objetivo trabalhar com análise e visualização de dados, utilizando Power BI, Microsoft Excel e Google Colab. Foram utilizadas duas bases de dados: uma relacionada à expectativa de vida mundial e outra contendo informações sobre horas de estudo e notas de estudantes.

## 2. Análise da expectativa de vida

No Power BI, foram desenvolvidas três visualizações:

- Evolução da expectativa de vida mundial ao longo dos anos;
- Comparação da expectativa de vida entre países no ano mais recente disponível;
- Evolução da expectativa de vida por continente.

As visualizações permitem observar diferenças entre países e continentes, além de acompanhar as mudanças na expectativa de vida ao longo do tempo.

## 3. Análise das horas de estudo e notas

No Excel, foi construído um gráfico de dispersão relacionando as horas de estudo dos estudantes às respectivas notas nas provas.

A visualização apresentou uma tendência positiva, indicando que estudantes que dedicam mais horas aos estudos tendem a apresentar notas maiores.

## 4. Resultados da regressão linear

Foi aplicado um modelo de regressão linear para analisar a relação entre as horas de estudo e as notas obtidas.

Os resultados encontrados foram:

| Indicador | Resultado |
|---|---:|
| Inclinação | 1,6341 |
| Intercepto | 23,6184 |
| R² | 0,6033 |

A equação obtida foi:

**y = 1,6341x + 23,6184**

O coeficiente R² de aproximadamente 0,6033 indica que 60,33% da variação das notas é explicada pelo modelo linear baseado nas horas de estudo.

A inclinação positiva indica que, para cada hora adicional de estudo, a nota prevista aumenta aproximadamente 1,63 ponto.

## 5. Comparação entre Excel e Google Colab

A regressão linear foi realizada inicialmente no Excel e posteriormente reproduzida no Google Colab, utilizando a biblioteca Scikit-learn.

Os resultados dos dois ambientes foram praticamente idênticos:

- Inclinação: aproximadamente 1,6341;
- Intercepto: aproximadamente 23,6184;
- R²: aproximadamente 0,6033.

As pequenas diferenças observadas são decorrentes do arredondamento dos valores apresentados.

Portanto, os dois modelos produziram resultados equivalentes.

## 6. Conclusão geral

A atividade permitiu aplicar conceitos de análise de dados, visualização gráfica e regressão linear em diferentes ferramentas.

O Power BI possibilitou explorar dados relacionados à expectativa de vida mundial, enquanto o Excel e o Google Colab foram utilizados para investigar a relação entre horas de estudo e desempenho acadêmico.

Os resultados indicaram uma associação positiva entre o tempo dedicado aos estudos e as notas dos estudantes. Além disso, a comparação entre Excel e Google Colab demonstrou que diferentes ferramentas podem produzir resultados equivalentes quando utilizam os mesmos dados e métodos estatísticos.

A experiência contribuiu para desenvolver conhecimentos práticos em análise de dados, interpretação de resultados e utilização de ferramentas de Business Intelligence e programação.
