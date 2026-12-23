



## ARP Spoofing / ARP Poisoning

Attacker sends forged ARP replies so victim and gateway map each other's IP to the attacker's MAC → MitM.
ARP has no authentication; hosts accept unsolicited replies.

Possible indicators:
* One host constantly sending ARP replies (often without matching requests)
* One IP address claimed by two different MACs (esp. the gateway IP)
* One MAC claiming multiple IPs
* Gateway MAC in `arp -a` suddenly changes
* Afterwards: victim traffic (TCP/HTTP/DNS) flows via the attacker's MAC; duplicate packets / retransmissions

Helper with Wireshark:
* `arp.opcode == 1` → request; `arp.opcode == 2` → reply
* Expert info: "Duplicate IP address detected for ... (also in use by ...)"
* `arp.duplicate-address-detected && arp.opcode == 2`
* `arp.opcode == 2 && eth.src == <suspicious MAC>` → all replies from the attacker
* `arp.src.proto_ipv4 == <gateway IP>` → check for more than one `arp.src.hw_mac`
* `arp.isgratuitous` → gratuitous ARP
* `eth.addr == <attacker MAC> && !arp` → what traffic is actually relayed through the attacker
* Statistics → Endpoints / Conversations (Ethernet) → host with unusual ARP volume

Mitigation:
* Dynamic ARP Inspection + DHCP Snooping on switches
* Static ARP entries for critical hosts (gateway)
* Monitoring: arpwatch, IDS (Snort/Suricata ARP rules)


## ARP Scanning

Can easily be detected using `arp.opcode` and seing that the ip count is going up. 


## ARP Cache & ARP-Poisoning-DoS

**ARP cache:** Local table IP → MAC (`arp -a` / `ip neigh`). Learned from ARP replies, no authentication → can be overwritten with forged replies.

**Attack flow:**
1. **ARP scan** → attacker builds a list of live hosts in the subnet
2. **Poison the router's cache** → attacker announces its own (or a fake) MAC for all live client IPs
3. **Poison the clients' caches** → attacker claims the gateway IP (e.g. `192.168.10.1`) to every client
→ Traffic is blocked in both directions (DoS), or relayed through the attacker (MitM)

**Indicators:**
* Burst of ARP requests from one host across the whole subnet (scan)
* One MAC claiming many / all client IPs in ARP replies
* Gateway IP (`192.168.10.1`) announced with a duplicate MAC to clients
* Victims: no responses, many TCP retransmissions

**Wireshark:**
* `arp.opcode == 1 && eth.src == <MAC>` → ARP scan
* `arp.opcode == 2 && eth.src == <MAC>` → forged replies
* `arp.duplicate-address-detected`
* `arp.src.proto_ipv4 == 192.168.10.1` → more than one MAC = gateway spoofed



## Questions 

- What is the ARP cache and how can it be corrupted?