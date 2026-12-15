# 📊 Dashboard Analítico de Marketing e Comportamento do Cliente — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

Dashboard interativo desenvolvido no **Microsoft Power BI** para análise do perfil demográfico, comportamento de consumo, efetividade de campanhas promocionais e desempenho geográfico por canal e ponto de venda a partir da base `dados_marketing.csv`.

---

## 💡 Principais Insights de Negócio
* **Perfil Predominante:** A base ativa conta com **1.999 clientes**, majoritariamente **solteiros (59,9%)** e com **ensino superior completo (50,0%)**, concentrando o maior volume de transações em **lojas físicas (11,59 Mil compras)**, seguidas pelo canal **Web (8.147 compras)**.
* **Renda e Estrutura Familiar:** Existe correlação positiva direta entre salário anual e gasto total (**1,20 Mi** acumulados). Domicílios sem filhos respondem por **85,8% do volume financeiro (1,03 Mi)**, enquanto a presença de adolescentes tem impacto menor na redução do consumo (**0,47 Mi** com 1 adolescente contra **0,71 Mi** sem adolescentes).
* **Conversão de Campanhas:** A taxa global de conversão nas campanhas é de **16,01%**, com forte viés de poder aquisitivo: clientes convertidos possuem média salarial anual **15,7% maior** (**59 Mil** contra **51 Mil** dos não convertidos).
* **Liderança Geográfica:** Os **Estados Unidos** lideram tanto em base de clientes (~950) quanto em faturamento, impulsionados pelas categorias **Eletrônicos (~0,30 Mi)** e **Móveis (~0,16 Mi)**, atingindo recorde histórico em **2023 (~159 Mil)**.

---

## 🖥️ Páginas do Dashboard

O relatório é estruturado em **4 páginas analíticas** conectadas por uma **barra de navegação superior** e telas de fundo customizadas:

### 1. Visão Cliente
Panorama demográfico e volume de compras por canal de aquisição.
* **Cartões de Resumo (KPIs):** Quantidade de Clientes (**1.999**), Média Salarial (**51,98 Mil**), Compras na Loja (**11,59 Mil**), Compras Web (**8.147**), Compras Catálogo (**5.270**) e Compras com Desconto (**4.661**).
* **Perfil Demográfico:** Distribuição por **Escolaridade** (*Curso Superior*: 999, *Doutorado*: 437, *Mestrado*: 337, *Segundo Grau*: 177, *Primeiro Grau*: 49) e **Estado Civil** (*Solteiro*: 1.197, *Casado*: 522, *Divorciado*: 280).
* **Interatividade:** Segmentação horizontal por **País** (*Alemanha*, *Argentina*, *Brasil*, *Chile*, *Espanha*, *Estados Unidos* e *Portugal*).

![Dashboard Marketing - Visão Cliente](Dash%20Marketing%20-%20Visao%20Cliente.jpg)

---

### 2. Visão Comportamento
Análise de poder aquisitivo, gasto acumulado e impacto da composição familiar.
* **Total de Gasto por Salário Anual (Dispersão):** Evidencia a concentração de consumo entre faixas salariais de **30 Mil a 90 Mil**.
* **Estrutura de Consumo por Perfil (Árvore Hierárquica):** Detalha o gasto total (**1.205 Mil**) por **Escolaridade** (*Curso Superior*: 618 Mil, *Doutorado*: 284 Mil, *Mestrado*: 208 Mil) e **Estado Civil** (*Solteiro*: 364 Mil, *Casado*: 171 Mil, *Divorciado*: 83 Mil).
* **Impacto Familiar:** Comparativo de gastos por **Filhos em Casa** (`0`: 1,03 Mi | `1`: 0,17 Mi | `2`: 0,01 Mi) e **Adolescentes em Casa** (`0`: 0,71 Mi | `1`: 0,47 Mi | `2`: 0,02 Mi).
* **Filtros Laterais:** Segmentações dinâmicas por *Estado Civil*, *Escolaridade*, *Filhos em Casa* e *Adolescentes em Casa*.

![Dashboard Marketing - Visão Comportamento](Dash%20Marketing%20-%20Visao%20Comportamento.jpg)

---

### 3. Visão Campanhas
Avaliação da efetividade das ações promocionais e perfil de conversão no site.
* **Resultado das Campanhas (Pizza):** **16,01%** de adesão (`Sim` — 0,32 Mil) contra **83,99%** de não adesão (`Não` — 1,68 Mil).
* **Efetividade X Nº de Filhos:** Comparativo de conversão por filhos no domicílio (`0`: 208 Sim / 936 Não; `1`: 110 Sim / 706 Não; `2`: 2 Sim / 37 Não).
* **Comprou pelo Site (Matriz Hierárquica):** Cruza conversão (`Sim`/`Não`, com drill-down por *Estado Civil* e *País*) por *Escolaridade*, totalizando **1.703** compras via site entre convertidos e **8.946** entre não convertidos (**10.649** no total).
* **Média Salarial X Resultado:** Comparativo entre compradores convertidos (**59 Mil**) e não convertidos (**51 Mil**).

![Dashboard Marketing - Visão Campanhas](Dash%20Marketing%20-%20Visao%20Campanhas.jpg)

---

### 4. Visão Pontos de Venda
Desempenho geográfico por categoria de produto e evolução temporal.
* **Total de Gastos em Diferentes Categorias Por País (Colunas Agrupadas e Linhas):** Compara faturamento nas 6 categorias e volume de clientes por país, destacando **Estados Unidos**, **Espanha** e **Chile**.
* **Total de Gastos Por Ano e País (Linhas):** Série histórica de **2018 a 2023**, evidenciando o crescimento dos **Estados Unidos** (pico de ~143 Mil em 2020, retração em 2021 para ~68 Mil e recorde em 2023 com ~159 Mil).

![Dashboard Marketing - Visão Pontos de Venda](Dash%20Marketing%20-%20Visao%20Pontos%20de%20Venda.jpg)

---

## 🛠️ Tratamento de Dados (ETL) e Modelagem DAX

### Power Query (ETL)
* **Auditoria Estrutural:** Validação de cabeçalhos, tipagem de dados, ausência de valores nulos e unicidade da chave `ID`.
* **Remoção de Outlier:** Exclusão de registro anômalo extremo (`Salário Anual = 666.666`), ajustando a amostra para **1.999 clientes válidos** e eliminando distorções na média salarial e na dispersão.
* **Padronização Semântica (`Comprou`):** Conversão da coluna `Comprou` para texto e substituição dos valores `1` e `0` por **`Sim`** e **`Não`** para leitura executiva em gráficos e matrizes.

### Medida DAX
* **`Total_Gasto`:** Consolidação do gasto total acumulado por cliente nas 6 categorias de consumo:

```dax
Total_Gasto = SUMX(
    Db_marketing,
    Db_marketing[Gasto com Alimentos] +
    Db_marketing[Gasto com Brinquedos] +
    Db_marketing[Gasto com Eletronicos] +
    Db_marketing[Gasto com Moveis] +
    Db_marketing[Gasto com Utilidades] +
    Db_marketing[Gasto com Vestuario]
)