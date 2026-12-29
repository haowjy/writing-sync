# Changelog

## [Unreleased]

## [0.2.3] - 2026-12-29

### Changed
- `writing-sync` is no longer listed in every chat (`model-invocable: false`). Agents that name it, and writers who run it, still can.

## [0.2.2] - 2026-12-28

### Removed
- The skill's tests are no longer part of what gets installed. They stay in this repository.

## [0.2.1] - 2026-11-16

### Changed
- Maintainer material (live integration testing, unit tests, reinstall isolation) moved out of the skill's resources into `skills/writing-sync/tests/TESTING.md`, so no user run loads it.

## [0.2.0] - 2026-10-27

### Changed
- Agent and skill definitions use Mars schema 1; requires Mars >=0.20.0 (Meridian with Mars 0.20).

## [0.1.1] - 2026-09-17

### Changed
- Renamed the skill from `drive-sync` to `writing-sync`. CLI remains `drive-sync`.
- README lists current Drive capabilities and explicit non-goals.

## [0.1.0] - 2026-09-17

### Added
- `writing-sync` skill: selected local files to Google Drive/Docs reading copies,
  with workflow resources for install, auth, first sync, destination folders,
  everyday sync, and recovery.
