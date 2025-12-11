# Claude.md - AI 협업 가이드

이 문서는 Claude AI와 함께 JVM.js를 개발할 때 참고할 수 있는 가이드입니다.

## 프로젝트 컨텍스트

### 프로젝트 목표
브라우저에서 동작하는 교육용 JVM 구현체를 만들어, Java 바이트코드를 파싱하고 실행하며 그 과정을 실시간으로 시각화합니다.

### 핵심 철학
1. **교육 중심**: 코드는 이해하기 쉽고 명확해야 합니다
2. **단계적 구현**: 한 번에 하나의 기능씩, 테스트하면서 진행합니다
3. **스펙 준수**: JVM Specification을 최대한 따르되, 교육 목적에 맞게 단순화합니다

### 제약 사항
- 순수 JavaScript만 사용 (프레임워크 없음)
- 복잡한 JVM 기능은 제외 (GC는 선택적)
- FizzBuzz 수준의 코드가 실행되면 성공

---

## 개발 원칙

### 1. 코드 구조
```javascript
// ✅ Good: 명확한 책임 분리
class ClassFileParser {
    parse(buffer) {
        this.readMagicNumber(buffer);
        this.readVersion(buffer);
        this.readConstantPool(buffer);
        // ...
    }
}

// ❌ Bad: 한 함수에서 모든 것 처리
function parseClassFile(buffer) {
    // 200줄의 파싱 로직...
}
```

### 2. 에러 처리
```javascript
// ✅ Good: 명확한 에러 메시지
if (magicNumber !== 0xCAFEBABE) {
    throw new Error(`Invalid magic number: 0x${magicNumber.toString(16)}`);
}

// ❌ Bad: 불명확한 에러
if (magicNumber !== 0xCAFEBABE) {
    throw new Error('Invalid file');
}
```

### 3. 주석
```javascript
// ✅ Good: Why를 설명
// Constant Pool의 인덱스는 1부터 시작 (JVM Spec 4.4)
const constantPool = new Array(constantPoolCount);

// ❌ Bad: What을 반복
// 배열 생성
const constantPool = new Array(constantPoolCount);
```

---

## 주요 참고 자료

### JVM Specification
- **Chapter 4**: The class File Format
  - `4.1`: ClassFile 구조
  - `4.4`: Constant Pool
  - `4.6`: Methods
  - `4.7`: Attributes (특히 Code Attribute)

- **Chapter 6**: JVM Instruction Set
  - `6.5`: Instructions (각 opcode 상세 설명)

### 유용한 명령어
```bash
# Java 파일 컴파일
javac Simple.java

# 바이트코드 디스어셈블 (가장 중요!)
javap -c -v Simple.class

# Hex dump로 바이너리 확인
xxd Simple.class | head -20

# Constant Pool만 확인
javap -v Simple.class | grep -A 20 "Constant pool"
```

---

## 개발 히스토리

### 2025-12-11 (Day 1)
- **완료**:
  - 프로젝트 구조 설정
  - README.md 작성
  - claude.md 생성
  - 각 디렉토리별 가이드 문서 작성

- **다음 단계**:
  - ClassFileParser 기본 구조 작성
  - Magic Number & Version 파싱
  - 첫 테스트 케이스 작성

---

## AI에게 요청할 때 팁

### 효과적인 요청 방법
```
✅ Good:
"ClassFileParser.js에서 Constant Pool의 CONSTANT_Utf8 타입을 파싱하는
함수를 만들어줘. JVM Spec 4.4.7을 따라야 해."

❌ Bad:
"Constant Pool 파싱해줘"
```

### 디버깅 요청
```
✅ Good:
"javap 출력에서는 'Hello'가 나오는데, 내 파서는 'Hell'만 읽어.
DataView로 UTF-8을 읽는 부분을 확인해줘."

❌ Bad:
"문자열 파싱이 안돼"
```

### 구현 전 확인 사항
1. JVM Spec 어느 부분을 구현하는지
2. `javap` 출력과 비교할 수 있는지
3. 테스트 케이스가 준비되어 있는지

---

## 코딩 컨벤션

### 네이밍
- **클래스**: PascalCase (예: `ClassFileParser`, `StackFrame`)
- **함수/변수**: camelCase (예: `readMagicNumber`, `constantPool`)
- **상수**: UPPER_SNAKE_CASE (예: `MAGIC_NUMBER`, `CONSTANT_UTF8`)

### 파일 구조
```javascript
// 1. 상수 정의
const MAGIC_NUMBER = 0xCAFEBABE;
const CONSTANT_UTF8 = 1;

// 2. 클래스 정의
class ClassFileParser {
    constructor() {
        // ...
    }

    // 3. Public 메서드
    parse(buffer) {
        // ...
    }

    // 4. Private 메서드 (관례상 _ prefix)
    _readU1(dataView, offset) {
        // ...
    }
}

// 5. Export (필요시)
export default ClassFileParser;
```

---

## 테스트 전략

### 단계별 테스트
1. **Unit Test**: 각 파서 함수를 독립적으로 테스트
2. **Integration Test**: 전체 파싱 파이프라인 테스트
3. **E2E Test**: 실제 Java 파일로 end-to-end 테스트

### 테스트 케이스 우선순위
1. `Simple.java` - 가장 간단한 케이스
2. `Loop.java` - 반복문 (for, while)
3. `Method.java` - 메서드 호출
4. `FizzBuzz.java` - 최종 목표

---

## 자주 하는 실수

### 1. Constant Pool 인덱스
```javascript
// ❌ Wrong: 0부터 시작
constantPool[0] = ...

// ✅ Correct: 1부터 시작 (0은 예약됨)
constantPool[1] = ...
```

### 2. Unsigned vs Signed
```javascript
// ❌ Wrong: JavaScript number는 signed
const u4 = dataView.getInt32(offset);

// ✅ Correct: Unsigned로 읽기
const u4 = dataView.getUint32(offset);
```

### 3. Big Endian
```javascript
// ✅ Correct: JVM은 Big Endian 사용
const value = dataView.getUint16(offset, false); // false = big endian
```

---

## 현재 진행 상황

### Week 1: Class 파일 파서
- [ ] Magic Number & Version
- [ ] Constant Pool
- [ ] Fields
- [ ] Methods
- [ ] Attributes

### Week 2: Runtime Data Area
- [ ] StackFrame
- [ ] ThreadStack
- [ ] RuntimeDataArea

### Week 3: Execution Engine
- [ ] 기본 명령어 (iconst, iload, istore, iadd 등)
- [ ] 분기 명령어 (if_icmp*, goto)
- [ ] 메서드 호출 (invokestatic, ireturn)

### Week 4: Visualization
- [ ] UI 구축
- [ ] 실시간 시각화
- [ ] Step-by-step 실행

---

## 참고할 만한 오픈소스

- [mini-jvm](https://github.com/guxingke/mini-jvm) - C로 작성된 미니 JVM
- [Coffee](https://github.com/paulkaefer/coffee) - JavaScript JVM
- [Doppio](https://github.com/plasma-umass/doppio) - TypeScript JVM

---

## 문제 해결 체크리스트

막혔을 때 확인할 것들:
- [ ] JVM Spec 해당 섹션을 다시 읽었는가?
- [ ] `javap -v` 출력과 비교했는가?
- [ ] Offset 계산이 정확한가?
- [ ] Endianness를 올바르게 처리했는가?
- [ ] Constant Pool 인덱스가 1부터 시작하는가?
- [ ] 데이터 타입 (u1, u2, u4)을 정확히 사용했는가?

---

## 마무리

이 문서는 개발하면서 계속 업데이트됩니다. 새로운 인사이트나 팁이 생기면 추가해주세요!
