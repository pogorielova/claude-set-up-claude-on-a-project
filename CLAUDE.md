# Claude course starter

A small Express API for managing users, backed by an in-memory store.

## Commands

- `npm run dev` — start the API on http://localhost:3000, restarting on file changes
- `npm test` — run all tests
- `node --test tests/users.test.js` — run a single test file
- `npm run lint` — run ESLint

Run `npm test` and `npm run lint` before calling a change done; CI runs both.

## Conventions

- Use CommonJS (`require` / `module.exports`), not ES modules (`import` / `export`).
- Read and write data through functions in `db/store.js`, not directly in route files.
- Return errors as JSON, `res.status(<code>).json({ error: "<message>" })`, not as plain text.
- Write tests with `node:test`, `node:assert` and `supertest`, not Jest or Mocha.

## Architecture

- `server.js` — entry point; mounts the routes and exports `app`. It only listens when run directly, so tests can import `app` without opening a port.
- `routes/` — one file per resource; mount each new one in `server.js`.
- `db/store.js` — the only data layer. Data resets on every restart.
- `tests/` — tests that send requests to `app`.
