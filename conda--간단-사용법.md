# conda 사용법

## 설치

적당한 버전을 홈페이지에서 다운받아 설치한다.

[미니콘다 바로가기](https://conda.io/miniconda.html)

## 버전 확인 및 업데이트

```bsh
conda --version
conda update conda
```

## zsh에서 conda가 실행되지 않는 경우

- 2019년 1월 현재 zsh을 사용할 경우 ~/.bash_profile의 내용 (아래 참고)을  ~/.zshrc에 붙여 넣는다. 
- 스크립트에서 base 부분을 내 환경으로 설정할 수도 있다.
- PS1 부분을 주석 처리하면 자동으로 conda 환경이 활성화되는 것을 막을 수 있다. 

```bash
# >>> conda init >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$(CONDA_REPORT_ERRORS=false '/miniconda3/bin/conda' shell.bash hook 2> /dev/null)"
if [ $? -eq 0 ]; then
    \eval "$__conda_setup"
else
    if [ -f "/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/miniconda3/etc/profile.d/conda.sh"
        CONDA_CHANGEPS1=false conda activate base
    else
        \export PATH="$PATH:/miniconda3/bin"
    fi
fi
unset __conda_setup
# <<< conda init <<<
```

## 비활성화하기

- 이전과 달리 터미널 실행시 conda가 기본 환경이 된다. 
- 시스템 파이썬 환경으로 돌아가려면 

```bash
conda deactivate
```

## 환경 만들기

```bash
conda create -n myenv python=3.7 [패키지이름]
```

## 설치된 환경 확인

```bash
conda info --envs
conda env list
```

현재 적용중인 환경에는 *이 붙어 있다.

## 적용

- windows: `activate myenv`
- mac: `conda activate myenv`

이전 버전에서는 `source`였으나 명령이 `conda`로 바뀌었다. 

## 추가 패키지 설치

```bash
conda install -n myenv scipy
```

## 적용환경에서 나오기

```bash
conda deactivate
```

## 환경 삭제

```bash
conda remove -n myenv --all
```

### 참고 문서

https://conda.io/docs/user-guide/getting-started.html#
