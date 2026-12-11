# iptables Firewall Lab Redo · Part B

I configured the router container's firewall to protect the internal network while letting internal hosts ping external hosts. In my tests, the external host received no replies from the internal host and received both replies from the router. The internal host also received both replies from the external host.

## Lab setup

I revisited Part B of my CSCI262 firewall lab in one Linux VM running Docker. The router container connected the external network (`10.9.0.0/24`, `eth0`) and the internal network (`192.168.60.0/24`, `eth1`). I applied the iptables rules on the router. The starting policy allowed all traffic.

The policy I wanted was to let internal hosts ping external hosts, let external hosts ping the router, and block other traffic forwarded between the two networks.

## Rules and reasoning

I initially considered dropping all forwarded ICMP traffic from the external network to the internal network. That would also block the replies needed by internal hosts when they ping external hosts. I allowed echo requests and replies in their respective directions, then set the default policy for traffic that reached the end of the `FORWARD` chain to `DROP`.

### Rule 1. Allow echo requests from internal hosts

```bash
iptables -t filter -A FORWARD -p icmp --icmp-type echo-request -i eth1 -o eth0 -j ACCEPT
```

**Why I chose it.** An internal host's ping starts with an ICMP echo request. I allowed those requests to be forwarded from `eth1` to `eth0` so they could reach the external host.

### Rule 2. Allow echo replies from external hosts

```bash
iptables -t filter -A FORWARD -p icmp --icmp-type echo-reply -i eth0 -o eth1 -j ACCEPT
```

**Why I chose it.** An internal host needs to receive the external host's echo replies to complete the ping. I allowed replies from `eth0` to `eth1`. An echo request in that direction falls through to the default drop policy.

### Rule 3. Drop other forwarded traffic by default

```bash
iptables -t filter -P FORWARD DROP
```

**Why I chose it.** Any forwarded packet that reaches the end of the chain is dropped. That includes an external host's echo request to an internal host. A ping addressed to the router itself is handled by the router's `INPUT` chain, whose policy remained `ACCEPT`.

## Verification

I checked the router's active policy with `iptables -L`, then ran these ping tests from the listed source containers.

| Check | Source | Command | Expected | Actual | Result | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| External host to internal host | `10.9.0.5` | `ping 192.168.60.5 -c 2` | No replies | 0 of 2 replies, 100% packet loss | Pass | [Figure 2](#figure-2-external-host-to-internal-host) |
| External host to router | `10.9.0.5` | `ping 10.9.0.11 -c 2` | Replies received | 2 of 2 replies, 0% packet loss | Pass | [Figure 3](#figure-3-external-host-to-router) |
| Internal host to external host | `192.168.60.6` | `ping 10.9.0.5 -c 2` | Replies received | 2 of 2 replies, 0% packet loss | Pass | [Figure 4](#figure-4-internal-host-to-external-host) |

These results cover the three ICMP cases above. The default drop policy is visible in the rules listing in Figure 1.

## Screenshots

### Figure 1. Rules configured on the router

![Router terminal showing the two ICMP forwarding rules and the default FORWARD policy of DROP](iptables-screenshots/01-router-rules.png)

### Figure 2. External host to internal host

![Ping from 10.9.0.5 to 192.168.60.5 showing zero replies and 100 percent packet loss](iptables-screenshots/02-external-to-internal.png)

### Figure 3. External host to router

![Ping from 10.9.0.5 to the router at 10.9.0.11 showing two replies and zero packet loss](iptables-screenshots/03-external-to-router.png)

### Figure 4. Internal host to external host

![Ping from 192.168.60.6 to 10.9.0.5 showing two replies and zero packet loss](iptables-screenshots/04-internal-to-external.png)
