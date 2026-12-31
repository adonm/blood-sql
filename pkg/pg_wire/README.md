# `pg_wire`

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero FFI) **PostgreSQL v3 wire protocol** codec, connection state machine, AWS RDS IAM token validator, and injectable `PgBackend` service.

Part of the [`adonm/blood-sql`](../../README.md) monorepo.

## Installation

Add `pg_wire` and its sibling `sql_dialect` dependency to your Blood package (targets Blood `v0.0.28`):

```sh
blood pkg add --name sql_dialect --path pkg/sql_dialect github:adonm/blood-sql@v0.2.0
blood pkg add --name pg_wire --path pkg/pg_wire github:adonm/blood-sql@v0.2.0
```

Or directly in `package.blood`:

```blood
deps: [
    Dep {
        name: "sql_dialect"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/sql_dialect" }
    }
    Dep {
        name: "pg_wire"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/pg_wire" }
    }
]
```

## Features

- **PostgreSQL v3 state machine** — `SSLRequest` (`'S'` / TLS upgrade signal), `CancelRequest`, `StartupMessage`, cleartext password exchange, `force_ssl`, `AuthenticationOk`, `ParameterStatus`, `BackendKeyData`, and `ReadyForQuery` with `I`/`T`/`E` transaction state bytes.
- **Simple + Extended Query protocol** — `Query`, `Parse`, `Bind`, `Describe` (statement/portal), `Execute`, `Close`, `Flush`, `Sync`, `Terminate`, `RowDescription`, `DataRow`, `CommandComplete`, `ErrorResponse`, and synthesized `IDENTIFY_SYSTEM`.
- **RDS IAM authentication** — `sign_rds_iam_token` / `validate_rds_iam_token` with inlined pure SigV4, SHA-256/HMAC-SHA256, query canonicalization, and `YYYYMMDDTHHMMSSZ` date parsing.
- **Engine-agnostic `PgBackend` service** — `pub shareable service PgBackend` with `list_listeners`, `get_listener`, `check_pg_auth`, and `execute_sql`; plus deterministic in-memory `PgBackend.Memory` layer (`MemoryPgBackendHandle`) for tests.
- **Shared data types** — `PgListenerConfig`, `PgProxyConnectRequest`, `PgAuthRequest`, `PgAuthDecision`, `SqlValue`, `SqlQueryResult`, `SqlExecError`, and `build_pg_error_frame`, reusing `sql_dialect.SqlColMeta` / `sql_dialect.SqlColumnType`.

## Usage

Implement `PgBackend` with a `layer` or use the in-memory test fake:

```blood
let mem = pg_wire.MemoryPgBackendHandle.new()
defer pg_wire.MemoryPgBackendHandle.release(move mem)
mem.set_listener(listener_config)
mem.set_result("SELECT 1", pg_wire.SqlQueryResult {
    columns: [sql_dialect.SqlColMeta.simple("one", .Int4)]
    rows: [[pg_wire.SqlValue.Int(1i64)]]
    rows_affected: 1i64
    last_insert_rowid: 0i64
    command_tag: "SELECT 1"
    returns_rows: true
})

provide { pg_wire.PgBackend.Memory(move mem.inner.share()) } {
    let conn = pg_wire.PgConnState.new(listener_config)
    let step = conn.process_bytes(startup_bytes, Map.new(), 1_767_052_800_000i64)
}
```

`PgConnState.process_bytes` only requires `needs { pg_wire.PgBackend }`; any filesystem/network authority lives in the backend layer supplied by the caller.

## License

Apache-2.0 — see [LICENSE](../../LICENSE).
