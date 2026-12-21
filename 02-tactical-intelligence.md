# 02 — Tactical Intelligence

![Tactical Intelligence — Ocupação espacial, passes e movimento](./tactical.svg)

[← Voltar ao Hub](./README.md)

[← Athlete Performance](./01-athlete-performance.md) · [Próximo: Scouting Intelligence →](./03-scouting-intelligence.md)

## Pergunta analítica

Como os eventos de jogo ajudam a interpretar a ocupação do campo e as interações entre jogadores?

O protótipo foi pensado para explorar diferentes recortes de uma partida por meio de visuais personalizados em Deneb/Vega, integrados ao Power BI.

| Visual | Informação representada | Questão que orienta a análise |
| --- | --- | --- |
| Mapa de calor | Distribuição espacial dos registros | Em quais regiões se concentra a atividade observada? |
| Movimento | Coordenadas de origem e destino de eventos | Como os deslocamentos registrados se organizam? |
| Posições médias | Localização agregada no recorte selecionado | Como a equipe ocupa o espaço? |
| Rede de passes | Conexões e volumes de passes | Quais relações são mais frequentes? |

## Engenharia de visualização

A leitura espacial depende de uma convenção coerente de coordenadas. Antes de plotar, é necessário documentar a escala X/Y, a orientação de ataque, a forma de agregação e o evento registrado. Uma rede de passes pode representar atletas como nós e volumes entre pares como conexões.

A intensidade de um mapa de calor deve ser interpretada de acordo com a fonte: eventos com bola, posições rastreadas e deslocamentos não são equivalentes. A posição média também não descreve sozinha uma formação tática.

## Contexto de filtro

A seleção de partida, atleta e demais recortes disponíveis deve preservar o contexto do visual. Isso torna possível investigar padrões em vez de tratar uma imagem agregada como explicação completa do jogo.

> O campo ilustrado neste repositório é uma representação conceitual. Não é a reconstrução de uma partida real.
