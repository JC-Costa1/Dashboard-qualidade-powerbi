# Dashboard-qualidade-powerbi
Estudo de caso de dashboard em Power BI para controle de qualidade e não conformidades

![Preview do Dashboard](dashboard-sopro.png)

## Estudo de Caso: Dashboard de Controle de Qualidade & Não Conformidades (Power BI)

### O Desafio
Os registros de inspeção e não conformidades do setor de sopro eram acompanhados em planilhas isoladas, dificultando a identificação rápida de quais SKUs, moldes ou tipos de teste concentravam mais desvios ao longo dos meses.

### A Solução Técnica
* **ETL e Padronização (Power Query / Linguagem M):** limpeza de bases brutas, tratamento de datas e padronização de categorias para atualização contínua e sem retrabalho manual.
* **Modelagem e Indicadores (DAX):** construção de KPIs dinâmicos de volume total de avaliações, taxa de conformidade (%), índice de não conformidades e ranking automático dos maiores ofensores (*Top 5*).
* **Design Orientado à Decisão (UI/UX):** layout executivo com 5 cartões de resumo no topo, curva de evolução mensal para deteção de picos e gráficos de barras horizontais para rápida priorização de causas.
* **Governança:** inclusão de indicador de data/hora da última atualização para garantir confiabilidade na leitura dos dados.

### Resultados
* Consolidação de dezenas de milhares de registros de qualidade em uma visão única e interativa.
* Redução drástica no tempo de análise mensal e maior agilidade na identificação de gargalos por linha e tipo de teste.

**Ferramentas:** Power BI | Power Query (M) | DAX | Excel
