# CLAUDE.md

## 리포 목적

이론 학습, ADR, 로드맵 문서를 관리하는 저장소.
3개 리포의 관계: `developer-roadmap`(이론/ADR) → `developer-labs`(기술 검증) → `commerce-platform`(실제 적용)

---

## 디렉토리 구조

```
docs/
├── roadmap/          # 전체 로드맵 및 Phase별 계획
├── fundamentals/     # CS 이론 (Track B)
├── backend/          # 백엔드 기술 학습 문서 + ADR
├── frontend/         # 프론트엔드 기술 학습 문서 + ADR
├── infrastructure/   # 인프라/배포 학습 문서 + ADR
├── architecture/     # 아키텍처 설계 문서 + ADR
├── software-engineering/ # 설계 원칙, 패턴
├── ai/               # AI 관련 문서
├── retrospective/    # 회고
└── ideas/            # 아이디어 메모

templates/            # 재사용 템플릿
logs/                 # 세션 로그 (gitignore)
```

---

## 파일 위치 규칙

- **ADR**: 관련 주제 폴더에 저장 (`docs/backend/ADR-001-jpa.md` 등) — 별도 `adr/` 하위 폴더 만들지 말 것
- **템플릿**: `templates/`
- **세션 로그**: `logs/` (`.gitignore`에 포함, 커밋하지 않음)

---

## ADR 작성 규칙

- 템플릿: `templates/adr-template.md`
- 파일명: `ADR-001-제목.md` (번호 3자리, 소문자 케밥케이스)
- **이력서용 한 줄 요약 필드 필수** 작성

---

## 로드맵 준수 규칙

- 모든 작업은 `docs/roadmap/fullstack-roadmap.md` 및 각 Phase 상세 계획을 기준으로 진행한다
- 로드맵에 정의된 순서, 기술 스택, 산출물(ADR 번호 등)을 반드시 따른다
- 로드맵과 다른 방향으로 진행해야 할 경우, 먼저 사용자에게 내용을 설명하고 확인을 받은 후 진행한다
- 커밋 전에 작업 내용이 로드맵과 다른 점이 있는지 확인하고, 차이가 있으면 사용자에게 알린다

---

## 커밋 메시지 규칙

`docs/conventions.md`의 Conventional Commits 형식을 따른다.

- 제목 한 줄만 작성 (`<type>: <subject>`)
- 상세 메시지(body) 작성 금지
- 예시: `docs: ADR-001 JPA 도입`, `chore: .gitignore 추가`

---

## 세션 로그 규칙

- 파일 위치: `logs/YYYY-MM-DD.md`
- 하루 1파일 (날짜만, 번호 없음)
- 오늘 할 일 목록 기준으로 세션 시작 시 생성
- `logs/`는 `.gitignore`에 포함 — 커밋하지 않음

---

## 작성 규칙

- 문서는 한국어로 작성 (한자, 일본어 등 혼용 금지)
- 일반 학습 문서 파일명: 소문자 케밥케이스 (`jpa-basics.md`, `spring-security.md`) — 추후 변경될 수 있음
- `.gitkeep` 파일 생성 금지
- 폴더에 실제 파일이 생기면 해당 폴더의 `.gitkeep` 삭제
