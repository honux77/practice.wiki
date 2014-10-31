### CentOS7 방화벽 해제하기
centOS7 부터 기본 방화벽이 firewalld로 변경되었다.
* 방화벽 상태보기
```bash
$ sudo systemctl status filrewalld
```
* 방화벽 멈추기
```bash
$ sudo systemctl stop firewalld
```
* 방화벽 재시작하기 
```bash
$ sudo systemctl mask firewalld
```

### CentOS ipv6 해제하기
먼저 /etc/sysctl.conf를 편집한다.
```bash
$ sudo vi /etc/sysctl.conf
```

다음 내용을 추가한다.

    net.ipv6.conf.all.disable_ipv6 = 1

특정 네트워크 어댑터만 설정을 바꾸려면 (예: eno16777736 장치라면)

    net.ipv6.conf.eno16777736.disable_ipv6 = 1

다음 명령으로 설정을 반영한다.
``` bash
$ sysctl -p
```






