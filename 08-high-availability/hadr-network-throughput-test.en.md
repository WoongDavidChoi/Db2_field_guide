# HADR Network Throughput Test (python socket + dd)

[한국어](./hadr-network-throughput-test.md) | **English**

When an HADR standby catches up slowly, first find out whether Db2 is the problem or **the network between the servers is simply slow**.
Sending data over plain TCP, without Db2 involved, answers that quickly. It needs only python3 and dd, with nothing extra to install.

## 1. Receiver (standby): open a port and discard what arrives

```
python3 -c "
import socket
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('', 50058))
s.listen(1)
conn, _ = s.accept()
while conn.recv(65536): pass
"
```

Use a free port (50058 here) that does not collide with the HADR ports, and make sure the firewall allows it.

## 2. Sender (primary): send data with dd

bash's `/dev/tcp/<host>/<port>` opens a TCP connection directly; dd sends zero-filled data through it.

```
dd if=/dev/zero bs=65536 count=16000 status=progress > /dev/tcp/<standby host>/50058
```

## 3. Example results

The primary sent the same amount of data (about 1 GB) to each of two standbys.

```
# to the principal standby
1048576000 bytes (1.0 GB, 1000 MiB) copied, 0.983061 s, 1.1 GB/s

# to the auxiliary standby
806551552 bytes (807 MB, 769 MiB) copied, 115 s, 7.0 MB/s
```

The principal standby got 1.1 GB/s, but the auxiliary standby only 7 MB/s.
Because the gap was already that large without Db2 in the picture, we could conclude that the slow catchup on the auxiliary standby was caused by **the network path**.
