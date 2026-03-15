# CLAUDE.md — Project Caledonia
## Innovation Gravity Engine · POC Phase

---

## 1. Project Overview

**Project Caledonia** is a locally-hosted intelligence platform that maps the "gravity" of global research and innovation hubs. The name is derived from the New Caledonian Corvid — a bird noted for its exceptional problem-solving and tool use, mirroring the project's goal of finding signal in complex systems.

The core question: *how does academic research transform into industrial output across geographic boundaries?*

This is a **research/POC phase**. We are exploring and validating ideas, not building production systems. Prefer working code over perfect code. Make decisions and move fast.

---

## 2. Current Phase: POC / Exploration

**Goal:** Demonstrate that we can ingest data from open APIs, construct a meaningful knowledge graph in-memory, and render it geospatially in a Plotly/Dash interface.

**What success looks like:**
- A running Dash app that shows institutions on a world map
- A NetworkX graph linking Institutions → Papers → Grants
- At least one "gravity" metric computed and rendered

**What we are NOT doing yet:**
- Production-grade error handling or retry logic
- Full patent or ORCID integration
- NLP tagging or BERT inference
- Any database persistence layer

---

## 3. Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.11+ | Use the project venv |
| Data / Graph | NetworkX | In-memory; no DB required |
| Visualisation | Plotly + Dash | Interactive web app, local only |
| Geospatial | Plotly `scatter_geo` / `scatter_mapbox` | No heavy GIS libs needed for POC |
| HTTP | `httpx` or `requests` | Prefer `httpx` for async if needed |
| Config | `.env` + `python-dotenv` | API keys, bounding boxes |
| Notebooks | Jupyter | For quick exploration alongside scripts |

---

## 4. Data Sources (POC Scope)

Only the following sources are in scope for the POC:

| Domain | Source | API | Key Identifier |
|---|---|---|---|
| Papers & Institutions | OpenAlex | REST API (free, no key needed) | DOI / ROR ID |
| Organisations | ROR.org | Data dump or REST API | ROR ID |
| Grants | OpenAlex (grants endpoint) | REST API | Award ID |

**Out of scope for now:** Lens.org patents, ORCID, OSM Overpass, Crunchbase.

### OpenAlex Quick Reference

Base URL: `https://api.openalex.org`

Useful endpoints:
```
GET /works?filter=institutions.ror:ROR_ID          # Papers by institution
GET /institutions?filter=country_code:AU           # Institutions by country
GET /works?filter=grants.funder:FUNDER_ROR         # Works with grants
GET /works?filter=concepts.id:CONCEPT_ID           # Works by research concept
```

Always include `mailto=your@email.com` as a query param to access the polite pool (higher rate limits).

Example:
```python
params = {
    "filter": "institutions.ror:04v9m1h52",
    "per-page": 25,
    "mailto": "poc@caledonia.local"
}
```

---

## 5. Core Data Model

The world is a **Knowledge Graph**. Every entity must be anchored to a Persistent Identifier (PID).

### Node Types (POC Scope)

```
Institution  — identified by ROR ID
Paper        — identified by DOI (OpenAlex "Work")
Grant        — identified by Award ID (from OpenAlex grants field)
```

### Relationship Edges

```
INSTITUTION  --[PRODUCED]-->  PAPER
GRANT        --[FUNDED]-->    PAPER
INSTITUTION  --[LOCATED_IN]-> (lat, lon)   ← stored as node attribute, not a separate node
```

### NetworkX Implementation Pattern

```python
import networkx as nx

G = nx.MultiDiGraph()

# Add an institution node
G.add_node(
    ror_id,
    type="institution",
    label=name,
    lat=lat,
    lon=lon,
    country=country_code
)

# Add a paper node
G.add_node(
    doi,
    type="paper",
    label=title,
    year=publication_year
)

# Add a grant node
G.add_node(
    award_id,
    type="grant",
    label=funder_name,
    amount=None  # often not available
)

# Add edges
G.add_edge(ror_id, doi, relation="PRODUCED")
G.add_edge(award_id, doi, relation="FUNDED")
```

---

## 6. Project Structure

```
project-caledonia/
├── CLAUDE.md                  ← this file
├── README.md
├── .env                       ← local secrets (gitignored)
├── .env.example
├── requirements.txt
│
├── ingestion/
│   ├── openalex.py            ← OpenAlex API client
│   └── ror.py                 ← ROR lookup helpers
│
├── graph/
│   └── builder.py             ← NetworkX graph construction
│
├── metrics/
│   └── gravity.py             ← Gravity metric calculations
│
├── viz/
│   └── app.py                 ← Dash app entry point
│
├── notebooks/
│   └── explore.ipynb          ← scratch exploration
│
└── data/
    └── cache/                 ← lightweight JSON cache for API responses
```

No `__init__.py` files needed — scripts import from each other directly using relative paths or `sys.path`. If this structure doesn't exist yet, create it. Don't ask — just scaffold it.

---

## 7. Gravity Metrics (POC — implement at least one)

### 7.1 Innovation Velocity (priority)
Time delta between a paper's publication date and its first patent citation.
- For POC: approximate using OpenAlex `cited_by` and Lens patent data when available.
- Store as an edge attribute `velocity_days` on the `PATENT --[CITES]--> PAPER` edge.
- For now: compute a stub using random or placeholder data to prove the pipeline.

### 7.2 Institutional Porosity
Percentage of an institution's works that have both an academic and corporate co-author.
```python
def institutional_porosity(G, ror_id):
    papers = [n for n in G.successors(ror_id) if G.nodes[n]["type"] == "paper"]
    mixed = [p for p in papers if G.nodes[p].get("has_corporate_author")]
    return len(mixed) / len(papers) if papers else 0.0
```

### 7.3 Field-Weighted Specialisation (stretch)
Not required for POC. Leave a `# TODO` stub.

---

## 8. Visualisation Guidelines

Use **Plotly Dash** for the local web interface. Keep it simple for the POC.

### Map View
- Use `plotly.express.scatter_geo` for a global choropleth/bubble map
- Bubble size = number of papers from that institution
- Bubble colour = a gravity metric (e.g. porosity score)
- Tooltip = institution name, ROR ID, country, paper count

### Graph View (stretch for POC)
- Use `dash-cytoscape` or a Plotly network layout if you want to show the graph
- Not required — the map is the priority

### Dash App Skeleton

```python
import dash
from dash import dcc, html
import plotly.express as px

app = dash.Dash(__name__)

app.layout = html.Div([
    html.H1("Project Caledonia — Innovation Gravity Engine"),
    dcc.Graph(id="globe-map"),
    # controls go here
])

if __name__ == "__main__":
    app.run(debug=True, port=8050)
```

Run with: `python viz/app.py`

---

## 9. Coding Standards

These are the only hard rules. Everything else: use your judgement.

- **Python 3.11+** syntax. Use `match` statements where they read well.
- **Type hints** on all function signatures.
- **Docstrings** on public functions — one-liner is fine.
- **No global state** outside of `config.py`.
- **Cache API responses** to `data/cache/` as JSON to avoid hammering APIs during dev. Use filename = hash of request params.
- **Raise, don't swallow** exceptions during POC — we want to see failures loudly.
- Use `logging` not `print` for anything that isn't a user-facing output.

---

## 10. Decision-Making Protocol

> **When uncertain: pick something and move. Don't ask.**

- If there are two reasonable approaches, choose the simpler one and leave a comment: `# DECISION: chose X over Y because simpler for POC`
- If something is deferred: leave `# TODO(poc): description` so it's easy to grep
- If a dependency isn't installed: add it to `requirements.txt` and note it in a comment

---

## 11. Theoretical Grounding

These are the intellectual anchors for the project. Reference them in comments and docstrings where relevant.

- **Economic Complexity** (Hausmann & Hidalgo): A location's future growth is predicted by the adjacent capabilities it already has. Our "Field-Weighted Specialisation" metric operationalises this.
- **Agglomeration Economies**: Doubling the density of a research cluster increases innovation output by ~15%. Informs our proximity-spillover metric.
- **Triple Helix** (Etzkowitz & Leydesdorff): Measures the tightness of the Government–University–Industry bond. Our graph edges between grant nodes, institution nodes, and paper nodes are a direct computational expression of this.

---

## 12. Key Vocabulary

Use these terms consistently in code, comments, and variable names:

| Term | Meaning |
|---|---|
| `gravity` | The aggregate innovation pull of a hub |
| `hub` | A geographic cluster of institutions |
| `artifact` | A paper, patent, or dataset (a `Work` in OpenAlex) |
| `vehicle` | A grant or funding instrument |
| `porosity` | The academic/industry co-authorship ratio |
| `velocity` | The paper-to-patent time delta |
| `pid` | Persistent Identifier (DOI, ROR ID, etc.) |

---

## 13. Getting Started (for Claude Code)

1. Check the existing repo structure and read the README.
2. If the folder structure doesn't exist, scaffold it per Section 6.
3. Install dependencies: `pip install networkx plotly dash httpx python-dotenv`
4. Start with `ingestion/openalex.py` — write a function to fetch institutions by country code.
5. Then `graph/builder.py` — ingest those institutions into a NetworkX graph.
6. Then `viz/app.py` — render them on a Plotly globe.
7. Run with `python viz/app.py` and show the map. That's the POC milestone.