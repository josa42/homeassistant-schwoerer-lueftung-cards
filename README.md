# Schwörer Lüftung Cards

<!-- ha-marketplace:exclude-start -->
[![GitHub Release](https://img.shields.io/github/v/release/josa42/homeassistant-schwoerer-lueftung-cards?style=flat-square)](https://github.com/josa42/homeassistant-schwoerer-lueftung-cards/releases)
[![License](https://img.shields.io/github/license/josa42/homeassistant-schwoerer-lueftung-cards?style=flat-square)](LICENSE)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=flat-square)](https://hacs.xyz/)
<!-- ha-marketplace:exclude-end -->

Dashboard cards for the [Schwörer Lüftung integration](https://github.com/josa42/homeassistant-schwoerer-lueftung).

<br><br>

## WGT Luftweg

![The WGT Luftweg card](assets/wgt-air-flow-card.gif)

Every temperature sensor at its position in the air path. Supply and exhaust
cross in the heat exchanger, and the dots move at a speed set by the fans.

```yaml
type: custom:wgt-air-flow-card
device_id: a3f9c2e17b8d4056af21c9e4d7b60385
```

It fits any width, but shows every sensor only from 1160 px on, so give it a
section that spans the view:

```yaml
type: sections
max_columns: 2
sections:
  - type: grid
    column_span: 2
    cards:
      - type: custom:wgt-air-flow-card
        device_id: a3f9c2e17b8d4056af21c9e4d7b60385
```

<br><br>

## WGT Raum

![The WGT Raum card](assets/wgt-room-card.gif)

One room: measured against target, the auxiliary heater, and the supply air
reaching it. Each room is its own device, so one card shows one room.

```yaml
type: custom:wgt-room-card
device_id: 6b2e84d05c1af739e8b4260d95c1f7a2
```

<br><br>

## Configuration

Pick the device in the visual editor. Both cards work out their entities from
it, and name themselves.

The Luftweg card has two options more. `compact: true` (Kompakt in the
editor) shows the same diagram at about half the height, without the labels
under the sensors and the component titles. `reheater: false` (Nachheizregister
vorhanden, off) leaves out the NE for a unit without one; the card cannot tell
by itself.

Both cards fit any width on their own and keep their text at one size. A wider
card spreads the diagram out rather than enlarging it, and a narrower one
leaves out what no longer fits. The Luftweg card drops first the coil labels,
then T2 and the coil temperatures T7 and T8, then the coils, and on a phone
shows only T10, T5 and T4. On a phone the room card gives the whole width to
the room. [Reference](docs/reference.md#widths) lists the widths.

<br><br>

## Requirements

- Home Assistant **2026.9.0** or newer
- The [Schwörer Lüftung integration](https://github.com/josa42/homeassistant-schwoerer-lueftung), 2.1.0 or newer
- A WGT device, since WRT units do not expose these sensors

<br><br>

<!-- ha-marketplace:exclude-start -->
## Installation

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=josa42&repository=homeassistant-schwoerer-lueftung-cards&category=plugin)

[Manual installation](docs/manual_installation.md) covers adding the repository
by hand and installing without HACS.

<br><br>
<!-- ha-marketplace:exclude-end -->

## Documentation

- [Reference](docs/reference.md): which entity fills which position, and troubleshooting
- [Air path](docs/air-flow.md): where each sensor sits in the unit, with sources
- [Changelog](CHANGELOG.md)

<br><br>

<!-- ha-marketplace:exclude-start -->
## Development

`npm run sandbox` serves a test page at <http://127.0.0.1:8765/sandbox/>. It
loads either card straight from the working tree with mocked Home Assistant
data, so a reload shows every change. It has switches for the heat pump, the
bypass, the fan rate, each temperature, the card width and the room.

`npm run preview` renders the GIFs in `assets/`.

<br><br>
<!-- ha-marketplace:exclude-end -->

## License

[MIT](LICENSE)

<br><br>

## Disclaimer

This is an unofficial integration and is not affiliated with or endorsed by Schwörer Haus KG.
