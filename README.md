# Teoria do Aprendizado Estatístico - Team Shannon

**Ciência de Dados · Fatec Rubens Lara - Baixada Santista**

Estimar e avaliar modelos de aprendizado a partir de dados - da regressão
às redes neurais e ao aprendizado não supervisionado - com
**pseudocódigo** e implementação em **R**.

![R](https://img.shields.io/badge/R-base-276DC3?style=flat&logo=r&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-success)
![Equipe](https://img.shields.io/badge/equipe-Team%20Shannon-0B3954)
![Banco](https://img.shields.io/badge/banco-ANTAQ%20local-lightgrey)

---

## Entrega final (pacote)

| Peça | Arquivo |
|---|---|
| Artigo final (9 p., RF + EDA) | [`entregas/entrega-2-final/artigo-final/artigo-final.pdf`](entregas/entrega-2-final/artigo-final/artigo-final.pdf) |
| Apresentação final (28 slides) | [`entregas/entrega-2-final/apresentacao-final/apresentacao-final-shannon.pdf`](entregas/entrega-2-final/apresentacao-final/apresentacao-final-shannon.pdf) |
| Entrega 1 (parcial) | [`entregas/entrega-1-parcial/entrega-1-pergunta.pdf`](entregas/entrega-1-parcial/entrega-1-pergunta.pdf) |

**Pergunta do projeto:** quando um navio é programado para atracar em Santos, quantas horas ele vai operar no berço? (T3 = `TOperacao`)

| Item | Valor |
|---|---|
| Recorte | Santos 2024, movimentação de carga, peso > 0, T3 ≤ P99 |
| n | 5.681 escalas |
| Entrega 1 | `lm` RMSE **23,7 h** vs média **32,8 h** |
| Entrega 2 | floresta aleatória, OOB MSE ≈ **0,182** (escala log) |
| Funil (MSE log) | base 0,624 → MQO 0,302 → GAM 0,267 → árvore 0,228 → **RF 0,182** |

Artigo e apresentação contam a mesma história: escolha da base ANTAQ/Santos, dicionário T1–T4, EDA ampla e segmentada, funil de modelos e floresta como modelo final.

---

## Sobre a disciplina

**Objetivo:**  
Utilizar conhecimentos estatísticos para análise e projeto de algoritmos de aprendizado de máquina para modelar, compreender e analisar conjuntos de dados complexos. Escrever esses algoritmos em pseudocódigo e executá-los por meio de linguagens de programação. Utilizar os conhecimentos adquiridos em problemas de Ciência de Dados para fundamentar a tomada de decisões baseadas em informações obtidas por meio de algoritmos de aprendizado de máquina.

**Ementa:**  
Teoria da aprendizagem estatística. Métodos de reamostragem. Expansão e regularização. Métodos de suavização. Método EM (Expectation-Maximization). Avaliação e seleção de modelos. Árvores de decisão. Redes neurais e aprendizado de máquina (redes Adaline, Madaline, Perceptron e Multilayer Perceptron - MLP). Máquina de vetores suporte. Agrupamentos. Componentes principais e independentes. Aplicação desses conhecimentos para solução dos problemas de Ciência de Dados, utilizando linguagem de programação.

**Professor:**  
Prof. Dr. João Paulo Ferreira de Mello  
([joao.mello12@fatec.sp.gov.br](mailto:joao.mello12@fatec.sp.gov.br))

**Equipe:** Team Shannon  

**Alunos:**  
Adriane da Costa Santos  
([adriane.santos01@aluno.cps.sp.gov.br](mailto:adriane.santos01@aluno.cps.sp.gov.br))

Danilo Prado de Lima Silva  
([danilo.silva25@aluno.cps.sp.gov.br](mailto:danilo.silva25@aluno.cps.sp.gov.br))

Victória Cabral Quintério  
([victoria.quinterio@aluno.cps.sp.gov.br](mailto:victoria.quinterio@aluno.cps.sp.gov.br))

**Linguagem das entregas:**  
Sempre **R base**.

**Banco de trabalho:**  
O Dataset de Dados Estatístico Aquaviário (ANTAQ), recorte 2021-2025, está em `estrutura/dataset` (~4,6 GB). Fica só na máquina local e no Google Drive; pelo tamanho não entra no GitHub.

---

## Cinco blocos do curso

| Bloco | Conteúdo                                          |
| ----- | ------------------------------------------------- |
| I     | Fundamentos do aprendizado estatístico            |
| II    | Supervisionado: avaliação e regularização         |
| III   | Modelos flexíveis: suavização, árvores, ensembles |
| IV    | Redes neurais e SVM                               |
| V     | Não supervisionado: agrupamento, EM, PCA/ICA      |

Neste repositório o funil entregue cobre os Blocos I–III e o início do V
(até agrupamento/PCA na Aula 12). Redes neurais e SVM (Bloco IV) não entram
nas atividades desta turma.

---

## Estrutura do repositório

```
.
├── README.md
├── estrutura/
│   ├── dataset/                      # ANTAQ local - fora do Git
│   └── codigos/                      # scripts .R das atividades
├── consolidados/
│   ├── consolidados-aulas/           # relatórios .md + graficos/
│   └── consolidados-tutora/          # diários Colab (teoria + Parte D)
├── conteudos/
│   ├── conteudos-aulas/              # PDFs das aulas
│   └── conteudos-tutora/             # GUIA_ESTUDO_*.md
├── entregas/
│   ├── entrega-1-parcial/            # Entrega 1 (pergunta + lm)
│   └── entrega-2-final/
│       ├── artigo-final/             # Rnw + PDF (9 p., RF)
│       ├── apresentacao-final/       # PDF/PPTX (28 slides) + gerador
│       └── modelo-professor/         # template abnTeX2
└── .to-delete-trash/                 # layout antigo
```

| Pasta | Conteúdo |
|---|---|
| `estrutura/dataset` | Microdados ANTAQ (local, fora do Git) |
| `estrutura/codigos` | Códigos R das atividades e da Parte D da tutora |
| `consolidados/consolidados-aulas` | Relatórios técnicos das atividades + gráficos |
| `consolidados/consolidados-tutora` | Diários Colab: teoria (Danilo) + Parte D (grupo) |
| `conteudos/conteudos-aulas` | PDFs das aulas |
| `conteudos/conteudos-tutora` | Guias `GUIA_ESTUDO_*.md` |
| `entregas/entrega-1-parcial` | Entrega 1: pergunta e `lm` |
| `entregas/entrega-2-final` | Artigo acadêmico (RF) + apresentação final |
| `.to-delete-trash` | Layout antigo |

---

## Atividades × Aulas

| # | Entrega (atividade) | Script | Tutora (teoria) | Tutora (Parte D) | Aula |
|---|---|---|---|---|---|
| 01 | [01-dicionario-variaveis.md](consolidados/consolidados-aulas/01-dicionario-variaveis.md) | `01-dicionario-variaveis.R` | - | - | Aula 02 |
| 02a | [02a-analise-exploratoria-ampla.md](consolidados/consolidados-aulas/02a-analise-exploratoria-ampla.md) | `02a-analise-exploratoria-ampla.R` | - | - | Aula 03 |
| 02b | [02b-analise-exploratoria-segmentada.md](consolidados/consolidados-aulas/02b-analise-exploratoria-segmentada.md) | `02b-analise-exploratoria-segmentada.R` | - | - | Aula 03 |
| 03a | [03a-regressao-linear-t3.md](consolidados/consolidados-aulas/03a-regressao-linear-t3.md) | `03a-regressao-linear-t3.R` | - | - | Aula 04 |
| 03b | [03b-previsao-fila-t3.md](consolidados/consolidados-aulas/03b-previsao-fila-t3.md) | `03b-previsao-fila-t3.R` | - | - | Aula 04 |
| 04 | [04-regressao-logistica.md](consolidados/consolidados-aulas/04-regressao-logistica.md) | `04-regressao-logistica.R` | - | - | Aula 05 |
| 05b | - | `05b-poisson.R` | [aula05b_consolidado.md](consolidados/consolidados-tutora/aula05b_consolidado.md) | [aula05b_parteD_consolidado.md](consolidados/consolidados-tutora/aula05b_parteD_consolidado.md) | Aula 05b |
| 05 | [05-avaliacao-selecao-modelos.md](consolidados/consolidados-aulas/05-avaliacao-selecao-modelos.md) | `05-avaliacao-selecao-modelos.R` | - | - | Aula 06 |
| 06 | [06-metodos-reamostragem.md](consolidados/consolidados-aulas/06-metodos-reamostragem.md) | `06-metodos-reamostragem.R` | - | - | Aula 07 |
| 07 | [07-expansao-regularizacao.md](consolidados/consolidados-aulas/07-expansao-regularizacao.md) | `07-expansao-regularizacao.R` | - | - | Aula 08 |
| 08 | [08-metodos-suavizacao.md](consolidados/consolidados-aulas/08-metodos-suavizacao.md) | `08-metodos-suavizacao.R` | - | - | Aula 09 |
| 09 | [09-splines-modelos-aditivos.md](consolidados/consolidados-aulas/09-splines-modelos-aditivos.md) | `09-splines-modelos-aditivos.R` | - | - | Aula 10 |
| 10 | [10-arvores-random-forest.md](consolidados/consolidados-aulas/10-arvores-random-forest.md) | `10-arvores-random-forest.R` | - | - | Aula 11 |
| 11 | [11-agrupamento-pca.md](consolidados/consolidados-aulas/11-agrupamento-pca.md) | `11-agrupamento-pca.R` | - | - | Aula 12 |

Funil: dicionário → EDA → T3 → CV/bootstrap → regularização → suavização → splines/GAM → árvores/RF → agrupamento/PCA.

### Entregas avaliadas

| Entrega | Documento | Script / gerador |
|---|---|---|
| 1 - A pergunta | [entrega-1-pergunta.pdf](entregas/entrega-1-parcial/entrega-1-pergunta.pdf) | [entrega-1-pergunta.R](entregas/entrega-1-parcial/entrega-1-pergunta.R) |
| 2 - Artigo final | [artigo-final.pdf](entregas/entrega-2-final/artigo-final/artigo-final.pdf) (9 p.) | [entrega-2-banco.R](entregas/entrega-2-final/artigo-final/entrega-2-banco.R) · [.Rnw](entregas/entrega-2-final/artigo-final/artigo-final.Rnw) |
| Apresentação final | [apresentacao-final-shannon.pdf](entregas/entrega-2-final/apresentacao-final/apresentacao-final-shannon.pdf) (28 slides) | [gerar-apresentacao.py](entregas/entrega-2-final/apresentacao-final/gerar-apresentacao.py) · [.pptx](entregas/entrega-2-final/apresentacao-final/apresentacao-final-shannon.pptx) |

---

## Como regenerar (se precisar)

Na raiz, com `estrutura/dataset` disponível:

```bash
Rscript estrutura/codigos/01-dicionario-variaveis.R
# ... até 11-agrupamento-pca.R e 05b-poisson.R
```

Entrega 1:

```bash
Rscript entregas/entrega-1-parcial/entrega-1-pergunta.R
cd entregas/entrega-1-parcial
Rscript -e "knitr::knit2pdf('entrega-1-pergunta.Rnw', bib_engine = 'bibtex')"
```

Artigo final (`randomForest` + abnTeX2):

```bash
Rscript entregas/entrega-2-final/artigo-final/entrega-2-banco.R
cd entregas/entrega-2-final/artigo-final
Rscript -e "knitr::knit2pdf('artigo-final.Rnw', bib_engine = 'bibtex')"
```

Apresentação:

```bash
python entregas/entrega-2-final/apresentacao-final/gerar-apresentacao.py
```

Os scripts leem `estrutura/dataset` e gravam PNGs em `consolidados/consolidados-aulas/graficos/`.
Guias Colab: [`conteudos/conteudos-tutora/`](conteudos/conteudos-tutora/) · diários: [`consolidados/consolidados-tutora/`](consolidados/consolidados-tutora/).
