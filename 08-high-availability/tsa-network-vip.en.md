# TSA (db2haicu) Networks and the Virtual IP

[한국어](./tsa-network-vip.md) | **English**

## 1. Public and private networks

- With several network cards (eth0, eth1, ...) you can define a public network and a private network separately.
- With only one card, use the public network only.
- Put the virtual IP (VIP) that clients connect to on the **public network**.

## 2. Adding a virtual IP to the HADR database

After the HADR database is added to the cluster, db2haicu asks whether to create a VIP. The flow looks like this:

```
Do you want to configure a virtual IP address for the HADR database HADRDB? [1]
1. Yes
2. No
1
Enter the virtual IP address:
192.0.2.100
Enter the subnet mask for the virtual IP address 192.0.2.100: [255.255.255.0]
255.255.255.0
Select the network for the virtual IP 192.0.2.100:
1. db2_private_network_0
2. db2_public_network_0
Enter selection:
2
Adding virtual IP address 192.0.2.100 to the domain ...
Adding virtual IP address 192.0.2.100 to the domain was successful.
```

- The VIP and subnet mask must match the address range of the network you pick, otherwise they are rejected.
- Use the same address as the one in your client reroute setup.

## 3. Checking the created resources with lssam

Run `lssam` as root to see resource groups like these:

```
# Instance resources (one per node)
Online IBM.ResourceGroup:db2_db2inst1_linux01_0-rg Nominal=Online
    '- Online IBM.Application:db2_db2inst1_linux01_0-rs
        '- Online IBM.Application:db2_db2inst1_linux01_0-rs:linux01
Online IBM.ResourceGroup:db2_db2inst1_linux02_0-rg Nominal=Online
    '- Online IBM.Application:db2_db2inst1_linux02_0-rs
        '- Online IBM.Application:db2_db2inst1_linux02_0-rs:linux02

# HADR database and VIP: online only on the primary (linux01)
Online IBM.ResourceGroup:db2_db2inst1_db2inst1_HADRDB-rg Nominal=Online
    |- Online IBM.ServiceIP:db2ip_192_0_2_100-rs
        |- Online IBM.ServiceIP:db2ip_192_0_2_100-rs:linux01
        '- Offline IBM.ServiceIP:db2ip_192_0_2_100-rs:linux02
    '- Online IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs
        |- Online IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs:linux01
        '- Offline IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs:linux02

# Network equivalencies
Online IBM.Equivalency:db2_private_network_0
    |- Online IBM.NetworkInterface:eth1:linux02
    '- Online IBM.NetworkInterface:eth1:linux01
Online IBM.Equivalency:db2_public_network_0
    |- Online IBM.NetworkInterface:eth0:linux01
    '- Online IBM.NetworkInterface:eth0:linux02
```

The VIP (ServiceIP) and the HADR database resource are in the same resource group, so on a takeover the VIP moves to the new primary together with the database.
