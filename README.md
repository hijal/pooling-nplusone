# pooling-nplusone

Small PostgreSQL performance demos in TypeScript with Sequelize.

## Setup

Requires Node.js and Docker.

```bash
npm install
docker compose up -d
```

## Demos

| Command             | What it shows                                                  |
| ------------------- | -------------------------------------------------------------- |
| `npm run pool`      | Connection cost, pool size, and connection limits              |
| `npm run nplusone`  | N+1 queries vs JOIN vs batching, and row explosion from JOINs  |
| `npm run hydration` | Sequelize model instances vs `raw: true`                       |

> `nplusone` and `hydration` drop and recreate their tables, so only run them against the local demo database.
