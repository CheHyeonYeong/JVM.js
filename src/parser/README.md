# Parser 모듈

Java `.class` 파일을 파싱하여 바이트코드와 메타데이터를 추출하는 모듈입니다.

## 📁 파일 구조

```
parser/
├── ClassFileParser.js      # 메인 파서 (전체 Class 파일 구조)
├── ConstantPoolParser.js   # Constant Pool 전용 파서
└── MethodParser.js          # Method 및 Code Attribute 파서
```

---

## 📄 ClassFileParser.js

### 역할
Java Class 파일의 전체 구조를 파싱하는 메인 파서입니다.

### 파싱 순서
```
ClassFile {
    u4              magic;              // 0xCAFEBABE
    u2              minor_version;
    u2              major_version;
    u2              constant_pool_count;
    cp_info         constant_pool[constant_pool_count-1];
    u2              access_flags;
    u2              this_class;
    u2              super_class;
    u2              interfaces_count;
    u2              interfaces[interfaces_count];
    u2              fields_count;
    field_info      fields[fields_count];
    u2              methods_count;
    method_info     methods[methods_count];
    u2              attributes_count;
    attribute_info  attributes[attributes_count];
}
```

### 주요 메서드

#### `parse(arrayBuffer)`
- **입력**: ArrayBuffer (`.class` 파일의 바이너리 데이터)
- **출력**: 파싱된 클래스 정보 객체
- **동작**:
  1. DataView 생성
  2. Magic Number 검증 (0xCAFEBABE)
  3. Version 정보 읽기
  4. Constant Pool 파싱 (ConstantPoolParser에 위임)
  5. Access Flags, this_class, super_class 읽기
  6. Interfaces 파싱 (우선순위 낮음)
  7. Fields 파싱 (우선순위 낮음)
  8. Methods 파싱 (MethodParser에 위임)
  9. Attributes 파싱

#### `_readU1(dataView, offset)` / `_readU2()` / `_readU4()`
- **역할**: 1/2/4 바이트 unsigned 정수를 Big Endian으로 읽기
- **중요**: JVM은 Big Endian을 사용합니다!

### 구현 예시
```javascript
class ClassFileParser {
    parse(arrayBuffer) {
        const dataView = new DataView(arrayBuffer);
        let offset = 0;

        // Magic Number (0xCAFEBABE)
        const magic = this._readU4(dataView, offset);
        offset += 4;
        if (magic !== 0xCAFEBABE) {
            throw new Error(`Invalid magic number: 0x${magic.toString(16)}`);
        }

        // Version
        const minorVersion = this._readU2(dataView, offset);
        offset += 2;
        const majorVersion = this._readU2(dataView, offset);
        offset += 2;

        // ... 계속

        return {
            magic,
            minorVersion,
            majorVersion,
            constantPool,
            methods,
            // ...
        };
    }

    _readU4(dataView, offset) {
        return dataView.getUint32(offset, false); // false = big endian
    }
}
```

### 참고 자료
- [JVM Spec 4.1 - ClassFile Structure](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.1)

---

## 📄 ConstantPoolParser.js

### 역할
Constant Pool의 각 entry를 타입별로 파싱합니다. Constant Pool은 JVM의 심볼 테이블로, 클래스/메서드/필드 이름, 상수 등을 저장합니다.

### 중요 개념
- Constant Pool 인덱스는 **1부터 시작** (0은 예약됨)
- 각 entry는 1바이트 tag로 시작하며, tag에 따라 크기가 다름
- LONG과 DOUBLE은 2개의 슬롯을 차지함

### 주요 Constant 타입

| Tag | 타입 | 크기 | 설명 |
|-----|------|------|------|
| 1 | CONSTANT_Utf8 | 가변 | UTF-8 문자열 |
| 3 | CONSTANT_Integer | 4 bytes | int 상수 |
| 7 | CONSTANT_Class | 2 bytes | 클래스/인터페이스 참조 |
| 8 | CONSTANT_String | 2 bytes | String 상수 |
| 9 | CONSTANT_Fieldref | 4 bytes | 필드 참조 |
| 10 | CONSTANT_Methodref | 4 bytes | 메서드 참조 |
| 12 | CONSTANT_NameAndType | 4 bytes | 이름 및 타입 정보 |

### 구현 우선순위
1. **Phase 1** (필수):
   - CONSTANT_Utf8 (1)
   - CONSTANT_Integer (3)
   - CONSTANT_Class (7)
   - CONSTANT_Methodref (10)
   - CONSTANT_NameAndType (12)

2. **Phase 2** (추가):
   - CONSTANT_Fieldref (9) - 필드 접근 시
   - CONSTANT_String (8) - 문자열 리터럴 사용 시

3. **Phase 3** (선택):
   - CONSTANT_Float (4)
   - CONSTANT_Long (5)
   - CONSTANT_Double (6)

### 주요 메서드

#### `parseConstantPool(dataView, offset, count)`
- **입력**:
  - dataView: 클래스 파일의 DataView
  - offset: Constant Pool 시작 위치
  - count: constant_pool_count 값
- **출력**:
  - constantPool: 파싱된 constant pool 배열
  - newOffset: 다음 읽을 위치

#### `_parseUtf8(dataView, offset)`
- UTF-8 문자열 파싱
- 구조: `u1 tag | u2 length | u1 bytes[length]`
- **중요**: JavaScript의 `TextDecoder`를 사용하여 디코딩

#### `_parseMethodref(dataView, offset)`
- 메서드 참조 파싱
- 구조: `u1 tag | u2 class_index | u2 name_and_type_index`

### 구현 예시
```javascript
const CONSTANT_UTF8 = 1;
const CONSTANT_INTEGER = 3;
const CONSTANT_CLASS = 7;

class ConstantPoolParser {
    parseConstantPool(dataView, offset, count) {
        const constantPool = new Array(count);
        let currentOffset = offset;

        // 인덱스 1부터 시작 (0은 예약됨)
        for (let i = 1; i < count; i++) {
            const tag = dataView.getUint8(currentOffset);
            currentOffset += 1;

            switch (tag) {
                case CONSTANT_UTF8:
                    const result = this._parseUtf8(dataView, currentOffset);
                    constantPool[i] = result.entry;
                    currentOffset = result.offset;
                    break;

                case CONSTANT_CLASS:
                    // ...
                    break;

                // ... 다른 타입들
            }
        }

        return { constantPool, offset: currentOffset };
    }

    _parseUtf8(dataView, offset) {
        const length = dataView.getUint16(offset, false);
        offset += 2;

        const bytes = new Uint8Array(dataView.buffer, offset, length);
        const decoder = new TextDecoder('utf-8');
        const string = decoder.decode(bytes);
        offset += length;

        return {
            entry: { tag: CONSTANT_UTF8, string },
            offset
        };
    }
}
```

### 디버깅 팁
```bash
# Constant Pool 확인
javap -v Simple.class | grep -A 30 "Constant pool"
```

### 참고 자료
- [JVM Spec 4.4 - The Constant Pool](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.4)

---

## 📄 MethodParser.js

### 역할
메서드 정보와 Code Attribute를 파싱합니다. Code Attribute에는 실제 실행할 바이트코드가 포함되어 있습니다.

### Method 구조
```
method_info {
    u2              access_flags;
    u2              name_index;          // Constant Pool 참조
    u2              descriptor_index;    // Constant Pool 참조
    u2              attributes_count;
    attribute_info  attributes[attributes_count];
}
```

### Code Attribute 구조 (가장 중요!)
```
Code_attribute {
    u2 attribute_name_index;
    u4 attribute_length;
    u2 max_stack;              // Operand Stack 최대 깊이
    u2 max_locals;             // Local Variables 최대 개수
    u4 code_length;
    u1 code[code_length];      // 바이트코드!
    u2 exception_table_length;
    {   u2 start_pc;
        u2 end_pc;
        u2 handler_pc;
        u2 catch_type;
    } exception_table[exception_table_length];
    u2 attributes_count;
    attribute_info attributes[attributes_count];
}
```

### 주요 메서드

#### `parseMethods(dataView, offset, methodsCount, constantPool)`
- 모든 메서드를 파싱
- 특히 `main` 메서드의 Code Attribute를 추출

#### `_parseCodeAttribute(dataView, offset)`
- Code Attribute 파싱
- **출력**:
  - `maxStack`: Operand Stack 크기
  - `maxLocals`: Local Variable 개수
  - `code`: 바이트코드 배열 (Uint8Array)

### 구현 예시
```javascript
class MethodParser {
    parseMethods(dataView, offset, methodsCount, constantPool) {
        const methods = [];
        let currentOffset = offset;

        for (let i = 0; i < methodsCount; i++) {
            const accessFlags = dataView.getUint16(currentOffset, false);
            currentOffset += 2;

            const nameIndex = dataView.getUint16(currentOffset, false);
            currentOffset += 2;
            const methodName = constantPool[nameIndex].string;

            const descriptorIndex = dataView.getUint16(currentOffset, false);
            currentOffset += 2;

            const attributesCount = dataView.getUint16(currentOffset, false);
            currentOffset += 2;

            let codeAttribute = null;
            for (let j = 0; j < attributesCount; j++) {
                const attrNameIndex = dataView.getUint16(currentOffset, false);
                const attrName = constantPool[attrNameIndex].string;
                currentOffset += 2;

                const attrLength = dataView.getUint32(currentOffset, false);
                currentOffset += 4;

                if (attrName === 'Code') {
                    const result = this._parseCodeAttribute(dataView, currentOffset);
                    codeAttribute = result.code;
                    currentOffset = result.offset;
                } else {
                    // 다른 attribute는 skip
                    currentOffset += attrLength;
                }
            }

            methods.push({
                name: methodName,
                accessFlags,
                code: codeAttribute
            });
        }

        return { methods, offset: currentOffset };
    }

    _parseCodeAttribute(dataView, offset) {
        const maxStack = dataView.getUint16(offset, false);
        offset += 2;

        const maxLocals = dataView.getUint16(offset, false);
        offset += 2;

        const codeLength = dataView.getUint32(offset, false);
        offset += 4;

        // 바이트코드 배열 추출
        const code = new Uint8Array(dataView.buffer, offset, codeLength);
        offset += codeLength;

        // Exception table (일단 skip)
        const exceptionTableLength = dataView.getUint16(offset, false);
        offset += 2 + (exceptionTableLength * 8);

        // Code attribute의 attributes (LineNumberTable 등, skip)
        const attributesCount = dataView.getUint16(offset, false);
        offset += 2;

        for (let i = 0; i < attributesCount; i++) {
            offset += 2; // name_index
            const attrLength = dataView.getUint32(offset, false);
            offset += 4 + attrLength;
        }

        return {
            code: { maxStack, maxLocals, code },
            offset
        };
    }
}
```

### 디버깅 팁
```bash
# 메서드의 바이트코드 확인
javap -c Simple.class

# Code Attribute 상세 정보
javap -v Simple.class | grep -A 20 "Code:"
```

### 참고 자료
- [JVM Spec 4.6 - Methods](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.6)
- [JVM Spec 4.7.3 - Code Attribute](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.7.3)

---

## 🧪 테스트 방법

### 1. 간단한 테스트 케이스
```java
// test/fixtures/Simple.java
public class Simple {
    public static void main(String[] args) {
        int x = 5;
    }
}
```

### 2. 컴파일 및 확인
```bash
javac test/fixtures/Simple.java
javap -c -v test/fixtures/Simple.class
```

### 3. 파서 테스트
```javascript
// 브라우저 콘솔 또는 Node.js
const parser = new ClassFileParser();
const arrayBuffer = /* .class 파일 읽기 */;
const result = parser.parse(arrayBuffer);

console.log('Magic:', result.magic.toString(16)); // cafebabe
console.log('Version:', result.majorVersion);     // 52 (Java 8)
console.log('Constant Pool:', result.constantPool);
console.log('Methods:', result.methods);
```

---

## ⚠️ 주의사항

### 1. Endianness
JVM은 **Big Endian**을 사용합니다. DataView의 두 번째 인자는 항상 `false`여야 합니다.

```javascript
// ✅ Correct
dataView.getUint16(offset, false); // Big Endian

// ❌ Wrong
dataView.getUint16(offset, true);  // Little Endian
dataView.getUint16(offset);        // 기본값은 Big Endian이지만 명시하는 게 좋음
```

### 2. Constant Pool 인덱싱
Constant Pool의 인덱스는 **1부터 시작**합니다.

```javascript
// ✅ Correct
const constantPool = new Array(constantPoolCount);
for (let i = 1; i < constantPoolCount; i++) {
    constantPool[i] = ...;
}

// ❌ Wrong
for (let i = 0; i < constantPoolCount; i++) {
    constantPool[i] = ...;
}
```

### 3. LONG과 DOUBLE
`CONSTANT_Long`과 `CONSTANT_Double`은 2개의 슬롯을 차지합니다. 파싱 후 인덱스를 하나 더 증가시켜야 합니다.

---

## 📚 다음 단계

파서 구현이 완료되면 다음으로 넘어갑니다:
1. [`src/runtime/`](../runtime/README.md) - 런타임 데이터 영역 구현
2. [`src/executor/`](../executor/README.md) - 바이트코드 실행 엔진 구현
