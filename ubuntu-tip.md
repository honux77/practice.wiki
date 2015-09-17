### SSH 자동로그인 (윈도우 클라이언트)
* 준비물: [putty](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe), [puttygen](http://the.earth.li/~sgtatham/putty/latest/x86/puttygen.exe)

1. 다운받은 puttygen을 실행한다.
2. 'generate' 버튼을 클릭한 후 프로그램의 빈 공간에서 마우스를 열심히 흔들어 준다.
3. Save private key 버튼을 누르고 적당한 위치에 ppk 파일을 저장한다.
![](https://cloud.githubusercontent.com/assets/2168702/9939352/c535a1f2-5da4-11e5-8bd3-e4c5368403b9.PNG)
4. 위 그림에 보이는 퍼블릭 키에 해당하는 텍스트(텍스트박스안에 있는 긴 문자열) 전체를 ctrl+c로 메모장에 복사한다.
5. putty를 이용 리눅스에 접속한다. 아직 id와 password를 이용해서 접속해야 한다.
6. $HOME/.ssh/authorized_keys 파일을 열어 4번에서 복사한 텍스트를 붙여 넣는다. 디렉토리와 파일이 없을 경우 생성한다.
```bash
cd
mkdir .ssh
cd .ssh
vi authorized_keys
```
![](https://cloud.githubusercontent.com/assets/2168702/9939632/4132d7e2-5da6-11e5-8fe6-a6a573654edb.PNG)
7. putty 접속을 종료하고 다시 실행한다.
8. connection-ssh-Auth-Private key file - Browse 버튼을 클릭해서 3번에서 생성한 ppk 파일을 저장한다.
![](https://cloud.githubusercontent.com/assets/2168702/9939760/ebf6e3b2-5da6-11e5-9ee1-72ebc23b5cde.PNG)
9. 패스워드를 입력하지 않고 접속이 되는지 확인한다.
* ppk 파일이 접속을 위한 key 파일이므로 잘 보관해야 한다. 절대 클라우드 저장소에 업로드해서는 안 된다. 
