# Release Notes - smart system v19 - Live Data Interface

*Release notes for the smart system software with respect to the Live Data Interface*

---

**Copyright © 2026 Robert Bosch GmbH.**  
Use of the Interface is governed by the [Terms of Use](../TERMS_OF_USE.md).

---

- **smart system release:** `v19`
- **applicable live data interface release:** `v1.0.0`
  
---

## 1 Summary

eBike system release v19 is the first release to provide **experimental** support for the Live Data Interface (v1.0.0), introducing Bluetooth LE connectivity between eBikes and accessory devices. The eBike acts as a GAP Central and GATT Server, providing live data to connected accessories via the eBike Live Data Service.

**Experimental:** This is the first eBike software release implementing the Live Data Interface specifications. The implementation may be subject to changes, bug fixes, or behavioral adjustments in future software releases. See Section 6 for known issues and limitations.

Key capabilities:

- Real-time live data streaming from eBike to accessory via GATT notifications
- Protocol Buffers (proto3) encoding for compact, forward-compatible data serialization
- ATT_MTU and LE Data Length Extension support (see Section 6 for current limitations)
- LE Secure Connections (Security Mode 1, Level 2) with mandatory bonding
- Forward compatibility for future data field extensions without breaking existing accessories

---

## 2 Supported Accessory Appearance Categories

### 2.1 Appearance Value Structure

The Bluetooth Appearance is a 16-bit unsigned integer transmitted in little-endian byte order (as per the standard Bluetooth byte ordering defined in the Bluetooth Core Specification [[1](#001)], Vol. 3, Part C, Section 11). Its bit-field structure is defined in the Bluetooth Core Specification Supplement [[2](#002)], Part A, Section 1.12:

| Bits | Field       | Width  | Description                               |
| ---- | ----------- | ------ | ----------------------------------------- |
| 15–6 | Category    | 10 bit | Device category (e.g., 3 = Watch)         |
| 5–0  | Subcategory | 6 bit  | Subcategory within category (0 = Generic) |

The category and subcategory can be encoded and decoded as follows:

- `enc_appearance(category, subcategory)` = `(category << 6) | subcategory`
- `dec_category(appearance)` = `appearance >> 6`
- `dec_subcategory(appearance)` = `appearance & 0x3F`

**Example — Sports Watch (category 3, subcategory 1):**

- Encode: `enc_appearance(3, 1)` = `(3 << 6) | 1` = `0x00C0 | 0x01` = `0x00C1`
- Decode: `dec_category(0x00C1)` = `0x00C1 >> 6` = `3` (Watch), `dec_subcategory(0x00C1)` = `0x00C1 & 0x3F` = `1` (Sports Watch)

### 2.2 Supported Categories

The eBike UI matches on the **category** only (i.e., `dec_category(appearance)`). All subcategories within a supported category are represented with the same icon.

| Appearance Category | Category | Matched Range   | Notes                       |
| ------------------- | -------- | --------------- | --------------------------- |
| Watch               | 3        | 0x00C0 – 0x00FF | e.g., Sports Watch (0x00C1) |
| Display             | 5        | 0x0140 – 0x017F |                             |
| Cycling             | 18       | 0x0480 – 0x04BF |                             |

Accessories with an appearance not listed above will be shown with a generic icon in the eBike UI.

---

## 3 New Features

This being the initial release, all items below are new.

- **eBike Live Data Service:** Single-characteristic GATT service (UUID `0000eb20-eaa2-11e9-81b4-2a2ae2dbcce4`) providing live data via notifications and read
- **Protobuf Encoding:** Live Data characteristic encoded using Protocol Buffers proto3 (revision 3.15+), with `optional` field presence semantics
- **ATT_MTU Negotiation:** The eBike supports an ATT_MTU of 247 bytes and responds accordingly to ATT_MTU exchange requests from accessories. See Section 6 (LDI-003) for current limitations regarding disconnect behavior.
- **Data Length Extension:** See Section 6 (LDI-001, LDI-003) for current DLE limitations.
- **Bonding & Reconnection:** Mandatory bonding with reconnection procedures for bonded devices and link loss recovery
- **Service Solicitation:** Accessories advertise the eBike Live Data Service UUID for directed discovery
- **Optional Accessory Services:** Device Information Service and Battery Service optionally hosted by the accessory
- **Forward Compatibility:** Protobuf-based extensibility — unknown fields and enum values are gracefully handled

---

## 4 Changes

Not applicable — initial release.

---

## 5 Bug Fixes

Not applicable — initial release.

---

## 6 Known Issues and Limitations

| ID      | Issue                                        |
| ------- | -------------------------------------------- |
| LDI-001 | DLE not requested by eBike                   |
| LDI-002 | Unchanged fields in Live Data notifications  |
| LDI-003 | No disconnect on insufficient MTU or DLE     |

### LDI-001 — DLE not requested by eBike

The eBike does not initiate a Data Length Update procedure (LL_LENGTH_REQ) after connection establishment, despite the requirement in eBike Profile [[4](#004)] Section 4.7.2.

**Workaround:** The accessory (client) can initiate the Data Length Update procedure instead.

### LDI-002 — Unchanged fields in Live Data notifications

In this release, the server includes various unchanged fields alongside changed fields in each Live Data notification. The set of unchanged fields included is not guaranteed and may change in future releases.

**Workaround:** Clients shall ignore unchanged fields and shall not rely on their presence in notifications. See eBike Live Data Service [[5](#005)] Section 4.3.

### LDI-003 — No disconnect on insufficient MTU or DLE

The eBike does not validate the negotiated ATT_MTU (≥ 247) or the effective LE Data Length (≥ 251) after connection establishment. No automatic disconnection occurs when these values are below the required thresholds.

The eBike supports an ATT_MTU of 247 bytes. However, if the accessory does not initiate an ATT_MTU exchange or requests a smaller value, the negotiated MTU remains at the default (23 bytes). In that case, the BLE stack silently truncates notification payloads to 20 bytes, resulting in a corrupted protobuf byte stream on the accessory.

Similarly, if DLE remains at the default (27-byte LL payloads), larger ATT PDUs are fragmented across multiple Link Layer packets, increasing latency and RF overhead.

In both cases the connection remains active and the eBike continues sending (potentially corrupted) notifications. See: eBike Profile [[4](#004)] Sections 4.7.1 and 4.7.2.

**Workaround:** Future releases will enforce the specified ATT_MTU and DLE thresholds and disconnect the link (HCI reason 0x13) if the requirements are not met. Accessory implementors shall ensure their devices support ATT_MTU ≥ 247 and DLE ≥ 251 and shall test the disconnection behavior.

---

## 7 Compatibility

### 7.1 Bluetooth Core Specification Compatibility

- Bluetooth Core Specification 4.2 or later [[1](#001)]

### 7.2 Backwards Compatibility

Future releases are intended to maintain backwards compatibility. The use of Protocol Buffers (unknown field skipping, optional field presence, append-only enum values) is designed to support this goal, though breaking changes may occur in exceptional cases and will be communicated in the corresponding release notes.

---

## 8 Upgrade Instructions

Not applicable — initial release.

---

[<a name="001">1</a>]: Bluetooth Core Specification v4.2 or later (<https://www.bluetooth.com/specifications/specs/core-specification/>)  
[<a name="002">2</a>]: Bluetooth Core Specification Supplement (<https://www.bluetooth.com/specifications/specs/core-specification-supplement/>)  
[<a name="003">3</a>]: Bluetooth Assigned Numbers (<https://www.bluetooth.com/specifications/assigned-numbers/>)  
[<a name="004">4</a>]: [eBike Profile v1.0.0](../spec/ebike-profile/ebike-profile.md)  
[<a name="005">5</a>]: [eBike Live Data Service v1.0.0](../spec/live-data-service/live-data-service.md)  
