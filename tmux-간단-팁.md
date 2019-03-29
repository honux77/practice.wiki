# tmux 간단 팁

- tmux: screen, byobu와 더불어 많이 사용하는 세션 관리 프로그램
- 작업을 하다 SSH가 끊어져도 작업이 중단되지 않는다.
- 여러 명이 동시에 같은 창에서 작업을 할 수 있다. (원격 짝 프로그래밍? 가능)

## 설치

```
# ubuntu
sudo apt install tmux
# mac
brew install tmux
```

## 시작, 창 생성, 종료

- tmux new -s <세션이름> 명령으로 실행
- exit 또는 `ctrl` + d 로 종료
- 새 창 생성: ctrl + b, ctrl + c
- 창 간 이동: ctrl + 번호 
- 창 이름 변경: ctrl + b, ctrl + comma 
- 세션 유지한 체 종료하기: ctrl + b, ctrl + d

## 세션 보기 및 연결

- 세션 보기: tmux ls
- 세션 연결: tmux a -t <세션이름>

## 세션 죽이기

- tmux kill-session -t <세션이름>

## 스크롤
- tmux에서는 놀랍게도 평범하게는 창이 스크롤 되지 않는다! 
- ctrl + b, [ 누른 후에 스크롤 가능 (방향키, 페이지업다운) 
- 스크롤 종료를 위해서는 q를 누른다.

```
cd 
ls *
# 스크롤 해 보자.
``` 

## 창 나누기 (pane)

- 세로: ctrl + b, "
- 가로: ctrl + b, %
- 이동 1: ctrl + b, q
- 이동 2: ctrl + b, 화살표

## 창 크기 조절

- ctrl + b, : 입력 후

: resize-pane -L 10 
(L, R, U, D도 가능) 


## 참고 링크 

- https://gist.github.com/MohamedAlaa/2961058
- https://edykim.com/ko/post/tmux-introductory-series-summary/