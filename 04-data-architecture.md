# 04 — Data Architecture

![Data Architecture — Da base estruturada ao indicador](./data.svg)

[← Voltar ao Hub](./README.md)

[← Scouting Intelligence](./03-scouting-intelligence.md) · [Voltar ao Hub →](./README.md)

## Pergunta analítica

Como estruturar registros de futebol para sustentar filtros, cálculos comparáveis e visualizações espaciais?

O protótipo foi desenvolvido a partir de bases estruturadas para exploração em Power BI, relacionamentos entre entidades e medidas de análise. Abaixo, uma representação metodológica de como organizar os dados; ela não é uma exportação do modelo semântico original.

![Método de análise: entrada, modelo, leitura e interpretação.](./method.svg)

| Entidade conceitual | Granularidade | Finalidade |
| --- | --- | --- |
| Atleta | Um registro por atleta | Contexto de identificação e posição |
| Partida | Um registro por jogo | Recorte de competição e período |
| Desempenho | Um registro por atleta e partida | Indicadores de participação e intensidade |
| Eventos | Um registro por evento | Coordenadas, tipo de ação e relações de jogo |

## Regras de qualidade

- Identificar chaves e granularidade antes de criar relacionamentos.
- Validar unidades, coordenadas, chaves sem correspondência e registros duplicados.
- Preservar o contexto de filtro das medidas.
- Diferenciar métricas aditivas, taxas e medidas de pico.
- Validar o resultado agregado com recortes controlados.

## Exemplo didático de medida

Considerando uma tabela hipotética `Desempenho` com uma linha por atleta e partida e as colunas `Aceleracoes` e `Minutos`, o indicador pode ser calculado como:

```dax
Acelerações por 90 =
DIVIDE(
    SUM(Desempenho[Aceleracoes]) * 90,
    SUM(Desempenho[Minutos])
)
```

O exemplo ilustra por que se normaliza uma contagem pelo total de minutos no contexto de filtro. Não é a extração da medida original do projeto e não foi executado no Power BI nesta documentação.

## Ferramentas do protótipo

**Microsoft Power BI · DAX · Power Query · Deneb/Vega**

A evolução para uma solução operacional depende de fontes autorizadas, definições métricas verificáveis e validação de dados. O pipeline de produção e seus conectores não são disponibilizados neste repositório.

Para um estudo prático reproduzível de Power Query, modelagem e DAX, acesse o [Power BI Intelligence Toolkit](https://github.com/Ana576/Power-BI-Intelligence-Toolkit).
