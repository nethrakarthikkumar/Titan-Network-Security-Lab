# Titan Network Security Lab

Hands-on Layer 2 attack and defence lab using VirtualBox, a Linux bridge and Kali.

**Status:** in progress. Lab built and connectivity verified.

## Topology

```mermaid
graph LR
  K["Kali (attacker)<br>10.0.0.10/24"] ---|kali-net / enp0s8| S["Lab-Switch<br>Debian 13, br0"]
  S ---|enp0s9 / victim-net| V["Victim<br>10.0.0.20/24"]
```

| VM | Role | RAM | CPUs |
|---|---|---|---|
| Kali Linux | Attacker | 2 GB | 2 |
| Lab-Switch | Linux bridge | 1 GB | 1 |
| Victim | Target host (Debian) | 512 MB | 1 |

The lab uses VirtualBox internal networks. The switch VM also has a NAT adapter for installing packages, which is not part of the bridge.

## Switch configuration

`/etc/network/interfaces` (bridge section):

```
auto br0
iface br0 inet manual
    bridge_ports enp0s8 enp0s9
    bridge_stp off
    bridge_fd 0
```

## Verification

- Both bridge ports are in the `forwarding` state, including after a reboot
- Kali to Victim ping: 4/4 replies, 0% packet loss
- Baseline MAC table: Kali learned on `enp0s8`, Victim on `enp0s9`

### Evidence

**Bridge ports forwarding**

![Bridge ports forwarding](screenshots/01-bridge-forwarding.jpeg)

**Kali to Victim ping**

![Successful ping](screenshots/02-ping-success.jpeg)

**Baseline MAC table**

![Baseline MAC table](screenshots/03-baseline-mac-table.jpeg)

## Troubleshooting: why not EVE-NG?

I first tried EVE-NG in VirtualBox on an AMD Windows laptop. Nested virtualization was unavailable, and `msinfo32` showed Windows virtualization-based security running. Initial changes did not stop it. Rather than weaken the laptop's security further, I restored the protections and redesigned the lab so it needs no nested virtualization.

**Trade-off:** live attacks run against a Linux bridge, not a Cisco switch.

## Roadmap

- [x] Build the lab
- [x] Record the baseline
- [ ] MAC flooding test and defence
- [ ] ARP spoofing and rogue DHCP, with defences
- [ ] Equivalent Cisco defences in Packet Tracer
- [ ] Firewall and VPN
- [ ] Mini SOC
- [ ] Self-defending network

## Ethics

All testing is performed only inside my own isolated virtual lab.
