# Conteúdo dos Slides da Apresentação (10 minutos) — Trabalho Final de Machine Learning

**Projeto:** Previsão de Início de Episódios de El Niño via Machine Learning (CRISP-DM)
**Tempo planejado:** 9:30 (limite da professora: 10:00)
**Arquivo dos slides:** [`apresentacao/Apresentacao_El_Nino.pptx`](../apresentacao/Apresentacao_El_Nino.pptx) (PDF ao lado). As falas completas estão nas notas do apresentador de cada slide.
**Falas completas e guias de estudo:** pasta [`apresentacao/`](../apresentacao/) (`FALAS_APRESENTACAO.md` e `guias/`).

Este arquivo descreve **o que aparece em cada slide**. O texto falado fica em `apresentacao/FALAS_APRESENTACAO.md`, para existir uma única versão do roteiro.

## Divisão de falas e tempo

| Ordem | Apresentador | Slides | Início | Duração |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Lucas | 1 e 2 | 0:00 | 1:45 |
| 2 | Cássio | 3 | 1:45 | 2:00 |
| 3 | Caio | 4 | 3:45 | 2:00 |
| 4 | Eden | 5 e 6 | 5:45 | 2:00 |
| 5 | Beatriz | 7 e 8 | 7:45 | 1:45 |

---

## Slide 1 — Capa e contextualização (Lucas)
* **Título:** Previsão de Início de Episódios de El Niño via Machine Learning
* **Subtítulo:** Abordagem CRISP-DM com indicadores oceânicos e atmosféricos do Pacífico equatorial
* **Equipe:** Lucas, Cássio, Caio, Eden e Beatriz — UNAMA 2026.2
* **Visual:** mapa do Pacífico com a região aquecida; ícones de impactos (seca na Amazônia e no Nordeste, chuvas no Sul, hidrelétricas, agricultura).

## Slide 2 — Problema e pergunta de pesquisa (Lucas)
* **Pergunta:** "Com base somente no que se sabe em um determinado mês, vai começar um episódio de El Niño nos próximos *h* meses?"
* **Tipo:** aprendizado supervisionado, classificação binária (0 = não, 1 = sim).
* **Horizontes:** 1, 3, 6, 9 e 12 meses.
* **Desafio:** eventos raros. Proporção de meses positivos: 2,45% (1 mês) a 28,72% (12 meses).

## Slide 3 — Dados (Cássio)
* **Fonte:** NOAA (CPC, PSL, NCEI). 900 meses, de jan/1951 a dez/2025.
* **Variáveis:** anomalias de TSM (Niño 1+2, 3, 3.4 e 4), SOI, OLR (desde 1974), conteúdo de calor nos 300 m (desde 1979). RONI usado apenas para criar o alvo.
* **Tratamento:** códigos de "sem dado" (−99,9 etc.) convertidos em valores ausentes.
* **Dois experimentos:** Modelo 2 (1951–2009, variáveis de superfície e SOI) e Modelo 3 (1979–2009, com OLR e calor).
* **Destaque:** correlação SOI × Niño 3.4 = −0,72; calor × Niño 3.4 = +0,65.

## Slide 4 — Preparação dos dados (Caio)
* **Rótulo:** RONI ≥ +0,5 °C por pelo menos 5 trimestres seguidos; marca-se só o **primeiro mês** (22 episódios entre 1951 e 2025).
* **Alvo por horizonte:** 1 se houver início de episódio em algum dos próximos *h* meses.
* **Atributos:** valores de 1, 2, 3 e 6 meses atrás; variações em 1 e 3 meses; média móvel de 3 meses; seno e cosseno do mês. Total: 42 (Modelo 2) e 58 (Modelo 3).
* **Divisão:** treino até dez/2009; teste cego de 2010 a 2025, sem embaralhar. Pré-processamento ajustado só no treino.

## Slide 5 — Modelagem (Eden)
* **5 algoritmos:** Dummy (piso), Regressão Logística, Gaussian Naive Bayes, Random Forest, HistGradientBoosting. Todos com pesos de classe balanceados.
* **3 configurações de dados:** Modelo 2 (1951), **Modelo 2 comum (1979)**, que serve de controle, e Modelo 3 (1979).
* **Pergunta:** mais anos ou mais variáveis?

## Slide 6 — Resultados 1: efeito dos dados (Eden)
* **Título:** Os anos extras não ajudaram; OLR e calor deram ganho modesto.
* **Destaque:** acurácia do Dummy 95,2%, com Recall 0 e F1 0.
* **Gráfico:** ROC-AUC a 3 meses por algoritmo, em três configurações (0,5 = acaso):

| Algoritmo | Modelo 2 (1951) | Modelo 2 comum (1979) | Modelo 3 (1979) |
| :--- | :---: | :---: | :---: |
| HistGradientBoosting | 0,672 | 0,736 | 0,810 |
| Random Forest | 0,635 | 0,773 | 0,799 |
| Naive Bayes | 0,515 | 0,664 | 0,706 |
| Regressão Logística | 0,801 | 0,848 | 0,817 |

* **F1 do HistGradientBoosting:** 0,174 (Modelo 2), 0,286 (Modelo 2 comum), 0,400 (Modelo 3).

**Teste cego 2010–2025, 3 meses, Modelo 3 (para consulta):**

| Algoritmo | Acurácia | Precisão | Recall | F1 | Acur. balanceada | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Dummy | 0,952 | 0,000 | 0,000 | 0,000 | 0,500 | 0,500 |
| Regressão Logística | 0,693 | 0,123 | **0,889** | 0,216 | 0,786 | 0,817 |
| Naive Bayes | 0,735 | 0,064 | 0,333 | 0,107 | 0,544 | 0,706 |
| Random Forest | 0,815 | 0,158 | 0,667 | 0,255 | 0,744 | 0,799 |
| HistGradientBoosting | 0,921 | **0,312** | 0,556 | **0,400** | 0,747 | 0,810 |

## Slide 7 — Resultados 2: alarmes falsos e antecedência (Beatriz)
* **Título:** Regressão Logística não perde eventos; HistGradientBoosting alarma menos.
* **Matrizes de confusão (3 meses):** Regressão Logística [[123, 57], [1, 8]]; HistGradientBoosting [[169, 11], [4, 5]].
* **Gráfico:** ROC-AUC por horizonte (Regressão Logística 0,94; 0,82; 0,72; 0,62; 0,57. HistGradientBoosting 0,69; 0,81; 0,70; 0,72; 0,67).
* **Ressalva:** os 9 meses positivos são só 3 episódios (2015, 2018, 2023).
* **Importância (Random Forest):** médias de Niño 4 e Niño 3.4 lideram; calor defasado em 6 meses é o 8º.

## Slide 8 — Conclusão e proposta (Beatriz)
* **Resposta:** sim, é possível prever o início de El Niño com 3 a 6 meses de antecedência, acima do acaso (ROC-AUC de 0,70 a 0,82), com muitos alarmes falsos.
* **Proposta:** alerta em duas camadas: Regressão Logística (prontidão, Recall 88,9%) e HistGradientBoosting (confirmação, 11 alarmes falsos).
* **Limitações:** 3 episódios no teste, sem ajuste de hiperparâmetros, médias regionais.
* **Próximos passos:** calibrar probabilidades; campos espaciais de temperatura do mar.

---

## Guia para a arguição da banca (resumo)

* **Por que não Deep Learning?** São 22 episódios em 75 anos (cerca de 10 no treino do Modelo 3). Redes profundas precisam de muito mais exemplos.
* **Por que o Dummy tem 95,2% de acurácia?** Porque em 95,2% dos meses de teste não começa El Niño. Por isso usamos Recall, F1, acurácia balanceada e ROC-AUC.
* **Principal limitação?** Apenas 3 inícios de episódio no teste, ausência de ajuste de hiperparâmetros e uso de médias regionais. A barreira de previsibilidade da primavera é uma explicação plausível para a piora em 9 e 12 meses, mas não foi testada.
* **O calor subsuperficial é a variável mais importante?** Não na Random Forest, onde `nino4_anom_roll3` lidera e `heat_content_lag6` é o 8º. Na importância por permutação do HistGradientBoosting, `heat_content_lag6` empata na primeira posição.
