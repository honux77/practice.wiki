# tmux shortcuts & cheatsheet
## 기본 명령

1. tmux 시작:

    tmux new -s session_name

2. tmux 연결 끊기 (끊어도 살아있고 수행하던 명령어도 계속 수행됨):
    
    ctrl + b, ctrl +d

3. 살아있는 세션 보기:

    tmux ls

4. 세션에 재접속:

    tmux a -t session_name

5. 세션 죽이기

   tmux kill-session -t session_name

## 세션 접속 중 사용가능 명령
  
6. 윈도우 추가 

    ctrl + b, c

7. 윈도우간 이동

    ctrl + b, 숫자키

8. 윈도우 이름 바꾸기

    ctrl + b, 컴마키(,)

9. 윈도우 닫기

    ctrl + b, &