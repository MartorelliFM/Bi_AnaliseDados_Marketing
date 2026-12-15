# Dashboard Analítico de Marketing e Comportamento do Cliente — Power BI

Repositório com o dashboard interativo desenvolvido em Power BI para análise de perfil demográfico, desempenho de campanhas e comportamento de compra por canal a partir de dados de marketing.

---

## 🔄 Tratamento e Qualidade de Dados (ETL)

Antes da criação dos visuais, a base `dados\_marketing.csv` passou por auditoria de qualidade no Power Query:

- **Validação Estrutural:** Conferência do reconhecimento automático dos cabeçalhos das colunas.

- **Integridade dos Registros:** Verificação de ausência de células vazias, erros de tipagem e unicidade da chave `ID`.

---

## 📊 Indicadores e Análises — Aba: Visão Cliente

### Cartões de Resumo (KPIs)

- **Quantidade de Clientes:** 2 Mil

- **Média Salarial Anual:** 52,29 Mil

- **Número de Compras na Loja:** 11,60 Mil

- **Número de Compras na Web:** 8,15 Mil

- **Número de Compras via Catálogo:** 5,27 Mil

- **Número de Compras com Desconto:** 4,67 Mil

![Cartões de Resumo - Visão Cliente](01%20-%20Cards.png)


### Perfil Demográfico dos Clientes
- **Título da Página:** *Análise de Campanhas de Marketing - Visão Cliente*
- **Escolaridade dos Clientes:** Gráfico de colunas demonstrando que a base é majoritariamente composta por clientes com **Curso Superior** (~1.000), seguidos por **Doutorado** (~440), **Mestrado** (~340), **Segundo Grau** (~180) e **Primeiro Grau** (~50).
- **Estado Civil dos Clientes:** Gráfico de colunas evidenciando predominância de clientes **Solteiros** (~1.200), seguidos por **Casados** (~520) e **Divorciados** (~280).

![Gráficos de Escolaridade e Estado Civil](02%20-%20Graficos%20Escolaridade%20e%20Estado%20civil.png)


### Interatividade e Segmentação de Dados (Aba: Visão Cliente)
- **Filtro por País:** Segmentação horizontal posicionada na base da página permitindo filtrar todos os indicadores por localidade (**Alemanha**, **Argentina**, **Brasil**, **Chile**, **Espanha**, **Estados Unidos** e **Portugal**), além da opção **Selecionar tudo**.
- **Padronização Visual:** Ajuste de tipografia, escala e alinhamento dos cartões e colunas para melhor legibilidade na tela.

![Visão Cliente Consolidada com Filtro por País](03%20-%20Segmentacao%20de%20dados%20Visao%20Cliente.png)

## 📈 Indicadores e Análises — Aba: Visão Comportamento

### Tratamento de Anomalias e Modelagem DAX
- **Remoção de Outlier:** Identificação e exclusão de registro com valor extremo suspeito (`Salário Anual = 666.666`), evitando distorções na escala de análise de renda.
- **Medida DAX (`Total_Gasto`):** Consolidação do gasto total por cliente somando todas as categorias de consumo (`Alimentos`, `Brinquedos`, `Eletrônicos`, `Móveis`, `Utilidades` e `Vestuário`):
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
### Impacto da Estrutura Familiar e Exploração Hierárquica
- **Árvore Hierárquica (*Decomposition Tree*):** Detalha o gasto total acumulado (**1.204.809**) por **Estado Civil** — liderado por **Solteiro** (**707.515**), seguido por **Casado** (**319.107**) e **Divorciado** (**178.187**) — e seu desdobramento por **Escolaridade** (com destaque para **Curso Superior**, **Doutorado** e **Mestrado**).
- **Total Gasto X Filhos em Casa:** Gráfico de colunas demonstrando que clientes sem filhos em casa (`0`) respondem pelo maior volume de consumo (**~1,04 Mi**), seguidos por famílias com `1` filho (**~0,16 Mi**).
- **Total Gasto X Adolescentes em Casa:** Gráfico de colunas evidenciando maior gasto entre clientes sem adolescentes no domicílio (`0`, com **~0,71 Mi**), seguidos por domicílios com `1` adolescente (**~0,47 Mi**).

### Interatividade e Filtros (Aba: Visão Comportamento)
- **Segmentações de Dados Laterais:** Quatro filtros em lista suspensa posicionados à esquerda para cruzamento dinâmico por **Estado Civil**, **Escolaridade**, **Filhos em Casa** e **Adolescentes em Casa**.

![Análise de Comportamento Familiar e Árvore Hierárquica](04%20-%20Visao%20Comportamento.png)

## 🎯 Indicadores e Análises — Aba: Visão Campanhas

### Ajuste de Tipagem (ETL)
- **Categorização da Coluna `Comprou`:** Conversão do tipo de dado da coluna `Comprou` de numérico para texto (categórico), garantindo a correta segmentação entre clientes convertidos (`1`) e não convertidos (`0`).

### Performance e Perfil de Conversão
- **Título da Página:** *Análise de Campanhas de Marketing - Visão da Performance das Campanhas de Marketing*
- **Comprou nas Campanhas (Gráfico de Pizza):** Aponta uma taxa de conversão de **16,01%** (**0,32 Mil** clientes compraram - categoria `1`) contra **83,99%** (**1,68 Mil** clientes não compraram - categoria `0`).
- **Média Salário Anual de quem Comprou (Gráfico de Colunas):** Demonstra que os clientes que aderiram às campanhas (`1`) apresentam média salarial anual mais elevada (**~59,5 Mil**) frente aos não compradores (`0`, com **~50,8 Mil**).

![Análise de Performance das Campanhas](05%20-%20Nova%20tela%20Visao%20Campanhas.png)

## 🎯 Indicadores e Análises — Aba: Visão Campanhas

### Tratamento Semântico (Power Query)
- **Padronização de Rótulos (`Comprou`):** Substituição dos valores binários `1` e `0` por **`Sim`** e **`Não`** diretamente no Power Query, tornando os rótulos, legendas e matrizes autoexplicativos para o usuário final.

### Performance, Perfil Demográfico e Matriz de Compras
- **Título da Página:** *Análise de Campanhas de Marketing - Visão da Performance das Campanhas de Marketing*
- **Resultado das Campanhas de Marketing (Gráfico de Pizza):** Taxa de conversão geral de **16,01%** (**0,32 Mil** clientes responderam `Sim`) contra **83,99%** (**1,68 Mil** clientes `Não`).
- **Efetividade da Campanha X Nº de Filhos (Gráfico de Colunas Agrupadas):** Compara a adesão às campanhas por quantidade de filhos no domicílio (`0` filhos: **208 Sim** / **936 Não**; `1` filho: **110 Sim** / **706 Não**; `2` filhos: **2 Sim** / **37 Não**).
- **Comprou pelo Site (Matriz Hierárquica):** Cruza a adesão às campanhas (`Sim` / `Não`, com expansão hierárquica por **Estado Civil** e **País**) nas linhas contra **Escolaridade** nas colunas, exibindo totais verticais e horizontais (**1.703** compras registradas para clientes que aderiram às campanhas contra **8.946** para os que não aderiram, totalizando **10.649**).
- **Média Salário Anual X Resultado das Campanhas (Gráfico de Colunas):** Evidencia que os clientes convertidos (`Sim`) possuem média salarial anual superior (**59 Mil**) frente aos não convertidos (`Não`, com **51 Mil**).

### Interatividade, Filtros e Padronização Visual
- **Segmentações de Dados Laterais:** Cinco filtros suspensos dedicados para cruzamento dinâmico por **Comprou?**, **Estado Civil**, **Escolaridade**, **País** e **Contagem de Filhos**.
- **Navegação e Design:** Inclusão de botão interativo de navegação no canto superior esquerdo e padronização completa de fontes, alinhamento e transparência dos visuais.

![Visão Final - Performance das Campanhas de Marketing](06%20-%20Tela%20Final%20-%20Visao%20Campanhas.png)

## 📍 Indicadores e Análises — Aba: Visão Pontos de Venda

### Desempenho Geográfico por Categoria e Evolução Temporal
- **Título da Página:** *Análise de Campanhas de Marketing - Visão dos Padrões de Compra Por Ponto de Venda*
- **Total de Gastos em Diferentes Categorias Por País (Colunas Agrupadas e Linhas):** Evidencia a liderança expressiva dos **Estados Unidos** em volume financeiro (impulsionada principalmente pelas categorias **Eletrônicos**, com ~0,30 Mi, e **Móveis**, com ~0,16 Mi), acompanhada pela linha de **Clientes no País** (~950 clientes nos EUA), seguidos por **Espanha**, **Chile**, **Brasil**, **Argentina**, **Portugal** e **Alemanha**.
- **Total de Gastos Por Ano e País (Gráfico de Linhas):** Acompanha a evolução histórica de **2018 a 2023**, destacando a trajetória de crescimento dos **Estados Unidos** (atingindo pico de ~143 Mil em 2020, recuando para ~68 Mil em 2021 e alcançando o maior patamar da série em 2023 com ~159 Mil), seguidos por **Espanha** e **Chile** na faixa intermediária.

### Navegação e Interatividade
- **Botão de Retorno:** Botão interativo posicionado no canto superior esquerdo para navegação fluida entre as páginas do relatório.

![Visão Final - Padrões de Compra Por Ponto de Venda](07%20-%20Tela%20Final%20-%20Visao%20Pontos%20de%20Venda.png)
