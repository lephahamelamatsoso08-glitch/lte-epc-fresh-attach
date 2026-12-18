# Wireshark evidence

| Screenshot | Source | What to inspect |
| --- | --- | --- |
| [LTE attach Flow Graph](screenshots/attach-flow-graph.png) | `Part_2.pcapng` | Attach, authentication, session creation, and bearer setup. Background PFCP heartbeats are also visible. |
| [Diameter authentication and location update](screenshots/diameter-authentication.png) | `Part_2.pcapng` | In the packet list, look for AIR/AIA at **786/812** and ULR/ULA at **818/826**. The selected lower pane shows a watchdog packet. |
| [S11 Create Session Response](screenshots/session-response-848.png) | `Part_2.pcapng` | Frame **848** carries the UE address and the serving gateway’s S1-U TEID. |
| [Initial eNodeB endpoint](screenshots/modify-bearer-856.png) | `Part_2.pcapng` | Frame **856** shows the eNodeB TEID `0x00000001` in a Modify Bearer Request. |
| [S1AP idle recovery](screenshots/idle-recovery-1394.png) | `Part_2.pcapng` | Frame **1381** carries the Service Request. Frame **1394** shows the new eNodeB TEID `0x00000002`. |
| [GTP-U packet list and uplink detail](screenshots/uplink-gtpu-1436.png) | `Part_2.pcapng` | The list includes the first ping at **1384–1397**. The selected frame **1436** shows a later uplink GTP-U packet. |
| [Downlink GTP-U detail](screenshots/downlink-gtpu-1686.png) | `Part_2.pcapng` | Frame **1686** shows a downlink Echo Request and its S5-U TEID. |
| [Separate inactivity release](screenshots/separate-idle-release.png) | `Part_04.pcapng` | Frames **377, 382, 383** show S1AP UE Context Release Request, Command, and Complete. |

[Download the frame index](frame-index.csv) for selected frames and capture-relative timestamps. The original recordings remain private. The AIA screenshot shows the authentication exchange at packet-list level so the authentication vector stays private.


## Downloadable capture excerpts

| Download | What to inspect |
| --- | --- |
| [Attach and GTP-U excerpt](captures/attach-tunnels-public.pcapng) | 20 packets covering the S11 session response, bearer changes, inactivity release, and ICMP across S1-U and S5-U. |
| [Separate inactivity-release excerpt](captures/idle-release-public.pcapng) | 5 packets covering UE Context Release and the Release Access Bearers exchange from the second recording. |
| [Public-to-original frame map](capture-frame-map.csv) | Per-packet frame numbers and capture-relative times in both versions. |

These excerpts preserve the selected packet bytes and the intervals between packets. The PCAPNG container uses a common replacement start date and omits the original capture metadata and packet comments. The exports exclude the identity and authentication exchanges and the local database traffic. Use the [Wireshark reproduction steps](../docs/packet-analysis.md#reproduce-the-packet-checks) to follow the same packets described in the write-up.
