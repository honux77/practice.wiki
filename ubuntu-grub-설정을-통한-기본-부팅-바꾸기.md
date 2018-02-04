https://askubuntu.com/questions/52963/how-do-i-set-windows-to-boot-as-the-default-in-the-boot-loader

링크 참조해서 정리할 것 
## 마지막 부팅을 기억하는 방법 (권장)

### /etc/default/grub 편집
root 권한이 있어야 가능 
```
GRUB_DEFAULT=saved #기존 항목 변경
GRUB_SAVEDEFAULT=true #새로 추가 
```

## 수동 설정 방법 
아래처럼 바꾸면 됨. 단 ""안의 항목은 grub 파일에서 내용을 찾은 후에 붙여넣기 할 것 
```
GRUB_DEFAULT="Windows NT/2000/XP (loader) (on /dev/sda1)"
```

### 변경 적용하기 
아래 명령을 꼭 수행해야 적용된다
```
sudo update-grub
```