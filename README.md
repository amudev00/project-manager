# Project Manager

## Structure

- `frontend/` - HTML, CSS, and browser JavaScript
- `backend/cmd/server/` - Go HTTP server entry point
- `backend/migrations/` - PostgreSQL schema migrations
- `docker-compose.yml` - local PostgreSQL database

## Run locally

1. Start PostgreSQL:
   `make db-up`

2. Install Go dependencies and start the server:
   `cd backend && go mod tidy && go run ./cmd/server`

3. Open `http://localhost:8080`

Copy `.env.example` to `.env` before configuring environment variables for another setup.
