# 우분투 18.04에 postgreSQL 11 설치하기

## quick guide

### 설치 

```bash
sudo apt update -y
sudo apt install postgresql postgresql-contrib
```

### 실행 확인 관리자 접속

- postres 계정은 도메인 소켓 인증을 사용하므로 로컬에서 패스워드 없이 로그인 가능하다.

```
# 리눅스 계정 전환
sudo -i -u postgres 
# 클라이언트 접속
psql 
\q
```

### 사용자 및 디비 생성

- 사용자와 디비 생성

```
# id 입력 (honux), superuser가 아닌걸로 추천
$ createuser --interactive

# 이어서 디비 생성 -O 옵션으로 소유자 지정
$ createdb -O honux honuxdb

# 패스워드 변경은 명령어 또는 SQL 두가지 모두 가능
$ psql 
psql> \password crong7
# ALTER USER crong7 with password '와이파이&'
\q
```

### 서버 재시작 및 접속 확인

```
sudo systemctl restart postgresql
psql -h 127.0.0.1 -U crong7 crong7db -W
#패스워드 입력
```

### 외부 접속 허용하기

- `/etc/postgresql/10/main` 의 두 파일 수정 필요 
- 수정 후 서버 재시작

```
sudo -i
cd /etc/postgresql/10/main
vi postgresql.conf
```
listen_addresses 부분을 아래처럼 고친다. 

> listen_addresses = '*'

```
vi pg_hba.conf
```

"host    all             all             127.0.0.1/32            md5" 이 부분을 아래처럼 고친다.

> host    all             all             0.0.0.0/0            md5

## 요점

- 설치시에 기본으로 리눅스 사용자 postgres가 생긴다.
- 보통 postgres는 리눅스 사용자 = 디비 사용자 = 디비이름으로 정해진다.
- 리눅스 사용자를 굳이 생성할 필요는 없고, 디비 사용자와 디비 이름이 같을 필요는 없다. 
- 외부 접속 허용이 필요하다.

## 참고링크

- https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04
- https://bosnadev.com/2015/12/15/allow-remote-connections-postgresql-database-server/