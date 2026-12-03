# Programmability — NETCONF and RESTCONF

![Topology](topology.png)

Import [`programmability.unl`](programmability.unl) to build this topology — nodes and cabling only.

ENCOR 4.6, 5.3, 6.2, 6.5 · 1 CSR1000v + 1 Alpine Linux host · Oct 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.10.99.0/24 | Management | CSR1 `.1`, Linux `.39` — the API client |
| 10.99.99.0/24 | Loopback99 | CSR1 `.1`, created through RESTCONF |

One link, CSR1 Gi1 to Linux e0 on an in-lab bridge. NETCONF on 830, RESTCONF on 443.

## Configured

- **Management plane** — a local privilege-15 account, `aaa new-model` with login
  authentication and exec authorization both from the local database, and the HTTPS
  server authenticating locally
- **NETCONF-YANG** listening on 830, its capability list read from Linux with
  `ssh -s netconf`
- **RESTCONF** over HTTPS: `ietf-interfaces` read as JSON and as XML. `200` with
  credentials, `401` with none or a wrong password, `404` for a resource that does not
  exist
- **Writes through RESTCONF, none typed on the console** — a PUT setting Gi2's
  description to `set-via-restconf`, and a POST creating `Loopback99` with
  `10.99.99.1/24`, both confirmed in the running configuration

## Faults diagnosed

| Symptom | Cause |
|---|---|
| CSR1's interface up/up, every call from Linux times out | management interface readdressed into `10.10.98.0/24` |
| Every RESTCONF call `401`, credentials known good | `aaa authorization exec default local` removed — RESTCONF reports the failed authorization as `401` |
| Every RESTCONF call `403`, reads included | API account dropped to privilege 1 |
| Port 830 refuses connections, RESTCONF fine | `netconf-yang` removed |
| RESTCONF returns no data, NETCONF and the HTTPS server still up | `restconf` removed |
| RESTCONF hangs and curl reports `000`, NETCONF and ping fine | inbound ACL on Gi1 permitting 830 and denying 443 |
