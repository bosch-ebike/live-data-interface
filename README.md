# Bosch eBike Live Data Interface

Welcome to the specification of the Bosch eBike Live Data Interface. We are pleased to offer a direct and open channel for your applications to connect with the smart system, enabling a new range of possibilities for riders and developers alike.

This interface provides third-party applications with read-only access to a comprehensive set of live data points via a standard Bluetooth Low Energy (BLE) connection. Available data includes:

- Speed
- Battery State of Charge (SOC)
- Rider Power
- Cadence
- Odometer
- Time
- Light Status
- Ambient Brightness
- Light Reserve
- System Lock
- Bike Not Driving
- Charger Connected
- Diagnosis Connected

Our goal is to foster a broad and creative ecosystem of compatible products. As such, access does not require a formal partnership.

This repository contains all the necessary technical specifications for implementation, along with the governing terms and conditions for the use of this interface. We look forward to seeing the innovative solutions you will create.

## Contents

| Path | Content |
|---|---|
| [`spec/`](spec/) | Technical specification: eBike Profile, eBike Live Data Service incl. `.proto` and `.options` files |
| [`release-notes/`](release-notes/) | Release notes of the eBike software with respect to the Interface |
| [`TERMS_OF_USE.md`](TERMS_OF_USE.md) | Terms of Use for the Interface |
| [`CHANGELOG.md`](CHANGELOG.md) | History of changes of the Interface |

## Version

Current Interface version: **1.0.0**. Each Interface version is tagged in this repository (e.g. `v1.0.0`). The versions of the individual specification documents are listed in [`spec/`](spec/README.md).

## License

This repository contains content under multiple licenses:

| Path | License |
|---|---|
| `spec/**/*.proto`, `spec/**/*.options` | [Apache License, Version 2.0](LICENSES/Apache-2.0.txt) |
| `NOTICE`, `REUSE.toml` | [Apache License, Version 2.0](LICENSES/Apache-2.0.txt) |
| All other files (`*.md`) | [Terms of Use](TERMS_OF_USE.md) |

The Apache License does not grant any right to modify the Interface as implemented in Bosch eBike systems (see Terms of Use, section 4).

The license of each file is declared in its SPDX header or in [REUSE.toml](REUSE.toml), following the [REUSE specification](https://reuse.software). License texts are located in [LICENSES/](LICENSES/).

Use of the Interface as implemented in Bosch eBike systems is governed by the [Terms of Use](TERMS_OF_USE.md).
