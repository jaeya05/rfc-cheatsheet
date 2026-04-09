# BGP (Border Gateway Protocol) — Technical Cheat Sheet

## 📚 RFC References

| RFC | Title | Category | Status | Notes |
|-----|-------|----------|--------|-------|
| RFC 4271 | A Border Gateway Protocol 4 (BGP-4) | Standards Track | Active | Core specification; obsoletes RFC 1771 |
| RFC 4272 | BGP Security Vulnerabilities Analysis | Informational | Active | Security analysis |
| RFC 4456 | BGP Route Reflection | Standards Track | Active | Obsoletes RFC 2796; iBGP scaling |
| RFC 4760 | Multiprotocol Extensions for BGP-4 | Standards Track | Active | MP-BGP; extends NLRI/AFI/SAFI |
| RFC 4893 | BGP Support for Four-Octet AS Numbers | Standards Track | Active | Obsoleted by RFC 6793 |
| RFC 5065 | Autonomous System Confederations for BGP | Standards Track | Active | Obsoletes RFC 3065 |
| RFC 5492 | Capabilities Advertisement with BGP-4 | Standards Track | Active | Obsoletes RFC 3392 |
| RFC 6286 | Autonomous-System-Wide Unique BGP Identifier | Standards Track | Active | Updates RFC 4271 |
| RFC 6793 | BGP Support for Four-Octet AS Numbers | Standards Track | Active | Obsoletes RFC 4893 |
| RFC 7606 | Revised Error Handling for BGP UPDATE Messages | Standards Track | Active | Updates RFC 4271, 4760, 5543, 6368 |
| RFC 7607 | Codification of AS 0 Processing | Standards Track | Active | Updates RFC 4271 |
| RFC 7705 | Autonomous System Migration Mechanisms | Informational | Active | LOCAL_PREF/AS_PATH manipulation |
| RFC 8212 | Default External BGP (EBGP) Route Propagation Behavior | Standards Track | Active | Updates RFC 4271 |
| RFC 8654 | Extended Message Support for BGP | Standards Track | Active | Increases max message size |
| RFC 9234 | Route Leak Prevention and Detection | Standards Track | Active | ONLY_TO_CUSTOMER community |

---

## 📦 Protocol Overview

- **Purpose:** Inter-Autonomous System routing protocol; path-vector algorithm
- **Layer (OSI):** Application (Layer 7); operates over TCP
- **Transport:** TCP, port **179**
- **Default Timers:** Hold Time = 90s (default negotiated), Keepalive = 30s (1/3 of Hold Time)
- **Address Families:** IPv4 Unicast (native), IPv6/VPNv4/VPNv6/L2VPN via MP-BGP (RFC 4760)
- **AS Number Range:** 1–65535 (2-octet); 1–4294967295 (4-octet, RFC 6793); Reserved: 0 (RFC 7607), 23456 (AS_TRANS), 64512–65534 (private), 65535 (reserved)

---

## 🧱 Packet Structure

### BGP Message Header (RFC 4271, §4.1)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                  Marker (16 octets, all 1s)                   |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Length (2 octets)    |    Type (1 octet)             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### OPEN Message (RFC 4271, §4.2)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Version (1) |    My Autonomous System (2 octets)            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Hold Time (2 octets)  |   BGP Identifier (4 octets)   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   BGP ID cont |Opt Param Len  | Optional Parameters (variable)|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### UPDATE Message (RFC 4271, §4.3)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Withdrawn Routes Length (2)  | Withdrawn Routes (variable)   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Total Path Attr Length (2)    | Path Attributes (variable)    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Network Layer Reachability Information (variable)             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### NOTIFICATION Message (RFC 4271, §4.5)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Error Code (1)| Error Subcode | Data (variable)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Path Attribute TLV (RFC 4271, §4.3)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|O|T|P|X|unused | Attr. Type Code | Attr. Length (1 or 2 oct.) |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Attribute Value (variable)                                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Attribute Flags Byte:**

| Bit | Name | Meaning |
|-----|------|---------|
| 0 (MSB) | Optional (O) | 0=Well-known, 1=Optional |
| 1 | Transitive (T) | 0=Non-transitive, 1=Transitive |
| 2 | Partial (P) | 1=Partial (optional transitive, not recognized by some speaker) |
| 3 | Extended Length (X) | 0=1-octet length, 1=2-octet length |
| 4–7 | Unused | MUST be 0 |

---

## 🏷️ Header Fields

| Field | Size | Description | Valid Values |
|-------|------|-------------|--------------|
| Marker | 16 bytes | Synchronization/authentication marker | All 0xFF (must be) |
| Length | 2 bytes | Total message length including header | 19–4096 (or 65535 with RFC 8654 extended msg) |
| Type | 1 byte | Message type | 1=OPEN, 2=UPDATE, 3=NOTIFICATION, 4=KEEPALIVE |
| Version | 1 byte | BGP version | MUST be 4 |
| My AS | 2 bytes | Sender's AS number (2-octet) | 1–65535; use 23456 (AS_TRANS) for 4-octet AS |
| Hold Time | 2 bytes | Proposed hold time in seconds | 0 or ≥3; negotiated as minimum of two peers' values |
| BGP Identifier | 4 bytes | Router ID (IPv4 format) | Unique per BGP speaker; MUST NOT be 0.0.0.0 (RFC 6286) |
| Opt Param Len | 1 byte | Length of Optional Parameters field | 0–255 |

---

## 🔁 Message Types / Codes

| Type | Value | Min Length | Description |
|------|-------|------------|-------------|
| OPEN | 1 | 29 bytes | Session establishment; exchanges AS, Hold Time, BGP-ID, capabilities |
| UPDATE | 2 | 23 bytes | Route advertisement and withdrawal |
| NOTIFICATION | 3 | 21 bytes | Error notification; closes session immediately |
| KEEPALIVE | 4 | 19 bytes | Hold Timer refresh; header only, no data |
| ROUTE-REFRESH | 5 | 23 bytes | Request re-advertisement of Adj-RIB-Out (RFC 2918) |

---

## 🔄 State Machine (RFC 4271, §8)

```
                        +-----------+
              Start -->  |   Idle    | <-- Stop / Error / Collision
                        +-----------+
                              |
                        ManualStart / AutomaticStart
                              |
                        +-----------+
                        |  Connect  | <-- ConnectRetryTimer expires (retry)
                        +-----------+
                              |
                        TCP established
                              |
                        +-----------+
                        |  Active   | <-- TCP failed → ConnectRetryTimer
                        +-----------+
                              |
                        TCP established → send OPEN
                              |
                        +-------------+
                        | OpenSent    |
                        +-------------+
                              |
                        Receive OPEN (valid) → send KEEPALIVE
                              |
                        +-------------+
                        | OpenConfirm |
                        +-------------+
                              |
                        Receive KEEPALIVE
                              |
                        +-------------+
                        | Established |  ←→ UPDATE / KEEPALIVE / ROUTE-REFRESH
                        +-------------+
```

**State Transitions:**

| Current State | Event | Next State | Action |
|--------------|-------|------------|--------|
| Idle | ManualStart | Connect | Init ConnectRetryTimer; initiate TCP |
| Connect | TCP success | OpenSent | Send OPEN; start HoldTimer (large) |
| Connect | TCP fail | Active | Reset ConnectRetryTimer |
| Connect | ConnectRetryTimer expires | Connect | Drop TCP; re-initiate |
| Active | TCP success | OpenSent | Send OPEN; start HoldTimer |
| Active | ConnectRetryTimer expires | Connect | Initiate TCP |
| OpenSent | OPEN received (valid) | OpenConfirm | Send KEEPALIVE; set NegotiatedHoldTime |
| OpenSent | OPEN received (invalid) | Idle | Send NOTIFICATION; release resources |
| OpenConfirm | KEEPALIVE received | Established | Start KeepaliveTimer |
| OpenConfirm | HoldTimer expires | Idle | Send NOTIFICATION (Hold Timer Expired) |
| Established | UPDATE received | Established | Process route; reset HoldTimer |
| Established | HoldTimer expires | Idle | Send NOTIFICATION; release TCP |
| Established | NOTIFICATION received | Idle | Release TCP; log error |
| Any | Stop / NOTIFICATION | Idle | Release TCP; release resources |

---

## 🔀 Protocol Workflow

### Session Establishment

1. TCP connection initiated to peer port 179 (active speaker) or accepted on port 179 (passive speaker)
2. OPEN message sent by both peers containing: Version=4, My AS, Hold Time, BGP Identifier, Optional Parameters (capabilities)
3. Capabilities negotiated via Optional Parameters (Type=2, RFC 5492); unknown optional capabilities discarded; unknown well-known capabilities → NOTIFICATION (Unsupported Capability)
4. Hold Time negotiated: minimum of both peers' offered Hold Times; 0 = no keepalives/hold timer
5. BGP Identifier collision detection: if two sessions to same BGP-ID, higher BGP-ID speaker drops connection
6. KEEPALIVE sent to confirm OPEN acceptance → transitions to Established
7. UPDATE messages exchanged; HoldTimer reset on each UPDATE or KEEPALIVE

### Route Processing Pipeline

1. **Adj-RIB-In**: Store received routes as-is per peer
2. **Input Policy**: Apply import policy (filters, attribute modification)
3. **Decision Process** (RFC 4271, §9.1): Select best path per NLRI
4. **Loc-RIB**: Install best paths
5. **Output Policy**: Apply export policy per peer
6. **Adj-RIB-Out**: Store routes to be advertised per peer
7. **UPDATE generation**: Aggregate, pack NLRIs with common path attributes into single UPDATE

### Route Decision Process (RFC 4271, §9.1.2) — Tiebreaker Order

1. Highest LOCAL_PREF (iBGP only)
2. Shortest AS_PATH length
3. Lowest ORIGIN (IGP < EGP < INCOMPLETE)
4. Lowest MULTI_EXIT_DISC (MED) — compare only if same neighboring AS (RFC 4271 §9.1.2.2)
5. Prefer eBGP over iBGP
6. Lowest IGP metric to NEXT_HOP
7. Oldest eBGP route (optional; avoids route flap)
8. Lowest BGP Identifier (Router ID)
9. Lowest peer IP address

---

## 🚩 Path Attributes

### Well-Known Mandatory

| Code | Name | Type | Description |
|------|------|------|-------------|
| 1 | ORIGIN | Well-known Mandatory | 0=IGP, 1=EGP, 2=INCOMPLETE |
| 2 | AS_PATH | Well-known Mandatory | Sequence of AS sets/sequences; loop prevention |
| 3 | NEXT_HOP | Well-known Mandatory | IPv4 next-hop router; MUST be reachable |

### Well-Known Discretionary

| Code | Name | Type | Description |
|------|------|------|-------------|
| 5 | LOCAL_PREF | Well-known Discretionary | iBGP preference; MUST be included in iBGP UPDATE |
| 6 | ATOMIC_AGGREGATE | Well-known Discretionary | Indicates route aggregation loss of information |

### Optional Transitive

| Code | Name | RFC | Description |
|------|------|-----|-------------|
| 7 | AGGREGATOR | 4271 | AS and IP of aggregating speaker |
| 8 | COMMUNITY | 1997 | 4-byte community tag (AS:value) |
| 9 | ORIGINATOR_ID | 4456 | Route Reflector: originator BGP-ID |
| 10 | CLUSTER_LIST | 4456 | Route Reflector: list of cluster IDs traversed |

### Optional Non-Transitive

| Code | Name | RFC | Description |
|------|------|-----|-------------|
| 4 | MULTI_EXIT_DISC (MED) | 4271 | Influence entry point into AS; lower preferred |
| 14 | MP_REACH_NLRI | 4760 | Multiprotocol reachable NLRI (AFI/SAFI + next-hop) |
| 15 | MP_UNREACH_NLRI | 4760 | Multiprotocol unreachable NLRI withdrawal |
| 16 | EXTENDED_COMMUNITIES | 4360 | 8-byte community |
| 32 | LARGE_COMMUNITY | 8092 | 12-byte community (AS:value1:value2) |

### AS_PATH Segment Types

| Value | Name | Description |
|-------|------|-------------|
| 1 | AS_SET | Unordered set of ASes (used in aggregation) |
| 2 | AS_SEQUENCE | Ordered list of ASes; first = most recent |
| 3 | AS_CONFED_SEQUENCE | Confederation sequence (RFC 5065) |
| 4 | AS_CONFED_SET | Confederation set (RFC 5065) |

---

## ⏱️ Timers & Retransmission

| Timer | Default | Behavior |
|-------|---------|----------|
| ConnectRetryTimer | 120s | Reset on state change; restart TCP connect on expiry |
| HoldTimer | 90s (negotiated) | Reset on KEEPALIVE/UPDATE; NOTIFICATION sent on expiry |
| KeepaliveTimer | 30s (= HoldTime/3) | Send KEEPALIVE on expiry; reset when sent |
| MinASOriginationIntervalTimer | 15s | Min time between originating same route |
| MinRouteAdvertisementIntervalTimer (MRAI) | 30s eBGP, 5s iBGP | Min time between advertising same prefix to same peer |
| IdleHoldTimer | Implementation-defined | Delay before re-entering Connect from Idle (dampening) |

- **Hold Time = 0**: Both peers MUST agree; no KeepaliveTimer; HoldTimer never expires
- **HoldTime negotiation**: Each speaker MUST use the smaller of its configured value and the peer's offered value
- **MRAI per-prefix** (RFC 4271 §9.2.1.1): Applies per destination; implementation MAY apply per-peer

---

## ⚠️ Error Handling

### NOTIFICATION Error Codes

| Error Code | Name | Subcodes |
|------------|------|----------|
| 1 | Message Header Error | 1=ConnNotSync, 2=BadMsgLen, 3=BadMsgType |
| 2 | OPEN Message Error | 1=UnsupVersion, 2=BadPeerAS, 3=BadBGPIdent, 4=UnsupOptParam, 6=UnacceptHoldTime, 7=UnsupCapability (RFC 5492) |
| 3 | UPDATE Message Error | 1=MalformedAttrList, 2=UnrecognizedWellKnownAttr, 3=MissingWellKnownAttr, 4=AttrFlagsError, 5=AttrLenError, 6=InvalidOriginAttr, 8=InvalidNextHop, 9=OptionalAttrError, 10=InvalidNetworkField, 11=MalformedASPath |
| 4 | Hold Timer Expired | (no subcodes) |
| 5 | FSM Error | 1=UnexpectedMsgInOpenSent, 2=UnexpectedMsgInOpenConfirm, 3=UnexpectedMsgInEstablished |
| 6 | Cease | 1=MaxPrefixReached, 2=AdminShutdown, 3=PeerDeconfigured, 4=AdminReset, 5=ConnRejected, 6=OtherConfigChange, 7=ConnCollisionResolution, 8=OutOfResources |

### RFC 7606 — Revised Error Handling

- Replaces session reset for attribute errors with **treat-as-withdraw** (per-UPDATE) or **attribute discard**
- **Treat-as-withdraw**: Malformed UPDATE discarded; session not reset; applies to: MP_REACH_NLRI, MP_UNREACH_NLRI, AS_PATH, and others
- **Attribute discard**: Malformed optional non-transitive attribute silently dropped; session maintained
- **Session reset** still required for: malformed header, OPEN errors, FSM errors, Hold Timer expiry
- AS_PATH with AS 0 (RFC 7607): Routes MUST be treated as withdrawn

---

## 🔐 Security Considerations (RFC 4271, RFC 4272)

| Mechanism | Detail |
|-----------|--------|
| TCP MD5 Signature | RFC 2385; MD5 signature on TCP segments; authenticates BGP session |
| BGP-4 over TCP-AO | RFC 5925; replaces MD5; stronger algorithm negotiation |
| GTSM (TTL Security) | RFC 5082; set TTL=255 sent, drop if received TTL < 255-N; prevents off-link spoofing |
| RPKI / Route Origin Validation | RFC 6811; validates AS_PATH origin against ROAs |
| BGPsec | RFC 8205; AS_PATH cryptographic signing; requires 4-octet ASNs |

**Known Weaknesses (RFC 4272):**

- AS_PATH not cryptographically verified without BGPsec
- NEXT_HOP not validated; can redirect traffic
- MED manipulation can influence inter-AS traffic engineering
- Route flap amplification via UPDATE storms
- Subprefix hijacking (announce more-specific prefix)
- BGP session not encrypted by default; plaintext attributes exposed on wire
- TCP RST attacks possible without TCP-AO/MD5

---

## 🧩 Extensions & Negotiation

### Capability Advertisement (RFC 5492)

Optional Parameter Type = 2 in OPEN message:

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Capability Code (1) | Capability Len (1) | Capability Value |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Capability Code | Name | RFC |
|----------------|------|-----|
| 1 | Multiprotocol Extensions (AFI/SAFI) | 4760 |
| 2 | Route Refresh | 2918 |
| 5 | Extended Next Hop Encoding | 8950 |
| 6 | BGP Extended Message | 8654 |
| 9 | BGPsec Capability | 8205 |
| 65 | 4-Octet AS Number | 6793 |
| 69 | ADD-PATH | 7911 |
| 70 | Enhanced Route Refresh | 7313 |
| 71 | Long-Lived Graceful Restart | draft |
| 64 | Graceful Restart | 4724 |

### Multiprotocol Extensions (RFC 4760)

- **AFI** (Address Family Identifier): 1=IPv4, 2=IPv6, 25=L2VPN
- **SAFI** (Subsequent AFI): 1=Unicast, 2=Multicast, 4=MPLS (VPN labels), 128=MPLS VPN

### Route Reflection (RFC 4456)

- Eliminates full iBGP mesh requirement
- **Route Reflector (RR)**: Reflects routes between RR clients and non-clients
- **Cluster**: Group of RR + clients; identified by CLUSTER_ID (default = BGP-ID of RR)
- **Loop prevention**: ORIGINATOR_ID (set to originating peer BGP-ID); CLUSTER_LIST (prepend CLUSTER_ID)
- Reflect rules:
  - Route from **non-client iBGP**: Reflect to all clients only
  - Route from **client iBGP**: Reflect to all clients + all non-client iBGP peers
  - Route from **eBGP**: Reflect to all clients + all non-client iBGP peers

### 4-Octet AS Numbers (RFC 6793)

- AS_TRANS = 23456; used in My AS field of OPEN when 4-octet capability not negotiated
- New attribute: **AS4_PATH** (type 17); **AS4_AGGREGATOR** (type 18) — carry 4-octet values for peers without capability
- 4-octet speakers MUST include AS_PATH (with AS_TRANS for 4-octet AS) AND AS4_PATH for old speakers
- On receipt from 2-octet speaker: reconstruct AS_PATH from AS4_PATH if available

### Graceful Restart (RFC 4724)

- Capability code 64; advertises Restart Time and per-AFI/SAFI restart flags
- Restarting speaker: sets **Restart State (R)** bit; peer retains forwarding during Restart Time
- Stale routes marked; removed after **Stale Timer** expiry (implementation-defined, default per RFC)
- **Forwarding State (F)** bit: indicates whether forwarding was preserved during restart

### ADD-PATH (RFC 7911)

- Capability code 69; per-AFI/SAFI, per-direction (send, receive, both)
- Adds 4-byte **Path Identifier** to NLRI encoding to allow multiple paths per prefix
- Prevents best-path hiding in iBGP; enables BGP multipath

---

## ⚡ Implementation Notes (RFC-Derived)

### MUST Behaviors (RFC 4271)

- MUST accept connections on TCP port 179
- MUST send KEEPALIVE if HoldTime > 0; interval MUST be ≤ HoldTime/3
- MUST NOT send OPEN with Version < 4
- MUST discard routes with own AS in AS_PATH (loop detection for iBGP: MUST NOT send iBGP routes to iBGP peers without route reflection or confederation)
- MUST set NEXT_HOP to self on eBGP advertisements
- MUST propagate LOCAL_PREF in iBGP; MUST NOT send to eBGP peers
- MUST NOT compare MED across different neighboring ASes unless explicitly configured
- BGP Identifier MUST be unique per BGP speaker (per RFC 6286: AS-wide unique)
- MUST send NOTIFICATION before closing TCP session for detected errors
- After sending NOTIFICATION, MUST close TCP connection

### SHOULD Behaviors

- SHOULD implement ConnectRetryTimer jitter to prevent synchronization
- SHOULD implement MRAI per-destination
- SHOULD support configurable Hold Time; SHOULD default ≥ 90s for eBGP

### eBGP Route Propagation (RFC 8212)

- Implementations MUST default to **not propagating** eBGP routes unless an explicit policy is configured
- Applies to both import and export policy; prevents accidental route leaks

### Collision Detection (RFC 4271, §6.8)

- If two TCP connections established simultaneously to same peer: compare BGP Identifiers; higher value **keeps** the connection it initiated (as active speaker)

### AS 0 Handling (RFC 7607)

- Routes with AS 0 in AS_PATH or AGGREGATOR MUST be treated as withdrawn; MUST NOT be propagated

### Extended Message (RFC 8654)

- Capability code 6; increases max message size from 4096 to **65535 bytes**
- Only usable after both peers advertise the capability in OPEN

### NLRI Encoding (RFC 4271, §4.3)

```
+---------------------------+
| Length (1 byte: prefix bits) |
+---------------------------+
| Prefix (variable: ceiling(length/8) bytes) |
+---------------------------+
```
- Trailing bits of prefix MUST be 0

### Route Leak Prevention (RFC 9234)

- **ONLY_TO_CUSTOMER (OTC)** attribute (type 35): set when advertising to a customer
- If received with OTC set, MUST NOT propagate to peer or provider
- Enables detection and prevention of valley-free routing violations
