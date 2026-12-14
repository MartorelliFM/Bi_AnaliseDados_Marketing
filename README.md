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
