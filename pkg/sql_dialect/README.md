# `sql_dialect`

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero runtime dependencies, zero FFI) **PostgreSQL/MySQL → SQLite dialect translation** and SQL column type metadata helpers.

Part of the [`adonm/blood-sql`](../../README.md) monorepo.

## Installation

Add `sql_dialect` to your Blood package (targets Blood `v0.0.28`):

```sh
blood pkg add --name sql_dialect --path pkg/sql_dialect github:adonm/blood-sql@v0.2.0
```

Or directly in `package.blood`:

```blood
deps: [
    Dep {
        name: "sql_dialect"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/sql_dialect" }
    }
]
```

## Features

- **DDL translation** — `translate_create_table` converts PostgreSQL/MySQL column types, `SERIAL`/`BIGSERIAL`, `AUTO_INCREMENT`, arrays, `JSONB`, `UUID`, `BYTEA`, `TIMESTAMP`, defaults, primary/unique/foreign keys and indexes into SQLite-compatible DDL while recording column metadata.
- **DML/query translation** — `translate_dml_or_query` rewrites identifier quoting, `$1`/`?` placeholders, `ON DUPLICATE KEY UPDATE`, `UNHEX`, `ARRAY[...]`, `point(...)`, `money`, and common PostgreSQL/MySQL expression/type syntax.
- **Column metadata** — `SqlColumnType` (PostgreSQL OID, JDBC type, engine-native type name, `from_decl`) and `SqlColMeta` for result-set descriptions and RDS Data API metadata.
- **Statement helpers** — `first_sql_word`, identifier predicates, and top-level statement splitting.

## License

Apache-2.0 — see [LICENSE](../../LICENSE).
