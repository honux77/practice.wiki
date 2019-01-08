# conda 간단 사용법

## 설치

적당한 버전을 홈페이지에서 다운받아 설치한다.

[미니콘다 바로가기](https://conda.io/miniconda.html)

## 버전 확인 및 업데이트

```bash
conda --version
conda update conda
```

## 환경 만들기

```bash
conda create -n myenv python=3.5 [패키지이름]
```

## 설치된 환경 확인

```bash
conda env list
conda info --envs
```

현재 적용중인 환경에는 *이 붙어 있다.

## 적용

- windows: `activate myenv`
- mac: `source activate myenv`

## 추가 패키지 설치

```bash
conda install -n myenv scipy
```

## 적용환경에서 나오기

```bash
source deactivate
```

## 환경 설정 삭제

```bash
conda remove -n myenv --all
```

### 참고 문서

https://conda.io/docs/user-guide/getting-started.html#
