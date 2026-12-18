# CHANGELOG

## Unreleased

## 1.4.1 (2026-12-18)

- **`#search` on a projection that shadows a base column raises** — the read
  matched the projection's expression and answered the base column under the
  same name, silently; it now raises, as a sort on such a name does (pgi#58).

## 1.4.0 (2026-11-27)

- **`#explain` binds its parameters** — it spliced them into the SQL text, so
  a query with ten or more parameters had `$1`'s value inside `$10`, a String
  with a quote in it broke the EXPLAIN, and a Time, a Date, an Array or a Hash
  value made it invalid SQL; the parameters are now bound, and the driver
  encodes each one as it does for the query itself (operations#405, PGI-F1;
  operations#415, PGI-F2).
- **`#exec` and `#exec_params` log a failure** — only `#exec_stmt` logged a
  `PG::Error`; a failing `#explain`, or a consumer's own `exec_params`, raised
  with nothing in the log (operations#430, PGI-F2).
- **`DB#exec` passes its block on** — `db.exec(sql) { |result| ... }` ran the
  query and never called the block, where `PG::Connection#exec` yields the
  result (operations#439, PGI-F1).
- **`#search` takes a declared projection's name** — `#order` and `#keyset`
  already did; a search over a computed column had to be written by hand, its
  escaping with it (operations#439, API-F4).
- **`DB#respond_to?` knows `PGI::Connection`'s methods** — it answered false
  for `exec_stmt`, which the call itself reaches (operations#430, PGI-F1).

## 1.3.1 (2026-10-30)

- **A stale prepared statement is planned again** — `#exec_stmt` deallocates
  and re-prepares a statement that Postgres refuses with `cached plan must not
  change result type` (a `SELECT *` after an `ALTER TABLE` under a running
  process) and retries once, instead of raising until the process restarts.

## 1.3.0 (2026-10-30)

- **A sort-only projection collision raises** — a read that sorts on a
  `projections:` entry named after a base column raised nothing; it now raises
  when the shadowed column comes back in the rows (#48).

## 1.2.1 (2026-10-06)

- **json 3 compatible** — `JSONDecoder` no longer passes `quirks_mode:` to
  `JSON.parse`. The option has done nothing since json 2.0, and json 3 raises
  `ArgumentError` on unknown options, which broke every jsonb read.

## 1.2.0 (2026-10-02)

- **Sort on a projection** — `#order` and `#page`/`#keyset` accept a declared
  `projections:` name as the sort column and order (and seek) on its
  expression, so a list can page on a computed value.

- **`DB.configure` requires `pg_conn_uri`** — leaving it unset used to pass
  `configure` and raise at the first pool checkout, naming `Connection.new`'s
  keywords instead of the knob you set; it now raises `ArgumentError` there and
  then. Pass `pg_conn_uri: ""` to ask libpq for its defaults on purpose.

- **`DB.configure` no longer shares state between databases** (bug fix) — the
  options lived on the class and the pool read them at checkout time, so a second
  `configure` silently took over the first DB's pool. Each call now keeps its
  own options.

- **`Connection.new` requires a connection** — building one with neither
  `conn:` nor `conn_uri:` now raises `ArgumentError` instead of connecting to
  whatever libpq's environment defaults point at. Pass `conn_uri: ""` to ask
  for those defaults on purpose.

- **A colliding projection name raises** (behaviour change) — a `projections:`
  entry named after a base column landed as a second result field and silently
  overwrote the base value; the read now raises, as an unaliased joined column
  from `#select` already did.

- **Dependency updates**
  - connection_pool: the dependency widens from `~> 2.4` to `>= 2.4, < 4`.

## 1.1.0 (2026-08-28)

The query release: joins, search, projected columns — and server notices that
respect your logger.

- **Joins** — `#join(table, on:)` / `#page(joins:)` add INNER JOINs for
  filtering and sorting on combined rows; result rows stay the base table's,
  so model mapping is unchanged.

  ```ruby
  Repository.join(:memberships, on: { id: :member_id })
            .where(memberships: { accepted: true }).all
  ```

  `#where` and `#order` take qualified columns (`{ users: :name }`), keyset
  pagination works over a joined sort column (FK -> PK cardinality), and an
  `on:` key may itself be qualified to chain a second hop off an earlier join
  (declare joins in dependency order).

- **Search** — `#search(columns, terms)` / `#page(search:)`: case-insensitive
  substring search. Every term must hit in some column — the behaviour of a
  search box that narrows as words are added.

  ```ruby
  Repository.search([:name, :email], %w[john smith]).all
  ```

  LIKE metacharacters are escaped, columns may be join-qualified, and it only
  adds a predicate, so it composes with keyset pagination.

- **Projecting joined columns** — `#select({ table => column })` appends a
  joined table's column to the result alongside `"base".*` (`#join` alone
  stays filter/sort-only). Alias form `{ table => { column => alias } }`;
  rows come back as raw hashes. A projected column colliding with a base
  column raises when the rows come back — alias to disambiguate.

- **Projections** — a declared catalog of computed columns, opted into per
  read; never evaluated unless asked, so cost stays a visible per-read
  decision.

  ```ruby
  extend PGI::Dataset[DB, :teams,
                      projections: { mates_count: "SELECT COUNT(*) FROM teammates WHERE team_id = teams.id" }]

  TeamRepository.page(nil, 25, project: [:mates_count])
  ```

  Unknown names raise at `#project`; `#count` ignores projections; writes shed
  projected attribute keys so model round-trips just work.

- **Collation** — `#order(:name, :asc, collate: "da-x-icu")` and
  `#page(..., collate:)` sort text in a named (e.g. ICU) collation, so Danish
  `æ ø å` file after `z` regardless of the database default.

- **Server notices route to the configured logger** instead of libpq's stderr,
  on both constructor doors (`conn_uri:` and `conn:`). Severity is preserved:
  `RAISE WARNING` logs at `warn`, everything else at `debug` — a logger at
  INFO stays quiet through chatter but still surfaces warnings.

## 1.0.0

First public release.

- `PGI::DB` — pooled PostgreSQL access with auto-healing: lost connections and
  pool checkout timeouts share a configurable retry budget (`max_retries`,
  `retry_wait`; `Float::INFINITY` rides out arbitrarily long outages)
- `PGI::Connection` — thin `PG::Connection` wrapper with lazily auto-prepared
  statements and typed results (uuid, json/jsonb with symbolized keys)
- `PGI::Dataset` — super lightweight repository toolkit: CRUD, scoped queries
  and keyset pagination with a scalar id cursor
- `PGI::SchemaMigrator` — plain up/down SQL migrations tracked in a
  `schema_migrations` table
