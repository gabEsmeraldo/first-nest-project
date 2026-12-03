# first-nest-project

My first NestJS project: a study API where each module practices one backend topic. The main piece is a **job queue** — BullMQ on Redis, fed by an HTTP endpoint and a cron job, with a worker that hands each job to a separate consumer service running as seven replicas behind an nginx load balancer. Around it are smaller exercises: Oracle queries with SQL pagination, JWT-protected routes, PDF and Excel generation, an external API call (ViaCEP) and CPF validation.

The consumer side lives in [gabEsmeraldo/nest-consumer](https://github.com/gabEsmeraldo/nest-consumer).

## What it demonstrates

- **Queues with BullMQ + Redis** — a `fila` queue, a `WorkerHost` processor with concurrency 7, and a `QueueEventsListener` that logs when jobs are added.
- **Scheduled jobs** — `@nestjs/schedule` cron (`45 * * * * *`) that enqueues a job every minute; turned off with `CRON_ENABLED=FALSE`.
- **Load-balanced consumer** — the worker posts to `http://nginx:3030`; nginx spreads requests across seven consumer containers with `least_conn`.
- **Docker** — multi-stage Dockerfile that installs the Oracle Instant Client for `oracledb` thick mode, and Compose files that join both projects on a shared network.
- **Oracle** — connection pool and pagination with `OFFSET … FETCH NEXT … ROWS ONLY`, next to an in-memory version of the same pagination.
- **Other exercises** — JWT issue/verify guard, PDF generation with PDFKit, Excel ↔ JSON with SheetJS, ViaCEP lookup through an Axios provider, CPF check-digit validation, file-backed sorted insert.

## Stack

NestJS 11 · TypeScript (ESM) · BullMQ · Redis · `@nestjs/schedule` · Oracle (`oracledb`, Instant Client) · Axios · PDFKit · SheetJS (`xlsx`) · `@nestjs/jwt` · class-validator · nginx · Docker / Docker Compose · Vitest

## Running it

### Unit tests

```bash
npm ci
npx vitest run
```

Only the starter controller test exists (1 test, passing).

### Queue demo with Docker

Both Compose files expect an external network, and nginx addresses the replicas by the names Compose gives them under the project name `consumer`:

```bash
docker network create first-nest-network
```

In a clone of [nest-consumer](https://github.com/gabEsmeraldo/nest-consumer):

```bash
docker compose -p consumer up -d --build
```

Then in this repository, with a `.env` copied from `.env.example`:

```bash
docker compose up -d --build
```

The Dockerfile downloads the x86-64 Oracle Instant Client, so on Apple Silicon build with `DOCKER_DEFAULT_PLATFORM=linux/amd64`.

Fourteen jobs sent to `POST /fila/addjob`, plus one from the cron job: the worker runs seven at a time, and nginx spreads the requests across the seven consumer replicas.

![Queue run](docs/screenshots/queue-run.png)

The local run had no Oracle database (the project reads an existing schema and ships no seed), so the pool logged a connection error at startup and the `/bancoUsuario` routes were not exercised. The queue, cron and consumer flow does not depend on Oracle.

## Environment variables

From `.env.example`, plus the cron flag read in code:

| Variable | Purpose |
| --- | --- |
| `DB_USER` / `DB_PASSWORD` | Oracle user and password |
| `DB_HOST` / `DB_PORT` / `DB_DATABASE` | Oracle host, port and service name |
| `DB_LOGGING` | Log SQL statements (`true`/`false`) |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | Redis used by BullMQ (Compose sets host `redis`) |
| `CRON_ENABLED` | Set to `FALSE` to turn off the cron job |
| `PORT` | HTTP port (default 3000) |

## Endpoints

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/` | — | Hello world |
| `POST` | `/fila/addjob?mensagem=` | — | Add a job to the `fila` queue |
| `GET` | `/bancoUsuario/all` | — | All users from Oracle |
| `GET` | `/bancoUsuario/findOne/:nome` | — | Users by name |
| `GET` | `/bancoUsuario/paginated?page=&size=` | — | Users paginated in SQL |
| `GET` | `/usuarios?page=&page_size=` | — | Mock users paginated in memory |
| `POST` | `/auth/token?senha=` | — | Returns a JWT when the password matches |
| `GET` | `/pdf` | JWT | Generated PDF |
| `POST` | `/valor` | JWT | Insert a number into a sorted, file-backed list |
| `POST` | `/excel/getJson` | — | Upload `.xlsx`, get its rows as JSON |
| `POST` | `/excel/getXlsx` | — | Send JSON rows, download `.xlsx` |
| `GET` | `/cep?cep=` | — | Look up a CEP through ViaCEP |
| `POST` | `/cpf/validate?cpf=` | — | Validate a CPF's check digits |
| `GET` | `/mensagem/check/:mensagem` | — | Mock message check |
| `PUT` | `/prova/updateData` | — | Write a value to a CSV named by its type |
| `DELETE` | `/prova/deleteData/:type` | — | Delete that CSV |

Architecture, queue flow and data model: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
