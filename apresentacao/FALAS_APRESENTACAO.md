# Falas da Apresentação (10 minutos) — Previsão de El Niño com Machine Learning

Equipe: Lucas, Cássio, Caio, Eden e Beatriz. Total planejado: **9:30** (limite de 10:00).

Os guias de estudo em PDF (`apresentacao/guias/`) explicam cada parágrafo e cada termo. O conteúdo dos slides está em `docs/APRESENTACAO_SLIDES.md`.

| Ordem | Quem | Parte | Slides | Início | Duração |
|:--:|:--|:--|:--|:--:|:--:|
| 1 | Lucas | Abertura, contexto e definição do problema | Slides 1 e 2 | 0:00 | 1:45 |
| 2 | Cássio | Entendimento dos dados (CRISP-DM fase 2) | Slide 3 | 1:45 | 2:00 |
| 3 | Caio | Preparação dos dados (CRISP-DM fase 3) | Slide 4 | 3:45 | 2:00 |
| 4 | Eden | Modelagem e resultados, parte 1 (CRISP-DM fases 4 e 5) | Slide 5 e primeira metade do slide 6 | 5:45 | 2:00 |
| 5 | Beatriz | Resultados, parte 2, conclusão e proposta | Segunda metade do slide 6 e slide 7 | 7:45 | 1:45 |

---

## Parte 1 — Lucas: Abertura, contexto e definição do problema

**Slides 1 e 2 · entra aos 0:00 · 1:45 · ≈ 249 palavras**

Boa noite, professora, e boa noite a todos. Nós somos o grupo formado por Lucas, Cássio, Caio, Eden e Beatriz, e hoje apresentamos o nosso projeto final de Machine Learning, desenvolvido com a metodologia CRISP-DM.

O tema é a previsão do início de episódios de El Niño. O El Niño é um aquecimento anormal das águas do Pacífico equatorial, e ele altera o regime de chuvas no mundo inteiro. No Brasil, está associado a secas na Amazônia e no Nordeste e a chuvas intensas no Sul, o que afeta a geração hidrelétrica, a agricultura e a Defesa Civil. Quem sabe com meses de antecedência consegue se planejar.

Hoje essa previsão é feita por modelos físicos de altíssimo custo computacional. A nossa pergunta foi: será que o Machine Learning, usando dados observacionais públicos da NOAA, consegue dar um alerta útil?

Formulamos o problema assim: com base somente no que sabemos em determinado mês, vai começar um episódio de El Niño nos próximos h meses? É uma classificação binária, de aprendizado supervisionado, porque temos 75 anos de histórico em que a resposta, sim ou não, é conhecida. Testamos cinco horizontes: 1, 3, 6, 9 e 12 meses.

E o grande desafio é que o evento é raro. Dependendo do horizonte, apenas de 2,5% a 29% dos meses são positivos. Um modelo que responde sempre "não" acerta quase tudo e não serve para nada. Por isso, toda a nossa avaliação foi desenhada em torno desse problema. Agora o Cássio apresenta os dados.

---

## Parte 2 — Cássio: Entendimento dos dados (CRISP-DM fase 2)

**Slide 3 · entra aos 1:45 · 2:00 · ≈ 283 palavras**

Obrigado, Lucas. Eu vou falar da base de dados, que é a fase de Entendimento dos Dados do CRISP-DM.

Usamos apenas fontes oficiais da NOAA, a agência climática dos Estados Unidos. São 75 anos de dados mensais, de janeiro de 1951 a dezembro de 2025, ou seja, 900 meses. As variáveis são: as anomalias de temperatura da superfície do mar em quatro regiões do Pacífico, chamadas Niño 1+2, 3, 3.4 e 4; o SOI, que mede a diferença de pressão atmosférica entre o Taiti e Darwin; o OLR, que indica a convecção, isto é, a formação de nuvens de chuva; o conteúdo de calor armazenado nos 300 metros superiores do oceano; e o RONI, o índice oficial que usamos apenas para marcar quando houve El Niño, nunca como variável de entrada.

Os arquivos da NOAA não deixam células vazias: usam códigos como menos 99,9 para dizer "sem dado". Se não tratássemos isso, o modelo leria menos 99,9 como se fosse uma temperatura real. Escrevemos funções de leitura que convertem esses códigos em valores ausentes.

E há um ponto importante: o OLR só existe a partir de 1974 e o conteúdo de calor a partir de 1979. Por isso criamos dois experimentos: o Modelo 2, com dados desde 1951 e apenas variáveis de superfície e SOI, e o Modelo 3, a partir de 1979, que acrescenta OLR e calor subsuperficial.

Na análise exploratória, os dados se comportaram como a física prevê: o SOI tem correlação de menos 0,72 com o Niño 3.4, porque quando a água esquenta a pressão cai, e o calor subsuperficial tem correlação positiva de 0,65 com a temperatura da superfície. Com os dados entendidos, o Caio explica como os preparamos.

---

## Parte 3 — Caio: Preparação dos dados (CRISP-DM fase 3)

**Slide 4 · entra aos 3:45 · 2:00 · ≈ 277 palavras**

Obrigado, Cássio. Eu cuido da Preparação dos Dados, que é onde mais tomamos cuidado para não enganar a nós mesmos.

Primeiro, precisamos definir o que é um El Niño. Seguimos a regra da NOAA: o índice RONI precisa ficar em 0,5 grau ou mais por pelo menos cinco trimestres consecutivos. E marcamos apenas o primeiro mês de cada episódio como início. Com essa regra, o código encontrou 22 episódios entre 1951 e 2025, incluindo os grandes de 1982, 1997, 2015 e 2023. Marcar só o início é essencial: se marcássemos o evento inteiro, o modelo só aprenderia que quem está em El Niño continua em El Niño, o que é trivial.

Depois, construímos o alvo para cada horizonte h: ele vale 1 se existir um início de El Niño em qualquer um dos próximos h meses. Os últimos h meses da série ficam sem alvo e são descartados, porque o futuro deles é desconhecido.

Em seguida, a engenharia de atributos. Para cada variável criamos os valores de 1, 2, 3 e 6 meses atrás, as variações em 1 e 3 meses, a média móvel de 3 meses, e o mês do ano em seno e cosseno. Isso dá 42 atributos no Modelo 2 e 58 no Modelo 3, e todos olham apenas para o passado.

Por fim, o ponto mais crítico: a divisão entre treino e teste. Não embaralhamos os dados. Treinamos até dezembro de 2009 e testamos de 2010 a 2025, 16 anos que o modelo nunca viu. Embaralhar misturaria futuro com passado e inflaria os resultados. Além disso, a imputação e a padronização são ajustadas só com o treino. Agora a Eden apresenta os modelos.

---

## Parte 4 — Eden: Modelagem e resultados, parte 1 (CRISP-DM fases 4 e 5)

**Slide 5 e primeira metade do slide 6 · entra aos 5:45 · 2:00 · ≈ 286 palavras**

Obrigada, Caio. Eu vou apresentar a modelagem e a primeira parte dos resultados.

Comparamos cinco algoritmos, acima dos três exigidos. O Dummy, que sempre responde "não", serve de piso de comparação. A Regressão Logística é um modelo linear, simples e interpretável. O Naive Bayes é o modelo probabilístico que vimos em aula. A Random Forest combina várias árvores de decisão. E o HistGradientBoosting constrói árvores em sequência, cada uma corrigindo os erros da anterior. Todos usam pesos de classe balanceados, para que errar um El Niño custe mais do que errar um mês normal, e rodamos tudo nos cinco horizontes.

O experimento também tem uma pergunta científica. O Modelo 2 tem 60 anos de treino, mas só dados de superfície. O Modelo 3 tem apenas 31 anos, mas inclui OLR e calor subsuperficial. Mais anos ou mais variáveis? Como os dois diferem em duas coisas ao mesmo tempo, criamos um controle: o Modelo 2 comum, com as variáveis de superfície, mas treinado no mesmo período do Modelo 3, a partir de 1979.

Vamos aos resultados no teste cego, de 2010 a 2025, com 3 meses de antecedência. O Dummy tem 95,2% de acurácia, mas Recall zero e F1 zero. Ele não detecta nenhum El Niño. Por isso olhamos Precisão, Recall, F1, acurácia balanceada e ROC-AUC.

Com o HistGradientBoosting a 3 meses, o Modelo 2 de 1951 teve F1 de 0,174 e AUC de 0,672. Treinando só a partir de 1979, sobe para 0,286 e 0,736: os anos extras não ajudaram. Acrescentando OLR e calor, no Modelo 3, chega a 0,400 e 0,810. O ganho do calor é real, porém modesto, e vale para os modelos não lineares: na Regressão Logística ele não ajudou. A Beatriz continua.

---

## Parte 5 — Beatriz: Resultados, parte 2, conclusão e proposta

**Segunda metade do slide 6 e slide 7 · entra aos 7:45 · 1:45 · ≈ 250 palavras**

Obrigada, Eden. Vou completar os resultados e fechar a apresentação.

A Regressão Logística teve o maior Recall: 88,9% a 3 meses. Ela detectou 8 dos 9 meses positivos do teste, mas gerou 57 alarmes falsos. É um perfil de alerta de prontidão: não deixa passar, mas alarma demais. O HistGradientBoosting é o oposto: só 11 alarmes falsos, mas acerta 5 dos 9.

Uma ressalva de honestidade científica: esses 9 meses positivos correspondem a apenas 3 inícios de episódio no período de teste: 2015, 2018 e 2023. Portanto, o resultado é um indício promissor, não uma prova definitiva.

Sobre o horizonte: quanto maior a antecedência, pior o desempenho, o que é coerente com a barreira de previsibilidade da primavera. A faixa de 3 a 6 meses é o melhor equilíbrio entre antecedência útil e acerto. Entre as variáveis mais importantes da Random Forest aparecem as anomalias do Niño 4 e do Niño 3.4 e o calor subsuperficial defasado em 6 meses.

Concluindo: sim, é possível prever o início de El Niño com 3 a 6 meses de antecedência, com desempenho acima do acaso, usando dados públicos e modelos clássicos. Nossa proposta é um alerta em duas camadas: a Regressão Logística como alerta de prontidão, e o HistGradientBoosting como confirmação, com menos alarmes falsos.

Como limitações, temos poucos episódios no teste, não fizemos ajuste de hiperparâmetros, e usamos médias por região em vez de mapas completos. Como próximos passos, calibrar as probabilidades e usar campos espaciais. Muito obrigada. Estamos abertos às perguntas.
