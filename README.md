# D&D Character Sheet API

Reference API for creating D&D character sheets, supporting both the **2014 (5e)** and **2024 (5.5e)** editions.

## Tech Stack

- **Python 3.11** + **FastAPI**
- **GraphQL** via Graphene 3
- **MongoDB 7** with Beanie (async ODM)
- **Docker** + **Docker Compose**

## Quick Start

```bash
cp .env.example .env
docker compose up --build -d
```

### Seed the Database

```bash
docker compose exec api python -m scripts.seed_db
```

### GraphQL Endpoints

| Edition | URL                                | GraphiQL (browser)  |
|---------|------------------------------------|---------------------|
| 2014    | `http://localhost:8000/api/5e/`    | GET in browser      |
| 2024    | `http://localhost:8000/api/5_5e/`  | GET in browser      |

### Example Query

```graphql
{
  classes {
    name
    hitDie
    subclasses {
      name
    }
  }
  spells(level: 1, school: "evocation") {
    name
    castingTime
    range
  }
}
```

## Project Structure

```
dnd-api/
├── app/
│   ├── main.py            # FastAPI app + lifespan
│   ├── config.py          # Settings (Pydantic)
│   ├── database.py        # MongoDB init
│   ├── models/            # Beanie Documents
│   └── graphql/           # Schema, types, queries
├── scripts/
│   └── seed_db.py         # Populate database via JSON
├── seed/                  # Static data by edition
├── docker-compose.yml
└── Dockerfile
```
