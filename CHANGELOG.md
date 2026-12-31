# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- README: Installation with the Marketplace, which replaces HACS from Home Assistant 2026.11.

## [1.3.4] - 2026-11-27

### Fixed

- Brand images meet Home Assistant's sizes: `brand/icon.png` is 256×256 (was 128×128), `brand/logo.png` 256×256 (was 512×512), with the 512×512 originals as `icon@2x.png` and `logo@2x.png`.

## [1.3.3] - 2026-10-19

### Fixed

- Adding the integration with the Device Access Code set no longer hangs Home Assistant on busy networks. The NAT page lists every NAT session, and the NAT sensors' selectors took about a minute per update with ~1,600 sessions, on the event loop; the page is now reduced to its summary table after parsing. Thanks to @johnbr (#9).
- Unloading the integration releases its HTTP session properly instead of triggering Home Assistant's "closes the Home Assistant aiohttp session" warning (#9).

### Changed

- Entity state is now computed in the executor, once per update, instead of in the state properties on the event loop. A slow page can delay its own sensors but can no longer freeze Home Assistant.

 - 2026-10-19

### Fixed

- REST and Scrape are now declared as dependencies, so Home Assistant sets them up and installs beautifulsoup4 before this integration loads. Previously they were only ordering hints, and the integration failed to load where Scrape wasn't already set up.

### Changed

- The HACS validation no longer ignores the brands check; the in-tree `brand/` icons satisfy it.

## [1.3.1] - 2026-10-06

### Changed

- Byte counters (Receive/Transmit Bytes) now suggest GiB as display unit instead of showing raw bytes. Applies to newly created entities; existing entities can be switched under the entity's settings.

## [1.3.0] - 2026-10-01

### Added

- Binary sensors WAN, LAN (any port connected), LAN 1-4, and Wi-Fi (any radio on).
- Binary sensors Wi-Fi 2.4 GHz / 5 GHz without an access code; with one, these are the switches of the same name.
- With the access code: a Wi-Fi Mode select (Off, 2.4 GHz, 5 GHz, All).

### Changed

- Connectivity now means WAN up and (any LAN port connected or any Wi-Fi radio on); WAN alone is the new WAN sensor.
- Firewall Advanced uses `mdi:wall-fire` (on) and `mdi:wall` (off).

### Removed

- The Connection Status sensor; the WAN binary sensor shows the same.
- The LAN 1-4 Connection Status and Wi-Fi 2.4/5 GHz Status sensors, replaced by binary sensors (see Added).

### Fixed

- Disabled entities had no icon in the entity lists; icons now also come from `icons.json`.

## [1.2.0] - 2026-09-30

### Added

- Per-port LAN traffic counters: transmit/receive packets, bytes, dropped and errors (ports 2-4 disabled by default).
- Fiber status, fiber link state, and a "Fiber Alarm" problem sensor that is on when any of the fiber module's alarm/warning counters is non-zero.
- MTU and IPv6 MTU (disabled by default).
- With the access code: Wi-Fi 2.4 GHz, Wi-Fi 5 GHz and Guest Wi-Fi switches, and their SSIDs.
- With the access code: the number of MAC filter entries, packet filter rules, hosted applications and custom services, with the entries as attributes.
- With the access code: IPv6, DHCPv6 and DHCPv6 prefix delegation settings (binary sensors), router advertisement MTU (disabled by default), and the passthrough settings: allocation mode, passthrough mode, fixed MAC address and DHCP lease.

### Changed

- "IP Passthrough" and "IP Passthrough Address" are now called "Bridge Mode" and "Bridge Mode Address", matching the Xfinity Gateway integration. Entity IDs follow.
- The On/Off binary sensors (DHCP server, bridge mode, packet filter, NAT default server, Firewall Advanced) get their own state-dependent icons instead of the default check mark.
- LAN port status switches between `mdi:ethernet`/`mdi:ethernet-off`, Wi-Fi status between `mdi:wifi`/`mdi:wifi-off`, and LAN netmask uses `mdi:slash-forward-box`, matching the Xfinity Gateway integration.

### Fixed

- PON Link Status had no icon (invalid icon name); it now uses `mdi:wan`.

## [1.1.0] - 2026-09-30

### Added

- Optional Device Access Code in setup and reconfigure, unlocking the NAT table, speed test and restart.
- Sensors from the LAN status page: LAN IP address, LAN netmask, DHCP leases available/allocated, IP passthrough address, LAN IPv6 address and subnet, delegated IPv6 prefix, Wi-Fi 2.4/5 GHz status, per-port LAN connection status and speed, and the number of active/inactive clients.
- Sensors from the broadband status page: broadband source, external link speed, external IPv6 default gateway, primary/secondary IPv6 DNS, and PON link status.
- Binary sensors for DHCP server, packet filter, IP passthrough, NAT default server and "Firewall Advanced".
- An "IP Address" sensor: the address Home Assistant reaches the gateway on (the configured host, resolved).
- With the access code: NAT sessions available/in use, the latest speed test's download/upload throughput and time, a "Run Speed Test" button, and a "Restart" button (disabled by default).

### Changed

- "Model Number" is now called "Model", matching the Xfinity Gateway integration.
- Entity IDs now follow the entity name, like the Xfinity Gateway integration's. Old automatic IDs are renamed at startup (in practice only `sensor.att_gateway_model_number` → `sensor.att_gateway_model`).

## [1.0.0] - 2026-08-19

### Added

- Initial release: a Home Assistant custom integration (`att_gateway`)
  using the core Home Assistant integration `scrape` to create native
  config-flow-based entities.
- Depends on Home Assistant Core's built-in `scrape`/`rest` integrations.
- Sensors for connection status, current time, system uptime, last reboot,
  external IP/IPv6 address, default gateway, primary/secondary DNS, and
  receive/transmit packet/byte/unicast counters; a connectivity binary
  sensor; and device info (manufacturer, model, hardware/software version,
  serial number, first use date).
