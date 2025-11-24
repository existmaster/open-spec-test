# Spec: Core Calculator

**Capability**: `core-calculator`
**Change**: `create-calculator-prototype`
**Status**: Draft

## Overview
계산기의 핵심 연산 로직을 담당합니다. 5가지 기본 연산자(+, -, ×, ÷, %)를 지원하고 JavaScript 부동소수점 정밀도 문제를 해결하며 에러 상황을 적절히 처리합니다.

## ADDED Requirements

### Requirement: 기본 산술 연산 지원
계산기는 5가지 기본 연산자를 정확하게 처리해야 합니다. The system MUST support five basic arithmetic operators: addition (+), subtraction (-), multiplication (×), division (÷), and modulo (%).

#### Scenario: 덧셈 연산
**Given** 사용자가 첫 번째 피연산자로 `5`를 입력하고
**And** 덧셈 연산자 `+`를 선택하고
**And** 두 번째 피연산자로 `3`을 입력하고
**When** equals 버튼을 누르면
**Then** 결과는 `8`이어야 합니다

#### Scenario: 뺄셈 연산
**Given** 사용자가 `10 - 4`를 입력하면
**When** equals를 실행하면
**Then** 결과는 `6`이어야 합니다

#### Scenario: 곱셈 연산
**Given** 사용자가 `7 × 3`을 입력하면
**When** equals를 실행하면
**Then** 결과는 `21`이어야 합니다

#### Scenario: 나눗셈 연산
**Given** 사용자가 `15 ÷ 3`을 입력하면
**When** equals를 실행하면
**Then** 결과는 `5`이어야 합니다

#### Scenario: 나머지 연산
**Given** 사용자가 `10 % 3`을 입력하면
**When** equals를 실행하면
**Then** 결과는 `1`이어야 합니다

### Requirement: 소수점 연산 정밀도 처리
JavaScript 부동소수점 연산의 정밀도 문제를 해결하여 정확한 결과를 제공해야 합니다. The system MUST handle floating-point precision issues and provide accurate decimal calculations.

#### Scenario: 부동소수점 덧셈
**Given** 사용자가 `0.1 + 0.2`를 입력하면
**When** equals를 실행하면
**Then** 결과는 `0.3`이어야 합니다
**And** `0.30000000000000004`가 아니어야 합니다

#### Scenario: 소수점 곱셈
**Given** 사용자가 `0.1 × 0.2`를 입력하면
**When** equals를 실행하면
**Then** 결과는 `0.02`이어야 합니다

#### Scenario: 소수점 나눗셈
**Given** 사용자가 `0.3 ÷ 0.1`을 입력하면
**When** equals를 실행하면
**Then** 결과는 `3`이어야 합니다

#### Scenario: 긴 소수점 결과 처리
**Given** 사용자가 `10 ÷ 3`을 입력하면
**When** equals를 실행하면
**Then** 결과는 소수점 이하 최대 10자리까지 표시되어야 합니다
**And** 불필요한 끝자리 0은 제거되어야 합니다

### Requirement: 에러 처리
잘못된 연산이나 입력에 대해 적절한 에러 처리를 수행해야 합니다. The system MUST handle invalid operations and inputs with appropriate error messages.

#### Scenario: 0으로 나누기
**Given** 사용자가 `5 ÷ 0`을 입력하면
**When** equals를 실행하면
**Then** "Error: Division by zero" 메시지가 표시되어야 합니다
**And** 계산기 상태는 초기화되어야 합니다

#### Scenario: 잘못된 연산자 연속 입력
**Given** 사용자가 숫자 `5`를 입력하고
**When** 연산자 `+`를 연속으로 두 번 누르면
**Then** 마지막 연산자 `+`만 적용되어야 합니다

#### Scenario: 피연산자 없이 연산자 입력
**Given** 사용자가 아무 숫자도 입력하지 않고
**When** 연산자 `+`를 누르면
**Then** 연산자는 무시되어야 합니다

### Requirement: 연속 연산 지원
사용자가 equals 없이 연속으로 연산을 수행할 수 있어야 합니다. The system MUST support consecutive operations without requiring equals between each operation.

#### Scenario: 연속 덧셈
**Given** 사용자가 `2 + 3`을 입력하고
**When** equals 대신 `+ 4`를 입력하면
**Then** 중간 결과 `5`가 표시되고
**When** equals를 누르면
**Then** 최종 결과는 `9`이어야 합니다

#### Scenario: 혼합 연산
**Given** 사용자가 `10 + 5 × 2`를 입력하면
**When** equals를 실행하면
**Then** 결과는 `30`이어야 합니다
**Note**: 연산자 우선순위 없이 좌에서 우로 계산 (일반 계산기 방식)

### Requirement: 상태 관리
계산기의 현재 상태를 정확하게 관리해야 합니다. The system MUST maintain calculator state accurately including current value, previous value, and selected operator.

#### Scenario: Clear 버튼
**Given** 사용자가 `5 + 3`을 입력한 상태에서
**When** Clear(C) 버튼을 누르면
**Then** 모든 입력과 연산자가 초기화되어야 합니다
**And** 디스플레이는 `0`이어야 합니다

#### Scenario: Backspace 기능
**Given** 사용자가 `123`을 입력한 상태에서
**When** Backspace를 한 번 누르면
**Then** 디스플레이는 `12`가 되어야 합니다
**When** Backspace를 두 번 더 누르면
**Then** 디스플레이는 `0`이어야 합니다

## Implementation Notes
- 부동소수점 정밀도 처리를 위해 다음 중 하나를 사용:
  - 계산 전 정수로 변환 후 계산
  - `Number.EPSILON`을 이용한 비교
  - `toFixed()`와 `parseFloat()` 조합
- 연산자 우선순위는 구현하지 않음 (좌→우 순차 계산)
- 상태는 ES6 클래스의 private 필드로 관리

## Related Specs
- `user-interface`: UI에서 이 모듈의 함수를 호출
- `calculation-history`: 계산 완료 시 이력 저장
