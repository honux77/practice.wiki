OSX + IntelliJ 환경에서 기존에 만들어진 maven 스프링 프로젝트를 가져와서 실행하는 방법에 대해 설명한다.

1. 먼저 intelliJ를 다운받아서 설치한다.
https://www.jetbrains.com/idea/download/

2. JDK 1.7 설치
2015년 3월 현재 대부분의 웹 프로젝트는 JDK 1.7을 바탕으로 동작하고 있는 것 같다. 1.7을 선택하자.
링크에서 다운받아서 더블 클릭하면 잘 설치된다.
* 설치링크: http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

3. tomcat 설치
* 다운로드 링크: http://apache.tt.co.kr/tomcat/tomcat-7/v7.0.59/bin/apache-tomcat-7.0.59.zip 
* 다운받은 파일의 압축을 풀고 적당한 다른 디렉토리로 옮기면 끝 
* 잘 모르겠으면 아래 명령을 참고하자
```
$ cd     #home directory 로 이동
$ mkdir dev; cd dev
$ unzip ~/Downloads/apache-tomcat-7.0.59.zip
``` 
4. 프로젝트 다운로드 
github등에서 원하는 메이븐 프로젝트를 다운받는다. 없을 경우 아래 샘플을 받아보자.
저장소 주소: https://github.com/honux77/jwp-qna
git  도구는 터미널에서 명령으로 입력해도 좋고, Source Tree나 intelliJ 자체 기능을 사용해도 된다.

5. 메이븐 새로 고침
intelliJ오른쪽 탭에 Maven Project 탭이 있는데 새로 고침을 한 번 해 준다.
왼쪽의 프로젝트 익스플로러에 빨간 줄이 안 생기는지 확인해 보자.

6. 톰캣 설정
IntelliJ 메뉴의 run- edit configuration 을 선택한다. + 를 누르고 -  tomcat server - local 을 선택 후 새로 이름을 지어주자.
‘jwp-qna-tomcat’ 으로 정했다.

탭 중에 Deployment 탭에서 + 를 누르고 qna:war exploded 선택. 끝

7. 실행 
기본 브라우져가 열리고 잘 보인다면 성공. 그렇지 않다면 … 
로그를 잘 보고 에러를 처리하자.

