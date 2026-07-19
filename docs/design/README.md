# 디자인시스템 문서 안내

## 원칙

화면부터 그리지 않는다. 제품 명세, 사용자 흐름, API와 오류 계약을 승인한 뒤 디자인 원칙과 토큰, 컴포넌트, 패턴을 정의한다.

## 목표 구조

```text
docs/design
├─ principles.md
├─ foundations
│  ├─ color.md
│  ├─ typography.md
│  ├─ spacing.md
│  ├─ layout.md
│  └─ motion.md
├─ components
├─ patterns
│  ├─ authentication.md
│  ├─ permission.md
│  ├─ loading-and-empty.md
│  └─ errors.md
├─ accessibility.md
└─ screen-flows
```

## 작성 순서

```text
G0 사용자 흐름
→ G2 API·오류 계약
→ 디자인 원칙
→ Design Token
→ Component 명세
→ 화면 상태와 흐름
→ Storybook
→ 화면 구현
```

각 Component는 목적, Variant, Size, 기본·Hover·Focus·Disabled·Loading·Error 상태, 키보드 접근성, 반응형 동작, 콘텐츠 규칙, 관련 Token과 오류 코드를 문서화한다.
