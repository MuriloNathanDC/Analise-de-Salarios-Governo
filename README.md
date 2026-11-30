# Análise Exploratória de Remuneração — Paraná

**Estudo de análise de dados com Python, Pandas, NumPy, Matplotlib e Seaborn.**

Este repositório contém um notebook de exploração de uma base de remuneração, com etapas de inspeção, tratamento e visualização. O objetivo é demonstrar o processo analítico, **não publicar dados individuais nem apresentar conclusões estatísticas que ainda não foram verificadas**.

> **Situação do projeto:** estudo exploratório documentado. A base de entrada `TB_RH.csv` não está no repositório, a fonte e o período de referência ainda precisam ser documentados e há caminhos absolutos de um ambiente Windows a parametrizar antes de uma execução reproduzível.

## Perguntas exploradas

- Como a remuneração se distribui entre os registros disponíveis?
- Quais diferenças aparecem nas médias e medianas por **cargo** e **instituição**?
- Qual a dispersão da remuneração dentro dos cargos analisados?
- Que associações exploratórias aparecem entre remuneração, **idade** e **tempo de serviço**?

As análises são **descritivas**. Diferenças observadas nos gráficos não demonstram causalidade, disparidade injustificada nem conclusões sobre indivíduos.

## O que o notebook faz

| Etapa | Técnicas documentadas no código |
| --- | --- |
| Leitura e inspeção | `pd.read_csv`, `info`, `describe`, conferência de colunas e nulos |
| Preparação | Conversão de datas, remoção de registros sem remuneração e filtro de situação `ATIVO` |
| Engenharia de atributos | Idade estimada e tempo de serviço |
| Agregação | `groupby`, média, mediana, contagem e soma |
| Visualização | Histogramas, boxplots, barras, dispersão e mapa de correlação |
| Saída | Exportação opcional de CSV tratado para pasta local |

**Atenção:** o cálculo atual de idade usa `2026 - ano_nasc`, e o tempo de serviço usa a data da execução. Esses critérios precisam ser explicitados e/ou ajustados antes de comparações entre períodos.

## Estrutura do repositório

```text
notebooks/
  Projeto_Salarios_parana.ipynb        # Estudo exploratório principal
  📝 Manual de Análise de Dados com Python.py  # Roteiro de apoio
README.md
requirements.txt
.gitignore
```

## Como explorar o código

1. Abra [o notebook principal](notebooks/Projeto_Salarios_parana.ipynb) no GitHub para consultar as etapas e visualizações.
2. Para executar localmente, prepare um ambiente Python com Jupyter e as bibliotecas listadas em `requirements.txt`.
3. Disponibilize **apenas uma base que você tenha autorização para utilizar**, com estrutura compatível, e ajuste o caminho de leitura no notebook; atualmente há um caminho absoluto que depende do computador original.
4. Execute as células em ordem e valide os tipos de dados, filtros, denominadores e período de referência antes de interpretar os resultados.

Instalação das dependências (a execução do notebook ainda requer a base e o ajuste do caminho):

```bash
python -m venv .venv
python -m pip install -r requirements.txt
python -m jupyter lab
```

## Limitações e cuidados

- **Origem e recorte temporal:** a fonte original e o período coberto por `TB_RH.csv` ainda não estão documentados no repositório. Não atribua o conjunto a um órgão ou ano específico sem verificar.
- **Reprodutibilidade:** o CSV de origem não foi versionado. O código usa caminhos locais; resultados não podem ser reproduzidos apenas clonando este repositório.
- **Privacidade:** não incluir nomes, identificadores, remunerações individualizadas nem cópias de bases corporativas em exemplos públicos. É preferível demonstrar apenas resultados agregados, quando houver autorização.
- **Interpretação:** filtros como `ATIVO` e remuneração maior que zero alteram a população analisada; comparações exigem documentação dessa escolha.

## Evoluções planejadas

- [ ] Identificar e documentar oficialmente fonte, licença, período de referência e dicionário de dados
- [ ] Tornar caminhos e parâmetros relativos ao projeto
- [ ] Remover saídas locais desnecessárias do notebook e garantir que os exemplos publicados não exponham pessoas
- [ ] Criar validações de qualidade dos dados e testes simples
- [ ] Produzir um relatório final com números agregados, metodologia e ressalvas

---

**Stack:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter

Projeto técnico de portfólio em evolução. Este README descreve funcionalidades efetivamente presentes no código; não afirma que o pipeline esteja pronto para produção.
