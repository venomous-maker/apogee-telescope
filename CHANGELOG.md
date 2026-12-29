# Changelog

Every release of apogee-telescope, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.4.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.4.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

## 0.3.1 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.3.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later, apogee-http 0.4.0, apogee-queue 0.4.0 and grav-db 0.3.0.

### Traces

- `TelescopeSpanExporter`: a span exporter that records spans as entries on a
  new Spans tab, tagged `trace:<id>`, with their kind, status, duration and
  attributes; it can pass every batch on to another exporter (OTLP).
- Requests in a trace and jobs dispatched in one carry `trace_id` and a
  `trace:<id>` tag, so one tag lists a trace's request, jobs and spans.

## 0.2.4 (2026-12-10)

- Recording no longer slows a busy app down as much: `/branding` in a CRM went
  from about 11,000 requests a second (at 8 to 64 at once) to 21,000-31,000.
  - `DatabaseTelescopeStore` writes behind: a request queues its entries and
    one thread writes what has queued up in a single transaction, so requests
    no longer each borrow a pool connection and wait on the table's lock.
    Reads (the page, `find`, `query`, `counts`, `prune`, `clear`) write the
    queue first, so they see everything stored before them. `writeBehind =
    false` writes in `store()` as before. At most `maxPending` (5,000) entries
    wait; more are counted in `dropped`, and those a write fails in `failed`.
  - A request's batch is kept per thread, without a lock every request and
    every query took.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-console 0.2.5, apogee-container 0.2.1, apogee-events 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-queue 0.3.4, grav-orbit 0.3.2, grav-logger 0.2.2, apogee-testing 0.1.2.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-console, apogee-package, apogee-queue.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-console, apogee-package, apogee-queue, grav-db, grav-orbit.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `TelescopePackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring and commands moved here from the framework.
- Its tables as a migration (`CreateTelescopeEntriesTable`, run by `migrate`); the store's own
  table-making method uses the same definition.

### Dependencies

- Uses apogee-package 0.1.0, apogee-console 0.2.2, apogee-http 0.3.0, apogee-routing 0.3.0, apogee-queue 0.3.1, grav-orbit 0.3.0, apogee-testing 0.1.1 (from their GitHub tags).

## 0.1.2 (2026-11-21)

- Recording a query no longer goes over the request's earlier entries (for
  the N+1 check): a request of 2000 queries costs Telescope 27 ms, not 280.

## 0.1.1 (2026-11-21)

- A request that ends in an `HttpException` (a 404 from the router, say) is
  recorded with that status, not as a 500 failure.

## 0.1.0 (2026-11-21)

The first release. Needs grav 1.10.1 or newer.

- `Telescope`: requests (with their batch: queries, logs, exceptions, model
  changes, dumps), queries (slow and repeated ones tagged), exceptions, log
  lines, jobs and model changes; secrets hidden; pause, filters, ignored paths.
- Memory and database stores; pruning.
- The dashboard page and its JSON API, behind a gate.
