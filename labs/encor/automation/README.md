# Automation — EEM Applets

![Topology](topology.png)

Import [`automation.unl`](automation.unl) to build this topology — nodes and cabling only.

ENCOR 6.6 · 2 IOL L3 routers · Oct 2026

## Addressing

| Subnet | Name | Who uses it |
|---|---|---|
| 10.1.2.0/24 | R1–R2 | R1 `.1`, R2 `.2` |
| 10.0.0.x/32 | Loopbacks | R1 `10.0.0.1`, R2 `10.0.0.2` |

One link, R1 Et0/0 to R2 Et0/0, OSPF area 0 — it gives the applets an adjacency to count
and to lose.

## Configured

- **Data collection** — `NBR-REPORT` on R1, `event none`: loops over
  `show ip ospf neighbor`, counts FULL lines, prints `NBR-REPORT full=<n>`
- `NBR-WATCH` on R1, 300-second watchdog timer: runs `NBR-REPORT`, extracts the count,
  logs `NBR-WATCH full=<n>` to syslog
- **Troubleshooting** — `OSPF-LOST` on R2, syslog pattern `OSPF-5-ADJCHG.*FULL to DOWN`:
  a regexp submatch pulls the neighbour ID, then R2's `show ip ospf interface brief` is
  logged line by line at the moment of loss
- **Configuration** — `LO0-GUARD` on R1, triggered by Loopback0 going administratively
  down: re-enables it and logs `LO0-GUARD restored Loopback0`
- R2's logging buffer kept at debugging, so the applets' messages are retained

## Faults diagnosed

| Symptom | Cause |
|---|---|
| `NBR-REPORT` prints `full=0` with a FULL neighbour | regexp at 4.1 anchored to `^FULL`, but lines start with the neighbour ID |
| `NBR-REPORT` prints `full=0`, no error | `increment count` removed from the loop |
| `NBR-REPORT` errors when run, `NBR-WATCH` log line stops | `NBR-REPORT`'s event changed from `none` to a countdown timer |
| `NBR-WATCH` logs hourly instead of every five minutes | watchdog timer changed from 300 to 3600 seconds |
| Adjacency drops, ADJCHG logged, `OSPF-LOST` silent | pattern changed to `FULL to Down` — EEM patterns are case-sensitive |
| `OSPF-LOST` logs `nbr=Nbr 10.0.0.1`, not the bare ID | match variable removed, so `nbr` took the whole match |
| Adjacency drops, no new ADJCHG or `OSPF-LOST` lines on R2 | R2's buffer logging raised to warnings — the applet still fired |
| Loopback0 stays down, EEM shows `LO0-GUARD` ran | `enable` removed at 1.0, so `configure terminal` fails in user exec |
| Loopback0 stays down, no `LO0-GUARD` run recorded | pattern changed to match Loopback1 |
