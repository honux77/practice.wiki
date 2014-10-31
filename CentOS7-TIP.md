### CentOS7 방화벽 해제하기
centOS7 부터 기본 방화벽이 firewalld로 변경되었다.
* 방화벽 상태보기
```bash
    systemctl status filrewalld
```
* 방화벽 멈추기
```bash
    systemctl stop firewalld
```
* 방화벽 재시작하기 
```bash
    systemctl mask firewalld
```

