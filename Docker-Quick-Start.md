# 도커로 컨테이너 만들기 간단 실습

설명: 이 문서는 간단하게 MySQL8 이미지를 가져와서 새 사용자를 추가하고 이를 이미지로 만들어서 내 도커 허브에 push하는 실습 가이드이다.

## 사전 작업

- 도커허브(hub.docker.com) 회원 가입

## 이미지 확인

- 도커허브에서 mysql 공식 이미지를 확인한다. 
- <https://hub.docker.com/_/mysql> 를 꼼꼼하게 읽어보자.

## 도커 설치

- 도커 공식문서를 참조해서 각자 운영하는 PC 환경에 맞는 docker CLI를 설치한다.

## MySQL 이미지 실행하기

```
docker run --name mysql8 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=db1004 -d mysql
docker ps
```
mysql의 root pw를 `db1004` 로 설정하고 서버를 시작한다.

## 실행 확인

```
docker exec -it mysql8 /bin/bash
mysql -u root -p
```

정상적으로 동작한다면 mysql prompt를 확인할 수 있다.

## 추가 사용자 생성

```
create user 'scott'@'%' identified by 'tiger';
create database tigerdb;
grant all on tigerdb.* to 'scott'@'%' with grant option;
flush privileges;
```

## 외부 접속 확인

GUI 클라이언트 등을 이용해서 mysql에 정상 접속되는지 확인하자

## 현재 이미지 커밋하기

```
$ docker commit mysql8
sha256:f8411da...
```
성공하면 위에서 보이는 것처럼 sha256 체크섬을 확인할 수 있다.

## 이미지에 태깅하기


```
docker images
docker tag f841da <my-hub-id>/mysql8-scott
```

## 도커 로그인 및 push

```
docker login
docker push <my-hub-id>/mysql8-scott
```

이제 도커 허브에 가면 내 이미지를 볼 수 있다.

## 현재 컨테이너 중지 및 삭제

```
docker stop mysql8
docker rm mysql8
```

## 현재 이미지 삭제

```
docker images
docker rmi f841da 
```

이미지 체크섬을 이용해서 로컬에 저장된 이미지를 삭제할 수 있다.

## 만든 이미지 재활용하기

```
docker start --name mysql8a -p 3307:3306 -d <my-hub-id>/mysql8-scott
```

이렇게 만들면 3307 포트로 접속을 해야 한다.

<끝>