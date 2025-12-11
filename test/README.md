# Test 디렉토리

JVM.js를 테스트하기 위한 Java 소스 파일과 컴파일된 `.class` 파일을 저장하는 디렉토리입니다.

## 📁 디렉토리 구조

```
test/
├── fixtures/         # 테스트용 Java 파일 및 .class 파일
│   ├── Simple.java
│   ├── Simple.class
│   ├── Loop.java
│   ├── Loop.class
│   ├── Method.java
│   ├── Method.class
│   └── FizzBuzz.java
│       └── FizzBuzz.class
└── README.md
```

---

## 🧪 테스트 케이스

### Level 1: Simple.java (가장 기본)
**목표**: 기본 파싱 및 간단한 연산

```java
public class Simple {
    public static void main(String[] args) {
        int x = 5;
    }
}
```

**테스트 항목**:
- Magic Number 파싱
- Constant Pool 파싱
- Method 파싱
- Code Attribute 추출
- `bipush`, `istore_1`, `return` 실행

---

### Level 2: Arithmetic.java (산술 연산)
**목표**: 사칙연산 지원

```java
public class Arithmetic {
    public static void main(String[] args) {
        int a = 5;
        int b = 10;
        int sum = a + b;      // 15
        int diff = b - a;     // 5
        int prod = a * b;     // 50
        int quot = b / a;     // 2
        int rem = b % a;      // 0
    }
}
```

**테스트 항목**:
- `iadd`, `isub`, `imul`, `idiv`, `irem`
- Local Variables 관리
- Operand Stack 동작

---

### Level 3: Loop.java (반복문)
**목표**: 분기 명령어 및 반복문 지원

```java
public class Loop {
    public static void main(String[] args) {
        int sum = 0;
        for (int i = 1; i <= 10; i++) {
            sum = sum + i;
        }
        // sum = 55
    }
}
```

**테스트 항목**:
- `if_icmpgt`, `goto` 분기 명령어
- `iinc` 증감 명령어
- PC 관리
- 반복문 로직

**예상 바이트코드**:
```
0: iconst_0
1: istore_1       // sum = 0
2: iconst_1
3: istore_2       // i = 1
4: iload_2
5: bipush 10
7: if_icmpgt 20   // if (i > 10) goto 20
10: iload_1
11: iload_2
12: iadd
13: istore_1      // sum = sum + i
14: iinc 2, 1     // i++
17: goto 4        // loop
20: return
```

---

### Level 4: Conditional.java (조건문)
**목표**: if-else 지원

```java
public class Conditional {
    public static void main(String[] args) {
        int x = 15;
        int result;

        if (x % 3 == 0) {
            result = 1;
        } else {
            result = 0;
        }
    }
}
```

**테스트 항목**:
- `if_icmpeq`, `if_icmpne` 등 조건 분기
- if-else 구조 처리

---

### Level 5: Method.java (메서드 호출)
**목표**: 메서드 호출 및 반환값 처리

```java
public class Method {
    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int result = add(5, 10);
        // result = 15
    }
}
```

**테스트 항목**:
- `invokestatic` 메서드 호출
- 파라미터 전달 (Operand Stack → Local Variables)
- `ireturn` 반환값 처리
- Call Stack 관리

**주의사항**:
- 새로운 StackFrame 생성
- 파라미터는 호출한 프레임의 Operand Stack에서 가져옴
- 반환값은 호출한 프레임의 Operand Stack에 push

---

### Level 6: Print.java (System.out.println)
**목표**: 콘솔 출력

```java
public class Print {
    public static void main(String[] args) {
        System.out.println(42);
        System.out.println(100);
    }
}
```

**테스트 항목**:
- `getstatic` (System.out 가져오기)
- `invokevirtual` (println 호출)
- RuntimeDataArea의 output 배열에 추가

**특수 처리**:
`System.out.println`은 네이티브 메서드이므로 직접 구현할 수 없습니다. 다음 패턴을 감지하여 특수 처리합니다:

```
getstatic #2   // java/lang/System.out
iload_1
invokevirtual #3  // java/io/PrintStream.println
```

---

### Level 7: FizzBuzz.java (최종 목표)
**목표**: 프로젝트 완성!

```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 15; i++) {
            if (i % 15 == 0) {
                System.out.println("FizzBuzz");
            } else if (i % 3 == 0) {
                System.out.println("Fizz");
            } else if (i % 5 == 0) {
                System.out.println("Buzz");
            } else {
                System.out.println(i);
            }
        }
    }
}
```

**예상 출력**:
```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

**테스트 항목**:
- 반복문
- 중첩 조건문
- 산술 연산 (`%`)
- System.out.println (문자열 및 정수)
- 전체 통합

---

## 🛠 테스트 방법

### 1. Java 파일 작성
```bash
cd test/fixtures
# 원하는 에디터로 Java 파일 작성
```

### 2. 컴파일
```bash
javac Simple.java
```

### 3. 바이트코드 확인
```bash
# 디스어셈블
javap -c Simple.class

# 상세 정보 (Constant Pool 포함)
javap -c -v Simple.class

# Hex dump
xxd Simple.class | head -20
```

### 4. JVM.js에서 테스트
```javascript
// 브라우저 콘솔에서
// 1. .class 파일 로드
const fileInput = document.getElementById('file-input');
fileInput.addEventListener('change', async (e) => {
    const file = e.target.files[0];
    const arrayBuffer = await file.arrayBuffer();

    // 2. 파싱
    const parser = new ClassFileParser();
    const classFile = parser.parse(arrayBuffer);

    // 3. 실행
    const runtimeData = new RuntimeDataArea();
    runtimeData.initialize(classFile.constantPool);

    const mainMethod = classFile.methods.find(m => m.name === 'main');
    runtimeData.createFrame(
        mainMethod.code.maxStack,
        mainMethod.code.maxLocals
    );

    const engine = new ExecutionEngine(
        runtimeData,
        classFile.constantPool,
        mainMethod.code.code
    );

    // 4. 시각화
    const disassembler = new Disassembler(classFile.constantPool);
    const visualizer = new Visualizer(runtimeData, engine, disassembler);
    visualizer.initialize();
});
```

---

## 📊 테스트 진행 상황

### Week 1
- [ ] Simple.java 파싱 성공
- [ ] Constant Pool 정확도 검증
- [ ] 바이트코드 추출 검증

### Week 2
- [ ] Arithmetic.java 실행
- [ ] Loop.java 실행
- [ ] Conditional.java 실행

### Week 3
- [ ] Method.java 메서드 호출 성공
- [ ] Print.java System.out.println 동작

### Week 4
- [ ] FizzBuzz.java 완벽 실행
- [ ] 에지 케이스 테스트
- [ ] 성능 최적화

---

## 🐛 디버깅 팁

### Constant Pool 확인
```bash
javap -v Simple.class | grep -A 20 "Constant pool"
```

### 특정 메서드 바이트코드 확인
```bash
javap -c Simple.class | grep -A 30 "main"
```

### 바이너리 비교
```bash
# 파서가 읽은 값과 실제 바이너리 비교
xxd Simple.class
```

### JVM.js 디버깅
```javascript
// ExecutionEngine에 로그 추가
step() {
    const frame = this.runtimeData.getCurrentFrame();
    const pc = frame.getPC();
    const opcode = this.bytecode[pc];

    console.log(`PC: ${pc}, Opcode: 0x${opcode.toString(16)}`);
    console.log(`Stack before:`, frame.operandStack);
    console.log(`Locals before:`, frame.localVariables);

    const result = this.executeInstruction(opcode, frame, pc);

    console.log(`Stack after:`, frame.operandStack);
    console.log(`Locals after:`, frame.localVariables);
    console.log('---');

    return result;
}
```

---

## 📚 참고 자료

### javap 사용법
```bash
# 기본 디스어셈블
javap -c ClassName.class

# 상세 정보 (추천!)
javap -c -v ClassName.class

# private 멤버 포함
javap -c -v -p ClassName.class

# 줄 번호 테이블 포함
javap -c -v -l ClassName.class
```

### .class 파일 구조 확인
```bash
# Magic Number 확인 (CA FE BA BE)
xxd Simple.class | head -1

# Constant Pool 시작 위치
xxd Simple.class | head -10
```

---

## ✅ 체크리스트

새로운 테스트 케이스를 추가할 때:
- [ ] Java 파일 작성
- [ ] `javac`로 컴파일
- [ ] `javap -c -v`로 바이트코드 확인
- [ ] 예상 출력 문서화
- [ ] JVM.js에서 실행 테스트
- [ ] 성공/실패 기록

---

## 🎓 학습 목표

이 테스트들을 통해 다음을 학습할 수 있습니다:

1. **Class 파일 구조**: Java 바이트코드의 실제 구조
2. **JVM 명령어**: 각 opcode의 동작 방식
3. **스택 머신**: Operand Stack과 Local Variables의 상호작용
4. **메서드 호출**: Call Stack과 파라미터 전달 메커니즘
5. **제어 흐름**: 분기와 반복의 저수준 구현

이 프로젝트를 완료하면 JVM의 동작 원리를 깊이 이해하게 됩니다!