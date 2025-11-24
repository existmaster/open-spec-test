# Spec: User Interface

**Capability**: `user-interface`
**Change**: `create-calculator-prototype`
**Status**: Draft

## Overview
계산기의 사용자 인터페이스를 구현합니다. Bootstrap 5를 활용한 반응형 레이아웃, 버튼 이벤트 처리, 키보드 입력 지원, 그리고 계산 이력 표시 UI를 포함합니다.

## ADDED Requirements

### Requirement: 반응형 레이아웃
모바일과 데스크톱 모두에서 사용하기 편한 레이아웃을 제공해야 합니다. The system MUST provide responsive layout that adapts to mobile and desktop screen sizes.

#### Scenario: 모바일 화면 (375px)
**Given** 브라우저 너비가 375px일 때
**Then** 계산기가 화면 전체 너비를 차지해야 합니다
**And** 버튼 크기는 최소 48px × 48px이어야 합니다 (터치 친화적)
**And** 디스플레이는 가독성 있는 크기여야 합니다
**And** 이력 목록은 세로 스크롤이 가능해야 합니다

#### Scenario: 태블릿 화면 (768px)
**Given** 브라우저 너비가 768px일 때
**Then** 계산기는 중앙 정렬되어야 합니다
**And** 최대 너비는 600px을 넘지 않아야 합니다
**And** 버튼과 디스플레이 간격이 적절해야 합니다

#### Scenario: 데스크톱 화면 (1920px)
**Given** 브라우저 너비가 1920px일 때
**Then** 계산기는 중앙에 위치해야 합니다
**And** 최대 너비는 800px을 넘지 않아야 합니다
**And** 버튼 크기와 간격이 넓어져야 합니다

### Requirement: 디스플레이 영역
계산 입력과 결과를 명확하게 표시해야 합니다. The system MUST clearly display calculation inputs and results in a dedicated display area.

#### Scenario: 초기 상태
**Given** 페이지를 처음 로드하면
**Then** 디스플레이에 `0`이 표시되어야 합니다
**And** 디스플레이는 오른쪽 정렬되어야 합니다

#### Scenario: 숫자 입력 표시
**Given** 사용자가 `1`, `2`, `3`을 순서대로 입력하면
**Then** 디스플레이에 `123`이 표시되어야 합니다
**And** 각 입력마다 실시간으로 업데이트되어야 합니다

#### Scenario: 긴 숫자 처리
**Given** 사용자가 15자리 이상의 숫자를 입력하면
**Then** 폰트 크기가 자동으로 작아져야 합니다
**Or** 가로 스크롤이 가능해야 합니다
**And** 모든 숫자가 보여야 합니다

#### Scenario: 연산자 표시
**Given** 사용자가 `5 + 3`을 입력하면
**Then** 디스플레이 상단에 `5 +`가 표시되고
**And** 디스플레이 하단에 현재 입력 중인 `3`이 표시되어야 합니다

### Requirement: 버튼 그리드 레이아웃
계산기 버튼들이 직관적으로 배치되어야 합니다. The system MUST arrange calculator buttons in an intuitive grid layout.

#### Scenario: 숫자 버튼 배치
**Then** 숫자 버튼 0-9는 다음과 같이 배치되어야 합니다:
  ```
  [7] [8] [9]
  [4] [5] [6]
  [1] [2] [3]
  [0] [.]
  ```

#### Scenario: 연산자 버튼 배치
**Then** 연산자 버튼은 숫자 그리드 오른쪽에 세로로 배치되어야 합니다:
  ```
  [÷]
  [×]
  [-]
  [+]
  [%]
  ```

#### Scenario: 기능 버튼 배치
**Then** 기능 버튼은 다음과 같이 배치되어야 합니다:
  - Clear(C): 최상단 왼쪽
  - Backspace(⌫): 최상단 오른쪽
  - Equals(=): 하단, 가로로 넓게

#### Scenario: 버튼 스타일링
**Then** 모든 버튼은 다음 특성을 가져야 합니다:
  - Bootstrap 버튼 스타일 적용
  - 호버 시 색상 변경
  - 클릭 시 눌림 효과
  - 명확한 텍스트와 아이콘

### Requirement: 마우스 클릭 이벤트 처리
모든 버튼이 마우스 클릭에 반응해야 합니다. The system MUST handle mouse click events for all calculator buttons.

#### Scenario: 숫자 버튼 클릭
**Given** 디스플레이에 `0`이 표시된 상태에서
**When** 숫자 `5` 버튼을 클릭하면
**Then** 디스플레이가 `5`로 업데이트되어야 합니다

#### Scenario: 연산자 버튼 클릭
**Given** 디스플레이에 `10`이 표시된 상태에서
**When** `+` 버튼을 클릭하면
**Then** `core-calculator` 모듈의 연산자 선택 함수가 호출되어야 합니다
**And** 디스플레이 상단에 `10 +`가 표시되어야 합니다

#### Scenario: Equals 버튼 클릭
**Given** 사용자가 `5 + 3`을 입력한 상태에서
**When** `=` 버튼을 클릭하면
**Then** `core-calculator` 모듈의 계산 함수가 호출되어야 합니다
**And** 결과 `8`이 디스플레이에 표시되어야 합니다

#### Scenario: Clear 버튼 클릭
**Given** 계산기에 어떤 값이든 표시된 상태에서
**When** `C` 버튼을 클릭하면
**Then** `core-calculator` 모듈의 초기화 함수가 호출되어야 합니다
**And** 디스플레이가 `0`으로 리셋되어야 합니다

### Requirement: 키보드 입력 지원
키보드로도 모든 기능을 사용할 수 있어야 합니다. The system MUST support keyboard input for all calculator operations.

#### Scenario: 숫자 키 입력
**Given** 계산기가 포커스된 상태에서
**When** 키보드의 `5` 키를 누르면
**Then** 숫자 `5` 버튼 클릭과 동일하게 동작해야 합니다

#### Scenario: 연산자 키 입력
**Given** 계산기가 포커스된 상태에서
**When** 다음 키를 누르면 해당 연산자가 입력되어야 합니다:
  - `+` → 덧셈
  - `-` → 뺄셈
  - `*` → 곱셈
  - `/` → 나눗셈
  - `%` → 나머지

#### Scenario: Enter 키로 계산
**Given** 사용자가 `5 + 3`을 입력한 상태에서
**When** `Enter` 키를 누르면
**Then** `=` 버튼 클릭과 동일하게 계산이 실행되어야 합니다

#### Scenario: Backspace 키
**Given** 디스플레이에 `123`이 표시된 상태에서
**When** `Backspace` 키를 누르면
**Then** 디스플레이가 `12`로 업데이트되어야 합니다

#### Scenario: Escape 키로 초기화
**Given** 계산기에 어떤 값이든 표시된 상태에서
**When** `Escape` 키를 누르면
**Then** `C` 버튼 클릭과 동일하게 초기화되어야 합니다

#### Scenario: 키보드 입력 시 시각적 피드백
**Given** 사용자가 키보드로 입력할 때
**Then** 해당하는 버튼에 시각적 피드백(하이라이트)이 표시되어야 합니다

### Requirement: 이력 표시 UI
계산 이력을 하단 영역에 표시해야 합니다. The system MUST display calculation history in a bottom panel with scrollable list.

#### Scenario: 이력 목록 렌더링
**Given** LocalStorage에 3개의 이력이 있을 때
**Then** 하단 이력 영역에 최신 순으로 표시되어야 합니다
**And** 각 항목은 "expression = result" 형식이어야 합니다
**And** 타임스탬프도 함께 표시되어야 합니다 (예: "2분 전")

#### Scenario: 이력 영역 스크롤
**Given** 이력 개수가 많아서 화면을 넘을 때
**Then** 이력 영역에 세로 스크롤이 생겨야 합니다
**And** 최대 높이는 300px을 넘지 않아야 합니다

#### Scenario: 이력 없음 메시지
**Given** 저장된 이력이 없을 때
**Then** "계산 이력이 없습니다" 메시지가 중앙 정렬로 표시되어야 합니다

#### Scenario: 이력 삭제 버튼
**Given** 이력 영역 상단에
**Then** "이력 전체 삭제" 버튼이 표시되어야 합니다
**When** 버튼을 클릭하면
**Then** 확인 대화상자가 표시되어야 합니다
**And** 확인 시 `calculation-history` 모듈의 삭제 함수가 호출되어야 합니다

### Requirement: 접근성
모든 사용자가 계산기를 사용할 수 있어야 합니다. The system MUST provide accessibility features including keyboard navigation and ARIA labels.

#### Scenario: 키보드 네비게이션
**Given** 사용자가 Tab 키를 사용할 때
**Then** 모든 버튼이 포커스 가능해야 합니다
**And** 포커스 순서가 논리적이어야 합니다
**And** 포커스된 요소에 명확한 아웃라인이 표시되어야 합니다

#### Scenario: ARIA 레이블
**Then** 모든 버튼에 적절한 `aria-label`이 있어야 합니다
**And** 디스플레이 영역에 `role="status"`가 설정되어야 합니다
**And** 계산기 전체에 `role="application"`이 설정되어야 합니다

#### Scenario: 고대비 모드
**Given** 사용자가 고대비 모드를 사용할 때
**Then** 모든 텍스트와 버튼이 명확하게 보여야 합니다
**And** 버튼 경계선이 명확해야 합니다

### Requirement: 시각적 피드백
사용자 액션에 대한 즉각적인 피드백을 제공해야 합니다. The system MUST provide immediate visual feedback for all user interactions.

#### Scenario: 버튼 호버
**Given** 마우스 커서가 버튼 위에 있을 때
**Then** 버튼 배경색이 변경되어야 합니다
**And** 커서가 포인터로 변경되어야 합니다

#### Scenario: 버튼 클릭 애니메이션
**Given** 버튼을 클릭할 때
**Then** 눌림 효과 애니메이션이 표시되어야 합니다
**And** 애니메이션 지속 시간은 200ms 이하여야 합니다

#### Scenario: 에러 표시
**Given** 계산 중 에러가 발생하면
**Then** 디스플레이가 빨간색으로 변경되어야 합니다
**And** 에러 메시지가 표시되어야 합니다
**And** 2초 후 자동으로 초기화되어야 합니다

## Implementation Notes
- Bootstrap 5 그리드 시스템 사용
- CSS Grid 또는 Flexbox로 버튼 레이아웃 구성
- 이벤트 위임 패턴으로 버튼 클릭 처리
- `keydown` 이벤트로 키보드 입력 처리
- 모든 DOM 조작은 이 모듈에서 처리
- `core-calculator`와 `calculation-history`는 직접 DOM을 조작하지 않음

## Related Specs
- `core-calculator`: 계산 로직 호출 및 결과 수신
- `calculation-history`: 이력 데이터 요청 및 삭제 요청
