# SupplyDesk frontend

The React and TypeScript user interface for SupplyDesk.

## Local development

Start PostgreSQL and the backend by following the repository-root
[setup instructions](../README.md).

Then, from this directory, run:

```powershell
npm ci
npm run dev -- --host 127.0.0.1
```

Open `http://127.0.0.1:5173`.

## Checks

```powershell
npm ci
npm run lint
npm run build
```

For backend, database, account provisioning, and integration-test
instructions, use the repository-root README.
