# LTE EPC Packet Analysis

I built a local LTE network with **Open5GS**, **srsRAN 4G**, and a **ZeroMQ virtual radio**. I used Wireshark to trace a fresh LTE attach, follow an ICMP exchange across the S1-U and S5-U tunnels, and observe how the network restores the user plane when a device returns from idle.

[Packet analysis](docs/packet-analysis.md) · [Wireshark evidence](evidence/README.md) · [Verified frame data](evidence/frame-index.csv) · [Downloadable captures](evidence/README.md#downloadable-capture-excerpts)

## Key findings

| Finding | Capture evidence |
| --- | --- |
| **Fresh attach reached the HSS.** The MME requested authentication information and later updated the subscriber location. | Frames **786/812** (AIR/AIA) and **818/826** (ULR/ULA). [Diameter packet list](evidence/screenshots/diameter-authentication.png) |
| **The core supplied the UE address and established the bearer.** The S11 session response carries UE address `10.45.0.6` and S1-U serving gateway TEID `0x000085e7`. | Frame **848**. [Decoded Create Session Response](evidence/screenshots/session-response-848.png) |
| **The UE kept its IP when it returned from idle.** The base station’s downlink S1-U TEID changed from `0x00000001` to `0x00000002`. | Frames **856** and **1394**. [Original endpoint](evidence/screenshots/modify-bearer-856.png) · [Restored endpoint](evidence/screenshots/idle-recovery-1394.png) |
| **The first echo reply spent about 103.236 ms at the serving gateway.** I matched the reply as it arrived on S5-U and left on S1-U during bearer restoration. | Frames **1386** and **1397**, same ICMP identifier and sequence. [GTP-U packet list showing both frames](evidence/screenshots/uplink-gtpu-1436.png) · [Timing calculation](docs/packet-analysis.md#gateway-delay-during-idle-recovery) |

## Attach flow

[![Wireshark Flow Graph showing LTE attach, Diameter authentication, session creation, and bearer setup](evidence/screenshots/attach-flow-graph.png)](evidence/screenshots/attach-flow-graph.png)

Click the image to inspect the original Wireshark view. The [analysis](docs/packet-analysis.md#fresh-lte-attach) maps the graph to frame numbers.

## Lab setup

| Component | Role |
| --- | --- |
| Open5GS | LTE Evolved Packet Core (EPC) |
| srsRAN 4G | Simulated user equipment (UE) and LTE base station (eNodeB) |
| ZeroMQ | Virtual radio between the UE and eNodeB |
| Linux network namespace | Isolated the UE’s network stack from the core host |
| Wireshark | Inspected signalling, tunnel headers, and relative packet timing |

## Capture scope

The main capture covers attach, GTP-U traffic, and **UE-initiated idle recovery**. A separate capture shows inactivity release. The [evidence index](evidence/README.md) identifies the source of each screenshot and the limits of what the captures show. The public repository includes screenshots, selected frame data, and two packet excerpts you can open in Wireshark.
