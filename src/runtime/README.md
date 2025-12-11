# Runtime 모듈

JVM의 런타임 데이터 영역(Runtime Data Area)을 구현하는 모듈입니다. 바이트코드 실행 중에 필요한 메모리 구조를 제공합니다.

## 📁 파일 구조

```
runtime/
├── StackFrame.js        # 메서드 호출 시 생성되는 프레임
├── ThreadStack.js       # 스레드의 콜 스택 (Frame의 스택)
└── RuntimeDataArea.js   # 전체 런타임 영역 관리자
```

---

## 🏗️ JVM 런타임 데이터 영역 구조

```
Runtime Data Area
│
├── Method Area (생략 - Constant Pool로 대체)
│
├── Heap (생략 또는 단순화)
│
└── JVM Stacks (ThreadStack)
    │
    └── Stack Frames (StackFrame) - 여러 개
        │
        ├── Operand Stack      ← 연산에 사용
        ├── Local Variables    ← 지역 변수/파라미터
        └── PC (Program Counter)
```

---

## 📄 StackFrame.js

### 역할
하나의 메서드 호출을 나타내는 프레임입니다. 각 메서드 호출마다 새로운 StackFrame이 생성됩니다.

### 구성 요소

#### 1. Operand Stack
- 연산의 피연산자를 저장하는 스택
- LIFO(Last In First Out) 구조
- 크기: Code Attribute의 `max_stack` 값

**예시**:
```
바이트코드: bipush 5, bipush 10, iadd

실행 과정:
1. bipush 5    →  [5]
2. bipush 10   →  [5, 10]
3. iadd        →  [15]   (5 + 10 = 15)
```

#### 2. Local Variables
- 지역 변수와 메서드 파라미터를 저장하는 배열
- 인덱스로 접근 (0부터 시작)
- 크기: Code Attribute의 `max_locals` 값

**예시**:
```java
public static void main(String[] args) {  // args는 locals[0]
    int x = 5;                            // x는 locals[1]
    int y = 10;                           // y는 locals[2]
}
```

#### 3. Program Counter (PC)
- 현재 실행 중인 바이트코드의 위치 (인덱스)
- 각 명령어 실행 후 증가

### 주요 메서드

#### Stack 관련
- `push(value)`: Operand Stack에 값 추가
- `pop()`: Operand Stack에서 값 제거 및 반환
- `peek()`: Operand Stack의 top 값 확인 (제거하지 않음)

#### Local Variables 관련
- `loadLocal(index)`: Local Variables[index] 값을 Operand Stack에 push
- `storeLocal(index, value)`: Operand Stack에서 pop한 값을 Local Variables[index]에 저장
- `getLocal(index)`: Local Variables[index] 값 반환 (스택에 넣지 않음)
- `setLocal(index, value)`: Local Variables[index]에 값 설정 (스택에서 꺼내지 않음)

#### PC 관련
- `getPC()`: 현재 PC 값 반환
- `setPC(value)`: PC 값 설정 (분기 명령어에서 사용)
- `incrementPC(offset)`: PC를 offset만큼 증가

### 구현 예시

```javascript
class StackFrame {
    constructor(maxStack, maxLocals) {
        this.operandStack = [];
        this.maxStack = maxStack;

        this.localVariables = new Array(maxLocals).fill(0);
        this.maxLocals = maxLocals;

        this.pc = 0;
    }

    // ===== Operand Stack =====

    push(value) {
        if (this.operandStack.length >= this.maxStack) {
            throw new Error('Operand Stack overflow');
        }
        this.operandStack.push(value);
    }

    pop() {
        if (this.operandStack.length === 0) {
            throw new Error('Operand Stack underflow');
        }
        return this.operandStack.pop();
    }

    peek() {
        if (this.operandStack.length === 0) {
            throw new Error('Operand Stack is empty');
        }
        return this.operandStack[this.operandStack.length - 1];
    }

    // ===== Local Variables =====

    loadLocal(index) {
        if (index < 0 || index >= this.maxLocals) {
            throw new Error(`Invalid local variable index: ${index}`);
        }
        const value = this.localVariables[index];
        this.push(value);
    }

    storeLocal(index) {
        if (index < 0 || index >= this.maxLocals) {
            throw new Error(`Invalid local variable index: ${index}`);
        }
        const value = this.pop();
        this.localVariables[index] = value;
    }

    getLocal(index) {
        return this.localVariables[index];
    }

    setLocal(index, value) {
        this.localVariables[index] = value;
    }

    // ===== Program Counter =====

    getPC() {
        return this.pc;
    }

    setPC(value) {
        this.pc = value;
    }

    incrementPC(offset = 1) {
        this.pc += offset;
    }

    // ===== 디버깅 =====

    toString() {
        return `StackFrame {
  PC: ${this.pc}
  Operand Stack: [${this.operandStack.join(', ')}]
  Local Variables: [${this.localVariables.join(', ')}]
}`;
    }
}
```

### 테스트 예시
```javascript
const frame = new StackFrame(10, 5);

// bipush 5
frame.push(5);
console.log(frame.operandStack); // [5]

// bipush 10
frame.push(10);
console.log(frame.operandStack); // [5, 10]

// iadd
const b = frame.pop(); // 10
const a = frame.pop(); // 5
frame.push(a + b);     // 15
console.log(frame.operandStack); // [15]

// istore_1 (locals[1] = 15)
frame.storeLocal(1);
console.log(frame.localVariables); // [0, 15, 0, 0, 0]
```

### 참고 자료
- [JVM Spec 2.6 - Frames](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.6)

---

## 📄 ThreadStack.js

### 역할
메서드 호출 체인을 관리하는 콜 스택입니다. 메서드가 호출될 때마다 새로운 StackFrame을 push하고, 메서드가 종료되면 pop합니다.

### 구조
```
ThreadStack
│
├── StackFrame (main)         ← Current Frame
│
├── StackFrame (method1)
│
└── StackFrame (method2)
```

### 주요 메서드

#### `pushFrame(frame)`
- 새로운 StackFrame을 콜 스택에 추가
- 메서드 호출 시 사용

#### `popFrame()`
- 현재 StackFrame을 제거하고 반환
- 메서드 종료 시 사용

#### `currentFrame()`
- 현재 실행 중인 StackFrame 반환
- 가장 자주 사용되는 메서드

#### `isEmpty()`
- 콜 스택이 비어있는지 확인

### 구현 예시

```javascript
class ThreadStack {
    constructor() {
        this.frames = [];
    }

    pushFrame(frame) {
        this.frames.push(frame);
    }

    popFrame() {
        if (this.frames.length === 0) {
            throw new Error('Call stack is empty');
        }
        return this.frames.pop();
    }

    currentFrame() {
        if (this.frames.length === 0) {
            throw new Error('No current frame');
        }
        return this.frames[this.frames.length - 1];
    }

    isEmpty() {
        return this.frames.length === 0;
    }

    size() {
        return this.frames.length;
    }

    toString() {
        return `ThreadStack (${this.frames.length} frames):\n` +
            this.frames.map((frame, i) =>
                `  [${i}] ${frame.toString()}`
            ).join('\n');
    }
}
```

### 사용 예시

```javascript
const threadStack = new ThreadStack();

// main 메서드 호출
const mainFrame = new StackFrame(10, 4);
threadStack.pushFrame(mainFrame);

// add 메서드 호출
const addFrame = new StackFrame(5, 3);
threadStack.pushFrame(addFrame);

console.log(threadStack.size()); // 2

// add 메서드 종료
const result = threadStack.popFrame();

// main 메서드 계속 실행
const current = threadStack.currentFrame();
```

### 참고 자료
- [JVM Spec 2.5.2 - JVM Stacks](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.5.2)

---

## 📄 RuntimeDataArea.js

### 역할
전체 런타임 데이터 영역을 관리하는 최상위 클래스입니다. ThreadStack을 포함하며, 필요시 Heap이나 Method Area를 추가할 수 있습니다.

### 구성 요소
- **threadStack**: ThreadStack 인스턴스
- **constantPool**: 파서에서 받은 Constant Pool 참조
- **output**: `System.out.println`의 출력을 저장하는 배열

### 주요 메서드

#### `initialize(constantPool)`
- Constant Pool을 설정하고 초기화

#### `createFrame(maxStack, maxLocals)`
- 새로운 StackFrame을 생성하여 ThreadStack에 push

#### `getCurrentFrame()`
- 현재 실행 중인 StackFrame 반환

#### `print(value)`
- `System.out.println` 구현 (output 배열에 추가)

### 구현 예시

```javascript
class RuntimeDataArea {
    constructor() {
        this.threadStack = new ThreadStack();
        this.constantPool = null;
        this.output = [];
    }

    initialize(constantPool) {
        this.constantPool = constantPool;
    }

    createFrame(maxStack, maxLocals) {
        const frame = new StackFrame(maxStack, maxLocals);
        this.threadStack.pushFrame(frame);
        return frame;
    }

    getCurrentFrame() {
        return this.threadStack.currentFrame();
    }

    destroyFrame() {
        return this.threadStack.popFrame();
    }

    // System.out.println 구현
    print(value) {
        this.output.push(String(value));
        console.log(value); // 브라우저 콘솔에도 출력
    }

    getOutput() {
        return this.output;
    }

    // 디버깅 및 시각화용
    getState() {
        return {
            currentFrame: this.getCurrentFrame(),
            callStackSize: this.threadStack.size(),
            output: this.output
        };
    }

    toString() {
        return `RuntimeDataArea {
  ${this.threadStack.toString()}
  Output: [${this.output.join(', ')}]
}`;
    }
}
```

### 사용 예시

```javascript
const runtimeData = new RuntimeDataArea();
runtimeData.initialize(constantPool);

// main 메서드 시작
runtimeData.createFrame(10, 4);

// 연산 수행
const frame = runtimeData.getCurrentFrame();
frame.push(5);
frame.push(10);
const sum = frame.pop() + frame.pop();
frame.push(sum);

// System.out.println(sum)
const value = frame.pop();
runtimeData.print(value); // 출력: 15

// 프로그램 상태 확인
console.log(runtimeData.getState());
```

---

## 🧪 통합 테스트

### 간단한 시나리오
```java
public class Test {
    public static void main(String[] args) {
        int x = 5;
        int y = 10;
        int sum = x + y;
        System.out.println(sum);
    }
}
```

### 바이트코드
```
0: bipush 5      // Push 5
2: istore_1      // Store to locals[1]
3: bipush 10     // Push 10
5: istore_2      // Store to locals[2]
6: iload_1       // Load locals[1]
7: iload_2       // Load locals[2]
8: iadd          // Add
9: istore_3      // Store to locals[3]
10: getstatic #2 // System.out
13: iload_3      // Load locals[3]
14: invokevirtual #3 // println
17: return
```

### 실행 흐름
```javascript
const runtimeData = new RuntimeDataArea();
runtimeData.initialize(constantPool);

// main 메서드 프레임 생성
const frame = runtimeData.createFrame(2, 4);

// bipush 5
frame.push(5);

// istore_1
frame.storeLocal(1);

// bipush 10
frame.push(10);

// istore_2
frame.storeLocal(2);

// iload_1
frame.loadLocal(1);

// iload_2
frame.loadLocal(2);

// iadd
const b = frame.pop();
const a = frame.pop();
frame.push(a + b);

// istore_3
frame.storeLocal(3);

// System.out.println (간소화)
frame.loadLocal(3);
const value = frame.pop();
runtimeData.print(value);

console.log(runtimeData.getOutput()); // ['15']
```

---

## 🎨 시각화 지원

각 클래스는 `toString()` 메서드를 제공하여 디버깅과 시각화를 쉽게 합니다.

### 디버깅 출력 예시
```javascript
console.log(runtimeData.toString());

// 출력:
// RuntimeDataArea {
//   ThreadStack (1 frames):
//     [0] StackFrame {
//       PC: 10
//       Operand Stack: []
//       Local Variables: [0, 5, 10, 15]
//     }
//   Output: [15]
// }
```

---

## ⚠️ 주의사항

### 1. Stack Overflow/Underflow
항상 스택의 경계를 체크해야 합니다.

```javascript
// ✅ Good
pop() {
    if (this.operandStack.length === 0) {
        throw new Error('Operand Stack underflow');
    }
    return this.operandStack.pop();
}

// ❌ Bad
pop() {
    return this.operandStack.pop(); // undefined 반환 가능
}
```

### 2. Local Variables 초기화
Local Variables는 0으로 초기화됩니다.

```javascript
// ✅ Good
this.localVariables = new Array(maxLocals).fill(0);

// ❌ Bad
this.localVariables = new Array(maxLocals); // undefined로 채워짐
```

### 3. PC 관리
분기 명령어 (if, goto)는 PC를 직접 설정하므로, increment를 별도로 처리해야 합니다.

---

## 📚 다음 단계

Runtime 구현이 완료되면:
1. [`src/executor/`](../executor/README.md) - 명령어 실행 엔진 구현
2. [`src/visualizer/`](../visualizer/README.md) - UI 및 시각화
