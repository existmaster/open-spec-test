# Project Context

## Purpose
포트폴리오용 웹 계산기 애플리케이션. 기본 사칙연산과 나머지 연산을 지원하며, 계산 이력을 저장하고 소수점 계산을 정확하게 처리하는 것이 목표입니다.

## Tech Stack
- **언어**: Vanilla JavaScript (ES6+)
- **빌드 도구**: Vite
- **CSS 프레임워크**: Bootstrap 5
- **스토리지**: LocalStorage (계산 이력 저장)
- **패키지 매니저**: pnpm

## Project Conventions

### Code Style
- **포매터**: Prettier (기본 설정)
- **명명 규칙**:
  - 변수/함수: camelCase
  - 상수: UPPER_SNAKE_CASE
  - CSS 클래스: Bootstrap 규칙 준수
- **파일 구조**: 기능별 모듈 분리
- **주석**: 복잡한 로직에만 작성

### Architecture Patterns
- **모듈화**: ES6 모듈 시스템 사용
- **관심사 분리**:
  - UI 로직과 계산 로직 분리
  - 스토리지 관리 별도 모듈
- **이벤트 처리**: 이벤트 위임 패턴 활용
- **상태 관리**: 간단한 상태 객체로 관리

### Testing Strategy
- **단위 테스트**: 계산 로직 함수별 테스트
- **통합 테스트**: UI 상호작용 테스트
- **수동 테스트**: 브라우저 호환성 확인

### Git Workflow
- **브랜치 전략**: feature 브랜치 사용
- **커밋 메시지**:
  - feat: 새 기능
  - fix: 버그 수정
  - style: UI/스타일 변경
  - refactor: 리팩토링

## Domain Context

### 계산기 기능
1. **기본 연산**: 덧셈(+), 뺄셈(-), 곱셈(×), 나눗셈(÷)
2. **나머지 연산**: 모듈로 연산(%)
3. **소수점 처리**: JavaScript 부동소수점 정밀도 이슈 처리 필요
4. **계산 이력**:
   - LocalStorage에 저장
   - 최근 계산 내역 표시
   - 이력 삭제 기능

### UI/UX 요구사항
- 반응형 디자인 (모바일/데스크톱 대응)
- Bootstrap 그리드 시스템 활용
- 직관적인 버튼 레이아웃
- 계산 결과 즉시 표시
- 에러 처리 (0으로 나누기 등)

## Important Constraints
- **브라우저 호환성**: 최신 모던 브라우저 (Chrome, Firefox, Safari, Edge)
- **JavaScript 부동소수점 정밀도**: 소수점 계산 시 정밀도 손실 방지 필요
- **LocalStorage 용량**: 5-10MB 제한 고려
- **프레임워크 없음**: Vanilla JS만 사용 (React, Vue 등 사용 금지)

## External Dependencies
- **Bootstrap 5**: CDN 또는 npm 패키지
- **Vite**: 개발 서버 및 빌드 도구
- **Prettier**: 코드 포맷팅
