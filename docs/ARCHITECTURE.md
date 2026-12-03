# Architecture

## Modules

Every feature follows the same layout: a module, a controller, and a `*Services` module where each use case has its own `dto/`, `service/` and, when it reads data, `repository/` folder.

```mermaid
graph TD
    App[AppModule] --> Cfg[ConfigModule global]
    App --> Bull[BullModule.forRoot → Redis]
    App --> Sch[ScheduleModule]
    App --> Shared[SharedModule]
    App --> Fila[FilaModule]
    App --> Banco[BancoUsuarioModule]
    App --> Auth[AuthModule]
    App --> Others[Cep · Cpf · Excel · Pdf · Prova · Valor · Usuario · Mensagem]
    Shared --> DB[DatabaseModule → Oracle pool]
    Shared --> Worker[FilaProcessor]
    Shared --> Events[FilaEventListener]
    Shared --> Cron[FilaCron]
    Shared --> HTTP[CONSUMER axios → nginx:3030]
    Fila --> Q[(queue 'fila')]
    Cron --> Q
    Worker --> Q
    Banco --> DB
```

| Module | What it does | Backing store |
| --- | --- | --- |
| `fila` | `POST /fila/addjob` puts a job on the `fila` queue | Redis (BullMQ) |
| `shared/queue` | Worker (concurrency 7) and queue-event listener | Redis |
| `shared/cron` | Cron job that enqueues a job at second 45 of every minute | Redis |
| `bancoUsuario` | Reads users from Oracle, with SQL pagination | Oracle (`TASY.USUARIO`) |
| `usuario` | Same pagination idea over an in-memory list | memory |
| `auth`, `pdf`, `valor` | JWT issue/verify, PDF generation, guarded write | — / file |
| `excel` | `.xlsx` upload → JSON, JSON → `.xlsx` download | — |
| `cep` | CEP lookup through the ViaCEP HTTP API | external API |
| `cpf`, `mensagem`, `prova` | Validation and file-writing exercises | file |

## Queue and consumer flow

Jobs reach the queue from two places — the HTTP endpoint and the cron job. The BullMQ worker picks them up with up to seven jobs in flight and, for each one, posts the job id to the consumer service. The consumer is a separate repository ([nest-consumer](https://github.com/gabEsmeraldo/nest-consumer)): seven replicas of a tiny NestJS app behind nginx, which spreads requests with `least_conn`. Each consumer waits one second before answering, so the effect of concurrency and load balancing is visible in the logs.

```mermaid
sequenceDiagram
    participant C as Client
    participant Cron as FilaCron
    participant API as FilaController
    participant R as Redis (queue "fila")
    participant W as FilaProcessor x7
    participant N as nginx :3030
    participant K as consumer replicas 1..7
    C->>API: POST /fila/addjob?mensagem=...
    API->>R: queue.add("addJob")
    Cron->>R: every minute at :45, queue.add("cronJob")
    R-->>W: job
    W->>N: POST / {id}
    N->>K: least_conn upstream
    K-->>N: "hello world!" (after 1s)
    N-->>W: 201
    W->>W: completed event logged
```

Both stacks join the external Docker network `first-nest-network`, which is how the API reaches `nginx:3030` and how the consumer replicas get the predictable names that `nginx.conf` lists.

```mermaid
graph LR
    subgraph first-nest-network
        API[app :3000] --> Redis[(redis)]
        API --> NGINX[nginx :3030]
        NGINX --> C1[consumer-1]
        NGINX --> C2[consumer-2]
        NGINX --> Cn[... consumer-7]
    end
    API -.-> Oracle[(Oracle DB, external)]
```

## Request flow

A global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, `transform`) validates query and body DTOs. Controllers are thin and call one service; services handle errors and call repositories.

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctl as BancoUsuarioController
    participant S as GetUsuariosPaginatedService
    participant R as Repository
    participant O as Oracle pool "TASY"
    C->>Ctl: GET /bancoUsuario/paginated?page=2&size=10
    Ctl->>S: execute(dto)
    S->>R: getUsuariosCount() and getUsuariosPaginated()
    R->>O: SELECT COUNT(1) and ... OFFSET :init ROWS FETCH NEXT :rows_size ROWS ONLY
    O-->>C: { total, page, page_size, data }
```

`DatabaseService` creates an `oracledb` connection pool (min 3, max 25) in thick mode with the Oracle Instant Client that the Dockerfile downloads, and closes the pool on `SIGTERM`/`SIGINT`.

## Data model

The project only reads from an existing Oracle schema; it has no migrations or seed scripts.

```mermaid
erDiagram
    USUARIO {
        VARCHAR NM_USUARIO "returned as NOME"
        VARCHAR DS_USUARIO "returned as DESCRICAO"
    }
```

Queue jobs are plain payloads stored by BullMQ in Redis:

| Job name | Payload | Producer |
| --- | --- | --- |
| `addJob` | `{ mensagem, name: "job" }` | `POST /fila/addjob` |
| `cronJob` | `{ mensagem: "Este é um cronjob teste", name: "cronJob" }` | `FilaCron` |
