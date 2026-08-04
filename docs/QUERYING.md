# Querying the IMDB KG

Three ways to ask the graph questions, once it's loaded into the `imdb` tenant on a running engine
(see [GETTING_STARTED.md](../GETTING_STARTED.md)).

> **Note:** the example queries below are the repo's showcase patterns; because IMDB is a large KG they
> are shown as **query patterns**, not pinned to exact live numbers here. Run them against your loaded
> `imdb` tenant to see the current results.

---

## 1. Claude, over MCP (natural language)

```bash
# register this KG's MCP server with Claude Code (once), pointed at the running engine:
claude mcp add imdb -- python -m mcp_server.server --url http://localhost:8080 --graph imdb

# start a new Claude Code session (MCP servers load at session start), then just ask:
#   "which directors have worked with the same actor the most?"
#   "what are the highest-rated movies with over 100k votes?"
```

*(No engine? `python -m mcp_server.server --max-titles 5000` loads a small graph in-memory and serves it.)*

## 2. HTTP API (`POST /api/query`)

```bash
curl -s -X POST http://localhost:8080/api/query -H 'Content-Type: application/json' -d '{
  "graph": "imdb",
  "query": "MATCH (d:Person)-[:DIRECTED]->(m:Movie)<-[:ACTED_IN]-(a:Person) RETURN d.name AS director, a.name AS actor, count(m) AS films ORDER BY films DESC LIMIT 5"
}'
```

## 3. Samyama CLI (Redis wire protocol, `:6379`)

```bash
redis-cli -p 6379 GRAPH.QUERY imdb \
  "MATCH (m:Movie)-[:HAS_RATING]->(r:Rating) WHERE r.votes > 100000 RETURN m.title, r.average ORDER BY r.average DESC LIMIT 5"
```

---

## More queries
See the **Example Queries** section of the [README](../README.md) and the `mcp_server/` tools for the
graph-powered analytics (director–actor collaboration networks, rating leaders, genre bridges).
