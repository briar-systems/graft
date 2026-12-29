# Changelog

## [Unreleased]

## [0.13.3] - 2026-12-29

### Dependencies

- Graft and its example pin mach-fetch 0.9.5, which reaches a host with more than eight addresses (briar-systems/mach-fetch#62). Applications that pin mach-fetch must refresh their pin too.

## [0.13.2] - 2026-12-28

### Dependencies

- Graft and its example pin mach-tls 0.21.5 (briar-systems/mach-tls#216). The checks of a client's and a server's Finished message, and of the binder a client sends to resume a session, now keep the expected value secret until it is compared. No leak was observed. Applications that pin mach-tls must refresh their pin too.

## [0.13.1] - 2026-12-28

### Dependencies

- Graft and its example pin fetch 0.9.2. It releases the I/O runtime when the Hedge task thread stops or fails to start. Applications with their own fetch pin should update it to 0.9.2 too (#38).

## [0.13.0] - 2026-12-26

### Changed

- The configuration is read as the `hedge` binary reads it, through hedge's own reader. `include` works, it may be longer than 1 MB, and a reload gives back the memory it took.
- **Breaking.** `host.CONFIG_ARENA_BYTES` is gone, and `Options.resolver` reads the included files as well. A program that made its own takes `hedge.config.file.resolver()` or gives an `include` as hedge's host contract 4.0 has it.
- A signal has as many labels as laurel lets it, and an application as many metric series as `telemetry.metric_series` leaves room for. hedge no longer holds either to a number of its own.

### Dependencies

- **Breaking.** hedge `^0.37.0` and mach-std `^11.15.1`, with mach-quic 0.35.2. The example follows. Resolution is flat, so applications on graft move to these with it.

## [0.12.0] - 2026-12-26

### Changed

- How long a request may take follows hedge 0.36: its time starts again whenever some of it moves, so a long upload or download is no longer cut after `request_ms`. An application's own handler deadline holds as before.

### Dependencies

- **Breaking.** hedge `^0.36.0`, laurel `^0.30.0`, mach-http `^0.35.0` and mach-std `^11.15.0`, with mach-fetch 0.9.0, mach-crypto 0.31.5, mach-tls 0.21.4, mach-quic 0.35.1 and mach-acme 0.25.1. mach-fetch now needs mach-deflate and mach-zstd, so the root manifest pins both. The example follows. Resolution is flat, so applications on graft move to these with it.

## [0.11.0] - 2026-12-25

### Dependencies

- **Breaking.** hedge `^0.34.0`, laurel `^0.28.0`, mach-http `^0.33.0` and mach-std `^11.12.0`, with mach-fetch 0.6.1, mach-tls 0.21.3 and mach-acme 0.22.0. The example follows. Resolution is flat, so applications on graft move to these with it. mach-fetch 0.6.1 resumes TLS with the tickets a peer gave out.

## [0.10.0] - 2026-12-25

### Dependencies

- **Breaking.** hedge `^0.33.0` and mach-http `^0.32.4`, with mach-fetch 0.5.0, mach-tls 0.21.1 and mach-quic 0.34.1. The example follows. Resolution is flat, so applications on graft move to these with it. mach-fetch 0.5 speaks HTTP/2 and HTTP/3 and changes parts of its API, which its changelog lists.

## [0.9.0] - 2026-12-25

### Dependencies

- **Breaking.** hedge `^0.32.0`, laurel `^0.27.0`, mach-http `^0.32.1` and mach-std `^11.11.0`, with mach-fetch 0.4.1 and mach-acme 0.21.0. The example follows. Resolution is flat, so applications on graft move to these with it. hedge's host contract is version 2.0: an application that sends requests imports `fetch.client` from mach-fetch where it imported `hedge.outbound`.

## [0.8.0] - 2026-12-24

### Dependencies

- **Breaking.** hedge `^0.30.0`, laurel `^0.26.0`, mach-http `^0.30.3` and mach-std `^11.8.0`, with mach-tls 0.21.0, mach-quic 0.34.0 and mach-acme 0.20.0. The example follows. Resolution is flat, so applications on graft move to these with it. hedge now writes its log to standard output, and `telemetry.log_stream = "stderr"` keeps it where it was.

## [0.7.0] - 2026-12-23

### Dependencies

- **Breaking.** mach-std `^11.0.0`, hedge `^0.23.0`, laurel `^0.25.0` and mach-http `^0.27.0`, with mach-tls 0.20.0 and mach-quic 0.30.0. The example follows. Resolution is flat, so applications on graft move to these with it. Building needs mach 8.23.0 or later.

## [0.6.0] - 2026-12-11

### Dependencies

- **Breaking.** hedge `^0.20.0` (v0.20.0), laurel `^0.24.2` (v0.24.2), mach-http `^0.26.2` (v0.26.2) and mach-std `^10.9.0` (v10.9.1), with mach-tls v0.19.2 and mach-quic v0.29.0. The example follows. Resolution is flat, so applications on graft move to these with it.
- The compiler range is `^8`, and dependencies are pinned in `mach.toml`. Gitlinks and `.gitmodules` are removed and `/dep/` and `example/dep/` are ignored (briar-systems/mach#5311).

## [0.5.0] - 2026-11-24

### Dependencies

- **Breaking.** Updated dependencies to `hedge` `^0.19.0` (v0.19.1), `mach-std` `^10.1.0` (v10.1.1), and `laurel` v0.24.1, with `mach-tls` v0.18.1 and `mach-quic` v0.28.0. The example follows. Resolution is flat, so applications on graft move to these with it.

## [0.4.0] - 2026-11-23

### Dependencies

- **Breaking.** Migrated to Mach 7 (`mach = "^7"`).
- **Breaking.** Updated dependencies to `hedge` `^0.18.0` (v0.18.1), `laurel` `^0.24.0` (v0.24.0), `mach-http` `^0.26.0` (v0.26.0), and `mach-std` `^10.0.0` (v10.0.1), with `mach-crypto` v0.30.0, `mach-tls` v0.18.0, `mach-quic` v0.27.0, `mach-acme` v0.15.0, `mach-pki` v0.5.0, `mach-encoding` v0.1.0, `mach-json` v0.1.0, and `mach-toml` v0.1.0.

## [0.3.0] - 2026-09-28

### Dependencies

- **Breaking.** hedge `^0.17` (v0.17.0), laurel `^0.23` (v0.23.0), mach-http `^0.25` (v0.25.1) and mach-std `^9.4` (v9.4.1), committed as gitlinks with crypto v0.26.0, tls v0.16.0, quic v0.25.1 and acme v0.14.0. The example follows. Resolution is flat, so an application on graft moves to these with it. hedge 0.17 declares ACME certificates only as `[acme.certificate.<id>]` tables and refuses a route path without its leading `/`. laurel 0.23's decoders answer `invalid parameter`. std 9.4.1 maps a guard page below every linux thread stack.
- **Breaking.** Requires mach 6.5 (`mach = "^6.5"`), since mach-http 0.25.1 does, and CI seeds mach v6.5.0.

## [0.2.0] - 2026-09-28

graft bridges every laurel provider over hedge's host contract 1.7: tasks, secrets, configuration and telemetry (#4).

### Added

- The task bridge, `graft.bridge.task` (#4, #13). A hosted application's laurel tasks run on the task thread hedge's supervisor owns (`hedge.task`), one hedge task per laurel task. `host.Process` makes a hedge task facility, or adapts the program's when `Options.process.tasks` is set, and hands it to hedge through `composition.Options.tasks`. The lifecycle bridge drains the application's tasks beside `app.drain` toward the supervisor's deadline and stops them after the application. From the first drain the provider refuses registrations, triggers and runs that would begin, waits for admitted runs and cuts one off at the deadline, where it counts as abandoned.
- The secret bridge, `graft.bridge.secret` (#4, #14). `laurel.secret.Source` over `hedge.secret.source` and `secret.borrow`, so a secret stays secret-typed from hedge's store to the application's use and never passes through graft.
- The configuration bridge, `graft.bridge.settings` (#4, #14). `laurel.config.Provider` over `hedge.settings`, read through a view the lifecycle's start step takes and hedge's optional `reload` step retakes once a reload publishes. `READ_SECRET` and `READ_MISMATCH` read as `READ_INVALID`, and reads before the start step are invalid.
- The telemetry bridge, `graft.bridge.telemetry` (#4, #14). `laurel.observability.Telemetry` over `hedge.observe`: a counter adds to and a gauge sets `app_<name>` with its labels sorted, and an event is a log record. The request bridge writes each request's span as a record under hedge's active telemetry, so it carries hedge's trace id with hedge's span as its parent.
- `graft.bridge.providers` holds the four bridges. Its `entry` is `Setup.providers`, the one entry an application lists in its `provider.Set`, and it answers laurel's four provider keys. `mount` binds them to the application it registers, and `Process.finish` closes them (#14).

### Dependencies

- hedge `^0.16` (v0.16.0), laurel `^0.22` (v0.22.0), mach-http `^0.25` (v0.25.0) and mach-std `^9.3` (v9.3.0), committed as gitlinks with crypto v0.25.0, tls v0.15.0, quic v0.24.0 and acme v0.13.0 (#15). The example selects the same releases by caret range, where it pinned 0.1.0's exactly. hedge 0.16 refuses a key file group or other can read.

### Known gaps

- Health checks are not bridged: laurel has no health surface beyond its lifecycle readiness, which already reaches hedge's readiness check for the application (#14).
- laurel's WebSocket upgrade is accepted under graft, but graft hands hedge no tunnel owner, so nothing commits the 101 and an upgrade does not complete.

## [0.1.0] - 2026-09-27

The first release. graft hosts laurel applications in-process in hedge, as the reference binding on hedge's public host contract. It replaces the laurel adapter hedge shipped until 0.14.0.

### Added

- `graft.host` (#1). `host.run(path, name, application)` is the whole program around one application: it loads and seals hedge's configuration, assembles the application against the limits hedge commits responses under, mounts it under `name`, composes the process, supervises it with reloads until SIGINT or SIGTERM drains it, releases it, and answers the exit status (`EXIT_OK`, `EXIT_RUNTIME` 70, `EXIT_DRAIN_INCOMPLETE` 75, `EXIT_CONFIG` 78). `host.run_with` takes `host.Options` for the resolver, the capabilities, hedge's own process options and the log label. `host.Process` is the same sequence in steps (`start`, `serve`, `request_stop`, `request_reload`, `finish`), and `host.mount(registry, name, application, memory_bytes)` registers an assembled application into a registry a program already composes with. An application is a `host.Application` of an `assemble` and a `release` callback, a context and its request memory.
- The request bridge, `graft.bridge.request` (#1). Each request routed to the application is dispatched by laurel's router and run through its middleware, with hedge's trace id as laurel's request id. A handler waiting on body parks the call on `WAIT_BODY` under laurel's narrowed deadline and is resumed, never restarted, and a handler past its deadline is timed out through the exchange's scope. The finalizer hands the request back to laurel however the exchange settled, running any middleware exit owed.
- The lifecycle bridge, `graft.bridge.lifecycle` (#1). hedge's `service.Lifecycle` steps over laurel's `app.start`, `app.poll_ready`, `app.drain(deadline)` and `app.stop`.
- `example/`, laurel's hedge-hosted demo moved here, with its `hedge.toml` (#1). Its `main` is two callbacks and one `host.run` call.
- graft imports only the items hedge's `doc/HOSTING.md` names as the host contract, version 1.1. Configuration, secrets, telemetry and bound endpoints for hosted code wait on hedge#420, hedge#421, hedge#422 and hedge#423, and background tasks on graft#4.

### Dependencies

- hedge `^0.14` (v0.14.0), laurel `^0.21` (v0.21.0), mach-http `^0.24` (v0.24.0) and mach-std `^9.2` (v9.2.0), committed as gitlinks with crypto v0.24.1, tls v0.14.0, quic v0.23.0 and acme v0.12.0 (#5). The example pins the same releases exactly. hedge 0.14 routes a hosted application under `kind = "application"`, which the example uses.

### Known gaps

- laurel 0.21's WebSocket upgrade is accepted under graft, but nothing commits the 101, so an upgrade does not complete (hedge#427).
