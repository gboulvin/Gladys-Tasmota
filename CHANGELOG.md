# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.3.0] - 2026-12-05

### Added

- Dew point of the climate sensors (AM2301, BME280, SHT3X…), as a generic
  sensor in °C or °F: Gladys has no dew point type, and publishing it as a
  temperature would count it in the temperature of the room. Click Update in
  the Discovery tab to add it to an existing device.

### Fixed

- An RFID reader's "Last badge" feature can be added: Gladys refused the
  device with "HTTP 422 — t_device_feature.min cannot be null" (a text feature
  now has a 0 / 0 range). If the device was refused, click Update (or Add)
  again in the Discovery tab.

## [1.2.0] - 2026-11-02

### Added

- "Customize a feature" action, like the edit page of the native Tasmota
  integration: rename any feature, make a relay a switch or a light (or back to
  what Tasmota reports). The feature stays the same, so its history, scenes and
  dashboards are kept; a type change is applied with the Update button of the
  Discovery tab. Customizations are kept in /data.
- A device set with `SetOption30 1` in Tasmota publishes its relays as lights.
- A relay made a light can be identified (it blinks), from the action, the
  scene action and the device widget.
- RFID / NFC badge readers (RC522, PN532, RDM6300, Wiegand): a "RFID badge
  read" scene trigger (filter on the reader and the badge UID; `uid`, `data`
  and `reader` in the scene) and a "Last badge" text feature.

## [1.1.0] - 2026-10-26

### Changed

- Requires Gladys 5.3.0 or later: the manifest declares search keywords for
  the new catalog of Gladys 5.3.
- Integration SDK 0.16.

## [1.0.3] - 2026-10-22

### Added

- Documentation, in the four languages: how to migrate the devices of the
  Tasmota integration built into Gladys to this one, keeping their history,
  scenes and dashboards (needs a Gladys version with the Migrate button on the
  native Tasmota devices, GladysAssistant/Gladys#3256).

### Security

- The image is rebuilt on the latest `node:24-alpine` (Node.js and Alpine
  security patches); development tools and CI actions up to date.

## [1.0.2] - 2026-10-16

### Changed

- The configuration explains the connection choice better: a "Connection
  mode" with three numbered options (my existing MQTT broker, a dedicated
  broker deployed by the integration, HTTP only), then one block per option
  saying "fill in only if you chose this option". The Gladys form cannot hide
  the fields of the other options, so each block states which option uses it.
- The connection status of the Configuration screen names the active option
  and what is missing (broker URL to enter, broker unreachable, dedicated
  broker starting or failed to start).
- The action giving the console command of the dedicated broker is now
  "Option 2 — Get the command for the devices".

## [1.0.1] - 2026-10-16

## [1.0.0] - 2026-10-16

### Added

- First release of the Tasmota external integration for Gladys Assistant 5.1 or
  later, built on the official JavaScript template and the integration SDK 0.15.
- MQTT support: your own broker, or an embedded Mosquitto broker started by the
  integration (sub-container), with both `%prefix%/%topic%/` and
  `%topic%/%prefix%/` FullTopic layouts.
- HTTP support: a list of addresses and ranges in the configuration, an
  "Add an HTTP device" action, an IP range scan (1024 addresses at most), web
  password support, polling at a configurable interval.
- Automatic discovery from the LWT, `Status 0` and the Tasmota native discovery
  (`tasmota/discovery/<MAC>/config`); devices identified by their MAC address,
  so a new name, topic, IP or protocol keeps the same Gladys device.
- Relays, lights (on/off, brightness, RGB color, color temperature, effects and
  their speed), fans (`FanSpeed`) and shutters (state and position).
- Energy metering (power, apparent and reactive power, voltage, current, energy
  today / yesterday / total index), multi-channel meters included.
- Sensors: temperature, humidity, pressure, illuminance, CO2, VOC, PM2.5, PM10,
  distance, UV index, soil moisture, analog inputs, counters, switch inputs,
  chip temperature, Wi-Fi signal and uptime. A sensor plugged in later is added
  to its device.
- Scene triggers: button pressed, switch input changed, RF code received, IR
  code received, device online / offline.
- Scene actions: send a Tasmota command (with its answer as output), turn a
  relay on for a while, make a light blink, restart a device.
- Dashboard widgets: devices overview, device card, energy card.
- Configuration actions: test the connection, embedded broker settings, add an
  HTTP device, scan an IP range, identify a light, send a command, restart a
  device, move a device to MQTT.
- "Local" transport badge on every device, degraded when the broker is down and
  the commands fall back to HTTP, unreachable when the device is offline.
- English, French, German and Spanish texts and documentation.
- `SECURITY.md`, `CLAUDE.md`, CI on Node 22 and 24, multi-arch Docker image
  (amd64, arm64), Release workflow and GitHub Releases.

[Unreleased]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/gboulvin/Gladys-Tasmota/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/gboulvin/Gladys-Tasmota/releases/tag/v1.0.0
