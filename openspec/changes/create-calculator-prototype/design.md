# Design Document: Create Calculator Prototype

**Change ID**: `create-calculator-prototype`
**Status**: Draft
**Last Updated**: 2025-11-24

## Executive Summary

Vanilla JavaScript 기반의 웹 계산기 프로토타입 설계 문서입니다. 모듈화된 아키텍처, 부동소수점 정밀도 처리 전략, 그리고 반응형 UI 구현 방안을 다룹니다.

## Architecture Overview

### High-Level Architecture

```mermaid
graph TB
    subgraph Browser["Browser (Client)"]
        HTML["index.html<br/>(Structure)"]
        MAIN["main.js<br/>(Entry Point)"]
        UI["ui.js<br/>(View Layer)"]
        CALC["calculator.js<br/>(Logic)"]
        HIST["history.js<br/>(Storage)"]
        CSS["main.css<br/>Bootstrap"]
        LS[(LocalStorage)]

        HTML --> MAIN
        MAIN --> UI
        MAIN --> CALC
        MAIN --> HIST
        UI <--> CALC
        UI --> HIST
        HIST --> LS
        UI --> CSS
    end

    style Browser fill:#f9f9f9,stroke:#333,stroke-width:2px
    style MAIN fill:#4CAF50,stroke:#333,color:#fff
    style CALC fill:#2196F3,stroke:#333,color:#fff
    style HIST fill:#FF9800,stroke:#333,color:#fff
    style UI fill:#9C27B0,stroke:#333,color:#fff
    style LS fill:#607D8B,stroke:#333,color:#fff
```

### Module Responsibilities

| 모듈 | 책임 | 의존성 |
|------|------|--------|
| `main.js` | 애플리케이션 초기화, 모듈 통합 | ui.js, calculator.js, history.js |
| `calculator.js` | 계산 로직, 상태 관리, 부동소수점 처리 | None |
| `history.js` | LocalStorage CRUD, 데이터 직렬화 | None |
| `ui.js` | DOM 조작, 이벤트 처리, 렌더링 | calculator.js, history.js |
| `index.html` | 구조, Bootstrap CDN | None |
| `main.css` | 커스텀 스타일, 반응형 조정 | Bootstrap |

### Sequence Diagram: 계산 흐름

사용자가 "5 + 3 = 8"을 계산하는 전체 흐름:

```mermaid
sequenceDiagram
    actor User
    participant UI as ui.js
    participant Calc as calculator.js
    participant Hist as history.js
    participant LS as LocalStorage

    User->>UI: 클릭 "5"
    UI->>Calc: inputNumber("5")
    Calc-->>UI: display: "5"
    UI->>User: 화면 업데이트

    User->>UI: 클릭 "+"
    UI->>Calc: inputOperator("+")
    Calc-->>UI: display: "5"
    UI->>User: "5 +" 표시

    User->>UI: 클릭 "3"
    UI->>Calc: inputNumber("3")
    Calc-->>UI: display: "3"
    UI->>User: 화면 업데이트

    User->>UI: 클릭 "="
    UI->>Calc: calculate()
    Calc->>Calc: performCalculation(5, "+", 3)
    Calc->>Calc: roundToPrecision(8)
    Calc-->>UI: display: "8"

    UI->>Hist: add("5 + 3", "8")
    Hist->>LS: setItem("calculator-history", [...])
    LS-->>Hist: OK
    Hist-->>UI: success

    UI->>Hist: getAll()
    Hist->>LS: getItem("calculator-history")
    LS-->>Hist: [{...}]
    Hist-->>UI: history[]

    UI->>User: 화면 업데이트 (결과 + 이력)
```

### Class Diagram: 모듈 구조

```mermaid
classDiagram
    class Calculator {
        -string currentValue
        -string previousValue
        -string operator
        -boolean shouldResetDisplay
        +inputNumber(num)
        +inputDecimal()
        +inputOperator(op)
        +calculate()
        +clear()
        +backspace()
        +getDisplay() string
        +getState() object
        -performCalculation(a, op, b) number
        -roundToPrecision(value) number
    }

    class History {
        -MAX_ENTRIES = 100
        -STORAGE_KEY = "calculator-history"
        +add(expression, result)
        +getAll() array
        +clear()
        -load() array
        -save(data)
        -generateId() string
        -pruneOldEntries(entries) array
    }

    class UI {
        -Calculator calculator
        -History history
        -Element displayElement
        -Element buttonsContainer
        -Element historyContainer
        +constructor(calculator, history)
        -initElements()
        -attachEventListeners()
        -handleButtonClick(event)
        -handleKeyboardInput(event)
        -render()
        -updateDisplay()
        -renderHistory()
        -showError(message)
    }

    class Main {
        +init()
    }

    Main ..> Calculator : creates
    Main ..> History : creates
    Main ..> UI : creates
    UI --> Calculator : uses
    UI --> History : uses
    History --> LocalStorage : uses
```

## Key Design Decisions

### 1. 모듈 아키텍처: ES6 Modules

**결정**: ES6 모듈 시스템 사용

**근거**:
- 브라우저 네이티브 지원 (import/export)
- Vite가 번들링 자동 처리
- 명확한 의존성 그래프
- 테스트 용이성

**대안 고려**:
- ❌ IIFE 패턴: 구식, 의존성 관리 어려움
- ❌ CommonJS: 브라우저 미지원, 번들러 필수

**구현 예시**:
```javascript
// calculator.js
export class Calculator {
  // ...
}

// main.js
import { Calculator } from './modules/calculator.js';
import { History } from './modules/history.js';
import { UI } from './modules/ui.js';
```

### 2. 부동소수점 정밀도 처리

**문제**: JavaScript의 IEEE 754 부동소수점 표현
```javascript
0.1 + 0.2 // 0.30000000000000004
```

**해결 방안 비교**:

| 방안 | 장점 | 단점 | 선택 |
|------|------|------|------|
| **정수 변환** | 정확함 | 복잡도 증가, 큰 수 처리 어려움 | ❌ |
| **Number.EPSILON** | 간단 | 비교에만 유용, 표시는 별도 처리 | ❌ |
| **toFixed + parseFloat** | 구현 간단, 표시 정확 | 극단적 케이스 주의 필요 | ✅ |
| **라이브러리 (decimal.js)** | 완벽한 정밀도 | 의존성 추가, 학습 목적에 부적합 | ❌ |

**선택된 전략: toFixed + parseFloat**

```javascript
function calculate(a, operator, b) {
  let result;
  switch (operator) {
    case '+': result = a + b; break;
    case '-': result = a - b; break;
    case '*': result = a * b; break;
    case '/': result = a / b; break;
    case '%': result = a % b; break;
  }

  // 소수점 10자리로 반올림 후 불필요한 0 제거
  return parseFloat(result.toFixed(10));
}
```

**정밀도 레벨**: 소수점 10자리
- 일반적인 계산에 충분
- 과도한 정밀도로 인한 성능 저하 방지

### 3. 상태 관리: 클래스 기반 접근

**결정**: Calculator 클래스로 상태 캡슐화

```javascript
class Calculator {
  #currentValue = '0';
  #previousValue = null;
  #operator = null;
  #shouldResetDisplay = false;

  inputNumber(num) { /* ... */ }
  inputOperator(op) { /* ... */ }
  calculate() { /* ... */ }
  clear() { /* ... */ }
  backspace() { /* ... */ }
}
```

**근거**:
- Private 필드(`#`)로 상태 보호
- 메서드로 명확한 API 제공
- 테스트 가능한 단위
- 다중 인스턴스 가능 (확장성)

### 4. LocalStorage 데이터 구조

**스키마 설계**:

```mermaid
erDiagram
    LOCALSTORAGE ||--o{ HISTORY_ENTRY : contains
    HISTORY_ENTRY {
        string id PK "UUID v4"
        string expression "e.g., 5 + 3"
        string result "e.g., 8"
        string timestamp "ISO 8601 format"
    }
    LOCALSTORAGE {
        string key "calculator-history"
        json value "Array of HISTORY_ENTRY"
        number maxEntries "100"
        string strategy "FIFO"
    }
```

**JSON 구조 예시**:

```json
{
  "calculator-history": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "expression": "5 + 3",
      "result": "8",
      "timestamp": "2025-11-24T10:30:00.000Z"
    },
    {
      "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "expression": "10 - 3",
      "result": "7",
      "timestamp": "2025-11-24T10:31:15.000Z"
    }
  ]
}
```

**필드 설명**:
- `id`: 고유 식별자 (삭제/수정 시 사용 가능)
- `expression`: 수식 문자열
- `result`: 계산 결과 문자열
- `timestamp`: ISO 8601 형식

**용량 관리**:
- 최대 100개 제한
- FIFO 방식: 101번째 추가 시 첫 번째 삭제
- 예상 크기: ~10KB (항목당 ~100bytes)

### 5. UI 레이아웃: CSS Grid vs Flexbox

**결정**: CSS Grid for button layout, Flexbox for overall structure

**버튼 그리드 (CSS Grid)**:
```css
.calculator-buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(6, 60px);
  gap: 8px;
}

.btn-equals {
  grid-column: span 2; /* = 버튼은 2칸 차지 */
}
```

**전체 레이아웃 (Flexbox)**:
```css
.calculator-container {
  display: flex;
  flex-direction: column;
  max-width: 400px;
  margin: 0 auto;
}
```

**근거**:
- Grid: 정렬이 필요한 버튼 배치에 최적
- Flexbox: 상하 구조(디스플레이-버튼-이력)에 적합

### 6. 이벤트 처리: 이벤트 위임

**결정**: 단일 이벤트 리스너로 모든 버튼 처리

```javascript
// ❌ 비효율적: 각 버튼에 리스너
buttons.forEach(btn => {
  btn.addEventListener('click', handler);
});

// ✅ 효율적: 부모에 단일 리스너
buttonContainer.addEventListener('click', (e) => {
  const btn = e.target.closest('button');
  if (!btn) return;

  const action = btn.dataset.action;
  const value = btn.dataset.value;

  handleButtonClick(action, value);
});
```

**장점**:
- 메모리 효율적 (리스너 1개)
- 동적 버튼 추가 시 자동 작동
- 관리 용이

### 7. 반응형 디자인 전략

**레이아웃 구조**:

```mermaid
graph TD
    subgraph Mobile["Mobile < 576px"]
        M_Container["Container: 100% width"]
        M_Display["Display: Full width"]
        M_Buttons["Buttons: 48×48px<br/>4 columns"]
        M_History["History: Full width<br/>Max height: 200px"]

        M_Container --> M_Display
        M_Container --> M_Buttons
        M_Container --> M_History
    end

    subgraph Tablet["Tablet 576px - 991px"]
        T_Container["Container: Max 600px<br/>Centered"]
        T_Display["Display: Full width"]
        T_Buttons["Buttons: 56×56px<br/>4 columns"]
        T_History["History: Full width<br/>Max height: 250px"]

        T_Container --> T_Display
        T_Container --> T_Buttons
        T_Container --> T_History
    end

    subgraph Desktop["Desktop ≥ 992px"]
        D_Container["Container: Max 800px<br/>Centered"]
        D_Display["Display: Full width"]
        D_Buttons["Buttons: 60×60px<br/>4 columns"]
        D_History["History: Full width<br/>Max height: 300px"]

        D_Container --> D_Display
        D_Container --> D_Buttons
        D_Container --> D_History
    end

    style Mobile fill:#e3f2fd
    style Tablet fill:#fff3e0
    style Desktop fill:#f3e5f5
```

**브레이크포인트**:

| 크기 | 너비 | 변경사항 |
|------|------|----------|
| Mobile | < 576px | 전체 너비, 버튼 48px × 48px |
| Tablet | 576px - 991px | 최대 600px, 중앙 정렬 |
| Desktop | ≥ 992px | 최대 800px, 버튼 여백 증가 |

**구현 방법**:
```css
/* Mobile-first approach */
.calculator {
  width: 100%;
  padding: 16px;
}

.calculator-button {
  min-height: 48px; /* 터치 최소 크기 */
}

/* Tablet */
@media (min-width: 576px) {
  .calculator {
    max-width: 600px;
    margin: 0 auto;
  }
}

/* Desktop */
@media (min-width: 992px) {
  .calculator {
    max-width: 800px;
  }

  .calculator-button {
    min-height: 60px;
    font-size: 1.2rem;
  }
}
```

## Component Design

### Calculator Module (`calculator.js`)

**클래스 구조**:

```javascript
export class Calculator {
  // Private state
  #currentValue = '0';
  #previousValue = null;
  #operator = null;
  #shouldResetDisplay = false;

  // Public API
  inputNumber(num) { }
  inputDecimal() { }
  inputOperator(operator) { }
  calculate() { }
  clear() { }
  backspace() { }

  // Getters
  get display() { }
  get state() { }

  // Private helpers
  #performCalculation(a, op, b) { }
  #roundToPrecision(value) { }
}
```

**상태 전이 다이어그램**:

```mermaid
stateDiagram-v2
    [*] --> Initial: new Calculator()
    Initial: currentValue = "0"

    Initial --> HasValue: inputNumber(5)
    HasValue: currentValue = "5"

    HasValue --> WaitingSecond: inputOperator(+)
    WaitingSecond: previousValue = "5"<br/>operator = "+"<br/>currentValue = "0"

    WaitingSecond --> ReadyToCalc: inputNumber(3)
    ReadyToCalc: previousValue = "5"<br/>operator = "+"<br/>currentValue = "3"

    ReadyToCalc --> Result: calculate()
    Result: currentValue = "8"<br/>shouldReset = true

    Result --> HasValue: inputOperator(*)
    Result --> Initial: clear()
```

### History Module (`history.js`)

**인터페이스**:

```javascript
export class History {
  static MAX_ENTRIES = 100;
  static STORAGE_KEY = 'calculator-history';

  // CRUD operations
  add(expression, result) { }
  getAll() { }
  clear() { }

  // Private helpers
  #load() { }
  #save(data) { }
  #generateId() { }
  #pruneOldEntries(entries) { }
}
```

**에러 처리**:

```javascript
#save(data) {
  try {
    const json = JSON.stringify(data);
    localStorage.setItem(History.STORAGE_KEY, json);
  } catch (error) {
    if (error.name === 'QuotaExceededError') {
      // 용량 초과: 오래된 항목 절반 삭제
      this.#pruneHalf();
    } else {
      // LocalStorage 비활성화: 조용히 실패
      console.warn('History save failed:', error);
    }
  }
}
```

### UI Module (`ui.js`)

**책임 분리**:

```javascript
export class UI {
  constructor(calculator, history) {
    this.calculator = calculator;
    this.history = history;

    this.#initElements();
    this.#attachEventListeners();
    this.#render();
  }

  // Initialization
  #initElements() { }
  #attachEventListeners() { }

  // Event handlers
  #handleButtonClick(e) { }
  #handleKeyboardInput(e) { }

  // Rendering
  #render() { }
  #updateDisplay() { }
  #renderHistory() { }
  #showError(message) { }
}
```

## Error Handling Strategy

### 에러 처리 플로우

```mermaid
flowchart TD
    Start([사용자 입력/액션]) --> Type{액션 타입}

    Type -->|계산| CalcCheck{결과 검증}
    CalcCheck -->|정상| Success[결과 표시]
    CalcCheck -->|Infinity| DivZero[Division by zero 에러]
    CalcCheck -->|NaN| InvalidOp[Invalid operation 에러]

    DivZero --> ShowError[에러 메시지 표시]
    InvalidOp --> ShowError
    ShowError --> Reset[상태 리셋]
    Reset --> End([종료])

    Success --> SaveHist{이력 저장}
    SaveHist -->|성공| UpdateUI[UI 업데이트]
    SaveHist -->|실패| CheckLS{LocalStorage 상태}

    CheckLS -->|비활성화| Silent[조용히 무시]
    CheckLS -->|용량 초과| Prune[오래된 항목 삭제]
    CheckLS -->|기타| LogError[콘솔에 로그]

    Silent --> UpdateUI
    Prune --> Retry{재시도}
    Retry -->|성공| UpdateUI
    Retry -->|실패| LogError
    LogError --> UpdateUI

    UpdateUI --> End

    Type -->|입력| ValidInput{입력 유효성}
    ValidInput -->|유효| ProcessInput[입력 처리]
    ValidInput -->|무효| Ignore[무시]
    ProcessInput --> End
    Ignore --> End

    style ShowError fill:#ff6b6b,color:#fff
    style Success fill:#51cf66,color:#fff
    style Silent fill:#ffd43b
    style Prune fill:#ff922b
```

### 계산 에러

| 에러 상황 | 처리 방법 | 사용자 피드백 |
|-----------|-----------|---------------|
| 0으로 나누기 | `Infinity` 감지, 상태 리셋 | "Error: Division by zero" |
| 잘못된 입력 | 입력 무시 | (조용히 무시) |
| 오버플로우 | `Infinity` 표시 | "Error: Number too large" |

### LocalStorage 에러

| 에러 상황 | 처리 방법 | 사용자 피드백 |
|-----------|-----------|---------------|
| 비활성화 | 계산은 정상 작동, 저장 skip | "이력 기능을 사용할 수 없습니다" |
| 용량 초과 | 오래된 항목 삭제 재시도 | (투명하게 처리) |
| JSON 파싱 실패 | 이력 초기화 | "이력을 불러올 수 없습니다" |

### UI 에러

```javascript
showError(message) {
  this.displayElement.textContent = message;
  this.displayElement.classList.add('error');

  setTimeout(() => {
    this.calculator.clear();
    this.updateDisplay();
    this.displayElement.classList.remove('error');
  }, 2000);
}
```

## Performance Considerations

### 최적화 전략

1. **이벤트 위임**: 버튼 개수에 관계없이 O(1) 리스너
2. **Debouncing 불필요**: 계산은 즉시 응답 필요
3. **가상 스크롤 불필요**: 최대 100개 이력
4. **Lazy Loading 불필요**: 단일 페이지, 작은 용량

### 성능 목표

| 메트릭 | 목표 | 측정 방법 |
|--------|------|-----------|
| 첫 렌더링 | < 500ms | Lighthouse |
| 버튼 응답 | < 16ms | DevTools Performance |
| 이력 렌더링 | < 100ms | console.time |
| 번들 크기 | < 50KB | Vite build output |

## Accessibility Design

### WCAG 2.1 Level AA 준수

1. **키보드 접근성**:
   - 모든 기능 키보드로 접근 가능
   - Tab 순서 논리적
   - Focus indicator 명확

2. **ARIA 레이블**:
```html
<div role="application" aria-label="계산기">
  <div role="status" aria-live="polite" aria-atomic="true">
    <!-- 계산 결과 -->
  </div>
  <button aria-label="숫자 7">7</button>
  <button aria-label="더하기">+</button>
</div>
```

3. **색상 대비**:
   - 최소 4.5:1 (일반 텍스트)
   - 최소 3:1 (버튼)

4. **터치 타겟**:
   - 최소 48px × 48px
   - 버튼 간 8px 간격

## Security Considerations

### XSS 방지

```javascript
// ❌ 위험: innerHTML 사용
display.innerHTML = userInput;

// ✅ 안전: textContent 사용
display.textContent = sanitizedValue;
```

### LocalStorage 안전성

- 민감 정보 저장 안 함
- 계산 이력만 저장 (개인정보 없음)
- JSON 파싱 에러 처리

## Testing Strategy

### 단위 테스트 (선택사항)

```javascript
// calculator.test.js
describe('Calculator', () => {
  it('should add two numbers', () => {
    const calc = new Calculator();
    calc.inputNumber('5');
    calc.inputOperator('+');
    calc.inputNumber('3');
    calc.calculate();
    expect(calc.display).toBe('8');
  });

  it('should handle 0.1 + 0.2 precisely', () => {
    const calc = new Calculator();
    calc.inputNumber('0.1');
    calc.inputOperator('+');
    calc.inputNumber('0.2');
    calc.calculate();
    expect(calc.display).toBe('0.3');
  });
});
```

### 수동 테스트 체크리스트

- [ ] 모든 연산자 정확성
- [ ] 소수점 정밀도
- [ ] 연속 연산
- [ ] 에러 처리
- [ ] 이력 저장/삭제
- [ ] 키보드 입력
- [ ] 모바일 터치
- [ ] 브라우저 호환성

## Deployment

### 빌드 프로세스

```bash
# 개발 서버
pnpm dev

# 프로덕션 빌드
pnpm build

# 빌드 결과물
dist/
├── index.html
├── assets/
│   ├── main.[hash].js
│   └── main.[hash].css
```

### 호스팅 옵션

1. **GitHub Pages** (추천)
   - 무료
   - 자동 배포 (GitHub Actions)
   - HTTPS 기본 제공

2. **Vercel / Netlify**
   - 무료 티어
   - 자동 배포
   - 프리뷰 환경

3. **정적 파일 서버**
   - nginx
   - Apache
   - Python SimpleHTTPServer

## Open Questions & Future Enhancements

### 현재 제안서에서 다루지 않는 사항

1. **테마 변경**: 다크 모드 지원
2. **이력 검색**: 텍스트 검색 기능
3. **이력 개별 삭제**: 선택적 삭제
4. **수식 편집**: 계산 전 수식 수정
5. **공학용 기능**: sin, cos, log 등
6. **국제화**: 다국어 지원

### 확장성 고려사항

현재 설계는 다음 확장에 열려있습니다:
- 플러그인 시스템 (새 연산자 추가)
- 테마 시스템 (CSS 변수 활용)
- 백엔드 연동 (API 레이어 추가)

## References

- [MDN: Floating Point Arithmetic](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [LocalStorage Best Practices](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-24 | Initial design document |
