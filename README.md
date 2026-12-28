<p align="center"><img src="docs/assets/banner.png" alt="merged.dev: Early prototype of a tech events site with a Next.js frontend and a Rust API" width="880"></p>
<p align="center"><strong>Early prototype of a tech events site with a Next.js frontend and a Rust API</strong></p>
<p align="center"><a href="https://github.com/conao3/merged.dev/stargazers"><img src="https://img.shields.io/github/stars/conao3/merged.dev?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#development">Development</a> | <a href="#project-structure">Project Structure</a></p>
<h1>merged.dev</h1>

`merged.dev` is an early prototype of a tech events site combining a Next.js 16 (App Router), React 19, and TypeScript 6 frontend with a Rust Axum and SQLx API backed by PostgreSQL 17. Database schema migrations are managed declaratively with `sqldef` (`backend/schema.sql`). The frontend event list page currently renders sample entries from `frontend/lib/mock-data.ts`.

<p align="center"><img src="images/events.png" alt="merged.dev events list prototype rendered with sample data" width="880"></p>

## Quick Start

Prerequisites: Node 26+, Rust stable, Docker, and `psqldef`.

1. Start PostgreSQL 17 via Docker Compose (listens on port `5432`, credentials `postgres` / `postgres`, database `merged`):

```bash
docker compose up -d
```

2. Apply the database schema:

```bash
psqldef -U postgres -W postgres -h localhost merged < backend/schema.sql
```

3. Start the Rust API server (listens on `:3000`):

```bash
cd backend
export DATABASE_URL=postgres://postgres:postgres@localhost:5432/merged
cargo run
```

4. Start the Next.js frontend (listens on `:3001`):

```bash
cd frontend
pnpm install
pnpm dev
```

## Development

### Backend

```bash
cd backend
cargo build
cargo test
cargo clippy
```

### Frontend

```bash
cd frontend
pnpm dev
pnpm build
pnpm lint
```

## Project Structure

- `backend/`: Rust Axum + SQLx API server
- `backend/schema.sql`: Declarative PostgreSQL schema applied with `psqldef`
- `frontend/`: Next.js 16 + React 19 + TypeScript 6 web application
- `frontend/lib/mock-data.ts`: Sample event data displayed on the event list page
- `compose.yaml`: Local PostgreSQL 17 service definition

## License

Licensed under the [Apache-2.0](LICENSE) License.
