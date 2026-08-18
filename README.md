# 🏠 Boston Housing — Análise Exploratória de Dados

Análise exploratória (EDA) do clássico dataset **Boston House Price**, com 506 registros de bairros da região de Boston (EUA), 13 variáveis explicativas e 1 variável-alvo (`MEDV`, o valor mediano dos imóveis).

## 📁 Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| `Boston_Housing_EDA.ipynb` | Notebook Jupyter com toda a análise exploratória, gráficos e insights |
| `Boston-house-price-data.csv` | Dataset original usado na análise |
| `README.md` | Este arquivo |

## ▶️ Como rodar

### 1. Pré-requisitos
- Python 3.9+
- VSCode com a extensão **Jupyter** instalada (ou Jupyter Notebook/Lab)

### 2. Instalar as dependências
```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Abrir o notebook
1. Coloque `Boston_Housing_EDA.ipynb` e `Boston-house-price-data.csv` na **mesma pasta** (o notebook lê o CSV com caminho relativo).
2. Abra a pasta no VSCode.
3. Abra o arquivo `Boston_Housing_EDA.ipynb`.
4. Selecione um kernel Python (canto superior direito) que tenha as bibliotecas instaladas.
5. Rode todas as células (`Run All`).

## 📊 Dicionário de variáveis

| Coluna | Descrição |
|---|---|
| `CRIM` | Taxa de criminalidade per capita por bairro |
| `ZN` | % de terrenos residenciais zoneados para lotes grandes (>25.000 pés²) |
| `INDUS` | % de área ocupada por comércio/indústria não varejista |
| `CHAS` | Dummy: 1 se limita com o rio Charles, 0 caso contrário |
| `NOX` | Concentração de óxido nítrico (poluição do ar) |
| `RM` | Número médio de cômodos por habitação |
| `AGE` | % de unidades construídas antes de 1940 |
| `DIS` | Distância ponderada até 5 centros de emprego de Boston |
| `RAD` | Índice de acessibilidade a rodovias radiais |
| `TAX` | Taxa de imposto sobre propriedade (por US$ 10.000) |
| `PTRATIO` | Relação aluno-professor por bairro |
| `B` | 1000(Bk - 0.63)², onde Bk = proporção de população negra |
| `LSTAT` | % da população de status socioeconômico mais baixo |
| `MEDV` | **Valor mediano dos imóveis, em milhares de USD (alvo)** |

## 🔍 Estrutura da análise

1. Carregamento e inspeção dos dados
2. Estatísticas descritivas
3. Verificação de valores ausentes e duplicados
4. Distribuição da variável-alvo (`MEDV`) e das demais variáveis
5. Matriz de correlação
6. Relação entre as variáveis mais importantes e o preço
7. Efeito de estar próximo ao Rio Charles
8. Pairplot das variáveis-chave
9. Detecção de outliers (método IQR)
10. Resumo dos principais insights

## 💡 Principais insights

- **`LSTAT`** (% de população de baixa renda) e **`RM`** (nº de cômodos) são os dois maiores preditores do preço — correlações de aproximadamente **-0.74** e **+0.70** com `MEDV`, respectivamente.
- **`PTRATIO`** (relação aluno-professor) tem correlação negativa relevante (**-0.51**) — funciona como proxy da qualidade escolar do bairro.
- **`NOX`, `INDUS` e `TAX`** são correlacionados entre si e negativamente com `MEDV` — bairros mais industrializados e poluídos tendem a ter imóveis mais baratos.
- **`CHAS`** (proximidade ao Rio Charles) tem efeito positivo, porém modesto, e afeta poucos bairros.
- **`MEDV` está truncado em 50.0** — há um pico artificial de registros exatamente nesse valor, sinal de censura no dataset original. Isso deve ser tratado antes de qualquer modelagem preditiva.
- **`CRIM`, `ZN` e `B`** concentram a maior parte dos outliers do dataset.

## 🚀 Próximos passos sugeridos

- Remover ou tratar separadamente os registros com `MEDV = 50` antes de treinar um modelo de regressão.
- Testar transformação logarítmica em `CRIM`, `LSTAT` e `DIS` para reduzir assimetria.
- Avaliar multicolinearidade (`TAX` x `RAD`, `NOX` x `INDUS`) antes de rodar regressão linear.
- Treinar um modelo simples (regressão linear ou Random Forest) usando `RM`, `LSTAT` e `PTRATIO` como principais features.