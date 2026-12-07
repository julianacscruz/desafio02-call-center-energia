# Desafio 02 — Investigação em Call Center de Energia Elétrica

**Integrante:** Juliana Cristina Silva da Cruz  
**Modalidade:** Entrega individual

## 1. A base escolhida
Projeto planejado para uma base simulada de chamadas de um call center de energia elétrica (`dados/call_center_energia_original.csv`, com 480 registros iniciais), contendo identificador da chamada, motivo (`Falta de Energia`, `Segunda Via`, `Religacao`, `Ouvidoria`), turno (`Manha`, `Tarde`, `Noite`), tempo médio de espera (`tme_seg`), tempo médio de atendimento (`tma_seg`) e resolução na primeira ligação (`resolvido_1_ligacao`). Escolhi esse tema por aproximar a análise exploratória de métricas operacionais de atendimento.

## 2. As perguntas e sua importância para o negócio
1. **Qual motivo de ligação gera mais chamadas e como ele se distribui por turno?** Ajuda a dimensionar equipes, planejar escalas e prever picos de demanda.
2. **Como variam o TME e o TMA conforme o motivo da ligação?** Ajuda a identificar filas com maior espera e ocorrências que demandam atendimentos mais longos.
3. **As chamadas de `Falta de Energia` têm tempo de espera diferente das de `Segunda Via`?** Ajuda a verificar com teste de hipótese se existe diferença estatística de espera entre os dois grupos para apoiar decisões de fila.

## 3. Preparação dos dados (planejada no notebook)
- Inspeção de dimensões (`shape`), tipos de colunas (`dtypes`), valores ausentes (`isna().sum()`) e duplicatas (`duplicated().sum()`).
- Remoção de duplicatas exatas (`drop_duplicates()`) e preenchimento de valores ausentes em `tme_seg` e `tma_seg` com a mediana (`fillna`), preservando `dados/call_center_energia_original.csv` sem alterações.

## 4. Análise, estatística e visualizações
- Estrutura montada em `analise.ipynb` com `pandas`, `matplotlib` e `scipy.stats`, utilizando caminho relativo (`dados/call_center_energia_original.csv`), tabelas de frequência/cruzamento, medidas de tendência central e dispersão, gráfico de barras do TME por motivo e *boxplot* comparando `Falta de Energia` e `Segunda Via`.

## 5. Teste de hipótese (estrutura definida)
- **Grupos comparados:** `tme_seg` de `Falta de Energia` vs. `Segunda Via`.
- **Hipótese nula ($H_0$):** as médias de tempo de espera são iguais entre os dois grupos.
- **Hipótese alternativa ($H_1$):** as médias de tempo de espera são diferentes entre os dois grupos.
- **Critério:** teste *t* para duas amostras independentes (`ttest_ind` com `equal_var=False`) e nível de significância de `0,05` (`valor-p < 0,05` indica diferença estatisticamente significativa).

## 6. Principais conclusões esperadas e limitações
- **Conclusões planejadas:** espera-se observar maior concentração de chamadas em `Falta de Energia` e `Segunda Via` nos turnos da Manhã e da Tarde, além de diferenças nos tempos de espera e atendimento conforme o motivo e o resultado do teste de hipótese.
- **Limitações (incluindo execução):** **não consegui executar o código nesta fase** devido a travamento/fila no ambiente de execução, e as saídas/gráficos não puderam ser gerados ou validados antes do envio. Além disso, a base proposta é fictícia e não contempla fatores reais como temporais, quedas de rede, feriados, escala de operadores ou abandono de chamadas.

## 7. Reflexão
- Em Python, centralizar limpeza, estatística descritiva, gráficos e testes de hipótese em um único notebook reprodutível tende a ser mais rápido e organizado do que repetir filtros e fórmulas manualmente em planilhas, embora a dependência de ambiente de execução seja um ponto de atenção prático. Realizei a estruturação do desafio individualmente.
