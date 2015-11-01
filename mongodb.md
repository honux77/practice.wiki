### mongodb 가이드
* Amazon 리눅스에 설치하기: https://docs.mongodb.org/manual/tutorial/install-mongodb-on-amazon/
* 우분투 리눅스에서 설치하기: http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/
```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get install mongodb-org
sudo service --status-all | grep mongo
sudo service mongodb status
```
* 접속 및 간단 테스트: http://docs.mongodb.org/manual/core/crud-introduction/
```
mongo
> show dbs;
local   0.078125GB
> use honux-test
switched to db honux-test
> db.honux.insert(
... {
... name: "Hoyoung",
... age: 40,
... groups: [ "developer", "gamer"]
... }
... )
> db.honux.find()
{ "_id" : ObjectId("55faf3a2b234ace44108b77c"), "name" : "Hoyoung", "age" : 40, "groups" : [  "developer",  "gamer" ] }
> db.honux.find( { age: { $lt: 65 }})
{ "_id" : ObjectId("55faf3a2b234ace44108b77c"), "name" : "Hoyoung", "age" : 40, "groups" : [  "developer",  "gamer" ] }
```

* 어드민 계정, 데이터베이스, 사용자 계정 만들기
```
use admin
db.dropuser('honux')
db.createUser(
  {
    user: "honux",
    pwd: "pass123$",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
use webdb
db.dropUser('webuser')
db.createUser(
  {
    user: "webuser",
    pwd: "pass567@",
    roles: [ { role: "userAdmin", db: "webdb" },
            { role: "readWrite", db: "webdb" },
        ]
  }
) 
```
* 외부 접속 허용 및 접속시 인증 활성화
    * /etc/mongod.conf 편집하여 bind_ip 앞에 #을 추가 주석처리한다.
    * auth=true앞의 #을 제거하여 인증을 활성화한다.
```
# bind_ip = 127.0.0.1
...
auth=true
```

* 서비스 재시작 및 재접속
```
sudo service mongod restart
mongo
> use webdb
switched to db webdb
> show tables
2015-09-18T02:25:34.278+0900 E QUERY    Error: listCollections failed: {
        "ok" : 0,
        "errmsg" : "not authorized on webdb to execute command { listCollections: 1.0 }",
        "code" : 13
}
> exit
mongo 127.0.0.1/webdb -u webuser -p
> show tables  
```