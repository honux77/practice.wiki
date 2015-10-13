# 예제 코드 실습 사이트 
1. easy6502: https://skilldrick.github.io/easy6502/simulator.html

# 윈본 문서 
1. easy6502 by skilldrick: https://skilldrick.github.io/easy6502/

# day1
## 예제 코드
```
LDA #$01
STA $0200
LDA #$05
STA $0201
LDA #$08
STA $0202
```

* 애플의 인스트럭션은 주로 1~3 바이트로 되어 있다.따라서 코드를 실행하면 프로그램 카운터가 1/2/3씩 증가한다. 앞의 영어를 mnemonic (미모닉), 뒤의 숫자를 operand (오퍼랜드) 라고 부른다. 프로그램 카운터를 모른다면 뒤의 설명 참고

* \#은 숫자상수를 뜻하는 기호이며 $는 16진수를 나타내튼 기호이다. #$08은 16진수 상수 0x08을 나타낸다. #이 없는 숫자는 메모리 주소를 나타낸다. 

## 레지스터

* 6502에는 몇 개의 레지스터가 있다.
* A 레지스터: Accumulator의 약자이다. 일반적으로 상수를 저장하거나 계산한 결과값을 저장하는데 사용한다. A 레지스터의 값은 스택이나 메모리에 저장될 수 있다.
* SP 레지스터: 스택 포인터이다. 스택은 자료구조 또는 프로그래밍 언어에서 배우는 그 LIFO 자료구조로 1 byte push를 하면 감소하고 1byte pop을 하면 값이 증가한다. 초기값은 FF
* PC 레지스터: 프로그램 카운터. 우리가 작성한 어셈블리 코드는 기계어로 변환되고 메모리의 특정 위치에 저장되어 실행되는데 PC 레지스터는 현재 실행할 코드의 메모리 주소를 나타낸다.
* X 레지스터: X 인덱스 레지스터. 말처럼 인덱스로 사용. 추가기능 있음
* Y 레지스터: Y 인덱스 레지스터. X레지스터와 유사하지만 추가기능이 없다.
* CPU STATUS 레지스터: CPU의 상태를 나타내는 레지스터 
* 자세한 내용은 http://www.obelisk.me.uk/6502/registers.html 참조

## 인스트럭션 예제

* 6502 인스트럭션은 작은 기능의 집합이다. 아주 작은 함수라고 생각하면 이해가 쉬울 듯.
* 인스트럭션은 0개 또는 1개의 인자(오퍼랜드)를 갖는다. 

```
LDA #$c0  ;Load the hex value $c0 into the A register
TAX       ;Transfer the value in the A register to X
INX       ;Increment the value in the X register
ADC #$c4  ;Add the hex value $c4 to the A register
BRK       ;Break - we're done
```

* 위 코드를 실행하면 A 레지스터에 0xC0 + 0xC4 = 0x184 가 아닌 84만 저장된다. (Why?) 그리고 CPU Status 레지스터의 마지막 비트에는 1이 세팅된다. 
```
NV-BDIZC
10110001
```

```
LDA #$80
STA $01
ADC $01
```
* ADC 는 덧셈 명령이다. ADC #$01 은 A 레지스터에 1을 더하라는 명령이며 ADC $01은 메모리 1번지에 저장된 값을 A 레지스터에 더하라는 명령이다. 따라서 위 코드 실행화 A 레지스터에는 00이 저장된다. (0x80 + 0x80 = 0x0100) 

### 인스트럭션
```
LDA #$01 ;A 레지스터에 1값을 로드함
LDX #$01 ;X 레지스터에 1값을 로드함
STA $01 ;메모리의 1번지에 A 레지스터의 값을 저장함
ADC #$0F ;A레지스터에 0F 값을 더함 (ADD WITH CARRY)
SBC #$0F ;A레지스터에 0F 값을 뺌 (SUB WITH CARRY)
TAX ;A레지스터의 값을 X 레지스터로
TXA ;자매품 1
TAY ;자매품 2 
TYA ;자매품 3
INX ;X레지스터의 값을 1 증가
DEX ;X레지스터의 값을 1 감소
INY ;자매품
DEY ;자매품  
```

# Day 2

## 브랜칭
```
  LDX #$08
DECREMENT:
  DEX
  STX $0200
  CPX #$03
  BNE decrement
  STX $0201
  BRK
```

* decrement는 라벨로 -첫번째 스페이스에 사용한 단어는 라벨로 간주된다 - 코드 점프의 분기점으로 사용된다. 
* CPX는 COMPARE X의 의미로 X레지스터의 값을 주어진 값과 비교하여 값이 같을 경우 CPU STATUS의 Z플래그를 1로 만든다.
* 위 코드는 X에 8을 저장후 1씩 감소하면서 메모리의 0200번지에 해당 값을 기록
* X 레지스터 값이 3이 되면 해당 값을 0201 번지에 기록후 프로그램 종료

### 브랜치 관련 인스트럭션
```
CPX $#08 ;X레지스터와 상수 8의 크기 비교, 같을 경우 Z=1, 클 경우 C=1, 작을 경우 N=1이 각각 세팅된다.
BNE label ;Branch Not Equal 비교한 값이 같지 않을 경우 (Z플래그가 0일 경우) 지정된 라벨로 점프
BEQ label ;Branch EQual 비교한 값이 같을 경우 지정된 라벨로 점프
BCC label ;Branch on Carry Clear CPU Status의 캐리 플래그가 0일 경우 점프
BCS label ;캐리플래그가 1일 경우 점프
```

## day 3
