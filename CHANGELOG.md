# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Cover: the Orange logo removed (the Orange brand rules could not be read); the trademark notice stays

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of Orange (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for France only (`countries: ["FR"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

### Fixed

- Docs: the outputs of the scene actions come from the variable list
  (`{{<step>.<action>.<key>}}`), not `{{<key>}}`.

## [0.1.1] - 2026-10-13

### Added

- The Livebox device: internet connected, link type, public IP, uptime,
  Wi-Fi and guest Wi-Fi switches, devices online (total and Wi-Fi), missed
  calls and last call, and the xDSL line rates on a DSL box.
- One presence sensor per Wi-Fi device known by the box (wired devices on
  request), named after the box's device name.
- Scene triggers "device connected", "device disconnected", "missed call"
  and "internet up or down".
- Scene actions "devices online", "Wi-Fi on / off" (main or guest) and
  "reboot".
- Dashboard widgets "Livebox" (state, link, uptime, counters, Wi-Fi buttons)
  and "Livebox devices" (the devices online).
- "Test the connection" and "Reboot the Livebox" buttons.

[Unreleased]: https://github.com/LM1LC3N7/gladys-livebox/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-livebox/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-livebox/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-livebox/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-livebox/releases/tag/v0.1.1
