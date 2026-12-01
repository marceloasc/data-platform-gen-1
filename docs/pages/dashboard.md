# Dashboard da operação AdventureWorks

O painel de vendas da AdventureWorks mostra como o faturamento varia ao longo do tempo e quais produtos, mercados e vendedores mais contribuem para ele. Clique na imagem para ampliar a prévia em PDF. Para explorar os filtros, abra a aba **DASHBOARD** no Excel. [Relatório em Excel](../../report/Relatório_Operacional.xlsx)

[![Prévia do painel de vendas da AdventureWorks com filtros, indicadores de faturamento, pedidos e itens vendidos, gráficos e mapa por país](../assets/dashboard_sheet.png)](../assets/dashboard_sheet.pdf)

## Como ler os indicadores

| Cartão | Valor na prévia | O que o valor representa |
| --- | ---: | --- |
| **Faturamento** | US$ 109,8 milhões | Soma de `Sales.SalesOrderDetail.LineTotal`. Cada linha vale `OrderQty × UnitPrice × (1 − UnitPriceDiscount)`. O valor já inclui o desconto e exclui frete e impostos. |
| **Pedidos** | 113.325 | Soma das contagens de pedidos por grupo de vendas no recorte selecionado. A origem identifica cada pedido pelo campo `SalesOrderID`. |
| **Itens Vendidos** | 274.914 | Soma das quantidades registradas em `Sales.SalesOrderDetail.OrderQty`. Uma linha com quatro unidades do mesmo produto acrescenta quatro ao total. |

Ao lado do faturamento, **YoY** indica a variação percentual em relação ao ano anterior. O gráfico mensal permite situar os valores no tempo. Na prévia, a série vai de maio de 2022 a junho de 2025. [Especificação dos indicadores](../specs/dashboard.md) · [Prévia do painel](../assets/dashboard_sheet.pdf)

## Visualizações e filtros

| Visualização | Como interpretar |
| --- | --- |
| **Evolução do Faturamento** | A linha mostra a soma de `LineTotal` por mês e ano da data do pedido (`OrderDate`), em milhões de dólares. Permite localizar picos e comparar o mesmo mês em anos diferentes. |
| **Faturamento por Território** | A intensidade da cor no mapa representa o faturamento por país e ajuda a localizar os principais mercados. A origem geográfica é o território do pedido. Os territórios dos EUA aparecem reunidos em `UNITED STATES`. |
| **Participação por Categoria** | As barras mostram quanto cada categoria representa no faturamento do recorte. Na prévia, a categoria de bicicletas (`BIKES`) responde por 86,17% do total. |
| **Top 10 Produtos** | As barras horizontais mostram os dez produtos com maior faturamento no recorte selecionado. O agrupamento usa o nome tratado pela view e pode reunir variações de um mesmo produto. |
| **Faturamento por Vendedor** | As barras horizontais ordenam os vendedores identificados pelo faturamento dos pedidos associados a cada um. |

As oito segmentações ficam no topo do painel. Use **Ano** e **Mês** para o período, **Região** e **País** para o mercado, **Categoria**, **Subcategoria** e **Produto** para o catálogo e **Vendedor** para a equipe comercial. Por exemplo, selecione um ano e o país `CANADA`, veja qual categoria lidera a participação e consulte os produtos que aparecem no Top 10 desse recorte.

## De onde vêm os dados

O dicionário identifica `Sales.SalesOrderHeader` como o cabeçalho do pedido e `Sales.SalesOrderDetail` como seus itens. A view une essas tabelas por `SalesOrderID`, obtém a categoria pela hierarquia de produto e subcategoria, o território por `SalesOrderHeader.TerritoryID` e o nome do vendedor pelas tabelas `Sales.SalesPerson` e `Person.Person`. O calendário fornece os rótulos de mês e ano a partir de `OrderDate`. [Dicionário de dados](../assets/data_dictionary.pdf) · [View de operação](../../database/scripts/view_operation.sql) · [View de calendário](../../database/scripts/view_calendar.sql)

No Excel, a consulta **View Analítica da Operação** carrega o resultado de `analytics.operation` na aba oculta **DADOS**. A aba oculta **ANÁLISES** organiza as tabelas dinâmicas que alimentam o painel. Para atualizar a consulta a partir do banco local, siga o [guia de execução](instrucoes_execucao.md).

[Voltar à apresentação do projeto](../../README.md)
