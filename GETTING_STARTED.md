# Getting Started — IMDB Movies Knowledge Graph

From `git clone` to your first answer. The **snapshot path** is the fastest (a few minutes).

---

## 1. Prerequisites

- **Python ≥ 3.10** (required by the `samyama` SDK; macOS ships 3.9 — use `python3.10`+).
- **git**
- **Docker** — to run the Samyama engine (needed for the snapshot import and for serving MCP / CLI / API).

> This is a large KG (~1.94M nodes / 2.63M edges). Give the engine enough memory when you run it, and
> prefer the snapshot over building from source.

## 2. Install

```bash
git clone https://github.com/samyama-ai/imdb-kg.git
cd imdb-kg
python3 -m venv .venv && source .venv/bin/activate     # Python >= 3.10
pip install -r requirements.txt                         # note: pulls torch (~large) for semantic search
```

## 3. Run the engine (Docker)

```bash
docker run --rm -p 8080:8080 -p 6379:6379 public.ecr.aws/f9f6l5u4/samyama-graph:1.1.0
```

## 4. Load the graph — into the `imdb` tenant

### Option A — snapshot (recommended)
```bash
curl -LO https://github.com/samyama-ai/samyama-graph/releases/download/kg-snapshots-v8/imdb.sgsnap   # ~52 MB
curl -X POST http://localhost:8080/api/tenants -H 'Content-Type: application/json' \
  -d '{"id":"imdb","name":"IMDB KG"}'
curl -X POST http://localhost:8080/api/tenants/imdb/snapshot/import -F "file=@imdb.sgsnap"
```

### Option B — build from source (from IMDB's public datasets)
```bash
mkdir -p data && cd data                       # download the .tsv.gz files, then gunzip:
curl -LO https://datasets.imdbws.com/title.basics.tsv.gz
curl -LO https://datasets.imdbws.com/title.ratings.tsv.gz
curl -LO https://datasets.imdbws.com/name.basics.tsv.gz
curl -LO https://datasets.imdbws.com/title.principals.tsv.gz
gunzip *.gz && cd ..
python -m etl.loader --data-dir data --url http://localhost:8080                 # → imdb tenant
python -m etl.loader --data-dir data --url http://localhost:8080 --max-titles 5000   # quick subset
```
*(Both load into the `imdb` tenant. Omit `--url` to build an in-memory graph instead.)*

## 5. Ask your first question

Fastest is **Claude over MCP** — see **[docs/QUERYING.md](docs/QUERYING.md)**. Quick check over HTTP —
top directors by number of films:

```bash
curl -s -X POST http://localhost:8080/api/query -H 'Content-Type: application/json' -d '{
  "graph": "imdb",
  "query": "MATCH (p:Person)-[:DIRECTED]->(m:Movie) RETURN p.name AS director, count(m) AS films ORDER BY films DESC LIMIT 5"
}'
```

## 6. The ETL pipeline

- Data source: **IMDB non-commercial datasets** (`datasets.imdbws.com`).
- `etl/loader.py` — builds the graph (Movie, Series, Person, Rating, Genre + DIRECTED / ACTED_IN /
  HAS_RATING / …). Run `python -m etl.loader --help` for the filter options (min-votes, min-year, …).

## Next
- **[docs/QUERYING.md](docs/QUERYING.md)** — MCP (Claude), HTTP API, and the Samyama CLI
- **[README](README.md#schema)** — schema
