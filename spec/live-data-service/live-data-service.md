# eBike Live Data Service

*Bluetooth® Service Specification*

---

**Copyright © 2026 Robert Bosch GmbH.**  
Use of the Interface is governed by the [Terms of Use](../../TERMS_OF_USE.md).

---

- **Version:** 1.0.0
- **Date:** 23 Apr 2026

---

## 1 Introduction

This service allows a client to collect live data and states of an eBike (server).

### 1.1 Service Dependency

This service does not depend upon any other services.

### 1.2 Bluetooth Specification Release Compatibility

This specification is compatible with any of the following:

- Bluetooth Core Specification 4.2 or later [[1](#001)].

### 1.3 GATT Sub-procedure Requirements

Requirements in this section represent a minimum set of requirements for a server. Other procedures may be used if they are supported by both the client and the server.
Table 1.3-1 summarizes additional GATT sub-procedures required beyond those required by all GATT servers.

| GATT Sub-Procedure               | Requirements |
| -------------------------------- | ------------ |
| Notifications                    | M: mandatory |
| Read Characteristic Descriptors  | M: mandatory |
| Write Characteristic Descriptors | M: mandatory |
*Table 1.3-1: Additional GATT sub-procedure requirements*

### 1.4 Transport Dependencies

This service shall operate over an LE transport.

### 1.5 Application Error Codes

This service does not define any attribute protocol application error codes.

### 1.6 Byte Transmission Order

All characteristics in this service are encoded using protobuf [[3](#003)] (see Section 3.1), which defines its own byte transmission order as part of its wire format. The standard Bluetooth little-endian byte order therefore does not apply to the characteristic values in this service.

---

## 2 Service Declaration

This service shall be instantiated as a primary service.  
This service and all its characteristics share the same base UUID `0000xxxx-eaa2-11e9-81b4-2a2ae2dbcce4`, abbreviated as `ebike_uuid(xxxx)` throughout this document.  
This service shall be identified by `ebike_uuid(eb20)`.

---

## 3 Service Characteristics

The following characteristics shall be exposed.  
Unless otherwise specified, only one instance of each characteristic is permitted within this service.  
Where a characteristic can be notified or indicated, a client characteristic configuration descriptor shall
be included in that characteristic as required by the Core Specification [[1](#001)].

| Characteristic Name | Requirement | Properties (mandatory) | Properties (optional) | UUID               | Security Permissions |
| ------------------- | ----------- | ---------------------- | --------------------- | ------------------ | -------------------- |
| Live Data           | O: Optional | Read, Notify           | -                     | `ebike_uuid(eb21)` | Encryption           |
*Table 3-1: Service Characteristics*

**Note:** Individual characteristics are marked as optional to allow future extensions of this service with additional characteristics. A client is not required to support all characteristics and may subscribe only to those it is interested in.

### 3.1 Service Characteristics Content Format

The service characteristics shall be encoded using Protocol Buffers (protobuf) [[3](#003)] as defined in the following files:

- [ebike_live_data.proto](ebike_live_data.proto) — message definitions
- [ebike_live_data.options](ebike_live_data.options) — nanopb [[4](#004)] generator options (optional, for nanopb-based implementations)

The protobuf schema shall use proto3 syntax with a minimum language revision of 3.15 to support the `optional` keyword for explicit field presence tracking.

Implementations may use any protobuf library that is compatible with the proto3 wire format (e.g., nanopb, protobuf-c, Google protobuf). The choice of protobuf library is implementation specific and shall not affect interoperability, as all compliant libraries produce and consume the same wire format.

### 3.2 Live Data

The Live Data characteristic value shall be encoded as a `com.bosch.ebike.LiveData` protobuf message (referred to as `LiveData` throughout this document) as defined in [ebike_live_data.proto](ebike_live_data.proto).

When a client reads the Live Data characteristic, the server shall return the latest values of all available `LiveData` fields.

When notifications are enabled, the server shall send a notification whenever one or more `LiveData` fields change. The notification shall contain at least the fields that have changed since the last notification. A notification may also include additional unchanged fields (see Section 4.3).

**Note:** The server should send no more than one notification per connection event (see Section 4.5). Delivery of a notification may be delayed by one or more connection events due to RF interference, link layer scheduling, or concurrent connections on the eBike. The client shall not assume that notifications are delivered within a specific time frame.

**Note:** The service does not provide notifications on the availability of all individual data sources. For example, when a battery is disconnected from the system, the server does not notify the client that the `battery_soc` field is no longer available. The last transmitted value remains unchanged with no indication that it may be stale. The client shall not assume that a previously received field value is still valid as the underlying data source might have become unavailable. A future version of this service may introduce dedicated fields to indicate data source availability (e.g., similar to `charger_connected`). Note that the existing proto3 field presence accessors (e.g., `has_*` in C implementations) cannot be used for this purpose, as field absence in a notification already indicates that the field value has not changed (see Section 4.3).

---

## 4 Forward Compatibility

This section defines requirements to ensure that clients remain compatible with future versions of this service. The `LiveData` protobuf message may be extended with additional fields in future service versions. Clients shall be designed to gracefully handle such extensions without loss of functionality.

### 4.1 Protobuf Forward Compatibility

Proto3 provides built-in forward compatibility mechanisms that this service relies on:

- **Unknown fields:** When a protobuf decoder encounters a field tag it does not recognize (i.e., a field added in a newer version of the `.proto` file), it shall skip the field without error. Proto3 decoders preserve this behavior by default. The client shall not treat unknown fields as a decoding error.
- **Optional field presence:** This service requires proto3 release 3.15 or above (see Section 3.1) to support the `optional` keyword, which provides explicit field presence tracking via field presence accessors (e.g., `has_*` in C implementations). The client shall use field presence information to distinguish between a field that is absent (not included in the notification) and a field that is present with its default value.
- **Field ordering:** The client shall not assume a specific encoding order of fields within a protobuf message, as the protobuf wire format does not guarantee field ordering.

#### 4.1.1 Implementation-Specific Considerations

The protobuf library used may impose constraints on forward compatibility. Implementors shall verify that their chosen library meets the requirements of this section.

**Nanopb [[4](#004)]:** Nanopb may use statically allocated structures with compile-time size limits. The `.options` file defines maximum sizes for variable-length fields (e.g., `max_size`, `max_count`) and integers (e.g. `uint8_t`). By default, nanopb discards unknown fields during decoding. This is acceptable for this service, as the client is only required to process fields it recognizes. Implementors shall ensure that the nanopb `.options` file is kept in sync with the `.proto` file for each supported service version.

**Other libraries:** Libraries that use dynamic memory allocation (e.g., Google protobuf, protobuf-c with allocators) typically handle unknown fields and message extensions without additional configuration. Implementors shall ensure that their library is configured to skip — rather than reject — unknown fields during decoding.

### 4.2 Enum Handling

Future service versions may extend existing enums with new values. The client shall handle unrecognized enum values gracefully:

- The client shall not treat an unrecognized enum value as a decoding error.
- The client should treat an unrecognized enum value as an unsupported or unknown state and fall back to a safe default behavior.
- In proto3, unrecognized enum values are preserved as their integer representation during decoding. Most protobuf libraries (including nanopb) store them as-is in the corresponding integer field.

**Important:** Enum fields shall not be removed or renumbered in future versions of the `.proto` file. New values shall only be appended.

### 4.3 Unknown and Unchanged Fields

The client shall ignore any `LiveData` fields that it does not recognize. This allows the server to introduce new fields without breaking existing client implementations.

The client shall not rely on the presence of unchanged fields in a notification. A field is considered unchanged if its value has not been modified since the last notification. The server may include such fields in a notification for convenience, but their presence is not guaranteed across notifications or across service versions.

### 4.4 Buffer Sizing

The client and server shall size their protobuf encode and decode buffers based on the maximum ATT notification payload, not on the theoretical maximum encoded size of the `LiveData` message as defined in the current service version. The theoretical maximum encoded size may be smaller than the available ATT payload in the current version, but future versions may add fields that utilize the full payload capacity.

The maximum ATT notification payload is ATT_MTU − 3 bytes (accounting for the 1-byte ATT opcode and 2-byte attribute handle in the ATT_HANDLE_VALUE_NTF PDU). With the required ATT_MTU of 247 bytes, this results in a maximum payload of **244 bytes**.

Encode and decode buffers shall be allocated for at least 244 bytes. This ensures that the implementation can handle future extensions of `LiveData` that use the full available payload without requiring buffer reallocation or recompilation.

### 4.5 Multiple Notifications per Connection Event

Future versions of this service may require the server to send multiple notifications per connection event (e.g., if the Live Data characteristic is extended with additional fields that exceed the ATT_MTU, or if partial updates are sent at a higher frequency).

To ensure forward compatibility, the client shall be able to receive and process multiple notifications of the Live Data characteristic within a single connection event.

---

[<a name="001">1</a>]: Bluetooth Core Specification v4.2 or later  
[<a name="002">2</a>]: AD Type, Characteristic, and Descriptor descriptions, accessible from the Assigned Numbers webpage (<https://www.bluetooth.com/specifications/assigned-numbers>) on the Bluetooth SIG website  
[<a name="003">3</a>]: Google Protocol Buffers (<https://protobuf.dev>)  
[<a name="004">4</a>]: Nanopb — Protocol Buffers with small code size (<https://github.com/nanopb/nanopb>)  
