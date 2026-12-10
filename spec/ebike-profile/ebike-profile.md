# eBike Profile

*Bluetooth® Profile Specification*

---

**Copyright © 2026 Robert Bosch GmbH.**  
Use of the Interface is governed by the [Terms of Use](../../TERMS_OF_USE.md).

---

- **Version:** 1.0.0
- **Date:** 23 Apr 2026

**Abstract:**  
This Bluetooth profile enables an accessory device to connect to an eBike and retrieve data from it.

---

## Document Terminology

As specified by the Bluetooth SIG and the IEEE Standards Style Manual, the usage of the words ***"shall"***, ***"must"***, ***"will"***, ***"should"***, ***"may"***, and ***"can"***, is defined as follows:

- The word ***"shall"*** is used to indicate mandatory requirements strictly to be followed in order to conform to the standard and from which no deviation is permitted (shall equals is required to).
- The use of the word ***"must"*** is deprecated and shall not be used when stating mandatory requirements; must is used only to describe unavoidable situations.
- The use of the word ***"will"*** is deprecated and shall not be used when stating mandatory requirements; will is only used in statements of fact.
- The word ***"should"*** is used to indicate that among several possibilities one is recommended as particularly suitable, without mentioning or excluding others; or that a certain course of action is preferred but not necessarily required; or that (in the negative form) a certain course of action is deprecated but not prohibited (should equals is recommended that).
- The word ***"may"*** is used to indicate a course of action permissible within the limits of the standard (may equals is permitted).
- The word ***"can"*** is used for statements of possibility and capability, whether material, physical, or causal (can equals is able to).

---

## 1 Introduction

The eBike profile is used to enable an accessory device to obtain data from an eBike.

### 1.1 Profile Dependencies

This profile requires the Generic Attribute Profile (GATT).

### 1.2 Bluetooth Specification Release Compatibility

This specification is compatible with any of the following:

- Bluetooth Core Specification 4.2 or later [[1](#001)].

---

## 2 Configuration

### 2.1 Roles

The profile defines two roles:

- eBike
- Accessory

In this context, the eBike is a device that provides live data and states to an accessory.  

#### 2.1.1 GATT Roles - eBike

- The eBike shall be a GATT server hosting the live data.
- The eBike shall be a GATT client collecting device and/or battery information from the accessory, if supported by the accessory.

#### 2.1.2 GATT Roles - Accessory

- The accessory shall be a GATT client collecting the live data from the eBike.
- The accessory may be a GATT server hosting device and/or battery information.

### 2.2 Profile - Service Relationships

The following table shows the relationships between services and the profile roles.

| eBike GATT Server Services | Requirements | <-> | Accessory GATT Server Services | Requirements |
| -------------------------- | ------------ | --- | ------------------------------ | ------------ |
| eBike Live Data Service    | M: Mandatory |     | -                              | -            |
| Device Information Service | O: Optional  |     | Device Information Service     | O: Optional  |
| -                          | -            |     | Battery Service                | O: Optional  |
*Table 2.2-1: Roles and Services*  

Unless otherwise noted a server may instantiate one and only one instance of the specified services.

### 2.3 Concurrency Limitations and Restrictions

This profile does not impose any concurrency limitations or restrictions for the accessory and the eBike.

In cases where there are multiple accessories or other Bluetooth components connected to the eBike, limitations or restrictions (e.g. connection, bandwidth, latency) might occur.

### 2.4 Topology Limitations and Restrictions

The accessory shall use the GAP peripheral role.  
The eBike shall use the GAP central role.

### 2.5 Transport Dependencies

This profile shall operate over an LE transport.

---

## 3 eBike Role Requirements

*Note: Services and characteristics that are declared mandatory by the Bluetooth Core Specification [[1](#001)], are not explicitly mentioned in this section.*

### 3.1 eBike GATT Server Services

The eBike shall instantiate one and only one eBike Live Data Service.  
The eBike may instantiate one and only one Device Information Service.

| GATT Server Services       | eBike        |
| -------------------------- | ------------ |
| eBike Live Data Service    | M: Mandatory |
| Device Information Service | O: Optional  |
*Table 3.1-1: eBike GATT Server Services*  

### 3.2 eBike GATT Client Services

The eBike may support the Device Information Service (as a client).
The eBike may support the Battery Service (as a client).

| GATT Client Services       | eBike       |
| -------------------------- | ----------- |
| Device Information Service | O: Optional |
| Battery Service            | O: Optional |
*Table 3.2-1: eBike GATT Client Services*  

---

## 4 Accessory Role Requirements

*Note: Services and characteristics that are declared mandatory by the Bluetooth Core Specification [[1](#001)], are not explicitly mentioned in this section.*

**Note:** This profile is designed for dedicated accessory hardware. Smartphone operating systems may impose platform-specific restrictions on BLE Peripheral capabilities (e.g., limited control over advertising data content, or inability to perform GATT Client operations on connections initiated by a remote Central). These restrictions may prevent a smartphone application from fully conforming to the Accessory role requirements defined in this section. Smartphone support is not in scope of this specification.

### 4.1 Accessory GATT Server Services

The accessory may instantiate one and only one Device Information Service.  
The accessory may instantiate one and only one Battery Service.

| GATT Server Services       | Accessory   |
| -------------------------- | ----------- |
| Device Information Service | O: Optional |
| Battery Service            | O: Optional |
*Table 4.1-1: Accessory GATT Server Services*  

### 4.2 Accessory GATT Client Services

The accessory shall support the eBike Live Data Service (as a client).  
The accessory may support the Device Information Service (as a client).

| GATT Client Services             | Accessory    |
| -------------------------------- | ------------ |
| eBike Live Data Service          | M: Mandatory |
| Device Information Service (DIS) | O: Optional  |
*Table 4.2-1: Accessory GATT Client Services*  

### 4.3 Incremental eBike Live Data Service Requirements

This section describes additional eBike Live Data requirements beyond those defined in the eBike Live Data Service.

#### 4.3.1 Service Solicitation UUIDs AD Type

While in a GAP Discoverable Mode for initial connection to an eBike, the accessory shall include the eBike Live Data Service UUID in the Service Solicitation UUIDs AD type field of the advertising data. For more information on Service Solicitation, see [[2](#002)], 1.10 Service Solicitation.

#### 4.3.2 Local Name AD Type

For enhanced user experience, an accessory shall include the local name in its advertising data or scan response data.

#### 4.3.3 Appearance AD Type

For an enhanced user experience, an accessory shall include the value of the appearance characteristic (defined in [[3](#003)], 2.6 Appearance Values) in its advertising data or scan response data.  

#### 4.3.4 AD Flags

The accessory shall set the AD flags as follows:

- The `discoverable mode` flags set, depending on the selected discoverable mode
- `BR/EDR Not Supported` flag set to one
- `Simultaneous LE and BR/EDR to Same Device Capable (Controller)` flag set to zero

### 4.4 GATT Sub-Procedure Requirements

Requirements in this section represent a minimum set of requirements for an accessory. Other GATT sub-procedures may be used if supported by both client and server.  
The table below summarizes additional GATT sub-procedure requirements beyond those required by all GATT Clients.

| GATT Sub-Procedure                        | Accessory (Client) Requirements |
| ----------------------------------------- | ------------------------------- |
| Discover All Primary Services             | C.1                             |
| Discover Primary Services by Service UUID | C.1                             |
| Discover All Characteristics of a Service | C.2                             |
| Discover Characteristics by UUID          | C.2                             |
| Discover All Characteristic Descriptors   | M                               |
| Read Characteristic Value                 | M                               |
| Notification                              | M                               |
| Read Characteristic Descriptors           | M                               |
| Write Characteristic Descriptors          | M                               |
*Table 4.4-1: Accessory GATT Sub-Procedure Requirements*  

M: Mandatory
C.1: Mandatory to support at least one of these sub-procedures.
C.2: Mandatory to support at least one of these sub-procedures.

### 4.5 Service Discovery

The accessory shall perform a primary service discovery using either the GATT Discover
All Primary Services sub-procedure or the GATT Discover Primary Services by Service
UUID sub-procedure.

**Important:** The accessory shall not use persisted value handles or client characteristic configuration descriptors. A service and characteristic discovery shall be performed every time a connection has been established.

#### 4.5.1 eBike Live Data Service Discovery

The accessory shall perform primary service discovery to discover the eBike Live Data Service.

#### 4.5.2 Device Information Service Discovery

The accessory may perform primary service discovery to discover the Device Information Service.

### 4.6 Characteristic Discovery

As required by GATT, the accessory shall be tolerant of additional optional characteristics in the service records of services used with this profile.

#### 4.6.1 eBike Live Data Service Characteristic Discovery

The accessory shall use either the GATT Discover All Characteristics of a Service sub-procedure or the GATT Discover Characteristics by UUID sub-procedure to discover the characteristics of the service.  
The accessory shall use the GATT Discover All Characteristic Descriptors sub-procedure to discover the characteristic descriptors described in the following sections.

##### 4.6.1.1 Live Data Characteristic

The accessory shall discover the Live Data characteristic.  
The accessory shall discover the Client Characteristic Configuration descriptor of the Live Data characteristic.

#### 4.6.2 Device Information Service Characteristic Discovery

The accessory may discover the characteristics of the Device Information Service.  
In order for the accessory to discover the characteristics of the Device Information Service, it shall use either the GATT Discover All Characteristics of a Service sub-procedure or the GATT Discover Characteristics by UUID sub-procedure.

### 4.7 Live Data

The accessory shall control the configuration of notifications (i.e., via the Client Characteristic Configuration descriptor) of the Live Data characteristic.  
The accessory shall be able to receive and process multiple notifications of the Live Data characteristic from the eBike, including multiple notifications within a single connection event.

#### 4.7.1 ATT_MTU Requirements

Both the eBike and the accessory shall support an ATT_MTU of at least 247 bytes.  
The accessory (as GATT Client of the eBike Live Data Service) shall initiate an ATT_MTU exchange (ATT_EXCHANGE_MTU_REQ) after connection establishment, requesting an ATT_MTU of at least 247 bytes.  
The eBike (as GATT Server of the eBike Live Data Service) shall respond to the ATT_EXCHANGE_MTU_REQ with a Server RX MTU of at least 247 bytes.  
The negotiated ATT_MTU shall be large enough to encode the values of all Live Data fields into a single ATT notification (i.e., a single ATT_HANDLE_VALUE_NTF PDU without fragmentation at the ATT layer). This requirement also ensures headroom for future extensions of the Live Data characteristic while maintaining backwards compatibility with existing accessory implementations.  
If the negotiated ATT_MTU is less than 247 bytes, the eBike shall disconnect the link using HCI disconnect reason 0x13 (Remote User Terminated Connection).

#### 4.7.2 Data Length Extension Requirements

Both the eBike and the accessory shall support the LE Data Length Extension (DLE) feature.  
Both the eBike and the accessory shall support a Link Layer Data PDU payload size of at least 251 bytes (MaxTxOctets and MaxRxOctets).  
The eBike shall initiate a Data Length Update procedure (LL_LENGTH_REQ) after connection establishment, requesting a PDU payload size consistent with the required ATT_MTU (e.g., 251 bytes for an ATT_MTU of 247 bytes, accounting for the 4-byte L2CAP header).  
If the effective Link Layer Data PDU payload size remains below 251 bytes after the Data Length Update procedure, the eBike shall disconnect the link using HCI disconnect reason 0x13 (Remote User Terminated Connection).

### 4.8 Device Information Service Characteristics

The accessory may read the value of Device Information Service characteristics.

---

## 5 Connection Establishment Procedures

This section describes the procedures for establishing and terminating connections that are used by an eBike and its accessories in typical scenarios.

### 5.1 Accessory Connection Establishment Procedures

This section describes connection procedures that an accessory should follow to initiate a connection with an eBike.

- Section 5.1.1 describes the connection procedure that is used when the accessory is not bonded with the eBike.
- Section 5.1.2 describes the connection procedure that is used when the accessory is bonded with the eBike.
- Section 5.1.3 describes the connection procedure that is used when the established connection is broken after a link loss and a reconnection is required.

### 5.1.1 Connection Procedure for Unbonded Devices

This procedure is used for connection establishment when the accessory is not bonded with an eBike and ready for connection (for example, when the accessory is initially powered on or a dedicated mode for establishing a connection with a (new) eBike is triggered).  
If a connection is not established within a certain period of time, which is defined by the manufacturer, the accessory either may continue sending background advertising, to reduce power consumption, for as long as it chooses, or it may stop advertising. The advertising interval and the time to perform advertising are implementation specific and should be configured with consideration for user expectations of connection establishment time using the GAP timers defined in [[1](#001)] Volume 3, Part C, Section 9.3.11.  
If a connection is not established within a time limit defined by the accessory, the accessory may exit the GAP Connectable Mode.  
Table 5.1-1 summarizes the recommended connection procedure if the accessory is not bonded to an eBike.  

| Recommended GAP Modes       | Recommended Filter Policy       |
| --------------------------- | ------------------------------- |
| Limited Discoverable Mode   | Attempt to connect to any eBike |
| Undirected Connectable Mode |                                 |
| Bondable Mode               |                                 |
*Table 5.1-1: Recommended Connection Procedure for Unbonded Devices*

The accessory shall support the bonding mode and procedure.

### 5.1.2 Connection Procedure for Bonded Devices

| Recommended GAP Modes       | Recommended Filter Policy                                        |
| --------------------------- | ---------------------------------------------------------------- |
| Non-Discoverable Mode       | Attempt to connect only bonded eBikes in the Filter Accept List. |
| Undirected Connectable Mode |                                                                  |
*Table 5.1-2: Recommended Connection Procedure for Bonded Devices*  

If a connection is not established within T_GAP(adv_fast_period), the accessory may either continue sending background advertising to reduce power consumption for as long as it chooses, or stop advertising.  
The advertising interval and the time to perform advertising are implementation specific and should be configured with consideration for user expectations of connection establishment time using the GAP timers defined in [[1](#001)] Volume 3, Part C, Section 9.3.11.  
If a connection is not established within a time limit defined by the accessory, the accessory may exit the GAP Connectable Mode.  
When the accessory is disconnected and the accessory is ready for reconnection (e.g., when commanded by the user), the accessory should reinitiate the connection procedure (e.g., start advertising).

### 5.1.3 Link Loss Reconnection Procedure

When a connection is terminated due to link loss, the accessory should attempt to reconnect to the eBike by entering the GAP Connectable Mode.

---

## 6 Security Considerations

All eBike Live Data Service characteristics require encryption with security mode 1 and level 2, specifically Just Works with LE Secure Connections.  
The accessory shall accept the LE Security Mode and Security Level combination requested by the eBike.  

---

[<a name="001">1</a>]: Bluetooth Core Specification v4.2 or later  
[<a name="002">2</a>]: Bluetooth Core Specification Supplement  
[<a name="003">3</a>]: Bluetooth Assigned Numbers  
