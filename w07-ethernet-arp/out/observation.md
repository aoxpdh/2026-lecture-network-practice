# Week 07 Ethernet, ARP and Switching

## Task 1

- Sending a frame back out its ingress port puts a duplicate onto the same segment and can lead to repeated forwarding. A switch floods an unknown MAC within the LAN because the destination may be on another port. A router with no matching route has no next hop and drops the packet.
- The idle timeout can erase the entry for a quiet station that is still connected. Learning a source on a new port or seeing the old port go down gives more direct evidence.

## Task 2

- In an isolated Docker Ethernet network on my computer, the ARP table went from two entries to one after I cleared it and pinged one peer. The ping needed the MAC for `192.168.160.2`, so that entry returned first. For an off-link web server, ARP would resolve the local gateway's MAC and the server would have no entry of its own.
- The first request used `ff:ff:ff:ff:ff:ff`, so it reached all hosts on the test LAN. The matching reply used `02:42:c0:a8:a0:04`, so it was addressed to the requester only.
- The 60-second capture contained seven ARP frames, four requests and three replies. If each of N hosts generated the same observed workload, the extrapolation would be 7N frames per minute, or 7,000 for 1,000 hosts.

## Task 3

- The switch counts past source and non-broadcast destination appearances and evicts the cached MAC with the lowest count. It declines to learn an uncached source when the table is full and the source's count is no higher than the lowest cached count.
- On the same 48,954-frame trace, wasted deliveries fell from 323,380 with FIFO to 158,056 with least-active eviction and unconditional admission, then to 156,860 with selective admission. All three policies delivered 46,347 frames with zero misses.
- Deliberately exhausting the forwarding table can evict legitimate entries. That makes the switch flood subsequent frames to unknown destinations and can expose traffic on unintended ports. A per-port limit on learned MAC addresses can reduce the impact.
