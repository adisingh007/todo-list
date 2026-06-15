# AGENTS.md

## Cursor Cloud specific instructions

This is a small Node.js/Express TODO List REST API (single service, no monorepo). See `README.md` for the product overview and `package.json` for scripts.

### Services

| Service | Purpose | Run command | Notes |
|---|---|---|---|
| TODO API (Express) | The product; serves REST endpoints + Swagger UI | `npm start` | Runs `nodemon src/index.js` on `PORT` (default `3000`). Swagger UI at `/api-docs`. |
| MongoDB | Backing datastore (required) | `mongod --dbpath /var/lib/mongodb --bind_ip 127.0.0.1 --port 27017` | The app **requires** MongoDB; without it all `/todo` operations hang/fail. |

### Non-obvious gotchas

- **MongoDB must be running before the app.** The connection URI is hardcoded to `mongodb://localhost:27017` (db `todo-list`, collection `tasks`) in `src/models/mongodb-todo-list.js` — there is no env override. MongoDB Community Server 8.0 is installed at the system level (not via npm) and is captured in the VM snapshot; the update script does not install or start it. systemd is not active in this container, so start `mongod` manually (e.g. in a tmux session) rather than `systemctl start mongod`. Data dir `/var/lib/mongodb` is owned by the `ubuntu` user.
- The active entrypoint `src/index.js` wires in `mongodb-todo-list`. An alternative `src/models/in-memory-todo-list.js` exists but is not used; switching to it would remove the MongoDB dependency.
- The `mongodb` driver is pulled in transitively via `mongoose` (which is the listed dependency), even though the code does `require('mongodb')`.
- **No tests and no linter are configured.** `npm test` is a placeholder that exits 1 (`echo "Error: no test specified" && exit 1`); there is no ESLint/Prettier config. Don't expect lint/test commands to work.

### Quick verification (hello-world)

```bash
curl http://localhost:3000/                                   # welcome message
curl -X POST http://localhost:3000/todo -H 'Content-Type: application/json' \
  -d '{"task":{"title":"Buy milk","description":"2L"}}'        # create task
curl http://localhost:3000/todo                               # list tasks
```
