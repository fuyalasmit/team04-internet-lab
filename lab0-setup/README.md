# Lab 0 · Lab environment setup

**Group** team04  
**Members** Aadesh Manandhar (079BCT001), Asmit Phuyal (079BCT024), Divas Poudel (079BCT038)  
**Date** 25 December 2026  
**Repository** [team04-internet-lab](https://github.com/fuyalasmit/team04-internet-lab)

## 1. Objective

Prepare two ARM64 Linux VMs with fixed IPv4 and IPv6 addresses on a private lab network, Internet access over a separate adapter, and SSH access from the laptop. Verify Docker Engine, Docker Compose and the firewall on VM1. Record the network configuration and verification evidence for subsequent labs.

## 2. Theory

UTM's Shared mode provides outbound Internet access through the host. The separate Host Only network connects the two VMs and the laptop. Its interfaces carry fixed lab addresses and have no default gateway, so Internet traffic follows the default route on the shared adapter. Stable addresses give DNS, web and mail clients consistent endpoints. IPv4 and IPv6 operate on the same private segment.

SSH provides authenticated remote administration. Docker runs containers as processes isolated from one another while sharing the guest's Linux kernel. Each VM runs its own OS and kernel. Ubuntu's firewall is managed with UFW.

## 3. Setup

```text
                 Internet
                    |
          UTM Shared network (NAT)
           /                    \
    enp0s1                        eth0
    VM1 Ubuntu                    VM2 Kali
    enp0s2                        eth1
           \                    /
               UTM Host Only
                    |
               macOS bridge101
```

| Machine | Hostname | Shared IPv4 at test time | Host-only IPv4 | Host-only IPv6 |
| --- | --- | --- | --- | --- |
| VM1 · Ubuntu Server 26.04.1 LTS | `ns1.team04.bct.lab` | `192.168.64.6` | `192.168.56.10` | `2001:db8:56::10` |
| VM2 · Kali GNU/Linux Rolling 2026.3 | `ns2.team04.bct.lab` | `192.168.64.4` | `192.168.56.11` | `2001:db8:56::11` |
| macOS host · Apple Silicon | — | `192.168.64.1` (shared gateway) | `192.168.56.1` | `2001:db8:56::1` |

VM1 also carries `192.168.56.20` / `2001:db8:56::20` for web and `192.168.56.30` / `2001:db8:56::30` for mail. The lab subnets are `192.168.56.0/24` and `2001:db8:56::/64`.

## 4. Procedure

1. Verified the UTM Shared and Host Only adapters. Checked the guest addresses with `ip -br a` and the default IPv4 routes with `ip -4 route show default`.
2. Documented Ubuntu's active configuration as a [Netplan example](vm1-lab-config.yaml) and Kali's [NetworkManager profiles](vm2-networkmanager.txt). Checked that the hosts had distinct machine IDs and SSH host keys. Added Kali’s current hostname to its local `/etc/hosts` and verified that it resolves to `127.0.1.1`. The prior file is retained in the guest at `/etc/hosts.lab0-backup`.
3. Logged in over the host-only network using `ssh -o HostName=192.168.56.10 ubuntu` and `ssh -o HostName=192.168.56.11 -o HostKeyAlias=192.168.64.4 kali`. The Kali command validates the host against the SSH key already trusted for its shared address.
4. Ran `ping -c2 -W 3 ubuntu.com` from each VM to check outbound IPv4 connectivity and DNS resolution. Used `ping -c2` and `ping -6 -c2` against the peer's lab addresses in both directions.
5. On VM1, checked the installed base packages (`git`, `curl`, `bind9-dnsutils`, `net-tools`, `ufw`, `tree`), ran Docker's locally cached `hello-world` image, and checked the Compose version and UFW service state.
6. Recorded the planned [laptop hosts entries](laptop-hosts.txt) for use before Lab 1 DNS is configured. The macOS hosts file still needs these entries if lab names are to resolve locally.

## 5. Results

The PNGs are rendered from the [live SSH transcripts](verification-output.txt). Each shows the guest hostname and date. Together they cover every ping run for this report.

| Check | Result | Evidence |
| --- | --- | --- |
| Static lab addresses and laptop SSH | Both logins succeeded over the host-only network. VM1 had all six static lab addresses and VM2 had both planned addresses. | [Ubuntu](screenshots/01-ubuntu-network.png), [Kali](screenshots/02-kali-network.png) |
| Internet via Shared adapter | Both guests resolved `ubuntu.com` and received 2 of 2 replies. | [Ubuntu](screenshots/03-ubuntu-internet.png), [Kali](screenshots/04-kali-internet.png) |
| VM1 → VM2 | IPv4 and IPv6 each received 2 of 2 replies with 0% loss. | [Ubuntu to Kali](screenshots/05-ubuntu-to-kali.png) |
| VM2 → VM1 | IPv4 and IPv6 each received 2 of 2 replies with 0% loss. | [Kali to Ubuntu](screenshots/06-kali-to-ubuntu.png) |
| Docker on VM1 | The container printed `Hello from Docker!`. Docker Compose reported `v5.8.1`. | [Docker](screenshots/07-ubuntu-docker.png) |
| UFW on VM1 | The service was active and enabled. SSH access worked. Listing the OpenSSH rule with `sudo ufw status` requires guest administrator authentication. | [UFW service check](screenshots/08-ubuntu-firewall.png) |
| VM snapshots | The existing disk metadata showed a `suspend` entry on each VM. The installed UTM CLI and the running VM’s action menu offered no named snapshot command. A `Lab 0 done` checkpoint is pending. | — |

Git and Cisco Packet Tracer 9.0.0 were present on the laptop. The manual calls for Packet Tracer 9.0.1. Wireshark, Thunderbird and draw.io desktop were unverified. The manual's 3–5 minute narrated recording remains for a group member to record.

## 6. Problems faced and how they were solved

- The laptop's `ubuntu` SSH alias tried `ubuntu.local`, which failed to resolve. The static lab address worked when passed as an SSH `HostName` override.
- The original repository configuration described two VirtualBox Ubuntu guests. The running lab uses UTM and a separate Kali installation for VM2. The repository now records the actual interfaces and the NetworkManager profile used by VM2.
- The Ubuntu SSH account required interactive sudo for the firewall rules. Service state and a successful SSH connection provided partial verification.

## 7. Conclusion

The two VMs can reach the Internet and each other over the expected networks. Both accept SSH from the laptop over their static lab addresses, and Docker and Compose work on VM1. The dual-stack host-only network is ready for Lab 1.

## 8. Answers to the viva questions

1. **Why does a server need a static IP address?** DNS records, clients and firewall rules can use a stable destination. Otherwise a DHCP lease change can leave those references pointing at the wrong address.
2. **What is the difference between a virtual machine and a container?** A VM runs its own kernel on virtual hardware. A container shares the machine's kernel and isolates the application and its dependencies.
3. **What does `netplan try` do that `netplan apply` does not?** It applies changes temporarily and asks for confirmation. If confirmation times out, it attempts to revert the changes, which helps when changing the configuration over SSH.
4. **Why must SSH be allowed before enabling the firewall?** A default deny rule can block new SSH connections and leave the administrator unable to reconnect remotely.

## References

- *Internet and Intranet Laboratory*, BCT, IOE Pulchowk Campus, Lab 0 (pp. 5–7) and Appendix C (pp. 36–37).
- [Team 04 repository and environment overview](../README.md)
