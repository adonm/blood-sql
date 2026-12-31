# `pg_server`

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: [.Clock, .Fs, .Net]`, zero FFI) **multi-port PostgreSQL v3 TCP + TLS 1.3 server and transparent TCP/TLS relay** with an injectable `pg_wire.PgBackend` service.

Part of the [`adonm/blood-sql`](../../README.md) monorepo.

## Installation

Add `pg_server` to your Blood package (targets Blood `v0.0.28`; the official `tls` package is pulled automatically):

```sh
blood pkg add --name pg_server --path pkg/pg_server --caps Clock,Fs,Net github:adonm/blood-sql@v0.2.0
```

Or directly in `package.blood`:

```blood
deps: [
    Dep {
        name: "pg_server"
        source: .Git { url: "https://github.com/adonm/blood-sql.git", tag: "v0.2.0", path: "pkg/pg_server" }
        caps: [.Clock, .Fs, .Net]
    }
]
```

## Features

- **Cooperative poll loop** — dynamically binds/unbinds every TCP port reported by `pg_wire.PgBackend.list_listeners()`, accepts clients, and runs until a `std.tasks.CancelSource` or enclosing scope cancels.
- **Generic TLS configuration** — `CaBundle` + `TlsIdentity` PEM pairs feed the official Blood `tls` package (`build_tls_server`); `generate_local_ca(seed, now_ms)` creates a deterministic pure-Blood P-256 local CA and leaf identities for `localhost`, `host.docker.internal`, and `host.containers.internal`. Bring your own certificate/key PEMs for production use.
- **In-place `SSLRequest` upgrade** — flushes the plaintext `'S'` byte, then upgrades the same socket to TLS 1.3 before feeding decrypted bytes back into `pg_wire.PgConnState`.
- **PostgreSQL serving via `PgBackend`** — authenticates startup/password/IAM flows and serves Simple + Extended Query directly through the injected `PgBackend` service; no database engine dependency.
- **Full-duplex relay** — `.RawTcp` dials the listener backend and pipes bytes transparently; `.TlsTcp` terminates TLS 1.3 then relays; `.Postgres` proxy mode dials the backend, performs Startup -> Trust/CleartextPassword authentication, and pipes the authenticated session.
- **Testable pieces** — `parse_bind_ipv4`, startup/password frame builders, `relay_authenticate_backend`, and `generate_local_ca` are pure or isolated from the poll loop.

## Usage

```blood
let ca = pg_server.generate_local_ca(7u64, 1_767_052_800_000i64)?
let srv = pg_server.BoundPgServer.new("127.0.0.1", ca, iam_creds)
let cancel = std.tasks.CancelSource.new()
defer std.tasks.CancelSource.close(move cancel)

provide {
    std.sys.Host,
    std.tasks.PoolTasks,
    pg_wire.PgBackend.Memory(move mem.inner.share()),
} {
    srv.run(cancel)
}
```

Listeners are supplied by the `PgBackend` implementation through `list_listeners` / `get_listener`; SQL and authentication are supplied through `check_pg_auth` / `execute_sql`.

## License

Apache-2.0 — see [LICENSE](../../LICENSE).
