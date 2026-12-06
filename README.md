# Análise Exploratória — Pedidos de Delivery

## Autor: João Marcos

## 1. A base escolhida
Utilizámos a base `pedidos_delivery_original.csv` (666 linhas e 9 colunas originais, entre 02/03/2026 e 31/05/2026). A base tem mais de 300 linhas, reúne dados reais de operação, logística, chuva e pagamento de um delivery e apresenta inconsistências que permitem aplicar limpeza e teste estatístico. O ficheiro original mantém-se sem alterações em `Dados/pedidos_delivery_original.csv`.

## 2. Perguntas investigadas
1. **Em quais dias da semana o delivery recebe mais pedidos?** *(Ajuda a dimensionar equipas, estoque e turnos nos dias de maior movimento).*
2. **Como variam o tempo de entrega, a distância média e a receita por bairro?** *(Ajuda a identificar gargalos logísticos em zonas mais afastadas e onde se concentra o faturamento).*
3. **O tempo de entrega muda de forma estatisticamente significativa quando há chuva (`Sim`) vs. sem chuva (`Não`)?** *(Ajuda a ajustar estimativas de entrega e operações em dias chuvosos).*

## 3. Preparação dos dados
* Remoção de **12 linhas duplicadas exatas** (restando **654 pedidos únicos**).
* Conversão de `data_pedido` de formatos mistos para data (`pd.to_datetime(..., format='mixed', dayfirst=True)`).
* Padronização de maiúsculas/minúsculas e acentos em `bairro` (8 bairros) e `chuva` (`Sim` / `Não`).
* Tratamento de valores ausentes (`avaliacao` e `tempo_entrega_min`) e de dois registos extremos de digitação no tempo de entrega (370 e 380 minutos, filtrados como `NaN` em `tempo_clean` acima de 150 minutos).

## 4. Principais conclusões e teste de hipótese
* **Dias de maior movimento:** Sexta (118), Sábado (147) e Domingo (121) concentram a maior parte dos pedidos, enquanto Terça e Quarta (57 cada) têm menor movimento.
* **Bairros:** O **Centro** lidera em volume (138 pedidos) e receita total (R$ 6.233,27) com tempo médio de 30,18 min; já **Cohab** (48,17 min) e **Turu** (42,92 min) apresentam tempos médios mais altos e maiores distâncias médias. Como ponto inesperado, a **Cohab** registou o maior ticket médio (R$ 48,54).
* **Teste de hipótese (Chuva: Sim vs. Não):**
  * Hipótese nula ($H_0$): não há diferença no tempo médio de entrega entre pedidos com chuva e sem chuva.
  * Hipótese alternativa ($H_1$): há diferença no tempo médio de entrega entre os dois grupos.
  * Com chuva (`n = 303`), a média foi de **42,23 min** (mediana **42,00 min**); sem chuva (`n = 341`), foi de **33,68 min** (mediana **34,00 min**).
  * O teste *t* de Welch indicou $t = 12,2178$ e **valor-$p = 5,54 \times 10^{-31}$** (Mann-Whitney $U$: $U = 77.397,0$, **valor-$p = 8,62 \times 10^{-28}$**). Como $\text{valor-}p < 0,05$, rejeitamos $H_0$: o aumento no tempo de entrega com chuva é estatisticamente significativo.

## 5. Reflexão
* **Python vs. planilha:** O Python permite repetir a limpeza, os gráficos e os testes estatísticos com um clique, mantendo a base bruta intocada e reduzindo erros manuais de cópia ou fórmulas.
* **Divisão do trabalho:** [Descreva brevemente como a equipa dividiu as tarefas].