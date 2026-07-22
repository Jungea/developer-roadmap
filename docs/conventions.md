# Git 컨벤션

## 커밋 메시지 (Conventional Commits)

[Conventional Commits](https://www.conventionalcommits.org/) 형식을 따릅니다.

형식: `type: 설명`

| 타입 | 용도 | 예시 |
|---|---|---|
| `feat` | 새로운 기능 추가 | `feat: 상품 검색 API 추가` |
| `fix` | 버그 수정 | `fix: N+1 문제 해결` |
| `refactor` | 코드 리팩토링 (기능 변화 없음) | `refactor: 주문 도메인 재설계` |
| `test` | 테스트 코드 추가/수정 | `test: 통합 테스트 추가` |
| `docs` | 문서 추가/수정 | `docs: ADR-005 작성` |
| `chore` | 빌드, 설정, 의존성 변경 | `chore: .gitignore 추가` |

- 제목은 한 줄로, 간결하게 (한글 사용 가능)
- 커밋 하나에 하나의 논리적 변경만 포함

---

## 브랜치 전략

| 브랜치 | 용도 |
|--------|------|
| `main` | 배포 가능한 안정 상태 유지 |
| `feature/기능명` | 기능 단위 작업 |

- 작업은 항상 `feature/기능명` 브랜치에서 진행
- 예: `feature/product-search`, `feature/order-domain`
- `main` 브랜치에 직접 커밋 금지
- PR 생성 → **머지 전 self-review 1회** (실무 코드리뷰 습관 트레이닝용)
  - 본인 PR을 GitHub에서 diff로 다시 훑어보고, 어색한 부분/누락된 테스트/불필요한 코드 확인 후 머지

---

## 목적

- 실무에서 쓰는 협업 컨벤션을 미리 체화해서, 이직 후 온보딩 마찰을 줄이는 것
- 커밋 히스토리 자체가 이력서/포트폴리오 검토 시 신뢰도를 높이는 증거 자료가 됨

---

## 관련 리포지토리

| Repository | 역할 |
|------------|------|
| `developer-roadmap` | 이론 학습, ADR, 로드맵 문서 |
| `developer-labs` | 기술 실험 및 검증 |
| `commerce-platform` | 기술 적용 메인 프로젝트 |
