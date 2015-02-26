### kdiff3를 merge tool로 사용하기
kdiff3는 다양한 플랫폼에서 사용가능한 툴입니다. 원래 mac이나 linux는 vim을 사용해서 충분히 충돌을 해결할 수 있는데, 윈도우에는 마땅한 도구가 없어서 찾아보던 차에 발견한 kdiff3입니다.

* 다운로드 링크: http://sourceforge.net/projects/kdiff3/files/kdiff3/0.9.98/

#### 기본 용어 설명
* LOCAL: 내가 작업한 내용들
* BASE: LOCAL과 리모트의 공통 조상
* REMOTE: 일반적으로 다른 개발자가 작업한 내용들

#### git 환경 설정 하기
git 콘솔에서 다음 명령을 입력하여 git의 환경 설정을 엽니다.
``` bash

```