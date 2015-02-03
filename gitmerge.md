# vim을 이용해 git의 conflict를 해결하기
### 환경설정
``` bash
git config --global diff.tool vimdiff
git config --global merge.tool vimdiff
git config --global difftool.prompt false
git config --global alias.d difftool
```

### conflict가 발생했을 때
``` bash
$ git status 
$ git mergetool
```
### vimdiff 화면에서 merge하기
```
\# 아래쪽 창이 최종결과물
\# ctrl W + hjkl: 창간 이동
:diffget LO  #local 선택
:diffget RE  #remote 선택
:diffget BA #base 선택
```
### 저장하고 종료하고
```
:wqa! 
```
### orig파일 삭제하기 (이 과정은 안 해도 됩니다.)
```
$ rm *.orig
```

### 커밋하기
```
$ git commit
```