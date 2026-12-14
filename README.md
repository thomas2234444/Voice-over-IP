# Voice over IP

A dedicated voice VLAN and QoS marking for a small IP telephony deployment, so calls stay usable while the uplink is busy.

Phones and PCs shared one network, so a large file transfer could put a call behind it. This lab gives voice its own VLAN, marks it at the switch port, and gives it a priority queue on the routed uplink.

Case study deck: [Voice-over-IP.pptx](https://github.com/thomas2234444/Voice-over-IP/blob/main/Voice-over-IP.pptx) covers the problem, why a VLAN alone is not enough, the verification plan and what I would change next.

## Topology

| Device | Model | Role |
| --- | --- | --- |
| R1 | 2911 | Edge router and Call Manager Express. Data and voice subinterfaces, DHCP, QoS policy. |
| SW1 | 3560-24PS | PoE access switch. Trunk to R1, three phone ports. |
| IP Phone 1001, 1002, 1003 | 7960 | Registered to CME on extensions 1001 to 1003. |
| PC1, PC2 | PC | Workstations on the PC port behind phones 1001 and 1002. |

## VLANs

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | DATA | Workstations |
| 100 | VOICE | Phones, and the CME server address |
| 999 | UNUSED | Native VLAN on the trunk |

## Addressing

| Device | Interface | Address | VLAN / note |
| --- | --- | --- | --- |
| R1 | Gi0/0.10 | 192.168.10.1/24 | Data gateway, VLAN 10 |
| R1 | Gi0/0.100 | 192.168.100.1/24 | Voice gateway and CME, VLAN 100 |
| IP Phone 1001 | NIC | 192.168.100.11/24 | DHCP from the VOICE pool, extension 1001 |
| IP Phone 1002 | NIC | 192.168.100.12/24 | DHCP from the VOICE pool, extension 1002 |
| IP Phone 1003 | NIC | 192.168.100.13/24 | DHCP from the VOICE pool, extension 1003 |
| PC1 | NIC | 192.168.10.21/24 | DHCP from the DATA pool, behind phone 1001 |
| PC2 | NIC | 192.168.10.22/24 | DHCP from the DATA pool, behind phone 1002 |

## Connections

| From | Interface | To | Interface | Link |
| --- | --- | --- | --- | --- |
| R1 | Gi0/0 | SW1 | Gi0/1 | Trunk, native 999, allowed 10,100 |
| SW1 | Fa0/1 | IP Phone 1001 | Switch port | Access VLAN 10, voice VLAN 100, PoE |
| SW1 | Fa0/2 | IP Phone 1002 | Switch port | Access VLAN 10, voice VLAN 100, PoE |
| SW1 | Fa0/3 | IP Phone 1003 | Switch port | Access VLAN 10, voice VLAN 100, PoE |
| IP Phone 1001 | PC port | PC1 | NIC | Data VLAN passed through the phone |
| IP Phone 1002 | PC port | PC2 | NIC | Data VLAN passed through the phone |

## What was built

- A voice VLAN separate from data, carried to R1 on the same trunk as the data VLAN.
- Switch ports configured for both VLANs at once: access VLAN 10 for the PC behind the phone, voice VLAN 100 for the phone itself.
- PoE on the phone ports, so the phones power from the switch.
- DHCP pools DATA and VOICE on R1, one per VLAN, so a PC and the phone it sits behind get addresses from different subnets on the same cable.
- Call Manager Express on R1: `telephony-service` with a limit of five phones and the CME source address set to 192.168.100.1 port 2000, three `ephone-dn` blocks for extensions 1001 to 1003, and three `ephone` entries bound to the phone MAC addresses.
- QoS at the edge: `mls qos` on the switch, `mls qos trust cos` on the phone ports so the phone's marking is kept, and a `WAN-EDGE` policy on R1 with a VOICE class matching DSCP EF in a priority queue.
- An ACL on the data subinterface that keeps workstation traffic out of the voice subnet.

## Verification

| Command | What it shows |
| --- | --- |
| `show ip dhcp binding` | 192.168.10.21 and .22 from DATA, 192.168.100.11 to .13 from VOICE |
| `show ephone` | Three phones registered, each with its extension and an idle line |
| `show interfaces Fa0/1 switchport` | Access VLAN 10 (DATA) and Voice VLAN 100 (VOICE) on the same port |
| `show mls qos interface Fa0/1` | Trust state `trust cos` |
| `show power inline` | Fa0/1 to Fa0/3 delivering power to a class 3 phone |
| `show policy-map interface Gi0/0` | The WAN-EDGE policy with the VOICE class in the priority queue |

Traffic and call tests:

| Test | Expected |
| --- | --- |
| Phone 1001 registers and shows 1001 on its display | Registered |
| PC1 takes 192.168.10.21 while the phone beside it takes 192.168.100.11 | Two subnets on one cable |
| PC1 to PC2 | Reply, both in VLAN 10 |
| PC1 to 192.168.100.11 (the phone) | No reply, the data ACL blocks it |
| 1001 dials 1002 | Call rings and connects, visible in `show ephone` |
| 1001 dials 9999 | Rejected, no such directory number |

## What broke and how I fixed it

The phones sat on Registering after the first configuration pass. Two things have to line up before a phone registers: the phone needs to reach the CME source address on 192.168.100.1 port 2000, and the MAC in the `ephone` entry has to match the phone. Once both matched, `show ephone` showed the phone idle on its line within a minute.

`show mls qos interface` reported no trust state until `mls qos` was enabled globally on the switch. The interface command alone does nothing, which is why the marking looked lost at the uplink.

## Files

| File | What it is |
| --- | --- |
| [Voice-Over-IP-Lab.pkt](https://github.com/thomas2234444/Voice-over-IP/blob/main/Voice-Over-IP-Lab.pkt) | Packet Tracer topology with phones, CME and the QoS policy |
| [Voice-over-IP.pptx](https://github.com/thomas2234444/Voice-over-IP/blob/main/Voice-over-IP.pptx) | Case study: problem, approach, solution, verification plan, next steps |

## How to run it

1. Open the `.pkt` file in Cisco Packet Tracer 8 or newer.
2. Wait for the phones to register; the display changes from Registering to the extension number.
3. Check `show ephone` on R1, then place a call from 1001 to 1002.
4. To hear the difference QoS makes, remove the WAN-EDGE policy from Gi0/0, put load on the link and call again.

## Skills covered

Voice and data VLANs on one access port, PoE, Call Manager Express with directory numbers and ephone binding, Layer 2 CoS marking and trust boundaries, and a Layer 3 priority queue for voice.
