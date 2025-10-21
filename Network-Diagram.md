## Naming Convention

All devices are named under the format `lllldddd`
- `l` : lowercase letter (a-z)
- `d` : digit (0-9)

- First three letters : **Device role** (e.g. `hypervisor -> hyp`, `firewall node -> fwn`)
- Fourth letter : **Infrastructure section** (e.g. `student -> s`, `underlying infrastructure -> u`)
- First two numbers : **Group ID** (11 in our case)
- Last two numbers : **Serial ID** (incremental identifier, starting from 01 and up)

> For example, the machine named `hyps1102` refers to student group 11's second hypervisor.

## IP Addressing

- Firewall :
  - WAN : 172.31.90.11
  - MGM (LAN in pfsense) : 172.31.80.211
  - VmNet (OPT2 in pfsense) : 10.11.0.254

- Hypervisor 1 : 
  - MGM : 172.31.80.11 (web interface on port 8086)