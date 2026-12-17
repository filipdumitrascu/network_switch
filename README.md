# network_switch

An Ethernet switch in Python with the three features of a real managed switch: a **MAC learning
table**, **VLANs** (IEEE 802.1Q) and the **Spanning Tree Protocol**, which keeps a network with
redundant links free of loops.

> The frame I/O wrapper, the Mininet topology and the checker were provided as starter code; the
> switching logic in `switch.py` is my implementation.

## MAC learning

The switch keeps a table from MAC address to port. For every frame it:

1. **learns** the source MAC on the port the frame came from;
2. sends a frame for a **known** unicast address only on that address's port;
3. **floods** a frame for an unknown address, or for the broadcast address
   `FF:FF:FF:FF:FF:FF`, on every other port.

## VLANs (802.1Q)

Each port is configured, from the switch's config file, either as an **access** port in one VLAN
or as a **trunk** port that carries every VLAN.

| From → to | What happens to the frame |
|---|---|
| access → access | forwarded only if both ports are in the same VLAN |
| access → trunk | a 4-byte 802.1Q tag with the VLAN ID is **added** |
| trunk → access | forwarded only to ports of the frame's VLAN, and the tag is **removed** |
| trunk → trunk | forwarded with its tag unchanged |

## Spanning Tree Protocol

Redundant links protect a network against a cable failure, but they also create loops in which
broadcast frames circulate forever (a *broadcast storm*). STP keeps every physical link but
blocks just enough ports to turn the network into a tree:

- every switch starts by believing it is the **root bridge**; trunk ports start **blocking** and
  access ports **listening**;
- the root bridge sends a **BPDU** every second from a separate thread;
- on each BPDU (destination `01:80:c2:00:00:00`) a switch updates the root bridge (the lowest
  bridge ID wins), its **path cost** to the root and its **root port**, and recomputes which ports
  are **designated** and which stay **blocked**;
- only blocked ports stop forwarding data, so the network ends up loop-free.

## Run

The switch runs inside a Mininet topology; the included checker builds it and runs the tests:

```bash
./checker/checker.sh
```
