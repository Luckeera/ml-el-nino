# Previsão de Início de Episódios de El Niño via Machine Learning: Uma Abordagem CRISP-DM com Indicadores Multivariados do Pacífico Equatorial

**Resumo.** Este trabalho investiga a viabilidade de antecipar o início de episódios de El Niño — Oscilação Sul (ENSO) utilizando modelos de aprendizado de máquina supervisionado sob a metodologia CRISP-DM. A partir de 75 anos de séries temporais oficiais da NOAA (1951 a 2025), implementou-se a regra climatológica de detecção baseada no Relative Oceanic Niño Index (RONI $\ge +0{,}5$ °C por no mínimo cinco temporadas consecutivas), identificando 22 episódios históricos. Foram formuladas tarefas de classificação binária para horizontes de 1, 3, 6, 9 e 12 meses de antecedência. Avaliaram-se cinco algoritmos (Dummy Baseline, Regressão Logística, Gaussian Naive Bayes, Random Forest e HistGradientBoosting) em dois cenários controlados: Modelo 2 (histórico longo com variáveis de superfície e atmosféricas, 1951–2009) e Modelo 3 (enriquecido com convecção OLR e conteúdo de calor subsuperficial, 1979–2009). Em teste cego fora da amostra (2010 a 2025), a 3 meses de antecedência, o HistGradientBoosting obteve F1-Score de 0,400 e ROC-AUC de 0,810 no Modelo 3, enquanto a Regressão Logística alcançou Recall de 88,9%, ao custo de muitos alarmes falsos. Um experimento de controle (Modelo 2 treinado no mesmo período do Modelo 3) mostrou que os anos adicionais de dados de superfície não melhoraram o desempenho e que OLR e calor subsuperficial trouxeram um ganho modesto, restrito a 3 meses e aos modelos não lineares. O desempenho piora em horizontes maiores, o que é consistente com a barreira de primavera, e a faixa de 3 a 6 meses oferece o melhor equilíbrio entre antecedência e acerto. As conclusões se apoiam em apenas três episódios no período de teste.

**Palavras-chave:** El Niño, Machine Learning, CRISP-DM, Séries Temporais Climáticas, Previsão Antecipada.

---

**Abstract.** This study investigates the feasibility of predicting the onset of El Niño – Southern Oscillation (ENSO) episodes using supervised machine learning within the CRISP-DM framework. Using 75 years of official monthly time series from NOAA (1951–2025), we implemented the climatological detection criterion based on the Relative Oceanic Niño Index (RONI $\ge +0.5$ °C for at least five consecutive overlapping seasons), capturing 22 historical episodes. Binary classification targets were constructed for lead horizons of 1, 3, 6, 9, and 12 months. Five algorithms (Dummy Baseline, Logistic Regression, Gaussian Naive Bayes, Random Forest, and HistGradientBoosting) were evaluated across two controlled configurations: Model 2 (long historical record with sea surface temperature anomalies and SOI, 1951–2009) and Model 3 (enriched with OLR and equatorial upper-ocean heat content, 1979–2009). Evaluated on an out-of-sample holdout test set (2010–2025) at a 3-month lead, HistGradientBoosting on Model 3 achieved an F1-Score of 0.400 and a ROC-AUC of 0.810, while Logistic Regression reached 88.9% Recall at the cost of many false alarms. A control experiment (Model 2 trained over the same period as Model 3) showed that the extra decades of surface-only data did not improve performance, and that OLR and heat content brought a modest gain restricted to the 3-month lead and to non-linear models. Performance degrades at longer leads, consistent with the spring barrier, and the 3-to-6-month range offers the best trade-off between lead time and accuracy. Conclusions rest on only three onset events in the test period.

**Keywords:** El Niño, Machine Learning, CRISP-DM, Climate Time Series, Early Warning Systems.

---

## 1. Introdução

O fenômeno El Niño — Oscilação Sul (ENSO) constitui a principal fonte de variabilidade climática interanual do planeta, exercendo teleconexões profundas sobre os regimes hidrológicos globais, regimes de monções, produtividade agrícola, segurança alimentar e incidência de desastres naturais em diversos continentes, inclusive na América do Sul e no Brasil (Trenberth, 1997; McPhaden et al., 2006).

A capacidade de antecipar a deflagração de novos episódios com meses de antecedência é crucial para o planejamento governamental e setorial (gestão de bacias hidrográficas, setor elétrico e agronegócio). Contudo, a previsão climática sazonal enfrenta barreiras físicas complexas, destacando-se a chamada "Barreira de Previsibilidade da Primavera Boreal" (*Spring Predictability Barrier*), período durante o qual o acoplamento entre os ventos alísios e a termoclina enfraquece, reduzindo o sinal preditivo (Webster e Yang, 1992).

Tradicionalmente, a previsão operacional de ENSO depende de Modelos de Circulação Geral Acoplados Oceano-Atmosfera (AOGCMs), que demandam elevado custo computacional e parametrizações empíricas. Recentemente, abordagens fundamentadas em Aprendizado de Máquina (*Machine Learning* — ML) emergiram como alternativas complementares promissoras, capazes de extrair relações não lineares diretamente de dados observacionais (Ham et al., 2019).

Este artigo apresenta o desenvolvimento completo de um projeto de Machine Learning estruturado conforme o padrão de processo **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*). O objetivo central consiste em responder cientificamente à seguinte questão de pesquisa:

> *Com base exclusivamente nas variáveis oceânicas e atmosféricas conhecidas no mês corrente, é viável prever o início de um episódio de El Niño dentro de horizontes futuros de 1, 3, 6, 9 e 12 meses?*

Adicionalmente, investiga-se se a inclusão de variáveis físicas tridimensionais (radiação de onda longa emitida e anomalia do conteúdo de calor subsuperficial) compensa a redução do tamanho amostral histórico disponível.

---

## 2. Fundamentação Teórica e Trabalhos Relacionados

### 2.1 O Fenômeno ENSO e Índices Diagnósticos
O ENSO compreende oscilações acopladas entre o Oceano Pacífico tropical e a atmosfera global. A fase quente (El Niño) manifesta-se através de anomalias positivas na Temperatura da Superfície do Mar (TSM) nas regiões equatorial central e oriental (Niño 1+2, Niño 3, Niño 3.4 e Niño 4), acompanhadas pelo enfraquecimento dos ventos alísios e declínio do *Southern Oscillation Index* (SOI), índice baseado no gradiente barométrico entre Tahiti e Darwin (Ropelewski e Jones, 1987).

Para diagnóstico e classificação oficial dos episódios, a NOAA (*National Oceanic and Atmospheric Administration*) adotou historicamente o *Oceanic Niño Index* (ONI). Mais recentemente, introduziu-se o **RONI** (*Relative Oceanic Niño Index*), que calcula a anomalia trimestral da região Niño 3.4 relativa à média dos trópicos globais, removendo a tendência de aquecimento global antropogênico de fundo e evitando a detecção espúria de eventos em cenários de aquecimento secular (L'Heureux et al., 2024).

### 2.2 Física Subsuperficial e Mecanismo de Recarga/Descarga
O paradigma clássico do oscilador recarregado (*recharge oscillator*) estabelece que o calor acumulado na camada superior do oceano (0–300 m) atua como memória térmica fundamental: anomalias de calor subsuperficial propagam-se para leste na forma de ondas de Kelvin equatoriais meses antes de aquecerem a superfície (Jin, 1997). Logo, hipóteses climatológicas sugerem que o conteúdo de calor equatorial e a convecção tropical (medida via OLR — *Outgoing Longwave Radiation*) devam aumentar a previsibilidade de médio prazo.

---

## 3. Metodologia (Processo CRISP-DM)

Adotou-se o modelo de referência CRISP-DM, cobrindo as fases de Entendimento do Negócio, Entendimento dos Dados, Preparação dos Dados, Modelagem e Avaliação dos Resultados.

```
+-----------------------------------------------------------------------------------+
|                            METODOLOGIA CRISP-DM                                   |
+-----------------------------------------------------------------------------------+
| 1. Entendimento do Negócio: Formulação da questão de pesquisa e horizontes (1–12m)|
| 2. Entendimento dos Dados: Coleta NOAA, saneamento de sentinelas (-99.9) e EDA    |
| 3. Preparação dos Dados: Rotulagem do evento RONI, Lags, Deltas e Split Temporal  |
| 4. Modelagem: 5 Algoritmos (Dummy, RegLog, Naive Bayes, Random Forest, HistGB)    |
| 5. Avaliação: Teste Fora da Amostra (2010–2025), F1, Recall, Balanced Acc, ROC-AUC|
+-----------------------------------------------------------------------------------+
```

### 3.1 Coleta e Saneamento da Base Histórica
Foram coletadas séries temporais mensais contínuas diretamente dos repositórios oficiais da NOAA (CPC e PSL) cobrindo o período de janeiro de 1951 a dezembro de 2025 (900 observações mensais consecutivas):
1. **Regiões Niño (ERSSTv5)**: anomalias de TSM para Niño 1+2, Niño 3, Niño 4 e Niño 3.4;
2. **SOI (CPC)**: índice padronizado da oscilação atmosférica sul;
3. **OLR Equatorial (CPC/PSL)**: radiação de onda longa (disponível desde jun/1974);
4. **Conteúdo de Calor Subsuperficial (CPC/PSL)**: anomalia térmica nos 300 m superiores do Pacífico equatorial (disponível desde jan/1979);
5. **RONI (ERSSTv6)**: índice trimestral centrado para identificação oficial dos episódios.

Todos os sentinelas numéricos negativos (`-99.9`, `-999.9`, `-9999.0`) e meses não consolidados foram convertidos em `NaN`.

### 3.2 Rotulagem Formal de Início de Episódio (Onset Detection)
Um episódio de El Niño é formalmente caracterizado quando o índice RONI permanece igual ou superior a $+0{,}5$ °C durante pelo menos **cinco temporadas consecutivas de três meses** (ex.: DJF, JFM, FMA, MAM, AMJ).

Para construir o alvo de início (*onset*):
* Identificaram-se sequências de anomalia sustentada com duração $\ge 5$ trimestres.
* Apenas a **primeira temporada** de cada sequência qualificada foi rotulada com $1$ (`el_nino_onset = 1`).
* As temporadas subsequentes de um evento já estabelecido foram rotuladas com $0$, impedindo que a continuidade do evento fosse confundida com um novo início.
* O algoritmo identificou com exatidão **22 episódios históricos de El Niño** entre 1951 e 2025, reproduzindo o catálogo histórico da NOAA.

### 3.3 Construção dos Alvos por Horizonte ($h \in \{1, 3, 6, 9, 12\}$ meses)
Para cada mês $t$, a variável-alvo $y_t^{(h)}$ foi definida como:
$$y_t^{(h)} = \begin{cases} 1, & \text{se } \exists \, k \in (t, t + h] \text{ tal que } \text{onset}_k = 1 \\ 0, & \text{caso contrário} \end{cases}$$

Os últimos $h$ meses da base, cujo intervalo futuro não é completamente observável, foram preenchidos com `NaN` e removidos do respectivo experimento, eliminando falsos negativos artificiais. A proporção de classes positivas varia conforme o horizonte: 2,45% (1 mês), 7,36% (3 meses), 14,43% (6 meses), 21,55% (9 meses) e 28,72% (12 meses).

### 3.4 Engenharia de Atributos (Feature Engineering)
A partir das variáveis brutas de estado, extraíram-se atributos para capturar dinâmica e memória temporal sem vazamento de dados:
* **Defasagens temporais (*lags*)**: $x_{t-1}, x_{t-2}, x_{t-3}, x_{t-6}$;
* **Variações instantâneas (*deltas*)**: $\Delta_1 = x_t - x_{t-1}$ e $\Delta_3 = x_t - x_{t-3}$;
* **Médias móveis retrospectivas**: janela causal de 3 meses ($\bar{x}_{t-2:t}$);
* **Sazonalidade cíclica**: $\sin(2\pi m / 12)$ e $\cos(2\pi m / 12)$, onde $m$ é o mês do ano.

Para o **Modelo 2** foram geradas 42 variáveis preditoras; para o **Modelo 3**, 58 preditores.

### 3.5 Particionamento Temporal Cronológico (Out-of-Sample)
Para respeitar estritamente a causalidade física e impedir vazamento do futuro para o passado:
* **Treinamento e Validação**: Janeiro de 1951 a Dezembro de 2009 (Modelo 2) / Janeiro de 1979 a Dezembro de 2009 (Modelo 3);
* **Teste Fora da Amostra (OOS)**: Janeiro de 2010 a Dezembro de 2025 (16 anos completos de avaliação cega em dados nunca vistos).

Todos os transformadores (imputação pela mediana e padronização por Z-score) foram ajustados exclusivamente no conjunto de treinamento.

### 3.6 Experimento de Controle (Modelo 2 comum)
Como o Modelo 2 e o Modelo 3 diferem tanto nas variáveis quanto no período de treinamento, foi incluído o **Modelo 2 comum**: as mesmas variáveis do Modelo 2, treinadas no mesmo período do Modelo 3 (1979–2009). A comparação Modelo 2 → Modelo 2 comum isola o efeito de retirar os anos antigos; a comparação Modelo 2 comum → Modelo 3 isola o efeito de OLR e calor subsuperficial.

---

## 4. Configuração dos Modelos e Métricas

Foram implementados cinco algoritmos representativos de diferentes paradigmas de aprendizado:
1. **Dummy Baseline**: classificador ingênuo da classe mais frequente;
2. **Regressão Logística**: modelo linear com regularização $L_2$ e ponderação de classes (`class_weight='balanced'`);
3. **Gaussian Naive Bayes**: classificador probabilístico bayesiano;
4. **Random Forest Classifier**: ensemble não-linear com 100 estimadores, profundidade máxima de 4 e rebalanceamento de classes;
5. **HistGradientBoostingClassifier**: algoritmo moderno de Gradient Boosting baseado em histogramas com suporte nativo a dados com assimetria e valores faltantes.

Diante do severo desbalanceamento de classes, a acurácia clássica é comprovadamente falha. A avaliação pautou-se em **Precisão, Recall (Sensibilidade), F1-Score, Balanced Accuracy** ($\frac{\text{Sensibilidade} + \text{Especificidade}}{2}$) e **Área sob a Curva ROC (ROC-AUC)**.

---

## 5. Resultados e Discussão

### 5.1 Desempenho Comparativo no Teste Fora da Amostra (2010–2025)

A Tabela 1 sintetiza o desempenho dos algoritmos para o horizonte de 3 meses (antecedência tática/estratégica) e para o horizonte de 6 meses (antecedência semestral).

| Horizonte | Modelo | Algoritmo | Acurácia | Precisão | Recall | F1-Score | Balanced Acc | ROC-AUC |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **3 meses** | M2 (1951) | Dummy Baseline | 0,952 | 0,000 | 0,000 | 0,000 | 0,500 | 0,500 |
| **3 meses** | M2 (1951) | Regressão Logística | 0,704 | 0,102 | 0,667 | 0,176 | 0,686 | 0,801 |
| **3 meses** | M2 (1951) | Gaussian Naive Bayes | 0,693 | 0,070 | 0,444 | 0,121 | 0,575 | 0,515 |
| **3 meses** | M2 (1951) | Random Forest | 0,746 | 0,102 | 0,556 | 0,172 | 0,656 | 0,635 |
| **3 meses** | M2 (1951) | HistGradientBoosting | 0,899 | 0,143 | 0,222 | 0,174 | 0,578 | 0,672 |
| **3 meses** | **M3 (1979)** | **HistGradientBoosting** | **0,921** | **0,312** | **0,556** | **0,400** | **0,747** | **0,810** |
| **3 meses** | **M3 (1979)** | **Regressão Logística** | 0,693 | 0,123 | **0,889** | 0,216 | **0,786** | **0,817** |
| **3 meses** | **M3 (1979)** | Random Forest | 0,815 | 0,158 | 0,667 | 0,255 | 0,744 | 0,799 |
| **3 meses** | **M3 (1979)** | Gaussian Naive Bayes | 0,735 | 0,064 | 0,333 | 0,107 | 0,544 | 0,706 |
| **6 meses** | M2 (1951) | Regressão Logística | 0,581 | 0,143 | 0,667 | 0,235 | 0,617 | 0,688 |
| **6 meses** | **M3 (1979)** | **Regressão Logística** | 0,565 | 0,161 | **0,833** | 0,270 | **0,685** | **0,724** |
| **6 meses** | **M3 (1979)** | **Random Forest** | 0,715 | 0,193 | 0,611 | **0,293** | 0,669 | 0,718 |
| **6 meses** | **M3 (1979)** | **HistGradientBoosting** | **0,796** | **0,222** | 0,444 | **0,296** | 0,639 | 0,696 |

### 5.2 Análise Crítica dos Resultados

1. **A Falácia da Acurácia no Dummy Baseline**:
   O modelo Dummy atingiu acurácia de 95,2% no horizonte de 3 meses. Contudo, seu Recall, F1 e capacidade preditiva são rigorosamente nulos (ROC-AUC = 0,500). Isso comprova empiricamente a necessidade de métricas balanceadas em eventos climáticos raros.

2. **Modelo 3 versus Modelo 2 e o experimento de controle**:
   Com o HistGradientBoosting a 3 meses, o F1-Score vai de 0,174 (Modelo 2) para 0,400 (Modelo 3) e o ROC-AUC de 0,672 para 0,810. Essa comparação mistura dois efeitos, e o controle (Modelo 2 comum) os separa. O ROC-AUC a 3 meses, por modelo:

   | Algoritmo | M2 (1951) | M2 comum (1979) | M3 (1979) |
   | :--- | :---: | :---: | :---: |
   | HistGradientBoosting | 0,672 | 0,736 | 0,810 |
   | Random Forest | 0,635 | 0,773 | 0,799 |
   | Gaussian Naive Bayes | 0,515 | 0,664 | 0,706 |
   | Regressão Logística | 0,801 | 0,848 | 0,817 |

   * **Os anos antigos não ajudaram.** Treinar só a partir de 1979 aumentou o ROC-AUC de todos os algoritmos, de M2 (1951) para M2 comum (1979). Uma explicação plausível, não testada, é a diferença de qualidade dos dados anteriores à era dos satélites.
   * **OLR e calor deram um ganho modesto.** De M2 comum para M3, o ROC-AUC sobe 0,074 (HistGradientBoosting), 0,026 (Random Forest) e 0,042 (Naive Bayes), mas cai 0,031 na Regressão Logística. A 6 meses não há ganho claro (HistGradientBoosting: 0,699 para 0,696).
   * Em 9 e 12 meses o Modelo 2 de 1951 foi melhor que o Modelo 3 (ex.: HistGradientBoosting a 12 meses, F1 0,495 contra 0,378).

3. **Especialização dos Algoritmos**:
   * **Regressão Logística como Sistema de Alerta Máximo**: Com ponderação de classes, a Regressão Logística atingiu **88,9% de Recall a 3 meses** (capturou 8 de 9 meses positivos no conjunto de teste cego, que correspondem a 3 episódios) e **83,3% a 6 meses**. É o modelo ideal para defesa civil e gestão de risco onde o custo de não prever um evento (falso negativo) é crítico.
   * **HistGradientBoosting como Previsor Equilibrado**: Demonstrou a maior precisão (31,2%) e acurácia balanceada sólida (74,7%), minimizando alarmes falsos operacionais.

4. **Degradação com a Antecedência**:
   Na Regressão Logística, o ROC-AUC cai continuamente com o horizonte (0,94 em 1 mês; 0,82; 0,72; 0,62; 0,57 em 12 meses). Nos demais algoritmos o comportamento oscila (HistGradientBoosting: 0,69; 0,81; 0,70; 0,72; 0,67). O F1-Score não cai de forma limpa porque a proporção de positivos cresce com o horizonte (de 2,45% a 28,72%). A 1 mês os números são os melhores, mas a antecedência é curta demais para uso prático. A faixa de 3 a 6 meses é o melhor equilíbrio entre antecedência e acerto. A piora em 9 e 12 meses é **consistente com** a barreira de previsibilidade da primavera, hipótese não testada diretamente neste trabalho.

5. **Importância dos Preditores (Feature Importance)**:
   Na Random Forest (3 meses, Modelo 3) a importância está distribuída entre muitos atributos correlacionados, nenhum acima de 0,09. Os mais importantes foram `nino4_anom_roll3` (0,085), `nino34_anom_roll3`, `nino34_anom`, `nino4_anom` e `nino3_anom_lag3`. O calor subsuperficial aparece com defasagem de 6 meses (`heat_content_lag6`, 8ª posição). Na importância por permutação do HistGradientBoosting, `heat_content_lag6` empata na primeira posição. O ranking de importâncias é uma evidência fraca, pois atributos correlacionados dividem a importância.

6. **Limitações da Avaliação**:
   * No teste, os 9 meses positivos a 3 meses correspondem a apenas **três inícios de episódio** (março/2015, outubro/2018 e julho/2023). O Recall de 88,9% significa 8 de 9 meses.
   * O Modelo 3 aprende com cerca de 10 inícios de episódio e o Modelo 2 com 19.
   * Não houve ajuste de hiperparâmetros, conjunto de validação separado nem repetição com outras sementes.
   * As séries são médias regionais, não campos espaciais.

---

## 6. Considerações Finais

Este projeto conduziu um ciclo rigoroso de Machine Learning sobre 75 anos de observações climáticas do Pacífico equatorial, respondendo à questão de pesquisa: **é possível prever o início de episódios de El Niño com 3 a 6 meses de antecedência, com desempenho acima do acaso (ROC-AUC de 0,70 a 0,82), utilizando Machine Learning supervisionado, embora com muitos alarmes falsos e com evidência baseada em apenas três episódios de teste.**

As principais contribuições deste estudo incluem:
1. A formulação de um pipeline reprodutível, auditável e estritamente cronológico, com cuidados explícitos contra vazamento de dados;
2. A constatação, por meio de um experimento de controle, de que os anos adicionais de dados de superfície não melhoraram o desempenho e de que OLR e calor subsuperficial trazem um ganho modesto, restrito a 3 meses e aos modelos não lineares;
3. A comparação de múltiplos algoritmos sob métricas adequadas a eventos raros, fornecendo tanto um modelo de alta sensibilidade para alerta precoce (Regressão Logística, Recall 88,9%) quanto um modelo de alta precisão operacional (HistGradientBoosting, ROC-AUC 0,810).

Como trabalhos futuros, recomenda-se investigar técnicas de calibração de probabilidades (Platt scaling), o emprego de modelos de *Deep Learning* orientados a grafos ou redes neurais convolucionais sobre campos espaciais contínuos de TSM (OISST/ERA5), e a predição da intensidade contínua das anomalias via regressão.

---

## Referências Bibliográficas

* HAM, Y.-G.; KIM, J.-H.; LUO, J.-J. Deep learning for multi-year ENSO forecasts. **Nature**, v. 573, n. 7775, p. 568–572, 2019.
* JIN, F.-F. An equatorial ocean recharge oscillator for ENSO. Part I: Conceptual model. **Journal of the Atmospheric Sciences**, v. 54, n. 7, p. 811–829, 1997.
* L’HEUREUX, M. L. et al. Relative Oceanic Niño Index: An improved indicator of ENSO in a warming climate. **Geophysical Research Letters**, 2024.
* MCPHADEN, M. J.; ZEBIAK, S. E.; GLANTZ, M. H. ENSO as an integrating concept in earth science. **Science**, v. 314, n. 5806, p. 1740–1745, 2006.
* ROPELEWSKI, C. F.; JONES, P. D. An extension of the Tahiti–Darwin Southern Oscillation Index. **Monthly Weather Review**, v. 115, n. 9, p. 2161–2165, 1987.
* TRENBERTH, K. E. The definition of El Niño. **Bulletin of the American Meteorological Society**, v. 78, n. 12, p. 2771–2778, 1997.
* WEBSTER, P. J.; YANG, S. Monsoon and ENSO: Selectively interactive systems. **Quarterly Journal of the Royal Meteorological Society**, v. 118, n. 507, p. 877–926, 1992.
