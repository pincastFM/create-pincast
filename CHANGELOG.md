# Changelog

Each release of `create-pincast`, newest first. The README's Versions section explains what a patch, a minor and a major mean for this package. There are no dates here because npm keeps them.

## 0.5.0

### Changed

- Installs `@pincast/cli` 0.5.0, pinned to that exact version, and that package pins `@pincast/api` 0.4.0 the same way.
- The `AGENTS.md` in a new app names `claims_busy`, the 503 a claim answers when something else held the same rows for 5 seconds. It tells a coding agent to wait the seconds in `Retry-After`, then send the same claim once.
- The starter app is copied from commit `a5c511e` of the example app, still on `@pincast/placecard-kit` 1.6.1. Only its `AGENTS.md` changed.

## 0.4.0

### Added

- The starter app collects a card. A form takes the code on a lantern's plaque, and the app's server checks it, then records the card for that browser's own guest. A check-in sent again after a lost or cut-off answer counts once.
- `npm run goldens` in a new app writes the starter's goldens again, and a failing golden names that command.

### Changed

- Installs `@pincast/cli` 0.4.0, pinned to that exact version, and that package pins `@pincast/api` 0.3.0 the same way.
- The starter's README no longer says to clone the app, and its `AGENTS.md` counts the API's eleven calls.
- The starter app is copied from commit `e4e3d64` of the example app, still on `@pincast/placecard-kit` 1.6.1.

## 0.3.1

### Changed

- Installs `@pincast/cli` 0.3.1, pinned to that exact version. That package still pins `@pincast/api` 0.2.0.
- The `AGENTS.md` in every new app names the five webhook events, says browser keys only read public sets, and tells a coding agent never to open `.env`.
- The starter app is copied from commit `9dcc205` of the example app, still on `@pincast/placecard-kit` 1.6.1.

## 0.3.0

### Added

- Every new app gets two more files: `AGENTS.md`, which tells a coding agent how the Placecard API works and what to send, and `CLAUDE.md`, whose one line has Claude Code read `AGENTS.md`.
- The starter's test mock answers each refused call with the code, field and fix the API reference gives for it.

### Changed

- Installs `@pincast/cli` 0.3.0, pinned to that exact version, and that package pins `@pincast/api` 0.2.0 the same way.
- The starter app is copied from commit `e41466f` of the example app, still on `@pincast/placecard-kit` 1.6.1.

## 0.2.0

The command now runs from `@pincast/cli`, the package behind the `pincast` command, so `npm create pincast` and `pincast init` run the same code.

### Changed

- Installs `@pincast/cli` 0.1.0, pinned to that exact version, and that package pins `@pincast/api` 0.1.0 the same way. This package holds only the command's name.
- The starter app comes inside `@pincast/cli`, copied from commit `c6393d4` of the example app, which uses `@pincast/placecard-kit` 1.6.1. The 0.1.0 starter came from `192ebea`, on 1.6.0.
- Apart from that kit version in the starter's `package.json` and `package-lock.json`, what the command prints, the files it writes, the calls it makes and its exit codes are the same as in 0.1.0.

## 0.1.0

The first release.

### Added

- `npm create pincast [folder]`: copies the starter app, Lantern Walk, into a new or empty folder. It makes one test app with no account, writes the app's key to `.env` (mode 600) and sets the app's id.
- A first run: the command sends the starter's set and one collect for the test person `test_demo`. If either doesn't go through, the app is kept and the command prints what's left to send.
- It never prints the key and never makes a second test app on its own. When Pincast refuses, it takes back what it wrote.
