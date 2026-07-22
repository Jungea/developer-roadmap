# Phase 0. 준비 주차 상세 계획 (07.22 수 ~ 07.28 화)

목표: 3개 리포지토리 세팅 + Commerce 플랫폼 기능 뼈대(CRUD 수준)를 이번 주 안에 끝내서, 다음 주(JPA Lab)부터 바로 기술 심화에 들어갈 수 있는 상태 만들기.

---

## 일자별 할 일

### 07.22 (수) — 리포 & 컨벤션 세팅
- [ ] GitHub 리포 3개 생성: `developer-roadmap`, `developer-labs`, `commerce-platform`
- [ ] 각 리포 README 작성 (목적, 구조, 다른 리포와의 관계 — 이미 초안 있음)
- [ ] Git 컨벤션 문서화 (`developer-roadmap`에 `docs/conventions.md`)
  - Conventional Commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`
  - 브랜치 전략: `feature/기능명`, PR 머지 전 self-review 1회
- [ ] ADR 템플릿 파일 생성: `developer-roadmap/docs/architecture/adr/template.md`
  - 상태 / 배경 / 검토한 대안 / 결정 / 적용 방법 / 결과 + **한 줄 요약(이력서용)** 필드 포함
- [ ] 알고리즘: 2588 곱셈

### 07.23 (목) — 프로젝트 초기 세팅
- [ ] `commerce-platform`에 Spring Boot 프로젝트 생성 (Gradle 기준)
- [ ] 패키지 구조 설계: `domain` / `application` / `api` 레이어 분리
- [ ] 로컬 개발용 MySQL을 Docker Compose로 띄우기 (`docker-compose.yml`)
- [ ] `.gitignore`, `application.yml` 기본 설정 정리 (local/prod 프로필 분리해두면 나중에 편함)
- [ ] 알고리즘: 2941 크로아티아 알파벳

### 07.24 (금) — 회원 도메인
- [ ] Member Entity, Repository 작성
- [ ] 회원가입 API (`POST /members`)
- [ ] 비밀번호 암호화 적용 (BCrypt)
- [ ] 알고리즘: 1157 단어 공부

### 07.25 (토) — 로그인 + 상품 등록
- [ ] 로그인 API (`POST /login`) — 우선 세션 기반으로 단순 구현
  - JWT 전환은 08.05 Security 주차에서 다룰 예정이니 지금은 복잡하게 안 가도 됨
- [ ] 상품 Entity, 상품 등록 API (`POST /products`)
- [ ] 알고리즘: 2504 괄호의 값, 1181 단어 정렬

### 07.26 (일) — 상품 조회 + 장바구니
- [ ] 상품 조회 API (`GET /products`, `GET /products/{id}`)
- [ ] 장바구니 Entity
- [ ] 장바구니 담기/조회 API
- [ ] 알고리즘: 11650 좌표 정렬하기, 2751 수 정렬하기 2

### 07.27 (월) — 주문
- [ ] 주문 Entity
- [ ] 주문 생성/조회 API (CRUD 수준)
  - 재고 차감 시 동시성 처리는 지금 안 해도 됨 — 08.04 JPA 주차에서 비관적/낙관적 락 비교하며 다룸
- [ ] 알고리즘: 2798 블랙잭

### 07.28 (화) — 통합 확인 & 정리
- [ ] 전체 플로우를 Postman 또는 `.http` 파일로 순서대로 실행: 회원가입 → 로그인 → 상품 등록 → 상품 조회 → 장바구니 담기 → 주문 생성
- [ ] 커밋 히스토리 정리 (컨벤션 지켰는지 확인)
- [ ] 다음 주(JPA Lab, N+1/영속성 컨텍스트) 자료 미리 훑어보기
- [ ] 알고리즘 1문제

---

## 이번 주 완료 기준 (Definition of Done)

- [ ] 3개 리포 생성 + README 작성 완료
- [ ] 회원가입 → 로그인 → 상품 등록 → 상품 조회 → 장바구니 담기 → 주문 생성까지 API로 한 번에 실행 가능
- [ ] ADR 템플릿 파일이 `developer-roadmap`에 존재
- [ ] 커밋이 Conventional Commits 형식으로 최소 5개 이상 쌓임
- [ ] 알고리즘 최소 7문제 이상 풀이 (평일 1문제 + 주말 몰아서 2~3문제)

---

## 참고
- 이번 주는 "제대로 설계"보다 "돌아가게 만들기"가 목표. 완성도는 다음 주부터 Track A(JPA/Security/재고 동시성 등)를 거치며 점진적으로 높아짐.
- Track C(알고리즘)는 이번 주 07.22부터 매일 시작 (평일 1문제, 주말 몰아서 2~3문제).