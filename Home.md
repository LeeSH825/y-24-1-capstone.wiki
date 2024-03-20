Welcome to the y-24-1-capstone wiki!

# Coding Convention

- ASCII 코드에 있는 영어만 사용

# Code

- 탭: 4 만 사용
- 다음 방식만 사용
    
    ```c
    int doSomeThing() {
        left_var = right_var;
    }
    ```
    
    - 한 줄 이어도 { } 사용
        - 단 정말 간단한 구문은 한 줄 안으로 기술 가능하되, { } 사이에 띄워 써야 한다
            
            ```c
            if(doSimple()) { doSimpleThing(); }
            ```
            
- Comment는 //만 사용한다
- 불필요한 white space는 사용하지 않는다
    - 단, 모든 파일의 마지막 줄은 비운다 ( verilog 문법 검사 기능 때문)
- if - elseif-else 등의 구문은 다음과 같이 사용한다
    
    ```c
    if(0 < condition < 1){
    	doSomething();
    } else if(condition < 0){
    	doSomethingElse1();
    } else{
    	doSomethingElse2();
    }
    ```
    
- 크기를 비교할 때는 보기에 자연스러워야 한다
- indent 레벨을 항상 맞춰줘야 한다
    
    ```c
    int 	digit;
    char	*cvtDigit2Char;
    ```
    

# Naming Sense

- File & Directory
    - 소문자만
    - 띄워쓰기는 -로 대체
- Function & Module
    - camelCase로 사용
        - 맨 처음 단어는 소문자 동사로
        - 두 번째부터는 첫 문자를 대문자로
    - example
        - isCapable()
        - queue()
        - addLastBit()
- Variable
    - snake_case로 사용
        - 소문자만 사용
        - 단어 사이에 _ 추가
    - example
        - count
        - ticks_per_minute
- Parameter
    - 모두 대문자로만 사용
    - 필요시 _ 사용
    - 다른 파일에서도 사용하는 전역 Parameter면 앞에 G_를 붙임
    - example
        - #define WIDTH 8
        - parameter AGENT_PER_MODULE = 16;
        - localparam G_BASE = 4;

# Branch

- master
    - FPGA에 업로드되어 정상적으로 동작하는 코드
    - 매주 수요일마다 feature branch 검토하여 mater로 통합
    - example
        - master는 하나밖에 없음
- feature
    - 핵심 기능 하나 구현
    - Synthesis 및 Implementation, FPGA Simulation이 완벽하게 되는 경우만 master branch로 통합
    - feature/{tag} 형식으로 생성
        - 띄워쓰기는 -로 대체
        - 더 세분화된 기능이 있다면 /로 작성
        - 맨 처음 단어는 대문자
    - example
        - feature/Neural-Coding-Engine
            - feature/Neural-Coding-Engine/TTFS-Learning
        - feature/PS-PL-Connection
        - feature/Neuron-Processor/Learning-Module-STDP

# Commit

- 구문 에러 없고, Synthesis 및 Compile 되는 것
- 이전 버전으로 rollback이 용이하도록 소규모 기능 단위로 작성
- 다음 형식으로 작성
    - {Tag}:{subject}  \n  {comment} \n {issue Tag: issue ID (optional)}
    - 띄워쓰기 사용
    - 소문자만 사용
        - 파일 이름 또는 모듈 이름은 대문자 사용
    - tag는 정해진 것만, subject는 최대한 간략하게
        - subject에서는 동사 원형을 가장 앞에 사용
    - comment에서는 50자가 넘지 않는 수준에서 자세하게
    - (optional) issue Tag는 정해진 것만, issue ID는 linear.app의 Issue ID
- example
    - docs: add commit style guide
    커밋 스타일 가이드 최초 업로드
    - test: verificate PS-PL DRAM
    PS-PL을 연결하는 브릿지 중 PL-side 모듈 검증
    Fixes: #42 Related-to: #22 #20
    

# Tag

| Tag | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 코드 스타일 누락된 부분 수정 |
| sim | 시뮬레이션 코드 수정 |
| case | 시뮬레이션 테스트 케이스 수정 |
| comment | 주석 수정 |
| remove | 파일 또는 폴더 삭제 |
| rename | 파일 또는 폴더 이름 수정 |
| chore | 코드와 무관한 잡 일 |

| Subject 동사 원형 | 설명 |
| --- | --- |
| add | 추가 |
| remove | 삭제 |
| simplify | 단순화 |
| update | 보완 |
| implement | 구현 |
| verificate | 검증(시뮬레이션) |
| move | 이동 |
| rename | 이름 변 |

| Issue Tag | 설명 |
| --- | --- |
| Fixes | 이슈 수정 중 (아직 해결 X) |
| Resolves | 이슈를 해결 |
| Ref | 참고할 이슈가 있는 경우 |
| Related-to | 해당 커밋과 관련된 이슈 |
| Reviewed-by | 검토한 사람 |