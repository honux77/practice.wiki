# python에서 virtualenv 사용하기
virtualenv 를 사용하면 프로젝트별로 패키지를 따로 설정할 수 있어, 패키지가 꼬여서 발생하는 문제를 줄여줄 수 있다.

## 설치
``` bash
$ pip install --upgrade pip 
$ pip install virtualenv
```

## 셋업
```bash
$ virtualenv myenv #기본사용법
$ virtualenv -p /usr/bin/python2.7 myenv #인터프리터지정
```

## 사용
```bash
$ source myenv/bin/activate
$ pip install PACKAGE_NAME
$ pip freeze > requirement.txt
$ pip install -r requirement.txt
$ deactivate
```
## Reference
https://python-guide-kr.readthedocs.io/ko/latest/dev/virtualenvs.html#virtualenv 