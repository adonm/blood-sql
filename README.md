# blood-sql

[![BloodPkg](https://bloodpkg.org/badge/adonm/blood-sql.svg)](https://bloodpkg.org/pkg/adonm/blood-sql/)

Pure-[Blood](https://github.com/anomalyco/blood) SQL parser and database wire protocol monorepo (Apache-2.0, targets Blood `v0.0.28`, zero `unsafe`, zero FFI).

## Packages

| Package | Path | Capabilities | Runtime Deps | Description |
|---|---|---|---|---|
| `sqlparser` | [`pkg/sqlparser`](pkg/sqlparser) | `[]` | none | DuckDB 2.0 & PostgreSQL-dialect SQL lexer, flat arena AST (`AstArena`), and parser |
| `quack_wire` | [`pkg/quack_wire`](pkg/quack_wire) | `[]` | none | DuckDB Quack v3 binary RPC & `StorageVersion::V2_0_0` columnar `DataChunk` wire codec |
| `sql_dialect` | [`pkg/sql_dialect`](pkg/sql_dialect) | `[]` | none | PostgreSQL/MySQL → SQLite dialect translation, column type metadata, and statement helpers |
| `pg_wire` | [`pkg/pg_wire`](pkg/pg_wire) | `[]` | `sql_dialect` (workspace) | PostgreSQL v3 wire protocol codec, connection state machine, RDS IAM SigV4 auth, and `PgBackend` service + in-memory fake |
| `pg_server` | [`pkg/pg_server`](pkg/pg_server) | `[.Clock, .Fs, .Net]` | `pg_wire` (workspace), `tls` (`.Blood`) | Multi-port PostgreSQL v3 TCP + TLS 1.3 server and transparent TCP/TLS relay loop |
| `chargewire` | [`pkg/chargewire`](pkg/chargewire) | `[.Clock, .Random]` | `arrow` (`.Blood`) | Chargewire 1.0 (Spec 2.7.1) HTTP / Apache Arrow IPC SQL & ADBC server protocol library |

## Installation

Add any package from this workspace in your `package.blood` via `.Git` with `path`:

### `sqlparser`

```blood
deps: [
    Dep {
        name: "sqlparser"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.1.0", path: "pkg/sqlparser" }
    }
]
```

Or with the CLI:

```sh
blood pkg add --name sqlparser --path pkg/sqlparser github:adonm/blood-sql@v0.1.0
```

### `quack_wire`

```blood
deps: [
    Dep {
        name: "quack_wire"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.1.0", path: "pkg/quack_wire" }
    }
]
```

Or with the CLI:

```sh
blood pkg add --name quack_wire --path pkg/quack_wire github:adonm/blood-sql@v0.1.0
```

### `chargewire`

```blood
deps: [
    Dep {
        name: "chargewire"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.1.0", path: "pkg/chargewire" }
        caps: [.Clock, .Random]
    }
]
```

Or with the CLI:

```sh
blood pkg add --name chargewire --path pkg/chargewire --caps Clock,Random github:adonm/blood-sql@v0.1.0
```

### `sql_dialect`

```blood
deps: [
    Dep {
        name: "sql_dialect"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/sql_dialect" }
    }
]
```

### `pg_wire`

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

### `pg_server`

```blood
deps: [
    Dep {
        name: "pg_server"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/pg_server" }
        caps: [.Clock, .Fs, .Net]
    }
]
```

## Overview

### `pkg/sqlparser` (`namespace sqlparser`)

- **DuckDB 2.0 & Friendly SQL**: `FROM`-first queries, trailing commas, colon aliases (`a: col0`), `SELECT * EXCLUDE / REPLACE / RENAME`, `COLUMNS(...)`, `UNPACK`, `GROUP BY ALL`, `ORDER BY ALL`, `UNION [ALL] BY NAME`, `INSERT ... BY NAME`, `TRY_CAST` / `TRY(...)`, `ASOF JOIN`, `PIVOT` / `UNPIVOT`, `QUALIFY`, `USING SAMPLE`, `ATTACH` / `DETACH`, `CREATE [PERSISTENT] SECRET`, `CREATE MACRO`, `COPY`, `SUMMARIZE`, `DESCRIBE`, `SET VARIABLE`.
- **Full SQL:2016 & PostgreSQL**: recursive CTEs (`[NOT] MATERIALIZED`, `USING KEY`), `LATERAL`, `WITH ORDINALITY`, `GROUPING SETS` / `ROLLUP` / `CUBE`, `DISTINCT ON`, window frames, `FILTER`, `WITHIN GROUP`, `MATCH_RECOGNIZE`, `MERGE INTO`, DDL/DML, `EXPLAIN`, `PREPARE` / `EXECUTE`, savepoints.
- **Flat arena AST**: `ParsedStmt { arena: AstArena, stmt: Stmt }` indexed by `Copy` `ExprId` / `QueryId` / `TableRefId` handles, with bounded recursion returning typed `ParseError`.
- **Entrypoints**: `parse_sql`, `parse_script`, `parse_expr_sql`, `tokenize`.

### `pkg/quack_wire` (`namespace quack_wire`)

- **DuckDB `v2.0.1` binary framing**: `BinaryWriter` / `BinaryReader` with ULEB128/SLEB128 VarInts, little-endian IEEE-754 floats, 128-bit `HugeInt`, `optional_idx`, length-prefixed UTF-8 strings, and `0xFFFF`-terminated tagged objects.
- **Columnar type & vector codec**: `LogicalType` (primitives, `DECIMAL`, `LIST`, `STRUCT`, `MAP`, `ARRAY`, `ENUM`, `GEOMETRY`), `StorageVersion::V2_0_0` `VARCHAR`/`BLOB` (`107`/`108`/`109`) + legacy `102`, 64-bit packed `ValidityMask`, `FLAT`/`CONSTANT`/`SEQUENCE`/`DICTIONARY` vectors, lossless `LIST(VARCHAR)`, and `DataChunkWrapper`.
- **All 14 Quack v3 RPC messages**: `Envelope`, `MessageHeader`, `Body`, `encode_envelope`, `decode_envelope`, `encode_success_response`, `encode_error_response`.

### `pkg/sql_dialect` (`namespace sql_dialect`)

- **DDL/DML translation**: PostgreSQL/MySQL DDL and DML/query rewriting to SQLite, including `SERIAL`, `ON DUPLICATE KEY UPDATE`, `UNHEX`, `ARRAY[...]`, `point(...)`, and placeholders.
- **Column metadata**: `SqlColumnType` (PostgreSQL OIDs, JDBC types, engine type names) and `SqlColMeta` tracked from DDL and query expressions.
- **Entrypoints**: `translate_create_table`, `translate_dml_or_query`, `SqlColumnType.from_decl`.

### `pkg/pg_wire` (`namespace pg_wire`)

- **PostgreSQL v3 connection state machine**: `SSLRequest`/TLS upgrade signal, `CancelRequest`, `StartupMessage`, cleartext password / RDS IAM validation, `force_ssl`, Simple Query and Extended Query (`Parse`/`Bind`/`Describe`/`Execute`/`Close`/`Flush`/`Sync`), row descriptions/data rows, command complete, errors, transaction state, and `IDENTIFY_SYSTEM`.
- **RDS IAM SigV4**: `RdsIamTokenSpec`, `sign_rds_iam_token`, and `validate_rds_iam_token` with inlined pure SigV4/SHA-256/query/date helpers (no `floci_core` dependency).
- **Injectable backend + test fake**: `pub shareable service PgBackend` (`list_listeners`, `get_listener`, `check_pg_auth`, `execute_sql`) and deterministic `PgBackend.Memory` / `MemoryPgBackendHandle`; shared wire/result/config types including `PgListenerConfig`, `PgProxyConnectRequest`, `PgAuthRequest`, `PgAuthDecision`, `SqlValue`, `SqlQueryResult`, `SqlExecError`, and `build_pg_error_frame`.

### `pkg/pg_server` (`namespace pg_server`)

- **Multi-port TCP + TLS 1.3 server**: `BoundPgServer` binds every port from `PgBackend.list_listeners()`, accepts clients, upgrades `SSLRequest` in place to TLS 1.3 (official Blood `tls` package), and runs the PostgreSQL wire protocol through `PgBackend`.
- **Generic TLS bundle**: `CaBundle` / `TlsIdentity` accept PEM chain/key pairs, `build_tls_server` builds a `tls.TlsServer`, and `generate_local_ca` produces a deterministic pure-Blood P-256 local CA + leaf identities.
- **Transparent relay**: full-duplex `.RawTcp` and `.TlsTcp` proxying plus `.Postgres` backend Startup -> Trust/CleartextPassword handshake (`relay_authenticate_backend`) and non-blocking poll-loop piping.

### `pkg/chargewire` (`namespace chargewire`)

- **Chargewire 1.0 protocol state machine**: transport-agnostic `Server` (`HttpRequest` -> `HttpResponse`) covering discovery, health/draining, CORS, RFC 9457 Problem Details, header/body limits, OAuth password + Bearer/Basic auth, sessions, transactions, sync/async/partitioned statements, prepared statements, bulk ingest, and all 10 Flight SQL metadata endpoints.
- **Rich Apache Arrow IPC codec**: strict EOS & bounds validation, `Int`/`UInt`/`Float`/`Bool`/`Utf8`/`LargeUtf8`/`Binary`/`Date32`/`Time64`/`Timestamp`, exact 128-bit `Decimal128`, bridged FlatBuffers `Interval` & `Map`, `List`, `Struct`, `Dictionary`, `Null`, plus `LZ4_FRAME` and `Zstd` body compression.
- **Engine-agnostic `SqlBackend` service**: plug in any SQL engine via `pub shareable service SqlBackend`, or use the built-in thread-safe `SqlBackend.Memory` (`MemoryBackendHandle`).

## Development

```sh
blood pkg lock && blood pkg fetch
blood check --all-errors
blood lint pkg
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
