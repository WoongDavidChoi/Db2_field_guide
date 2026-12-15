# HADR 네트워크 처리량 테스트 (python socket + dd)

**한국어** | [English](./hadr-network-throughput-test.en.md)

HADR standby의 catchup이 느릴 때, Db2 문제인지 **서버 사이 네트워크 자체가 느린지** 먼저 가려야 합니다.
Db2를 거치지 않고 순수하게 TCP로 데이터를 보내 보면 바로 확인할 수 있습니다. 추가 도구 설치 없이 python3와 dd만 씁니다.

## 1. 받는 쪽(standby): 포트를 열고 받은 데이터를 버리기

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

포트(여기서는 50058)는 HADR 포트와 겹치지 않는 빈 포트를 쓰고, 방화벽에서 열려 있는지 확인합니다.

## 2. 보내는 쪽(primary): dd로 데이터를 보내기

bash의 `/dev/tcp/<host>/<port>`로 바로 TCP 연결을 만들어 0으로 채운 데이터를 보냅니다.

```
dd if=/dev/zero bs=65536 count=16000 status=progress > /dev/tcp/<standby host>/50058
```

## 3. 결과 비교 예

primary에서 두 standby로 각각 같은 크기(약 1GB)를 보낸 결과입니다.

```
# principal standby로
1048576000 bytes (1.0 GB, 1000 MiB) copied, 0.983061 s, 1.1 GB/s

# auxiliary standby로
806551552 bytes (807 MB, 769 MiB) copied, 115 s, 7.0 MB/s
```

principal standby로는 1.1GB/s인데 auxiliary standby로는 7MB/s밖에 나오지 않았습니다.
Db2를 거치지 않은 테스트에서 이미 이만큼 차이가 나므로, auxiliary standby의 catchup이 느린 원인은 **네트워크 구간**이라고 판단할 수 있었습니다.
