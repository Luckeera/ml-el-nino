# Roteiro da Apresentação Oral (10 Minutos) — Trabalho Final de Machine Learning

**Projeto:** Previsão de Início de Episódios de El Niño via Machine Learning (CRISP-DM)  
**Tempo Máximo:** 10 minutos (rigorosamente cronometrado)  
**Público-alvo:** Professora e banca avaliadora da disciplina de Machine Learning (UNAMA)

---

## ⏱️ Distribuição de Tempo por Slide

| Slide | Tópico | Tempo Estimado | Foco Principal |
| :---: | :--- | :---: | :--- |
| **1** | Capa, Contextualização e Relevância | 1 min | Impacto global do ENSO e motivação prática |
| **2** | Pergunta de Pesquisa e Horizontes de Previsão | 1 min | Delimitação formal do problema (Classificação Binária) |
| **3** | Base de Dados e Saneamento (CRISP-DM 2) | 1,5 min | Séries da NOAA (1951–2025), tratamento de sentinelas |
| **4** | Rotulagem do Evento RONI e Engenharia de Atributos (CRISP-DM 3) | 1,5 min | Regra dos 5 trimestres, lags, ausência de vazamento de dados |
| **5** | Estratégia de Modelagem (CRISP-DM 4) | 1,5 min | Os 5 algoritmos e os 2 cenários (Modelo 2 vs. Modelo 3) |
| **6** | Resultados Empíricos e Discussão Crítica (CRISP-DM 5) | 2 min | Falácia do Dummy, Recall de 88,9%, F1 de 0,40, ganho do calor |
| **7** | Conclusão, Proposta de Solução e Encerramento | 1,5 min | Resposta à pergunta de pesquisa e janela ótima (3 a 6 meses) |

---

## Slide 1: Capa e Contextualização do Problema (0:00 – 1:00)

### 📌 Conteúdo Visual do Slide
* **Título:** Previsão de Início de Episódios de El Niño via Machine Learning
* **Subtítulo:** Abordagem CRISP-DM Aplicada a Indicadores Multivariados do Pacífico Equatorial
* **Equipe:** Grupo de Machine Learning (UNAMA 2026.2)
* **Elementos Visuais:**
  * Mapa esquemático do aquecimento das águas do Pacífico (El Niño);
  * Ícones ilustrando impactos: secas na Amazônia e no Nordeste, cheias no Sul, impacto na geração hidrelétrica e no agronegócio.

### 🎙️ Roteiro de Fala (Pitch de Abertura)
> *"Boa noite, professora e colegas. Hoje apresentamos nosso projeto final de Machine Learning, onde aplicamos a metodologia CRISP-DM para resolver um dos desafios mais críticos da climatologia mundial: **a previsão antecipada do início de episódios de El Niño**.*  
> *O El Niño não é apenas um fenômeno meteorológico abstrato; ele altera o regime de chuvas em escala global, impactando diretamente a segurança alimentar, o setor elétrico brasileiro e a incidência de desastres naturais. Nosso objetivo foi investigar se algoritmos de Machine Learning conseguem identificar a deflagração desse fenômeno com meses de antecedência utilizando dados observacionais oficiais."*

---

## Slide 2: Definição do Problema e Pergunta de Pesquisa (1:00 – 2:00)

### 📌 Conteúdo Visual do Slide
* **Pergunta Central de Pesquisa:**
  > *"Com base exclusivamente nas condições conhecidas em um determinado mês, ocorrerá o início de um episódio de El Niño dentro de um horizonte futuro definido?"*
* **Tipo de Aprendizado:** Aprendizado Supervisionado — **Classificação Binária** ($y \in \{0, 1\}$).
* **Horizontes Avaliados:** **1, 3, 6, 9 e 12 meses** de antecedência.
* **Desafio Técnico:** Desbalanceamento severo de classes (eventos de início ocorrem em apenas 2,5% a 7,4% dos meses).

### 🎙️ Roteiro de Fala
> *"Estruturamos nosso problema como uma classificação binária supervisionada. Não tentamos prever o clima para daqui a 5 anos, mas sim responder: **dado o estado do oceano e da atmosfera hoje, um episódio de El Niño terá início nos próximos 3 ou 6 meses?**  
> Avaliamos 5 horizontes temporais: de 1 a 12 meses. O grande desafio técnico aqui é o desbalanceamento: como o início de um El Niño é um evento esporádico, a imensa maioria dos meses é 'não'. Por isso, nossa modelagem precisou ser desenhada para não cair na armadilha da acurácia ilusória."*

---

## Slide 3: Base de Dados e Entendimento dos Dados (2:00 – 3:30)

### 📌 Conteúdo Visual do Slide
* **Fonte:** Repositórios oficiais da NOAA (CPC e PSL) — 75 anos de registros (1951 a 2025).
* **900 observações mensais contínuas** sem interrupções temporais.
* **Tabela de Variáveis:**
  * Anomalias de TSM: Regiões Niño 1+2, 3, 3.4 e 4 (ERSSTv5);
  * Pressão atmosférica: Southern Oscillation Index (SOI);
  * Convecção tropical: Outgoing Longwave Radiation (OLR);
  * Energia subsuperficial: Conteúdo de Calor nos 300 m superiores do Pacífico.
* **Saneamento:** Conversão estrita de sentinelas negativos (`-99.9`, `-999.9`) em `NaN` e parser robusto do SOI.

### 🎙️ Roteiro de Fala
> *"No Entendimento dos Dados, coletamos 75 anos de séries históricas mensais da NOAA, de 1951 a 2025, totalizando 900 meses.  
> As fontes oficiais utilizavam convenções antigas com códigos sentinela como -99.9 para dados ausentes. Desenvolvemos uma rotina robusta de sanitização, tratando cada variável e integrando tanto dados de superfície (temperatura e pressão do SOI) quanto dados tridimensionais do oceano: a radiação de onda longa (OLR) e o conteúdo de calor armazenado até 300 metros de profundidade."*

---

## Slide 4: Preparação dos Dados e Engenharia de Atributos (3:30 – 5:00)

### 📌 Conteúdo Visual do Slide
* **Rotulagem Oficial pelo RONI:**
  * Regra NOAA: anomalia $\ge +0{,}5$ °C mantida por pelo menos 5 trimestres consecutivos;
  * Marcação estrita apenas do **primeiro mês de deflagração** (22 episódios históricos detectados com exatidão).
* **Engenharia de Features:**
  * Memória temporal (*Lags* de 1, 2, 3 e 6 meses);
  * Variação instantânea ($\Delta_1$ e $\Delta_3$);
  * Médias móveis retrospectivas de 3 meses;
  * Decomposição sazonal ($\sin$ e $\cos$ do mês).
* **Particionamento Temporal Rígido:**
  * Treino: 1951/1979 até 2009.
  * Teste Cego Fora da Amostra: 2010 a 2025 (16 anos nunca vistos).
  * ❌ *Zero data leakage* (sem embaralhamento aleatório).

### 🎙️ Roteiro de Fala
> *"Na etapa de Preparação dos Dados, implementamos a regra oficial da NOAA sobre o índice RONI. Detectamos com exatidão matemática os 22 eventos históricos de El Niño de 1951 a 2025, marcando estritamente o mês de início para que o modelo aprenda a prever a deflagração, e não apenas a continuação de um evento já instaurado.  
> Criamos atributos derivados para capturar a física do problema: defasagens temporais, aceleração térmica e componentes harmônicas de sazonalidade.  
> E um ponto metodológico essencial: jamais usamos train_test_split aleatório. Em dados climáticos isso causaria vazamento do futuro para o passado. Usamos corte cronológico: treinamos até 2009 e avaliamos os últimos 16 anos (2010 a 2025) como teste cego."*

---

## Slide 5: Modelagem e Experimentos Controlados (5:00 – 6:30)

### 📌 Conteúdo Visual do Slide
* **5 Algoritmos Comparados:**
  1. *Dummy Classifier* (Baseline da classe majoritária);
  2. *Regressão Logística* (Linear com regularização $L_2$ e pesos balanceados);
  3. *Gaussian Naive Bayes* (Modelo probabilístico clássico dos Labs);
  4. *Random Forest* (Ensemble de árvores não-linear);
  5. *HistGradientBoosting* (Gradient Boosting moderno de alta performance).
* **Os 2 Cenários de Comparação Científica:**
  * **Modelo 2 (1951–2009):** 60 anos de treino com variáveis de superfície e SOI.
  * **Modelo 3 (1979–2009):** 31 anos de treino, mas enriquecido com OLR e Conteúdo de Calor Subsuperficial.

### 🎙️ Roteiro de Fala
> *"Para atender à exigência de comparar múltiplos algoritmos, selecionamos 5 abordagens: desde o modelo Dummy de referência e o Naive Bayes visto em aula, até a Regressão Logística regularizada, Random Forest e HistGradientBoosting.  
> Mais do que testar modelos, desenhamos um experimento controlado: o Modelo 2 tinha mais dados históricos (60 anos), mas apenas de superfície. Já o Modelo 3 tinha menos anos (31 anos), porém contava com variáveis subsuperficiais de calor e convecção. A pergunta foi: **mais dados no tempo superam dados fisicamente mais ricos?**"*

---

## Slide 6: Resultados Empíricos e Discussão (6:30 – 8:30)

### 📌 Conteúdo Visual do Slide
* **Tabela de Desempenho no Teste Cego (2010–2025) — Horizonte de 3 Meses:**

| Modelo | Algoritmo | Acurácia | Precisão | Recall | F1-Score | Balanced Acc | ROC-AUC |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline | Dummy (Majoritária) | 95,2% | 0,00 | 0,00 | 0,000 | 0,500 | 0,500 |
| M2 (Superfície) | HistGradientBoosting | 89,9% | 14,3% | 22,2% | 0,174 | 0,578 | 0,672 |
| **M3 (Enriquecido)**| **HistGradientBoosting**| **92,1%** | **31,2%** | **55,6%** | **0,400** | **0,747** | **0,810** |
| **M3 (Enriquecido)**| **Regressão Logística** | 69,3% | 12,3% | **88,9%** | 0,216 | **0,786** | **0,817** |
| **M3 (Enriquecido)**| Random Forest | 81,5% | 15,8% | 66,7% | 0,255 | 0,744 | 0,799 |

* **Destaques Visuais:**
  * O salto do F1-Score no HistGradBoost: de **0,174 no M2 para 0,400 no M3 (+130% de ganho)**;
  * O Recall da Regressão Logística: **88,9%** (detectou 8 de 9 eventos reais);
  * Gráfico de importância de variáveis: **heat_content** disparado como a feature número 1.

### 🎙️ Roteiro de Fala
> *"Vejam os resultados obtidos no teste cego.  
> Primeiro: o Dummy tem 95,2% de acurácia, mas é completamente inútil (F1 zero e Recall zero). Isso prova que acurácia simples não serve para eventos raros.  
> Segundo: **a resposta empírica à nossa hipótese climática**. Quando comparamos o Modelo 2 com o Modelo 3 a 3 meses de antecedência, o HistGradientBoosting salta de um F1 de 0,174 para 0,400 — um aumento de 130%! O ROC-AUC vai a 0,81. Isso prova que a energia armazenada abaixo da superfície oceânica é infinitamente mais importante para prever El Niño do que simplesmente ter 28 anos adicionais de histórico de superfície.  
> Terceiro: para a Defesa Civil, a Regressão Logística atingiu **88,9% de Recall**, capturando quase a totalidade dos eventos históricos com antecedência."*

---

## Slide 7: Conclusão e Proposta de Solução (8:30 – 10:00)

### 📌 Conteúdo Visual do Slide
* **Resposta Conclusiva à Pergunta de Pesquisa:**
  * **SIM**, é plenamente possível prever o início de El Niño via Machine Learning;
  * A **janela ótima de antecedência situa-se entre 3 e 6 meses**; além de 6 meses, atua a barreira de previsibilidade da primavera boreal.
* **Proposta de Solução Integrada:**
  * Sistema de Alerta em Camadas:
    1. *Nível 1 (Sensibilidade Máxima)*: Regressão Logística (Recall 88,9%) dispara alerta de prontidão;
    2. *Nível 2 (Confirmação Operacional)*: HistGradientBoosting (Precisão 31,2%, AUC 0,81) confirma a probabilidade com baixo alarme falso.
* **Próximos Passos:** Calibração probabilística e incorporação de mapas de anomalia espacial (Deep Learning).

### 🎙️ Roteiro de Fala (Fechamento)
> *"Para concluir: respondendo com precisão à pergunta do trabalho — **sim, é possível prever o início do El Niño com antecedência**, e a janela entre 3 e 6 meses representa o ponto ótimo de previsibilidade.  
> Como proposta de solução para órgãos governamentais e empresas, propomos um **sistema em duas camadas**: a Regressão Logística atua como alerta primário de altíssima sensibilidade (evitando surpresas), enquanto o HistGradientBoosting faz o filtro de precisão operacional para mitigar alarmes falsos dispendiosos.  
> Demonstramos que com rigor metodológico CRISP-DM, respeito à causalidade temporal e variáveis fundamentadas na física do problema, modelos clássicos e ensembles de Machine Learning entregam resultados consistentes e de grande impacto social e econômico.  
> Muito obrigado, estamos abertos às perguntas da banca."*

---

## 🎯 Guia para a Arguição da Banca (Possíveis Perguntas e Respostas)

* **Pergunta 1:** *"Por que vocês não usaram uma Rede Neural / Deep Learning?"*  
  * **Resposta:** *"Temos apenas 22 eventos históricos de El Niño em 75 anos. Redes neurais profundas necessitam de milhares de exemplos para não sofrer overfitting severo. Ensembles como Random Forest e Gradient Boosting com regularização são matematicamente mais adequados para amostras climáticas tabulares desse porte."*

* **Pergunta 2:** *"Por que a acurácia do Dummy foi a maior de todas (95,2%)?"*  
  * **Resposta:** *"Porque em 95,2% dos meses não há início de El Niño. Se o modelo sempre chutar 'não', ele acerta 95,2% das vezes, mas tem 0% de utilidade. É o chamado Paradoxo da Acurácia, o que justifica termos avaliado Recall, F1 e Balanced Accuracy."*

* **Pergunta 3:** *"Qual a principal limitação do trabalho?"*  
  * **Resposta:** *"A Barreira de Primavera Boreal, que degrada o sinal para horizontes superiores a 6 meses, e o fato de termos usado séries agregadas espacialmente por regiões médias, em vez de campos contínuos de alta resolução em grade."*
