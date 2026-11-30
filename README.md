# ETI Campus Code Games

A web application for campus coding games, built as part of the Elora Tech Institute learning platform. The repository is structured as a Node.js API with routes, controllers, models, middleware, and a separate game configuration layer.

## Run locally

1. Install a current Node.js LTS release and PostgreSQL if your local configuration uses it.
2. Install dependencies with `npm install`.
3. Review `config/` and set the required database and application values. Do not commit real credentials.
4. Apply `init.sql` to the configured database.
5. Start the server with `npm start` (or `node server.js` if no start script is configured).

Check `package.json` and `config/` for exact scripts and required settings before running.

## Project structure

- `api/`, `routes/`, `controllers/` — request handling
- `models/` — data models
- `middleware/` — shared request and access checks
- `config/` — application configuration
- `docs/` — project notes
- `init.sql` — database schema/bootstrap SQL

## Current status

This repository contains a server-side game platform and supporting documentation. Verify its schema, authentication, access rules, and checks for your environment before using it as a public service.
