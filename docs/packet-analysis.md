# Packet analysis

Frame numbers refer to the capture named in each section. Times in the [frame index](../evidence/frame-index.csv) are relative to the start of the corresponding capture.

## Fresh LTE attach

The main capture, `Part_2.pcapng`, contains the attach request, identity exchange, authentication, security mode exchange, and session establishment. [Open the Wireshark Flow Graph](../evidence/screenshots/attach-flow-graph.png).

| Stage | Frames | Evidence |
| --- | --- | --- |
| S1 setup and attach | 495, 497, 769, 771, 785 | The eNodeB establishes S1 signalling with the MME. The Initial UE Message carries the Attach Request, followed by an Identity Request and Response. [S1AP packet list](../evidence/screenshots/idle-recovery-1394.png) |
| S6a authentication | 786, 812 | The MME sends an Authentication-Information Request (AIR) to the Home Subscriber Server (HSS). The HSS returns the Authentication-Information Answer (AIA). [Diameter packet list](../evidence/screenshots/diameter-authentication.png) |
| NAS authentication and security | 813, 815, 816, 817 | Authentication Request and Response, followed by Security Mode Command and Complete. [S1AP packet list](../evidence/screenshots/idle-recovery-1394.png) |
| S6a location update | 818, 826 | Update Location Request (ULR) and Answer (ULA). [Diameter packet list](../evidence/screenshots/diameter-authentication.png) |
| Session and bearer setup | 827–860 | GTPv2-C carries session signalling on S11 and S5-C. PFCP sets up user-plane state, and Diameter Gx carries policy signalling. Frame 848 contains the UE address and serving gateway TEID. [Flow Graph](../evidence/screenshots/attach-flow-graph.png) · [Frame 848](../evidence/screenshots/session-response-848.png) |

## Gateway delay during idle recovery

In `Part_2.pcapng`, the inactivity release starts at **1281**. The UE sends a Service Request at **1381**. The Downlink Data Notification follows at **1389**, so this sequence shows UE-initiated recovery. The eNodeB advertises the new downlink TEID in the Initial Context Setup Response at **1394**. [S1AP screenshot](../evidence/screenshots/idle-recovery-1394.png) · [GTPv2-C packet list](../evidence/screenshots/modify-bearer-856.png).

All four GTP-U packets below carry ICMP identifier `0x0569` and sequence number `1`. The inner addresses identify the ping endpoints. The outer addresses change with each tunnel leg.

| Frame | Tunnel and direction | Outer source → destination | Inner source → destination | ICMP message | Receiver TEID |
| --- | --- | --- | --- | --- | --- |
| 1384 | S1-U uplink | `127.0.1.1` → `127.0.0.6` | `10.45.0.6` → `10.45.0.1` | Echo Request | `0x000085e7` |
| 1385 | S5-U uplink | `127.0.0.6` → `127.0.0.7` | `10.45.0.6` → `10.45.0.1` | Echo Request | `0x0000a6d9` |
| 1386 | S5-U downlink | `127.0.0.7` → `127.0.0.6` | `10.45.0.1` → `10.45.0.6` | Echo Reply | `0x00006511` |
| 1397 | S1-U downlink | `127.0.0.6` → `127.0.1.1` | `10.45.0.1` → `10.45.0.6` | Echo Reply | `0x00000002` |

The reply arrives at the serving gateway in frame **1386** at `176.805043482 s` and leaves in frame **1397** at `176.908279027 s`. Their difference is **103.235545 ms**, rounded to **103.236 ms**. The interval covers gateway ingress to egress during bearer restoration. [Packet list showing frames 1384–1397](../evidence/screenshots/uplink-gtpu-1436.png).

The same screenshot selects [frame 1436](../evidence/screenshots/uplink-gtpu-1436.png), a later S5-U uplink Echo Request with TEID `0x0000a6d9`. [Frame 1686](../evidence/screenshots/downlink-gtpu-1686.png) is a separate core-to-UE S5-U Echo **Request** using TEID `0x00006511`. Its reply appears at **1688–1689**. Together, the selected packets show both S5-U directions.

## Separate inactivity-release capture

In `Part_04.pcapng`, frames **377, 382, and 383** are the S1AP UE Context Release Request, Command, and Complete. Frames **378 and 381** show the GTPv2-C Release Access Bearers exchange. The capture contains zero S1AP Paging messages. [Wireshark inactivity-release screenshot](../evidence/screenshots/separate-idle-release.png).

## Reproduce the packet checks

Open [attach-tunnels-public.pcapng](../evidence/captures/attach-tunnels-public.pcapng) in Wireshark. The numbered rows below refer to the public file. The [frame map](../evidence/capture-frame-map.csv) links these rows to the original recording.

| What to check | Public frame(s) | Original frame(s) |
| --- | --- | --- |
| UE address and serving gateway TEID | 1 | 848 |
| Initial and restored eNodeB TEIDs | 2 and 13 | 856 and 1394 |
| First ICMP request and reply on both tunnel legs | 8, 9, 10, and 14 | 1384, 1385, 1386, and 1397 |
| Gateway delay between the two views of the reply | 10 and 14 | 1386 and 1397 |
| Separate inactivity-release sequence | 1–5 in [idle-release-public.pcapng](../evidence/captures/idle-release-public.pcapng) | 377, 378, 381, 382, and 383 in `Part_04.pcapng` |

In the public tunnel excerpt, filter with `frame.number == 10 || frame.number == 14`. The relative times are **69.288461692 s** and **69.391697237 s**, giving the same **103.235545 ms** interval as the original.

## Wireshark display filters

| Task | Filter |
| --- | --- |
| Review EPC control traffic | `s1ap \|\| diameter \|\| gtpv2 \|\| pfcp` |
| Isolate AIR and AIA | `diameter.cmd.code == 318` |
| Isolate ULR and ULA | `diameter.cmd.code == 316` |
| Find pings carried inside GTP-U | `gtp && icmp` |
| Compare the reply at the serving gateway | `frame.number == 1386 \|\| frame.number == 1397` |
| Check for S1AP Paging | `s1ap.procedureCode == 10` |

For the Flow Graph, apply the control-traffic display filter and open **Statistics → Flow Graph → Limit to display filter**. For packet details, compare outer IP, GTP-U TEID, inner IP and ICMP identifier and sequence.

## References

- [Wireshark Flow Graph guide](https://www.wireshark.org/docs/wsug_html_chunked/ChStatFlowGraph.html)
- [Open5GS documentation](https://open5gs.org/open5gs/docs/)
- [srsRAN 4G documentation](https://docs.srsran.com/projects/4g/en/latest/)
