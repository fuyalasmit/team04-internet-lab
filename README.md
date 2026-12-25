# team04 — Internet and Intranet Lab (BCT, IOE Pulchowk)

Group repository for the Internet and Intranet Laboratory. Each lab keeps its configuration files and report in its own folder.

## Members

| Name | Roll number |
|---|---|
| Aadesh Manandhar | 079BCT001 |
| Asmit Phuyal | 079BCT024 |
| Divas Poudel | 079BCT038 |

## Lab environment

| Machine | Hostname | Host-only IPv4 | Host-only IPv6 | RAM | Role |
|---|---|---|---|---|---|
| VM1 | ns1.team04.bct.lab | 192.168.56.10 (+ .20 web, .30 mail) | 2001:db8:56::10 (+ ::20, ::30) | 3 GB | primary DNS, web stack, Docker, mail, CMS, Squid |
| VM2 | ns2.team04.bct.lab | 192.168.56.11 | 2001:db8:56::11 | 1 GB | secondary DNS, second mail domain, test client |
| Laptop | — | 192.168.56.1 | 2001:db8:56::1 | — | browser, Thunderbird, Wireshark, Packet Tracer, draw.io |

- Lab domain: `team04.bct.lab` (second mail domain: `team04b.bct.lab`)
- Host: Apple Silicon laptop, VirtualBox 7.2.24, host-only network `HostNetwork` (192.168.56.0/24, vmnet)
- Guests: Ubuntu Server 26.04.1 LTS ARM64, two adapters each: `enp0s8` = NAT, `enp0s9` = host-only

## Layout

| Folder | Lab |
|---|---|
| `lab0-setup/` | Lab 0: environment setup |
| `lab1-dns/` | Lab 1: DNS server (BIND9) |
| `lab2-web/` | Lab 2: web stack and project website |
| `lab3-docker/` | Lab 3: AJAX, REST API and Docker hosting |
| `lab4-mail/` | Lab 4: e-mail server |
| `lab5-cms/` | Lab 5: CMS intranet portal |
| `lab6-proxy/` | Lab 6: proxy and load balancing |
| `lab7-pt/` | Lab 7: intranet design in Packet Tracer |
| `lab8-design/` | Lab 8: network design, BoQ and estimate |
