# Operations runbook

## Health check
Request `GET /api/health`. A healthy response should report service and database status.

## Start and stop
- Start: `npm start`
- Development: `npm run dev`
- Stop gracefully with `SIGINT` or `SIGTERM`.

## Common checks
- Port unavailable: set a different `PORT`.
- Database cannot open: verify `DB_PATH` exists and is writable.
- Missing internships: verify `data/seed.json` is present and database initialization completed.
- Application rejected: inspect the structured validation details returned by the API.

## Data safety
Use persistent storage, restrict access to applicant data, keep backups encrypted, and define retention/deletion procedures. Do not log full application payloads.
