# IMDB Movies Knowledge Graph

**1.94M nodes. 2.63M edges. Movies, TV series, directors, actors, writers and genres from IMDB's non-commercial dataset.**

> Part of the **Samyama** ecosystem — loaded into and queried via the graph engine at [samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph).
> This repo holds the loader and source-data specifics for the KG.

<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-blue" alt="License"></a>

---

We loaded movies, series, cast and crew from IMDB, then asked:

> *"Who keeps casting the same actors, and how does that pay off?"*

```cypher
MATCH (d:Person)-[:DIRECTED]->(m:Movie)<-[:ACTED_IN]-(a:Person)
RETURN d.name AS director, a.name AS actor, count(m) AS films_together
ORDER BY films_together DESC LIMIT 5
```

**Flat title tables give you ratings. A graph gives you connections** -- director-actor power pairs, genre-quality trends, multi-hop cast/crew traversals. Powered by [Samyama Graph](https://github.com/samyama-ai/samyama-graph).

---

## Documentation

New here? Start with the guides:

| Guide | What it covers |
|-------|----------------|
| **[GETTING_STARTED.md](GETTING_STARTED.md)** | prerequisites (Python ≥ 3.10) · install · run the engine (Docker) · load the graph · first query |
| **[docs/QUERYING.md](docs/QUERYING.md)** | ask questions via **MCP (Claude)**, the **HTTP API**, or the **Samyama CLI** |
| [docs/100-queries.md](docs/100-queries.md) | 100 example Cypher queries |

## Schema

<!-- schema:begin -->
<!-- samyama schema imdb.sgsnap | Samyama Graph v1.20.0 | sha256 13a91acd4bb1d5a4d9729a9d883d8f66cd86a9ee2bca19483e527245086445df | 2026-12-24 -->
```mermaid
graph LR
    AlternateTitle["AlternateTitle<br/>1517802"]
    Genre["Genre<br/>28"]
    Movie["Movie<br/>49632"]
    Person["Person<br/>293550"]
    Rating["Rating<br/>64490"]
    Series["Series<br/>14858"]
    Movie -->|"HAS_ALTERNATE_TITLE (1212426)"| AlternateTitle
    Movie -->|"HAS_GENRE (115004)"| Genre
    Movie -->|"HAS_RATING (49632)"| Rating
    Person -->|"ACTED_IN (476166)"| Movie
    Person -->|"ACTED_IN (165531)"| Series
    Person -->|"DIRECTED (53304)"| Movie
    Person -->|"PRODUCED (98902)"| Movie
    Person -->|"PRODUCED (224)"| Series
    Person -->|"WROTE (98686)"| Movie
    Person -->|"WROTE (10546)"| Series
    Series -->|"HAS_ALTERNATE_TITLE (305376)"| AlternateTitle
    Series -->|"HAS_GENRE (33470)"| Genre
    Series -->|"HAS_RATING (14858)"| Rating
```
<!-- schema:end -->

**6 node labels** -- Movie (49,632), Person (293,550), AlternateTitle (1,517,802), Series (14,858), Rating (64,490), Genre (28)

**7 edge types** -- HAS_ALTERNATE_TITLE, ACTED_IN, DIRECTED, WROTE, PRODUCED, HAS_RATING, HAS_GENRE

| Node label | Key properties |
|------------|----------------|
| Movie | tconst, title, year, runtime_minutes, title_type |
| Person | nconst, name, birth_year, death_year |
| AlternateTitle | title, region, language |
| Series | tconst, title, year, end_year |
| Rating | average_rating, num_votes |
| Genre | name |

The **director-actor collaboration network** -- `(:Person)-[:DIRECTED]->(:Movie)<-[:ACTED_IN]-(:Person)` -- is the star: a bipartite graph that turns "power pairs" into a first-class queryable structure.

**Data source** -- [IMDB Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/) (`title.basics.tsv`, `title.ratings.tsv`, `name.basics.tsv`, `title.principals.tsv`, `title.akas.tsv`)

### Counts

Measured from the published snapshot `imdb.sgsnap` (release `kg-snapshots-v8`, 52,268,789
bytes, sha256 `13a91acd4bb1d5a4d9729a9d883d8f66cd86a9ee2bca19483e527245086445df`) on Samyama
Graph v1.20.0, 2026-12-24.

| Node label | Nodes |
|---|---:|
| AlternateTitle | 1,517,802 |
| Person | 293,550 |
| Rating | 64,490 |
| Movie | 49,632 |
| Series | 14,858 |
| Genre | 28 |
| **Total** | **1,940,360** |

| Edge type | Edges |
|---|---:|
| HAS_ALTERNATE_TITLE | 1,517,802 |
| ACTED_IN | 641,697 |
| HAS_GENRE | 148,474 |
| WROTE | 109,232 |
| PRODUCED | 99,126 |
| HAS_RATING | 64,490 |
| DIRECTED | 53,304 |
| **Total** | **2,634,125** |

## Provenance

- **Upstream source:** the [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/),
  downloaded from `https://datasets.imdbws.com/` (the commands under *Build from source*).
- **What was taken:** five files -- `title.basics` (movies and series), `title.ratings`,
  `name.basics` (people), `title.principals` (acting, directing, writing, producing credits)
  and `title.akas` (alternate titles). The build command keeps movies with at least 1,000 votes,
  series with at least 500, from 1950 on (`--min-votes 1000 --min-votes-series 500 --min-year 1950`).
- **Version and date:** IMDb states "The data is refreshed daily". The date of
  the download behind the published snapshot is not recorded in this repository; the snapshot
  file on the `kg-snapshots-v8` release was uploaded 2026-06-30.
- **Terms:** personal and non-commercial use only. IMDb's
  [non-commercial licensing article](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX)
  says the data "must not be altered/republished/resold/repurposed to create any kind of
  online/offline database of movie information" (except for individual personal use) and asks
  for the credit "Information courtesy of IMDb (https://www.imdb.com). Used with permission."

## Quick Start

**Full walkthrough → [GETTING_STARTED.md](GETTING_STARTED.md)** (prerequisites, Docker, loading, querying).

### Load from snapshot (recommended)

Needs **Python ≥ 3.10** for the tooling and **Docker** for the engine:

```bash
pip install -r requirements.txt
docker run --rm -p 8080:8080 -p 6379:6379 public.ecr.aws/f9f6l5u4/samyama-graph:1.1.0

curl -LO https://github.com/samyama-ai/samyama-graph/releases/download/kg-snapshots-v8/imdb.sgsnap   # ~52 MB
curl -X POST http://localhost:8080/api/tenants -H 'Content-Type: application/json' -d '{"id":"imdb","name":"IMDB KG"}'
curl -X POST http://localhost:8080/api/tenants/imdb/snapshot/import -F "file=@imdb.sgsnap"
```

### Build from source

```bash
git clone https://github.com/samyama-ai/imdb-kg.git && cd imdb-kg
pip install -r requirements.txt          # or: pip install -e ".[dev]" for tests
mkdir -p data
curl -LO https://datasets.imdbws.com/title.basics.tsv.gz -o data/title.basics.tsv.gz
curl -LO https://datasets.imdbws.com/title.ratings.tsv.gz -o data/title.ratings.tsv.gz
curl -LO https://datasets.imdbws.com/name.basics.tsv.gz -o data/name.basics.tsv.gz
curl -LO https://datasets.imdbws.com/title.principals.tsv.gz -o data/title.principals.tsv.gz
curl -LO https://datasets.imdbws.com/title.akas.tsv.gz -o data/title.akas.tsv.gz
python -m etl.loader --data-dir data --min-votes 1000 --min-votes-series 500 --min-year 1950 --akas data/title.akas.tsv.gz
python -m etl.loader --data-dir data --max-titles 5000   # Quick test
```

## Example Queries

```cypher
-- Top-rated movies (min 50K votes)
MATCH (m:Movie)-[:HAS_RATING]->(r:Rating)
WHERE r.num_votes >= 50000
RETURN m.title, m.year, r.average_rating ORDER BY r.average_rating DESC LIMIT 5

-- Director-actor power pairs
MATCH (d:Person)-[:DIRECTED]->(m:Movie)<-[:ACTED_IN]-(a:Person)
RETURN d.name, a.name, count(m) AS films_together ORDER BY films_together DESC LIMIT 5
```

See the full **[100-query showcase](docs/100-queries.md)** -- from single-table aggregations to network intelligence that SQL cannot express.

## MCP Server

```bash
python -m mcp_server.server --max-titles 5000                     # embedded, quick test
python -m mcp_server.server --url http://localhost:8080 --graph imdb   # against a running Samyama server
python -m mcp_server.server --list-tools                          # see all auto-generated + custom tools
```

Register it with Claude and ask in natural language — see **[docs/QUERYING.md](docs/QUERYING.md)**.

## Links

| | |
|---|---|
| Samyama Graph | [github.com/samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph) |
| The Book | [samyama-ai.github.io/samyama-graph-book](https://samyama-ai.github.io/samyama-graph-book/) |
| IMDB Non-Commercial Datasets | [developer.imdb.com/non-commercial-datasets](https://developer.imdb.com/non-commercial-datasets/) |
| Contact | [samyama.dev/contact](https://samyama.dev/contact) |

## License

Apache 2.0. Data from IMDB Non-Commercial Datasets is for personal, non-commercial use only — see [IMDB terms](https://developer.imdb.com/non-commercial-datasets/) for full conditions.
