# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [2.0.2] - 2026-12-23

### Added

- Admin alerts when the bot uses too much memory and when the previous run did not stop cleanly.

### Changed

- `/list` with more than 5 stations is split into several messages.
- A broadcast is a copy of the admin's message, so formatting, links and an attachment are kept.
- Updated dependencies: `serde` 1.0.230 (1.0.229 was yanked), `jiff` 1.1.1, `tokio` 1.54.2, `rustls` 0.23.49, `tracing` 0.1.45.

### Fixed

- Memory use no longer grows over days: the static build uses the `mimalloc` allocator.
- A long `/list` was cut off.
- The first start after a database migration could fail to read stations.
- The "already taken" message lost its button to open the station.
- A merchant could miss "session started" when another user's request refreshed the station.

## [2.0.1] - 2026-12-08

### Security

- Updated `serde_json` to 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650).

### Changed

- Updated dependencies: `rustls` 0.23.48, `jiff` 1.1.0; replaced yanked `sha2` 0.11.2 and `pin-project-lite` 0.2.18.

## [2.0.0] - 2026-11-26

The bot was rewritten from Python to Rust. Versions 1.x are the old Python bot, its code is kept in the [`python`](https://github.com/Mahiron-hq/drova-bot/tree/python) branch.

### Added

- Current game of busy stations in `/status` and `/list`; game of the last session in notifications, station cards and `/history`; session length in "free" notifications.
- Station card in `/list` with history, comment, share link, removal and a link to drova.io.
- Hardware of the station in the card: processor, video cards, memory; BIOS for merchants.
- Station description from drova.io in the card, shortened to 500 characters with a link to the full page.
- Deleted stations: if Drova answers "not found" for an hour, subscribers are asked whether to remove the station. A deleted station is checked once an hour, subscribers are told when it comes back, and the subscription is removed after 30 days.
- Merchant alerts per station: "session started" with the game and "station went offline".
- Merchant and admin statistics for 7 days: load, sessions, idle time, peak hours, top games.
- Quiet hours in the user's time zone: messages arrive without sound.
- Time zone setting; all times are shown in the user's zone.
- `/settings` menu, `/about`, `/privacy`, `/forget`, admin `/broadcast`.
- One-click subscribe links `t.me/<bot>?start=<station uuid>`.
- Export and import keep comments.
- Higher subscription limit for merchants (20 by default, configurable).
- Admin alert when the Drova API is down as a whole and when Drova returns an unknown station state.
- systemd watchdog, readiness and clean shutdown.
- Test mode `ALLOWED_CHAT_IDS`.
- `migrate-legacy` command that converts the database of the Python bot.
- Several station links in one message are added at once, like an import.
- Release archive includes `THIRD-PARTY.txt` with the licenses of the dependencies.

### Changed

- New database schema with Unix timestamps, one row per station and automatic versioned migrations. Old column names stay available through read-only views.
- All messages go through one persistent queue that respects Telegram limits; stale "free" notifications are dropped instead of being sent late.
- `/status` answers from the monitor cache and shows how fresh the data is.
- Polling interval is 30 seconds by default.
- Users who block the bot keep their data for 90 days and get it back when they return.
- Messages use HTML formatting with escaping of all dynamic text.
- Shorter command menu; old commands keep working.
- Retention: sent notifications 30 days, station history 90 days.
- Confirmation buttons of `/clear` and `/forget` work for 10 minutes.

### Fixed

- Users waiting for a hidden station were not notified when it became public.
- Muted users got a duplicate "free" message right after the silence ended.
- Admin alerts could pile up and hit Telegram flood limits.
