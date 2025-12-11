# JVM.js

> A browser-based Java Virtual Machine implementation with real-time visualization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**JVM.js**는 브라우저에서 동작하는 교육용 JVM 구현체입니다. Java 바이트코드를 파싱하고 실행하며, 실행 과정을 실시간으로 시각화하여 JVM 내부 동작 원리를 학습할 수 있습니다.

## 🎯 프로젝트 개요

이 프로젝트는 다음 목표를 가지고 있습니다:

- **학습**: JVM의 내부 동작 원리를 직접 구현하며 깊이 이해
- **시각화**: Stack, Local Variables, PC 등 런타임 상태를 실시간으로 시각화
- **교육**: JVM을 배우는 학습자들을 위한 인터랙티브 도구 제공

### 주요 특징

- ✅ Java `.class` 파일 파싱 및 바이트코드 추출
- ✅ 30개 이상의 JVM 명령어 실행 지원
- ✅ Step-by-step 실행 및 디버깅
- ✅ 산술 연산, 조건문, 반복문, 메서드 호출 지원
- 🔄 실시간 런타임 상태 시각화
- 🔄 GC(Garbage Collection) 구현 (계획 중)

---

## 🎮 실행 가능한 코드

프로젝트의 최종 목표는 다음 수준의 Java 코드를 실행할 수 있는 것입니다:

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

## 🎨 UI 구성 (목표)
```
┌──────────────────────┬──────────────────────┐
│ 📝 Bytecode          │ 🎯 Runtime          │
├──────────────────────┼──────────────────────┤
│ 0: iconst_1      ←  │ Operand Stack        │
│ 1: istore_1         │ ┌────────────────┐   │
│ 2: iconst_1         │ │       1        │   │
│ 3: istore_2         │ └────────────────┘   │
│ 4: iload_2          │                      │
│ 5: bipush 15        │ Local Variables      │
│ 6: if_icmpgt 50     │ [1]: 1               │
│ ...                 │ [2]: 1               │
│                     │                      │
│                     │ PC: 0                │
├──────────────────────┴──────────────────────┤
│ ⏯️  [Step] [Run] [Reset]                   │
├──────────────────────────────────────────────┤
│ 📤 Output                                   │
│ 1                                           │
│ 2                                           │
│ Fizz                                        │
└──────────────────────────────────────────────┘
```

---

## 📁 프로젝트 구조

```
jvm.js/
├── src/
│   ├── parser/          # Class 파일 파싱
│   │   ├── ClassFileParser.js
│   │   ├── ConstantPoolParser.js
│   │   └── MethodParser.js
│   ├── runtime/         # 런타임 데이터 영역
│   │   ├── StackFrame.js
│   │   ├── ThreadStack.js
│   │   └── RuntimeDataArea.js
│   ├── executor/        # 바이트코드 실행 엔진
│   │   ├── ExecutionEngine.js
│   │   └── Instructions.js
│   └── visualizer/      # UI 및 시각화
│       ├── Visualizer.js
│       └── Disassembler.js
├── test/
│   └── fixtures/        # 테스트용 Java 파일
│       ├── Simple.java
│       └── Simple.class
├── index.html           # 메인 UI
├── style.css            # 스타일시트
└── README.md
```

각 디렉토리의 상세 설명은 해당 디렉토리의 `README.md`를 참고하세요.

---

## 📅 개발 로드맵

### Week 1: Class 파일 파서 (12/09 ~ 12/15)
- Magic Number & Version 파싱
- Constant Pool 파싱 (Utf8, Integer, Class, Methodref, NameAndType)
- Method 영역 및 Code Attribute 파싱
- **산출물**: `.class` 파일에서 바이트코드 추출 성공

### Week 2: 런타임 구현 (12/16 ~ 12/22)
- Runtime Data Area 구현 (StackFrame, ThreadStack)
- 기본 명령어 실행 (상수, 로드/스토어, 산술, 비교/분기)
- **산출물**: 간단한 반복문 코드 실행 성공

### Week 3: 메서드 호출 & 시각화 (12/23 ~ 12/29)
- 메서드 호출 지원 (invokestatic, ireturn)
- System.out.println 구현
- UI 구축 및 실시간 시각화
- **산출물**: Step-by-step 실행 및 시각화 완성

### Week 4: 완성 & 배포 (12/30 ~ 01/05)
- FizzBuzz, Fibonacci 등 종합 테스트
- 에러 처리 및 문서화
- GitHub Pages 배포
- **산출물**: 완성된 JVM.js 데모 사이트

---

## 🛠 기술 스택

### 핵심 기술
- **JavaScript (Vanilla)**: 프레임워크 없이 순수 JS로 구현
  - `ArrayBuffer`, `DataView`를 활용한 바이너리 파싱
  - 스택 머신 아키텍처 구현

- **HTML/CSS**: UI 및 시각화
  - CSS Grid 레이아웃
  - CSS Animation을 통한 실시간 상태 변화 표현

### 참고 문서
- [Java Virtual Machine Specification (SE 8)](https://docs.oracle.com/javase/specs/jvms/se8/html/)
- [JVM Bytecode Instruction Listings](https://en.wikipedia.org/wiki/Java_bytecode_instruction_listings)
- [Class File Format](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html)

---

## 🚀 시작하기

### 1. 테스트 Java 파일 컴파일

```bash
# Simple.java 컴파일
javac test/fixtures/Simple.java

# 바이트코드 확인
javap -c -v test/fixtures/Simple.class

# Hex dump로 바이너리 구조 확인 (옵션)
xxd test/fixtures/Simple.class
```

### 2. 브라우저에서 실행

```bash
# 로컬 서버 실행 (Python 3)
python -m http.server 8000

# 또는 Node.js
npx http-server
```

브라우저에서 `http://localhost:8000` 접속

---

## 📚 개발 가이드

- **Claude AI와 함께 개발하기**: [`claude.md`](./claude.md) 참고
- **Parser 구현**: [`src/parser/README.md`](./src/parser/README.md)
- **Runtime 구현**: [`src/runtime/README.md`](./src/runtime/README.md)
- **Executor 구현**: [`src/executor/README.md`](./src/executor/README.md)
- **Visualizer 구현**: [`src/visualizer/README.md`](./src/visualizer/README.md)

---

## 🎓 주요 구현 도전 과제

### Constant Pool 파싱
각 entry 타입마다 다른 구조를 가지며, 상호 참조가 복잡합니다. 타입별 파서 함수를 분리하고 `javap` 출력과 비교하며 단계적으로 구현합니다.

### 메서드 호출 스택
Stack Frame 생성/제거, 파라미터 전달, 리턴값 처리를 정확히 구현해야 합니다. Call Stack 자료구조를 명확히 설계하고 간단한 케이스부터 테스트합니다.

### System.out.println
네이티브 메서드이므로 직접 구현이 불가능합니다. `getstatic` + `invokevirtual` 패턴을 감지하여 특수 처리합니다.

---

## 📄 License

MIT License - 자유롭게 사용, 수정, 배포 가능합니다.

---

## ✨ Author

**Hyeonyeong** - Backend Developer & JVM Enthusiast

이 프로젝트는 JVM의 동작 원리를 깊이 이해하고, 학습자들에게 도움을 주기 위해 시작되었습니다.
