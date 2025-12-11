# Executor 모듈

바이트코드를 해석하고 실행하는 실행 엔진(Execution Engine) 모듈입니다.

## 📁 파일 구조

```
executor/
├── ExecutionEngine.js   # 메인 실행 엔진
└── Instructions.js      # 개별 명령어 구현
```

---

## 📄 ExecutionEngine.js

### 역할
바이트코드를 하나씩 읽어서 해당하는 명령어를 실행하는 메인 엔진입니다.

### 실행 모드
1. **Step 모드**: 한 명령어씩 실행
2. **Run 모드**: 프로그램이 끝날 때까지 실행
3. **Pause/Resume**: 실행 중 일시정지 및 재개

### 주요 메서드

#### `constructor(runtimeData, constantPool, bytecode)`
- **runtimeData**: RuntimeDataArea 인스턴스
- **constantPool**: Constant Pool 참조
- **bytecode**: 실행할 바이트코드 (Uint8Array)

#### `step()`
- 한 명령어만 실행
- 반환: `{ finished: boolean, opcode: number, instruction: string }`

#### `run()`
- 프로그램이 끝날 때까지 실행
- `return` 명령어를 만나면 종료

#### `reset()`
- 실행 상태를 초기화

### 구현 예시

```javascript
class ExecutionEngine {
    constructor(runtimeData, constantPool, bytecode) {
        this.runtimeData = runtimeData;
        this.constantPool = constantPool;
        this.bytecode = bytecode;
        this.finished = false;

        // Instructions 모듈 로드
        this.instructions = new Instructions(runtimeData, constantPool);
    }

    step() {
        if (this.finished) {
            return { finished: true };
        }

        const frame = this.runtimeData.getCurrentFrame();
        const pc = frame.getPC();

        // 바이트코드 범위 체크
        if (pc >= this.bytecode.length) {
            this.finished = true;
            return { finished: true };
        }

        // Opcode 읽기
        const opcode = this.bytecode[pc];

        // 명령어 실행
        const result = this.executeInstruction(opcode, frame, pc);

        return {
            finished: this.finished,
            opcode: opcode,
            instruction: result.name,
            pc: pc
        };
    }

    executeInstruction(opcode, frame, pc) {
        switch (opcode) {
            case 0x02: // iconst_m1
                return this.instructions.iconst_m1(frame);

            case 0x03: // iconst_0
                return this.instructions.iconst_0(frame);

            case 0x04: // iconst_1
                return this.instructions.iconst_1(frame);

            case 0x10: // bipush
                return this.instructions.bipush(frame, this.bytecode, pc);

            case 0x1a: // iload_0
                return this.instructions.iload_0(frame);

            case 0x3b: // istore_0
                return this.instructions.istore_0(frame);

            case 0x60: // iadd
                return this.instructions.iadd(frame);

            case 0xb1: // return
                this.finished = true;
                return { name: 'return', pcIncrement: 1 };

            // ... 다른 명령어들

            default:
                throw new Error(`Unknown opcode: 0x${opcode.toString(16)}`);
        }
    }

    run() {
        while (!this.finished) {
            this.step();
        }
    }

    reset() {
        this.finished = false;
        const frame = this.runtimeData.getCurrentFrame();
        frame.setPC(0);
    }
}
```

---

## 📄 Instructions.js

### 역할
각 바이트코드 명령어를 구현하는 모듈입니다. JVM Spec Chapter 6에 정의된 명령어들을 JavaScript로 구현합니다.

### 명령어 카테고리

#### 1. 상수 (Constants)
스택에 상수를 push합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x02 | iconst_m1 | Push -1 |
| 0x03 | iconst_0 | Push 0 |
| 0x04 | iconst_1 | Push 1 |
| 0x05 | iconst_2 | Push 2 |
| 0x06 | iconst_3 | Push 3 |
| 0x07 | iconst_4 | Push 4 |
| 0x08 | iconst_5 | Push 5 |
| 0x10 | bipush | Push 1바이트 정수 |
| 0x11 | sipush | Push 2바이트 정수 |

#### 2. 로드 (Loads)
Local Variables에서 값을 읽어 Operand Stack에 push합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x15 | iload | locals[index] 로드 |
| 0x1a | iload_0 | locals[0] 로드 |
| 0x1b | iload_1 | locals[1] 로드 |
| 0x1c | iload_2 | locals[2] 로드 |
| 0x1d | iload_3 | locals[3] 로드 |

#### 3. 스토어 (Stores)
Operand Stack에서 값을 pop하여 Local Variables에 저장합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x36 | istore | locals[index]에 저장 |
| 0x3b | istore_0 | locals[0]에 저장 |
| 0x3c | istore_1 | locals[1]에 저장 |
| 0x3d | istore_2 | locals[2]에 저장 |
| 0x3e | istore_3 | locals[3]에 저장 |

#### 4. 산술 (Arithmetic)
스택에서 값을 pop하여 연산 후 결과를 push합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x60 | iadd | a + b |
| 0x64 | isub | a - b |
| 0x68 | imul | a * b |
| 0x6c | idiv | a / b |
| 0x70 | irem | a % b |
| 0x74 | ineg | -a |

#### 5. 비교 & 분기 (Comparison & Branching)
두 값을 비교하여 조건에 따라 분기합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x99 | ifeq | if (value == 0) goto |
| 0x9a | ifne | if (value != 0) goto |
| 0x9b | iflt | if (value < 0) goto |
| 0x9c | ifge | if (value >= 0) goto |
| 0x9d | ifgt | if (value > 0) goto |
| 0x9e | ifle | if (value <= 0) goto |
| 0x9f | if_icmpeq | if (v1 == v2) goto |
| 0xa0 | if_icmpne | if (v1 != v2) goto |
| 0xa1 | if_icmplt | if (v1 < v2) goto |
| 0xa2 | if_icmpge | if (v1 >= v2) goto |
| 0xa3 | if_icmpgt | if (v1 > v2) goto |
| 0xa4 | if_icmple | if (v1 <= v2) goto |
| 0xa7 | goto | 무조건 분기 |

#### 6. 증감 (Increment)
Local Variable를 직접 증가/감소시킵니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0x84 | iinc | locals[index] += const |

#### 7. 메서드 호출 (Method Invocation)
다른 메서드를 호출합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0xb8 | invokestatic | static 메서드 호출 |
| 0xb6 | invokevirtual | 인스턴스 메서드 호출 |

#### 8. 리턴 (Return)
메서드를 종료하고 값을 반환합니다.

| Opcode | 명령어 | 설명 |
|--------|--------|------|
| 0xac | ireturn | int 값 반환 |
| 0xb1 | return | void 반환 |

### 구현 예시

```javascript
class Instructions {
    constructor(runtimeData, constantPool) {
        this.runtimeData = runtimeData;
        this.constantPool = constantPool;
    }

    // ===== 상수 =====

    iconst_0(frame) {
        frame.push(0);
        frame.incrementPC(1);
        return { name: 'iconst_0', pcIncrement: 1 };
    }

    iconst_1(frame) {
        frame.push(1);
        frame.incrementPC(1);
        return { name: 'iconst_1', pcIncrement: 1 };
    }

    bipush(frame, bytecode, pc) {
        // bipush는 1바이트 인자를 받음
        const value = bytecode[pc + 1];
        // signed byte로 변환 (-128 ~ 127)
        const signedValue = value > 127 ? value - 256 : value;
        frame.push(signedValue);
        frame.incrementPC(2); // opcode(1) + operand(1)
        return { name: 'bipush', pcIncrement: 2 };
    }

    sipush(frame, bytecode, pc) {
        // sipush는 2바이트 인자를 받음 (Big Endian)
        const byte1 = bytecode[pc + 1];
        const byte2 = bytecode[pc + 2];
        const value = (byte1 << 8) | byte2;
        // signed short로 변환
        const signedValue = value > 32767 ? value - 65536 : value;
        frame.push(signedValue);
        frame.incrementPC(3); // opcode(1) + operand(2)
        return { name: 'sipush', pcIncrement: 3 };
    }

    // ===== 로드 =====

    iload_0(frame) {
        frame.loadLocal(0);
        frame.incrementPC(1);
        return { name: 'iload_0', pcIncrement: 1 };
    }

    iload_1(frame) {
        frame.loadLocal(1);
        frame.incrementPC(1);
        return { name: 'iload_1', pcIncrement: 1 };
    }

    iload(frame, bytecode, pc) {
        const index = bytecode[pc + 1];
        frame.loadLocal(index);
        frame.incrementPC(2); // opcode(1) + index(1)
        return { name: 'iload', pcIncrement: 2 };
    }

    // ===== 스토어 =====

    istore_0(frame) {
        frame.storeLocal(0);
        frame.incrementPC(1);
        return { name: 'istore_0', pcIncrement: 1 };
    }

    istore_1(frame) {
        frame.storeLocal(1);
        frame.incrementPC(1);
        return { name: 'istore_1', pcIncrement: 1 };
    }

    istore(frame, bytecode, pc) {
        const index = bytecode[pc + 1];
        frame.storeLocal(index);
        frame.incrementPC(2);
        return { name: 'istore', pcIncrement: 2 };
    }

    // ===== 산술 =====

    iadd(frame) {
        const b = frame.pop();
        const a = frame.pop();
        frame.push(a + b);
        frame.incrementPC(1);
        return { name: 'iadd', pcIncrement: 1 };
    }

    isub(frame) {
        const b = frame.pop();
        const a = frame.pop();
        frame.push(a - b);
        frame.incrementPC(1);
        return { name: 'isub', pcIncrement: 1 };
    }

    imul(frame) {
        const b = frame.pop();
        const a = frame.pop();
        frame.push(a * b);
        frame.incrementPC(1);
        return { name: 'imul', pcIncrement: 1 };
    }

    idiv(frame) {
        const b = frame.pop();
        const a = frame.pop();
        if (b === 0) {
            throw new Error('Division by zero');
        }
        // Java는 정수 나눗셈 (소수점 버림)
        frame.push(Math.trunc(a / b));
        frame.incrementPC(1);
        return { name: 'idiv', pcIncrement: 1 };
    }

    irem(frame) {
        const b = frame.pop();
        const a = frame.pop();
        if (b === 0) {
            throw new Error('Division by zero');
        }
        frame.push(a % b);
        frame.incrementPC(1);
        return { name: 'irem', pcIncrement: 1 };
    }

    // ===== 비교 & 분기 =====

    if_icmpeq(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a === b) {
            // 분기 offset (2바이트, Big Endian, signed)
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmpeq', pcIncrement: 0 }; // PC는 이미 설정됨
    }

    if_icmpne(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a !== b) {
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmpne', pcIncrement: 0 };
    }

    if_icmplt(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a < b) {
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmplt', pcIncrement: 0 };
    }

    if_icmpge(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a >= b) {
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmpge', pcIncrement: 0 };
    }

    if_icmpgt(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a > b) {
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmpgt', pcIncrement: 0 };
    }

    if_icmple(frame, bytecode, pc) {
        const b = frame.pop();
        const a = frame.pop();
        if (a <= b) {
            const byte1 = bytecode[pc + 1];
            const byte2 = bytecode[pc + 2];
            const offset = (byte1 << 8) | byte2;
            const signedOffset = offset > 32767 ? offset - 65536 : offset;
            frame.setPC(pc + signedOffset);
        } else {
            frame.incrementPC(3);
        }
        return { name: 'if_icmple', pcIncrement: 0 };
    }

    goto(frame, bytecode, pc) {
        const byte1 = bytecode[pc + 1];
        const byte2 = bytecode[pc + 2];
        const offset = (byte1 << 8) | byte2;
        const signedOffset = offset > 32767 ? offset - 65536 : offset;
        frame.setPC(pc + signedOffset);
        return { name: 'goto', pcIncrement: 0 };
    }

    // ===== 증감 =====

    iinc(frame, bytecode, pc) {
        const index = bytecode[pc + 1];
        const constByte = bytecode[pc + 2];
        const constValue = constByte > 127 ? constByte - 256 : constByte;

        const currentValue = frame.getLocal(index);
        frame.setLocal(index, currentValue + constValue);

        frame.incrementPC(3); // opcode(1) + index(1) + const(1)
        return { name: 'iinc', pcIncrement: 3 };
    }

    // ===== 리턴 =====

    ireturn(frame) {
        const returnValue = frame.pop();
        // 호출한 프레임의 스택에 반환값 push
        this.runtimeData.destroyFrame();
        if (!this.runtimeData.threadStack.isEmpty()) {
            const callerFrame = this.runtimeData.getCurrentFrame();
            callerFrame.push(returnValue);
            callerFrame.incrementPC(3); // invokestatic 크기
        }
        return { name: 'ireturn', pcIncrement: 0 };
    }

    return(frame) {
        this.runtimeData.destroyFrame();
        if (!this.runtimeData.threadStack.isEmpty()) {
            const callerFrame = this.runtimeData.getCurrentFrame();
            callerFrame.incrementPC(3);
        }
        return { name: 'return', pcIncrement: 0 };
    }
}
```

---

## 🎯 구현 우선순위

### Phase 1: 기본 산술 연산
```
iconst_*, bipush, iload_*, istore_*, iadd, isub
```
간단한 산술 연산을 실행할 수 있습니다.

### Phase 2: 반복문 지원
```
if_icmp*, goto, iinc
```
for 루프를 실행할 수 있습니다.

### Phase 3: 메서드 호출
```
invokestatic, ireturn, return
```
메서드 호출 및 반환을 처리합니다.

### Phase 4: System.out.println
```
getstatic, invokevirtual (특수 처리)
```
콘솔 출력을 지원합니다.

---

## 🧪 테스트 예시

### 간단한 덧셈
```java
public class Test {
    public static void main(String[] args) {
        int x = 5 + 10;
    }
}
```

**바이트코드**:
```
0: bipush 5
2: bipush 10
4: iadd
5: istore_1
6: return
```

**테스트 코드**:
```javascript
const engine = new ExecutionEngine(runtimeData, constantPool, bytecode);

engine.step(); // bipush 5
console.log(frame.operandStack); // [5]

engine.step(); // bipush 10
console.log(frame.operandStack); // [5, 10]

engine.step(); // iadd
console.log(frame.operandStack); // [15]

engine.step(); // istore_1
console.log(frame.localVariables[1]); // 15

engine.step(); // return
console.log(engine.finished); // true
```

---

## ⚠️ 주의사항

### 1. Signed vs Unsigned
`bipush`와 `sipush`는 signed 값입니다.

```javascript
// ✅ Good
const signedValue = value > 127 ? value - 256 : value;

// ❌ Bad
const value = bytecode[pc + 1]; // 항상 양수
```

### 2. PC 관리
분기 명령어는 PC를 직접 설정하므로 `incrementPC`를 호출하면 안 됩니다.

```javascript
// ✅ Good
if (condition) {
    frame.setPC(pc + offset);
} else {
    frame.incrementPC(3);
}

// ❌ Bad
if (condition) {
    frame.setPC(pc + offset);
}
frame.incrementPC(3); // 조건 관계없이 항상 증가
```

### 3. 분기 Offset
분기 명령어의 offset은 **현재 명령어의 PC**를 기준으로 합니다.

```javascript
// ✅ Good
frame.setPC(pc + offset); // 현재 PC + offset

// ❌ Bad
frame.setPC(offset); // 절대 주소
```

---

## 📚 참고 자료

- [JVM Spec Chapter 6 - Instruction Set](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-6.html)
- [JVM Instruction Listings](https://en.wikipedia.org/wiki/Java_bytecode_instruction_listings)

---

## 📈 다음 단계

Executor 구현이 완료되면:
1. [`src/visualizer/`](../visualizer/README.md) - UI 및 실시간 시각화 구현
