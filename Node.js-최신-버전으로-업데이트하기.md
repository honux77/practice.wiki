#  Node.js 최신 버전으로 업데이트하기

## windows, mac

- 그냥 [다운로드 페이지](https://nodejs.org/en/download/) 를 통한 설치가 가장 쉽고 편하다. 

## Ubuntu

중간에 오류가 발생할 경우 메시지를 꼼꼼히 읽고 에러 메시지로 구글링해서 해결하자. 잘 모를 경우 `sudo` 명령을 사용하면 해결되는 경우가 많다.

```bash
node -v
npm cache clean -f
npm install -g n
sudo n stable
```


