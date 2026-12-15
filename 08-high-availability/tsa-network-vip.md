# TSA(db2haicu) 네트워크와 가상 IP

**한국어** | [English](./tsa-network-vip.en.md)

## 1. public / private network

- 네트워크 카드가 여러 개(eth0, eth1, ...)면 public network와 private network를 나눠서 정의할 수 있습니다.
- 카드가 하나뿐이면 public network만 씁니다.
- 클라이언트가 접속하는 가상 IP(VIP)는 **public network**에 둡니다.

## 2. HADR DB에 가상 IP 추가

db2haicu에서 HADR DB를 클러스터에 추가하고 나면 VIP를 만들지 묻습니다. 흐름은 아래와 같습니다.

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

- VIP와 subnet mask는 선택한 네트워크의 대역과 맞아야 합니다. 맞지 않으면 거부됩니다.
- VIP는 클라이언트 reroute 설정에 쓰는 주소와 같게 둡니다.

## 3. lssam으로 만들어진 리소스 확인

root로 `lssam`을 실행하면 아래와 같은 리소스 그룹이 보입니다.

```
# 인스턴스 리소스 (노드별)
Online IBM.ResourceGroup:db2_db2inst1_linux01_0-rg Nominal=Online
    '- Online IBM.Application:db2_db2inst1_linux01_0-rs
        '- Online IBM.Application:db2_db2inst1_linux01_0-rs:linux01
Online IBM.ResourceGroup:db2_db2inst1_linux02_0-rg Nominal=Online
    '- Online IBM.Application:db2_db2inst1_linux02_0-rs
        '- Online IBM.Application:db2_db2inst1_linux02_0-rs:linux02

# HADR DB와 VIP: primary 쪽(linux01)만 Online
Online IBM.ResourceGroup:db2_db2inst1_db2inst1_HADRDB-rg Nominal=Online
    |- Online IBM.ServiceIP:db2ip_192_0_2_100-rs
        |- Online IBM.ServiceIP:db2ip_192_0_2_100-rs:linux01
        '- Offline IBM.ServiceIP:db2ip_192_0_2_100-rs:linux02
    '- Online IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs
        |- Online IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs:linux01
        '- Offline IBM.Application:db2_db2inst1_db2inst1_HADRDB-rs:linux02

# 네트워크 equivalency
Online IBM.Equivalency:db2_private_network_0
    |- Online IBM.NetworkInterface:eth1:linux02
    '- Online IBM.NetworkInterface:eth1:linux01
Online IBM.Equivalency:db2_public_network_0
    |- Online IBM.NetworkInterface:eth0:linux01
    '- Online IBM.NetworkInterface:eth0:linux02
```

VIP(ServiceIP)와 HADR DB 리소스가 같은 리소스 그룹에 묶여 있어서, takeover가 일어나면 VIP도 새 primary로 함께 옮겨 갑니다.
