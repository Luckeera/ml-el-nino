# Como colocar o projeto no Google Colab

O notebook `src/Atividade_01_CRISP_DM.ipynb` já está preparado para o Colab: a célula da seção 2.2 detecta o ambiente, clona o repositório e acha os dados sozinha. Esse caminho foi testado a partir de uma pasta vazia, e as 75 linhas de resultado saíram idênticas às da execução local.

## O que você precisa subir

| O quê | Onde | Observação |
|---|---|---|
| **O notebook** (`src/Atividade_01_CRISP_DM.ipynb`) | Colab | É o entregável. Contém todo o código, as visualizações e as conclusões. |
| **Os dados** (5 arquivos em `src/data/enso/raw/`) | GitHub (clone automático) ou upload manual | O notebook baixa sozinho ao clonar o repositório. |

Nada mais precisa ser instalado: pandas, numpy, scikit-learn, seaborn e matplotlib já vêm no Colab.

## Passo a passo (caminho recomendado)

1. **Envie os commits para o GitHub** (o repositório local está à frente do remoto). No terminal do projeto: `git push`. O repositório precisa estar **público** para o clone automático funcionar (hoje está).
2. No Colab: *Arquivo > Abrir notebook > GitHub*, informe `Luckeera/ml-el-nino` e escolha `src/Atividade_01_CRISP_DM.ipynb`.
   Alternativa sem GitHub: *Arquivo > Fazer upload do notebook* e selecione o arquivo `.ipynb`.
3. *Ambiente de execução > Executar tudo*. Leva cerca de 1 minuto.
4. Confira que não há erros (células em vermelho) e que os gráficos aparecem.
5. *Arquivo > Salvar uma cópia no Drive* e depois compartilhe: *Compartilhar > Qualquer pessoa com o link > Leitor*. Esse é o link a enviar. Se a atividade pedir o arquivo, use *Arquivo > Fazer download > .ipynb* (com as saídas já executadas).

## Se o clone falhar (sem internet ou repositório privado)

Na célula da seção 2.3 há um **plano B comentado**. Descomente as linhas, execute a célula e selecione, na janela que abrir, os 5 arquivos de `src/data/enso/raw/`:

- `nino_regions_ersstv5.txt`
- `soi_cpc.txt`
- `olr_equatorial_cpc.csv`
- `heat_content_cpc.csv`
- `roni_ersstv6.txt`

## Se a professora exigir o template dela

O enunciado diz que a estrutura do Colab é fornecida por ela. Não consegui abrir o link do template. Se for obrigatório usá-lo:

1. Abra o template e use *Arquivo > Salvar uma cópia no Drive*.
2. Copie as células do nosso notebook para a seção correspondente do template:

| Fase CRISP-DM | Seções do nosso notebook | O que contém |
|---|---|---|
| Compreensão do Negócio | 1.1 a 1.5 | Contexto, problema, objetivo, tipo de aprendizado e critérios de sucesso |
| Compreensão dos Dados | 2.1 a 2.7 | Fontes, importações, leitura e limpeza, dicionário, EDA, ausentes, séries, correlação, duplicados e checklist |
| Preparação dos Dados | 3.1 a 3.4 | Rótulo do El Niño, alvos por horizonte, atributos, divisão treino/teste |
| Modelagem | 4 e 4.1 | Os 5 algoritmos e o treino dos experimentos |
| Avaliação | 5.1 a 5.6 | Tabela de desempenho, controle, degradação, matrizes de confusão, ROC, importância e limitações |
| Conclusões | 6 | Resposta à pergunta de pesquisa |
| Implantação | não se aplica | Conforme o enunciado |

3. **Copie sempre as células na ordem**, de cima para baixo: as variáveis (`df_enso`, `HORIZONS`, `artifacts_m3`...) são criadas ao longo do notebook e usadas nas células seguintes.
4. As seções 2.2 (importações) e 2.2.1 (parâmetros) e a 2.3 (dados) vão juntas, no início da parte de dados.

## Checklist antes de entregar

- [ ] *Executar tudo* roda do começo ao fim sem erro.
- [ ] Todos os gráficos e tabelas aparecem.
- [ ] O cabeçalho tem os nomes e matrículas corretos da equipe.
- [ ] O link do Colab abre em uma janela anônima (compartilhamento por link).
- [ ] O notebook salvo contém as saídas (rode tudo antes de salvar).
