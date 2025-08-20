🛡️ XDP + eBPF + TC DoS Guard Wiki

This wiki documents how to compile, load, verify, and test the XDP + TC
eBPF programs that mitigate UDP floods and TCP SYN floods.

------------------------------------------------------------------------

📌 Overview

-   XDP program: xdp_dos_guard
    -   Runs at NIC driver level (before kernel stack).
    -   Drops all UDP packets except port 53 (DNS).
    -   Rate-limits TCP SYN packets per source IP.
-   TC ingress program: tc_dos_guard
    -   Runs after XDP, at TC ingress hook.
    -   Enforces the same protections (backup in case XDP is not
        supported).
    -   Uses shared logic for SYN flood rate limiting.

Both programs maintain per-CPU stats and SYN-tracking maps.

------------------------------------------------------------------------

⚙️ Prerequisites

On Ubuntu/Debian:

    sudo apt update
    sudo apt install -y clang llvm gcc make iproute2 libbpf-dev linux-headers-$(uname -r) bpftool

------------------------------------------------------------------------

🔨 Compilation

    # For x86_64:
    clang -O2 -g -Wall -target bpf -D__TARGET_ARCH_x86   -c xdp_dos_guard.c -o xdp_dos_guard.o

    clang -O2 -g -Wall -target bpf -D__TARGET_ARCH_x86   -c tc_dos_guard.c -o tc_dos_guard.o

------------------------------------------------------------------------

🚀 Loading Programs

XDP

    # Native mode (if supported by NIC driver):
    sudo ip link set dev ens160 xdp obj xdp_dos_guard.o sec xdp

    # Fallback (generic mode):
    sudo ip link set dev ens160 xdpgeneric obj xdp_dos_guard.o sec xdp

TC ingress

    sudo tc qdisc add dev ens160 clsact
    sudo tc filter add dev ens160 ingress bpf da obj tc_dos_guard.o sec tc

------------------------------------------------------------------------

🔍 Verification

Show loaded programs

    sudo bpftool prog show

You should see entries like:

    761: xdp  name xdp_dos_guard ...
    765: sched_cls  name tc_dos_guard ...

Show net attachments

    sudo bpftool net

------------------------------------------------------------------------

📊 Maps and Stats

Each program creates two maps:

-   stats (percpu_array): counters
    -   Key 0: passed packets
    -   Key 1: dropped UDP
    -   Key 2: dropped SYN (rate-limited)
-   syn_rl (lru_hash): tracks SYN timestamps per source IP

Identify maps

    sudo bpftool map show

Look for maps linked to xdp_dos_guard or tc_dos_guard.

Dump counters

    # Example if stats map has ID 14:
    sudo bpftool map dump id 14

Reset counters

    for k in 0 1 2; do
      sudo bpftool map update id 14     key $(printf "%08x" $k | sed 's/../& /g')     value 00 00 00 00 00 00 00 00
    done

------------------------------------------------------------------------

🧪 Testing

UDP flood

    hping3 -2 -p 19000 -i u100 <SERVER_IP>    # dropped
    hping3 -2 -p 53    -i u100 <SERVER_IP>    # passed

Check stats:

    sudo bpftool map dump id <XDP_stats_map_id>

TCP SYN flood

    for i in $(seq 1 50); do
      nc -z -w1 <SERVER_IP> 22; done

Drops should be visible in drop_syn_rl counter.

------------------------------------------------------------------------

🛠️ Cleanup

    # XDP
    sudo ip link set dev ens160 xdp off || sudo ip link set dev ens160 xdpgeneric off

    # TC
    sudo tc filter del dev ens160 ingress
    sudo tc qdisc del dev ens160 clsact

------------------------------------------------------------------------

🔄 Persistence (systemd)

Create /etc/systemd/system/ebpf-dos-guard.service:

    [Unit]
    Description=eBPF DoS Guard
    After=network.target

    [Service]
    Type=oneshot
    ExecStart=/sbin/ip link set dev ens160 xdp obj /root/xdp_dos_guard.o sec xdp
    ExecStart=/sbin/tc qdisc add dev ens160 clsact
    ExecStart=/sbin/tc filter add dev ens160 ingress bpf da obj /root/tc_dos_guard.o sec tc
    RemainAfterExit=yes

    ExecStop=/sbin/ip link set dev ens160 xdp off
    ExecStop=/sbin/tc qdisc del dev ens160 clsact

    [Install]
    WantedBy=multi-user.target

Enable:

    sudo systemctl enable ebpf-dos-guard
