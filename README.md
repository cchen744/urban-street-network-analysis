# Urban Street Network Analysis

Graph-based analysis of urban street networks with **OSMnx** and **NetworkX** — downloading
real road networks from OpenStreetMap, measuring street-segment centrality, and computing
shortest-path routes.

## What it does

- **Network retrieval** — pulls drivable/walkable street networks for any place directly
  from OpenStreetMap (UW-Madison campus, Madison WI, and La Fortuna, Costa Rica)
- **Centrality analysis** — degree, closeness, and betweenness centrality computed on the
  **line graph** (so street segments are the unit of analysis), then mapped with color
  ramps and summarized as distributions
- **Shortest-path routing** — nearest-node lookup + Dijkstra shortest path between real
  coordinates
- **Network statistics** — intersection counts, average street length, circuity, node
  degree distribution

## Findings — La Fortuna, Costa Rica

| Measure | What the map reveals |
|---------|----------------------|
| Degree centrality | A regular grid of simple 3- and 4-way intersections |
| Closeness centrality | A monocentric town with a highly accessible central core |
| Betweenness centrality | A few arterial roads carry most through-traffic → bottleneck risk |

The shortest-path section routes from a hotel to the volcano through the town network.

## Quick start

```bash
pip install -r requirements.txt
jupyter notebook street_network_analysis.ipynb
```

Networks are downloaded live from OpenStreetMap, so an internet connection is required on
first run (OSMnx caches results locally afterward).

## Tech

Python · OSMnx · NetworkX · GeoPandas · matplotlib
