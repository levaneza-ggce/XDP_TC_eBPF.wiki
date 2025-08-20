XDP (eXpress Data Path)

Runs at the earliest point — in the NIC driver (before kernel networking stack).

Super-fast: packets don’t even enter the kernel if you drop them here.

Typical use cases:

DDoS mitigation → Drop unwanted traffic (UDP floods, SYN floods) before it hits the stack.

Firewall / ACLs → Source/destination IP filtering, port blocking.

Load balancing → Redirect packets to different backend NIC queues or hosts.

Packet steering → Send packets to a different interface or CPU core.

Telemetry → Count packets/bytes, export to Prometheus/Grafana.

Custom protocol detection → Filter out ICMP echo, unusual UDP floods, etc.

TC (Traffic Control with eBPF)

Runs at ingress/egress hooks of the Linux network stack (after XDP, before IP tables).

More flexible than XDP because the kernel stack is available.

Typical use cases:

QoS / Rate Limiting → Implement token bucket filters (TBF) or priority queues.

Traffic shaping → Limit bandwidth for certain IPs/ports.

Encapsulation/Decapsulation → Implement custom tunneling (GRE, VXLAN-like).

Header rewriting → NAT, DSCP marking, VLAN tagging.

Advanced observability → Full flow monitoring, TCP/UDP latency measurement.

Policy enforcement → e.g., “only allow SSH from subnet X, drop others.”


