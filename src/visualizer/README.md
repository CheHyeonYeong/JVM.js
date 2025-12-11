# Visualizer 모듈

JVM 실행 과정을 실시간으로 시각화하고 사용자 인터랙션을 처리하는 UI 모듈입니다.

## 📁 파일 구조

```
visualizer/
├── Visualizer.js      # 런타임 상태 시각화 및 UI 업데이트
└── Disassembler.js    # 바이트코드를 사람이 읽을 수 있는 형태로 변환
```

---

## 📄 Disassembler.js

### 역할
바이트코드(Uint8Array)를 읽어서 명령어를 사람이 읽을 수 있는 형태로 변환합니다.

### 주요 기능
- 바이트코드를 디스어셈블하여 명령어 리스트 생성
- Constant Pool 참조 해석
- 분기 target 계산 및 표시

### 주요 메서드

#### `disassemble(bytecode, constantPool)`
- **입력**:
  - bytecode: Uint8Array
  - constantPool: Constant Pool 배열
- **출력**: 명령어 리스트 배열

#### 출력 형식
```javascript
[
    { pc: 0, opcode: 0x10, instruction: 'bipush', operands: [5] },
    { pc: 2, opcode: 0x3c, instruction: 'istore_1', operands: [] },
    { pc: 3, opcode: 0xa7, instruction: 'goto', operands: [10], comment: '→ 13' },
    // ...
]
```

### 구현 예시

```javascript
class Disassembler {
    constructor(constantPool) {
        this.constantPool = constantPool;
        this.opcodeNames = this._initOpcodeNames();
    }

    disassemble(bytecode) {
        const instructions = [];
        let pc = 0;

        while (pc < bytecode.length) {
            const opcode = bytecode[pc];
            const instruction = this._disassembleInstruction(bytecode, pc);
            instructions.push(instruction);
            pc += instruction.size;
        }

        return instructions;
    }

    _disassembleInstruction(bytecode, pc) {
        const opcode = bytecode[pc];
        const name = this.opcodeNames[opcode] || `unknown_${opcode}`;

        switch (opcode) {
            // 인자 없는 명령어
            case 0x03: // iconst_0
            case 0x04: // iconst_1
            case 0x1a: // iload_0
            case 0x3b: // istore_0
            case 0x60: // iadd
            case 0xb1: // return
                return { pc, opcode, instruction: name, operands: [], size: 1 };

            // 1바이트 인자
            case 0x10: // bipush
                const value = bytecode[pc + 1];
                const signedValue = value > 127 ? value - 256 : value;
                return {
                    pc,
                    opcode,
                    instruction: name,
                    operands: [signedValue],
                    size: 2
                };

            // 2바이트 인자 (분기)
            case 0x9f: // if_icmpeq
            case 0xa0: // if_icmpne
            case 0xa1: // if_icmplt
            case 0xa2: // if_icmpge
            case 0xa3: // if_icmpgt
            case 0xa4: // if_icmple
            case 0xa7: // goto
                const byte1 = bytecode[pc + 1];
                const byte2 = bytecode[pc + 2];
                const offset = (byte1 << 8) | byte2;
                const signedOffset = offset > 32767 ? offset - 65536 : offset;
                const target = pc + signedOffset;
                return {
                    pc,
                    opcode,
                    instruction: name,
                    operands: [signedOffset],
                    comment: `→ ${target}`,
                    size: 3
                };

            // 2바이트 인자 (Constant Pool 참조)
            case 0xb2: // getstatic
            case 0xb6: // invokevirtual
            case 0xb8: // invokestatic
                const indexByte1 = bytecode[pc + 1];
                const indexByte2 = bytecode[pc + 2];
                const cpIndex = (indexByte1 << 8) | indexByte2;

                // Constant Pool에서 이름 가져오기
                const comment = this._resolveConstantPool(cpIndex);

                return {
                    pc,
                    opcode,
                    instruction: name,
                    operands: [cpIndex],
                    comment: comment,
                    size: 3
                };

            // 기타
            default:
                return {
                    pc,
                    opcode,
                    instruction: `unknown_0x${opcode.toString(16)}`,
                    operands: [],
                    size: 1
                };
        }
    }

    _resolveConstantPool(index) {
        // Constant Pool 참조 해석
        try {
            const entry = this.constantPool[index];
            if (!entry) return `#${index}`;

            switch (entry.tag) {
                case 7: // CONSTANT_Class
                    const className = this.constantPool[entry.nameIndex].string;
                    return className;

                case 10: // CONSTANT_Methodref
                    const classIndex = entry.classIndex;
                    const nameAndTypeIndex = entry.nameAndTypeIndex;

                    const classEntry = this.constantPool[classIndex];
                    const nameAndType = this.constantPool[nameAndTypeIndex];

                    const methodClass = this.constantPool[classEntry.nameIndex].string;
                    const methodName = this.constantPool[nameAndType.nameIndex].string;
                    const methodDesc = this.constantPool[nameAndType.descriptorIndex].string;

                    return `${methodClass}.${methodName}${methodDesc}`;

                default:
                    return `#${index}`;
            }
        } catch (e) {
            return `#${index}`;
        }
    }

    _initOpcodeNames() {
        return {
            0x02: 'iconst_m1',
            0x03: 'iconst_0',
            0x04: 'iconst_1',
            0x05: 'iconst_2',
            0x06: 'iconst_3',
            0x07: 'iconst_4',
            0x08: 'iconst_5',
            0x10: 'bipush',
            0x11: 'sipush',
            0x15: 'iload',
            0x1a: 'iload_0',
            0x1b: 'iload_1',
            0x1c: 'iload_2',
            0x1d: 'iload_3',
            0x36: 'istore',
            0x3b: 'istore_0',
            0x3c: 'istore_1',
            0x3d: 'istore_2',
            0x3e: 'istore_3',
            0x60: 'iadd',
            0x64: 'isub',
            0x68: 'imul',
            0x6c: 'idiv',
            0x70: 'irem',
            0x84: 'iinc',
            0x9f: 'if_icmpeq',
            0xa0: 'if_icmpne',
            0xa1: 'if_icmplt',
            0xa2: 'if_icmpge',
            0xa3: 'if_icmpgt',
            0xa4: 'if_icmple',
            0xa7: 'goto',
            0xac: 'ireturn',
            0xb1: 'return',
            0xb2: 'getstatic',
            0xb6: 'invokevirtual',
            0xb8: 'invokestatic',
        };
    }

    formatInstruction(instruction) {
        let result = `${instruction.pc}: ${instruction.instruction}`;
        if (instruction.operands.length > 0) {
            result += ' ' + instruction.operands.join(', ');
        }
        if (instruction.comment) {
            result += ` // ${instruction.comment}`;
        }
        return result;
    }
}
```

---

## 📄 Visualizer.js

### 역할
RuntimeDataArea의 상태를 읽어서 HTML DOM을 업데이트하고, 사용자 인터랙션(Step, Run, Reset)을 처리합니다.

### UI 구성

```
┌─────────────────────────────────────────┐
│           JVM.js Visualizer             │
├──────────────────┬──────────────────────┤
│  Bytecode        │  Runtime State       │
│  (좌측)          │  (우측)              │
│                  │                      │
│  0: bipush 5 ←   │  Operand Stack       │
│  2: istore_1     │  ┌──────────────┐   │
│  3: bipush 10    │  │      5       │   │
│  5: istore_2     │  └──────────────┘   │
│  6: iload_1      │                      │
│  ...             │  Local Variables     │
│                  │  [0]: 0              │
│                  │  [1]: 5              │
│                  │                      │
│                  │  PC: 0               │
├──────────────────┴──────────────────────┤
│  [ Step ]  [ Run ]  [ Reset ]           │
├──────────────────────────────────────────┤
│  Output:                                 │
│  > 15                                    │
└──────────────────────────────────────────┘
```

### 주요 메서드

#### `constructor(runtimeData, executionEngine, disassembler)`
- RuntimeDataArea, ExecutionEngine, Disassembler 인스턴스를 받음

#### `initialize()`
- UI 요소 초기화
- 이벤트 리스너 등록
- 바이트코드 디스어셈블 및 표시

#### `updateUI()`
- 현재 RuntimeDataArea 상태를 읽어서 DOM 업데이트
- Operand Stack, Local Variables, PC 표시

#### `highlightCurrentInstruction(pc)`
- 현재 실행 중인 명령어 하이라이트

#### `onStepClick()`
- Step 버튼 클릭 핸들러
- ExecutionEngine.step() 호출 후 UI 업데이트

#### `onRunClick()`
- Run 버튼 클릭 핸들러
- ExecutionEngine.run() 호출 후 UI 업데이트

#### `onResetClick()`
- Reset 버튼 클릭 핸들러
- 상태 초기화

### 구현 예시

```javascript
class Visualizer {
    constructor(runtimeData, executionEngine, disassembler) {
        this.runtimeData = runtimeData;
        this.executionEngine = executionEngine;
        this.disassembler = disassembler;

        this.elements = {
            bytecodePanel: document.getElementById('bytecode-panel'),
            stackPanel: document.getElementById('stack-panel'),
            localsPanel: document.getElementById('locals-panel'),
            pcPanel: document.getElementById('pc-panel'),
            outputPanel: document.getElementById('output-panel'),
            stepButton: document.getElementById('step-button'),
            runButton: document.getElementById('run-button'),
            resetButton: document.getElementById('reset-button')
        };
    }

    initialize() {
        // 바이트코드 디스어셈블 및 표시
        const instructions = this.disassembler.disassemble(
            this.executionEngine.bytecode
        );
        this.renderBytecode(instructions);

        // 이벤트 리스너 등록
        this.elements.stepButton.addEventListener('click', () => this.onStepClick());
        this.elements.runButton.addEventListener('click', () => this.onRunClick());
        this.elements.resetButton.addEventListener('click', () => this.onResetClick());

        // 초기 UI 업데이트
        this.updateUI();
    }

    renderBytecode(instructions) {
        const html = instructions.map(inst => {
            const formatted = this.disassembler.formatInstruction(inst);
            return `<div class="instruction" data-pc="${inst.pc}">${formatted}</div>`;
        }).join('');

        this.elements.bytecodePanel.innerHTML = html;
    }

    updateUI() {
        try {
            const frame = this.runtimeData.getCurrentFrame();

            // Operand Stack 업데이트
            this.renderStack(frame.operandStack);

            // Local Variables 업데이트
            this.renderLocals(frame.localVariables);

            // PC 업데이트
            this.renderPC(frame.getPC());

            // 현재 명령어 하이라이트
            this.highlightCurrentInstruction(frame.getPC());

            // 출력 업데이트
            this.renderOutput(this.runtimeData.getOutput());
        } catch (e) {
            // 프로그램 종료 시
            console.log('Program finished or no active frame');
        }
    }

    renderStack(stack) {
        if (stack.length === 0) {
            this.elements.stackPanel.innerHTML = '<div class="empty">Empty</div>';
            return;
        }

        const html = stack.map((value, index) =>
            `<div class="stack-item">${value}</div>`
        ).reverse().join(''); // Top이 위에 오도록 reverse

        this.elements.stackPanel.innerHTML = html;
    }

    renderLocals(locals) {
        const html = locals.map((value, index) =>
            `<div class="local-var">[${index}]: ${value}</div>`
        ).join('');

        this.elements.localsPanel.innerHTML = html;
    }

    renderPC(pc) {
        this.elements.pcPanel.textContent = `PC: ${pc}`;
    }

    renderOutput(output) {
        if (output.length === 0) {
            this.elements.outputPanel.innerHTML = '<div class="empty">No output</div>';
            return;
        }

        const html = output.map(line =>
            `<div class="output-line">&gt; ${line}</div>`
        ).join('');

        this.elements.outputPanel.innerHTML = html;
    }

    highlightCurrentInstruction(pc) {
        // 이전 하이라이트 제거
        document.querySelectorAll('.instruction.current').forEach(el =>
            el.classList.remove('current')
        );

        // 현재 명령어 하이라이트
        const currentInstruction = document.querySelector(
            `.instruction[data-pc="${pc}"]`
        );
        if (currentInstruction) {
            currentInstruction.classList.add('current');
            currentInstruction.scrollIntoView({ block: 'nearest' });
        }
    }

    onStepClick() {
        try {
            const result = this.executionEngine.step();
            this.updateUI();

            if (result.finished) {
                alert('Program finished!');
                this.elements.stepButton.disabled = true;
                this.elements.runButton.disabled = true;
            }
        } catch (e) {
            alert(`Error: ${e.message}`);
            console.error(e);
        }
    }

    onRunClick() {
        try {
            // Run 버튼 비활성화
            this.elements.runButton.disabled = true;
            this.elements.stepButton.disabled = true;

            // 애니메이션을 위해 requestAnimationFrame 사용
            const runStep = () => {
                const result = this.executionEngine.step();
                this.updateUI();

                if (!result.finished) {
                    requestAnimationFrame(runStep);
                } else {
                    alert('Program finished!');
                }
            };

            runStep();
        } catch (e) {
            alert(`Error: ${e.message}`);
            console.error(e);
            this.elements.runButton.disabled = false;
            this.elements.stepButton.disabled = false;
        }
    }

    onResetClick() {
        try {
            this.executionEngine.reset();
            this.runtimeData.output = [];

            // 프레임 리셋
            const frame = this.runtimeData.getCurrentFrame();
            frame.operandStack = [];
            frame.localVariables.fill(0);
            frame.setPC(0);

            this.updateUI();

            // 버튼 활성화
            this.elements.stepButton.disabled = false;
            this.elements.runButton.disabled = false;
        } catch (e) {
            alert(`Error: ${e.message}`);
            console.error(e);
        }
    }
}
```

---

## 🎨 CSS 스타일링 (style.css)

### 레이아웃
```css
body {
    font-family: 'Courier New', monospace;
    margin: 0;
    padding: 20px;
    background: #1e1e1e;
    color: #d4d4d4;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
}

.main-panel {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-bottom: 20px;
}

.panel {
    background: #252526;
    border: 1px solid #3e3e42;
    border-radius: 4px;
    padding: 15px;
}

.panel-title {
    font-weight: bold;
    margin-bottom: 10px;
    color: #4ec9b0;
}
```

### 바이트코드 패널
```css
.instruction {
    padding: 4px 8px;
    margin: 2px 0;
    border-radius: 2px;
    font-size: 14px;
}

.instruction.current {
    background: #094771;
    border-left: 3px solid #007acc;
}

.instruction:hover {
    background: #2a2d2e;
}
```

### 스택 및 로컬 변수
```css
.stack-item {
    background: #1e3a5f;
    border: 1px solid #4ec9b0;
    padding: 8px;
    margin: 4px 0;
    border-radius: 4px;
    text-align: center;
}

.local-var {
    padding: 4px 8px;
    margin: 2px 0;
    font-family: 'Courier New', monospace;
}

.empty {
    color: #6a6a6a;
    font-style: italic;
    text-align: center;
    padding: 20px;
}
```

### 버튼
```css
.controls {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

button {
    background: #0e639c;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
}

button:hover {
    background: #1177bb;
}

button:disabled {
    background: #3e3e42;
    cursor: not-allowed;
}
```

---

## 🧪 통합 테스트

### index.html 기본 구조
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>JVM.js</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>JVM.js - Browser-based JVM</h1>

        <div class="controls">
            <button id="step-button">Step</button>
            <button id="run-button">Run</button>
            <button id="reset-button">Reset</button>
        </div>

        <div class="main-panel">
            <div class="panel">
                <div class="panel-title">📝 Bytecode</div>
                <div id="bytecode-panel"></div>
            </div>

            <div class="panel">
                <div class="panel-title">🎯 Runtime State</div>

                <div class="panel-title">Operand Stack</div>
                <div id="stack-panel"></div>

                <div class="panel-title">Local Variables</div>
                <div id="locals-panel"></div>

                <div id="pc-panel"></div>
            </div>
        </div>

        <div class="panel">
            <div class="panel-title">📤 Output</div>
            <div id="output-panel"></div>
        </div>
    </div>

    <script type="module" src="src/parser/ClassFileParser.js"></script>
    <script type="module" src="src/runtime/RuntimeDataArea.js"></script>
    <script type="module" src="src/executor/ExecutionEngine.js"></script>
    <script type="module" src="src/visualizer/Visualizer.js"></script>
    <script type="module" src="main.js"></script>
</body>
</html>
```

---

## 📚 다음 단계

Visualizer 구현이 완료되면:
1. 전체 통합 테스트
2. 다양한 Java 프로그램으로 테스트
3. 버그 수정 및 최적화
4. GitHub Pages에 배포
