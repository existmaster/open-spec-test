# Spec: Calculation History

**Capability**: `calculation-history`
**Change**: `create-calculator-prototype`
**Status**: Draft

## Overview
계산 이력을 LocalStorage에 저장하고 관리하는 기능을 제공합니다. 사용자는 최근 계산 내역을 확인하고 필요시 전체 이력을 삭제할 수 있습니다.

## ADDED Requirements

### Requirement: 계산 이력 자동 저장
모든 계산 결과는 자동으로 LocalStorage에 저장되어야 합니다. The system MUST automatically save all calculation results to LocalStorage.

#### Scenario: 계산 완료 시 자동 저장
**Given** 사용자가 `5 + 3 = 8` 계산을 완료하면
**When** equals 버튼을 누른 직후
**Then** LocalStorage에 계산 이력이 저장되어야 합니다
**And** 저장된 데이터는 다음 정보를 포함해야 합니다:
  - `expression`: "5 + 3"
  - `result`: "8"
  - `timestamp`: ISO 8601 형식의 타임스탬프

#### Scenario: 여러 계산 연속 저장
**Given** 사용자가 다음 계산을 순서대로 수행하면:
  - `2 + 2 = 4`
  - `10 - 3 = 7`
  - `6 × 5 = 30`
**Then** LocalStorage에 3개의 이력이 저장되어야 합니다
**And** 각 이력은 고유한 타임스탬프를 가져야 합니다

#### Scenario: 에러 발생 시 저장 안 함
**Given** 사용자가 `5 ÷ 0`을 입력하면
**When** 에러가 발생하면
**Then** 해당 계산은 이력에 저장되지 않아야 합니다

### Requirement: 이력 개수 제한
저장되는 이력의 최대 개수를 제한하여 LocalStorage 용량을 관리해야 합니다. The system MUST limit the maximum number of stored history entries to 100 using FIFO strategy.

#### Scenario: 최대 100개 제한
**Given** LocalStorage에 이미 100개의 이력이 저장되어 있고
**When** 새로운 계산 `5 + 5 = 10`을 수행하면
**Then** 가장 오래된 이력 1개가 삭제되어야 합니다
**And** 새로운 이력이 추가되어야 합니다
**And** 총 이력 개수는 100개를 유지해야 합니다

#### Scenario: 100개 미만일 때
**Given** LocalStorage에 50개의 이력이 저장되어 있고
**When** 새로운 계산을 수행하면
**Then** 기존 이력은 삭제되지 않아야 합니다
**And** 새로운 이력이 추가되어 총 51개가 되어야 합니다

### Requirement: 이력 표시
저장된 이력을 사용자에게 보기 좋은 형태로 표시해야 합니다. The system MUST display stored history in a user-friendly format ordered by recency.

#### Scenario: 이력 목록 렌더링
**Given** LocalStorage에 다음 이력이 저장되어 있으면:
  - `2 + 2 = 4`
  - `10 - 3 = 7`
  - `6 × 5 = 30`
**When** 페이지를 로드하면
**Then** 하단 이력 영역에 최신 순으로 표시되어야 합니다:
  1. `6 × 5 = 30`
  2. `10 - 3 = 7`
  3. `2 + 2 = 4`

#### Scenario: 이력이 없을 때
**Given** LocalStorage에 저장된 이력이 없으면
**When** 페이지를 로드하면
**Then** 이력 영역에 "계산 이력이 없습니다" 메시지가 표시되어야 합니다

#### Scenario: 새 계산 후 실시간 업데이트
**Given** 이력 목록이 화면에 표시된 상태에서
**When** 새로운 계산 `8 + 2 = 10`을 수행하면
**Then** 이력 목록이 자동으로 업데이트되어야 합니다
**And** 새 이력이 목록 최상단에 추가되어야 합니다

### Requirement: 이력 삭제
사용자가 저장된 모든 이력을 삭제할 수 있어야 합니다. The system MUST allow users to delete all stored history entries.

#### Scenario: 전체 이력 삭제
**Given** LocalStorage에 여러 개의 이력이 저장되어 있고
**When** "이력 전체 삭제" 버튼을 클릭하면
**Then** LocalStorage의 모든 이력이 삭제되어야 합니다
**And** 화면의 이력 목록도 사라져야 합니다
**And** "계산 이력이 없습니다" 메시지가 표시되어야 합니다

#### Scenario: 삭제 후 새 계산
**Given** 모든 이력을 삭제한 상태에서
**When** 새로운 계산 `3 + 3 = 6`을 수행하면
**Then** 새 이력이 정상적으로 저장되어야 합니다
**And** 이력 목록에 1개의 항목이 표시되어야 합니다

### Requirement: 데이터 지속성
페이지를 새로고침하거나 브라우저를 재시작해도 이력이 유지되어야 합니다. The system MUST persist history data across page reloads and browser restarts.

#### Scenario: 페이지 새로고침 후 이력 유지
**Given** LocalStorage에 5개의 이력이 저장되어 있고
**When** 페이지를 새로고침하면
**Then** 5개의 이력이 그대로 표시되어야 합니다
**And** 각 이력의 데이터가 변경되지 않아야 합니다

#### Scenario: 브라우저 재시작 후 이력 유지
**Given** 계산을 여러 번 수행하고 브라우저를 종료한 후
**When** 브라우저를 다시 실행하고 페이지를 열면
**Then** 이전 이력이 모두 유지되어야 합니다

### Requirement: LocalStorage 에러 처리
LocalStorage 사용이 불가능한 상황을 적절히 처리해야 합니다. The system MUST gracefully handle LocalStorage unavailability or quota exceeded errors.

#### Scenario: LocalStorage 비활성화
**Given** 브라우저의 LocalStorage가 비활성화되어 있으면
**When** 계산을 수행하면
**Then** 계산은 정상적으로 동작해야 합니다
**And** 이력 저장은 조용히 실패해야 합니다 (에러 표시 없음)
**And** 이력 영역에 "이력 기능을 사용할 수 없습니다" 메시지가 표시되어야 합니다

#### Scenario: LocalStorage 용량 초과
**Given** LocalStorage가 용량 제한에 도달했을 때
**When** 새 이력을 저장하려고 하면
**Then** 오래된 이력을 삭제하여 공간을 확보해야 합니다
**Or** 저장에 실패하면 사용자에게 안내 메시지를 표시해야 합니다

## Implementation Notes
- LocalStorage 키: `calculator-history`
- 데이터 형식: JSON 배열
  ```json
  [
    {
      "expression": "5 + 3",
      "result": "8",
      "timestamp": "2025-11-24T10:30:00.000Z"
    }
  ]
  ```
- 최대 저장 개수: 100개 (상수로 정의)
- FIFO(First In First Out) 방식으로 오래된 이력 삭제

## Related Specs
- `core-calculator`: 계산 완료 이벤트를 받아 이력 저장
- `user-interface`: 이력 목록 렌더링 및 삭제 버튼 이벤트 처리
