# Enterprise network lab — Huawei AR651 + S5735

Physical lab rack: AR651 router, S5735-L16T4X L3 switch, firewall and access switches,
patched and configured over console at 9600-8-N-1 (PuTTY).

## What was built

- Three VLANs — 10 (staff), 20 (lab), 30 (guest) — trunked to the L3 core, one SVI each.
- Inter-VLAN routing on the core, default route out to the AR651, NAT to the WAN side.
- DHCP scope per VLAN, so hosts pick up the right subnet without static addresses.
- Management over SSH only (port 22), Telnet disabled, AAA local user at privilege 15.

Config excerpt: [`config/core-switch.cfg`](config/core-switch.cfg) ·
Topology: [`docs/topology.jpg`](docs/topology.jpg)

## Verification

| Check | Result |
|---|---|
| Ping across VLANs (10 → 20, 10 → 30) | replies, 0 % loss |
| Ping to WAN through NAT | replies, 0 % loss |
| SSH from management VLAN | login OK |
| Telnet | refused |

Screenshots of each ping were captured for the lab report; the topology figure is an
export of the documented rack, not a redrawn diagram.
