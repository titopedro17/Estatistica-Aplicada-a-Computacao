# Estatística Aplicada à Computação

Repositório com listas de exercícios, atividades práticas e projetos desenvolvidos durante a disciplina de **Estatística Aplicada à Computação** (IFPB – *Campus* Campina Grande).

---

## Notebooks

### Listas e Atividades
- **`Atividade_Estatistica.ipynb`** — Medidas de centralidade (média e mediana), medidas de posição e boxplots (quartis, percentis, IQR e detecção de outliers) e medidas de dispersão (DMA, variância, desvio padrão e coeficiente de variação).
- **`Inferencia_Estatistica.ipynb`** — Estimação de parâmetros: população vs. amostra, erro amostral, distribuição amostral, erro-padrão, Teorema Central do Limite e intervalos de confiança com `scipy.stats`.
- **`Testes_de_Hipoteses.ipynb`** — Conceitos fundamentais de testes de hipóteses: $H_0$ e $H_1$, erros Tipo I e II, nível de significância ($\alpha$), poder do teste ($1 - \beta$), simulações binomiais e testes unilaterais/bilaterais.

### Projetos
- **`Projeto1_Estatistica.ipynb`** — *Pré-processamento e Análise Exploratória (PRF)*: consolidação dos dados abertos de acidentes da PRF (2018–2025), tratamento de tipos, *label encoding*, discretização (*binning*) por faixa etária e distribuição de frequências.
- **`Projeto2_Estatistica.ipynb`** — *Análise de Atividades Policiais em Rhode Island*: limpeza e análise exploratória dos dados do *Stanford Open Policing Project* (`police.csv`) combinados com dados meteorológicos (`weather.csv`), tabelas de contingência, séries temporais e visualizações.
- **`Projetos_Finais_1.ipynb`** — *Testes de Hipóteses em Saúde (Segurança de Fármacos)*: avaliação de reações adversas entre grupos *Drug* e *Placebo* (`drug_safety.csv`) utilizando Z-test de proporções, teste qui-quadrado de independência, verificação de normalidade e teste U de Mann-Whitney.
- **`Projetos_Finais_2.ipynb`** — *Análise de Partidas de Futebol Masculino e Feminino*: comparação de gols em jogos oficiais da *FIFA World Cup* desde 2002 (`women_results.csv` e `men_results.csv`) com análise exploratória, teste de normalidade e teste U de Mann-Whitney.

---

## Tecnologias e Bibliotecas

- **Python 3** / **Jupyter Notebook**
- `pandas` e `numpy`
- `matplotlib` e `seaborn`
- `scipy`, `statsmodels` e `pingouin`

---

## Sobre os Dados e Execução

- Todos os notebooks já contêm as saídas, tabelas e gráficos salvos para visualização direta pelo GitHub.
- Os arquivos `.csv` utilizados nos projetos não foram incluídos no repositório (especialmente os dados da PRF, que ultrapassam o limite de tamanho do GitHub).
- Os notebooks de listas (`Atividade_Estatistica.ipynb`, `Inferencia_Estatistica.ipynb` e `Testes_de_Hipoteses.ipynb`) geram seus próprios dados em código e podem ser reexecutados diretamente.
- Para reexecutar os projetos localmente, organize os respectivos `.csv` nas subpastas `Projeto_Estatistica/`, `Projeto2_Estatistica/`, `Projeto_Final_1/` e `Projeto_Final_2/` na raiz do projeto.
