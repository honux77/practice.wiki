참고링크: https://beomi.github.io/2017/07/10/Ubuntu-Locale-to-ko_KR/

이전 버전에서도 정상 동작합니다만 일단 18.04 기준입니다.
간단히 명령어만 요약했습니다. 자세한 내용은 버미님 블로그 글을 참고하세요.

# 먼저 업데이트부터 

```bash
sudo apt update
sudo apt upgrade #커널 업데이트시 재부팅 필요
locale
```

# 방법 1: 쉬운 방법 
 
```
sudo apt install language-pack-ko
sudo dpkg-reconfigure locales 
```

실행하면 나오는 메뉴에서 ko_KR.UTF-8을 선택하고 탭 - OK - 엔터를 누르자.

---

# 방법 2: 고전적인 방법

```
sudo apt-get install language-pack-ko
sudo locale-gen ko_KR.UTF-8
sudo -i
cat << 'EOF' > /etc/default/locale
LANG="ko_KR.UTF-8"
LANGUAGE="ko_KR:ko:en_US:en"
EOF
exit
```
