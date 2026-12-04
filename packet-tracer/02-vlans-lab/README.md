# 02 - VLANs

One 2960 switch, four PCs, two VLANs. All PCs share the subnet 192.168.10.0/24 to show that the VLANs separate them on layer 2.

| PC  | Port  | VLAN       | IP address    |
|-----|-------|------------|---------------|
| PC0 | Fa0/1 | 10 (SALES) | 192.168.10.10 |
| PC1 | Fa0/2 | 10 (SALES) | 192.168.10.11 |
| PC2 | Fa0/3 | 20 (IT)    | 192.168.10.12 |
| PC3 | Fa0/4 | 20 (IT)    | 192.168.10.13 |

## Commands used

```
vlan 10
 name SALES
vlan 20
 name IT
interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
show vlan brief
```

## Result

- Before: PC0 can ping all PCs (all ports in VLAN 1)
- After: PC0 reaches PC1 only, PC2 and PC3 time out

![Ping before](02-ping-before.png)

![VLAN overview](03-show-vlan-brief.png)

![Ping after](04-ping-after.png)
