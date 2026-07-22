# 풀스택 개발자 이직 준비 통합 로드맵
**시작일: 2026.07.22 (수) / 종료 목표: 2027.03.02**

## 구조 요약

- **3개 리포지토리**: `developer-roadmap`(이론/ADR) → `developer-labs`(기술 검증) → `commerce-platform`(실제 적용)
- **3개 트랙 동시 진행**
  - **Track A (적용 기술)**: Study → Lab → Commerce 적용 → ADR 작성
  - **Track B (CS 이론)**: Track A 진입 직전 주에 배치, ADR의 "배경/근거"로 활용
  - **Track C (알고리즘)**: 매일 30분~1시간, 전체 기간 고정 루틴
- **학습 시간**: 평일 1.5~2시간(Track A/B), 주말 3~4시간 (밀린 것 보충 + Track A 위주)
- **Git 컨벤션**: Conventional Commits 고정
  - `feat: 상품 검색 API 추가`, `fix: N+1 문제 해결`, `refactor: 주문 도메인 재설계`, `test: 통합 테스트 추가`, `docs: ADR-005 작성`
  - 브랜치: `feature/기능명`, PR 머지 전 self-review 1회 (실무 코드리뷰 습관용)
- **프론트엔드 스택**: React + Vite (Vue 대신 확정 — 채용 시장 노출 빈도, 이력서 기재 활용도 고려)

---

## ADR 템플릿

```markdown
# ADR-XXX: [기술/결정명]

## 한 줄 요약 (이력서용)
- 이력서 불릿포인트로 바로 쓸 수 있게 성과 중심으로 작성
- 예: "Redis 캐시 도입으로 상품 조회 API 응답시간 320ms → 45ms 개선"

## 상태
제안됨 / 채택됨 / 폐기됨

## 배경 (Context)
- 어떤 문제/니즈가 있었는가
- 기존 방식의 한계는 무엇이었는가

## 검토한 대안
- 대안 A: 장단점
- 대안 B: 장단점
- (Lab에서 실험한 내용/수치 링크)

## 결정 (Decision)
- 최종 선택한 기술과 이유

## 적용 방법 (Implementation)
- 어느 기능에, 어떻게 적용했는가
- 코드/설정 핵심 부분

## 결과 (Consequences)
- Before/After 수치 (성능, 응답시간 등 있으면 가장 강력)
- 트레이드오프로 감수한 부분
- 앞으로 남은 과제
```

---

## Phase 0. 준비 (07.22 ~ 07.28)

| 날짜 | 항목 |
|---|---|
| 07.22 (수) ~ 07.28 (화) | Git 컨벤션, README 템플릿, ADR 템플릿 확정 / Commerce 기능 뼈대 생성 (회원가입·로그인, 상품 등록·조회, 장바구니, 주문 CRUD) |

Track C(알고리즘)는 이번 주부터 매일 시작.

---

## Phase 1. 백엔드 코어 (07.29 ~ 08.25)

| 기간 | Track A | Track B (직전 이론) | Commerce 적용 | ADR |
|---|---|---|---|---|
| 07.29 ~ 08.04 | JPA Lab (영속성 컨텍스트, Dirty Checking, N+1) + 재고 동시성 제어 (비관적 락 vs 낙관적 락 비교) | DB Index, 실행계획 | 상품/주문 조회 쿼리, 재고 차감 동시성 처리 | ADR-001 JPA 도입 및 N+1 해결 / ADR-001A 재고 동시성 제어 |
| 08.05 ~ 08.11 | Spring Security Lab (인증/인가, JWT) | OWASP Top 10, JWT vs Session | 회원가입/로그인 | ADR-002 인증 방식 선택 |
| 08.12 ~ 08.18 | API 설계 + Swagger/OpenAPI | REST 설계 원칙 (리소스, 상태코드, 버저닝) | 전체 API 문서화 | ADR-003 API 설계 원칙 |
| 08.19 ~ 08.25 | DDD 기본 개념 적용 (Aggregate, Bounded Context) + 쿠폰/할인 도메인 모델링 | - | 주문 도메인 재설계 + 쿠폰 적용 로직 | ADR-004 도메인 모델 재설계 / ADR-004A 쿠폰/할인 시스템 |

---

## Phase 2. 배포 & 성능 (08.26 ~ 09.22)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 08.26 ~ 09.01 | Docker Lab (이미지, 멀티스테이지 빌드) | TCP/IP, HTTP2, TLS | 컨테이너화 | ADR-005 컨테이너화 |
| 09.02 ~ 09.08 | Redis Lab (캐시 전략, 분산락) + 결제 모듈 연동 (토스페이먼츠/포트원 테스트 API, 멱등성 처리) | 캐시 일관성 이론, 분산락 원리 | 상품 조회 캐싱 + 결제 흐름 추가(주문→결제), 분산락으로 중복 결제 방지 | ADR-006 캐시 전략 도입 / ADR-006A 결제 모듈 연동 및 멱등성 처리 |
| 09.09 ~ 09.15 | k6 부하테스트 도입 | JVM 메모리 구조, GC | Before/After 성능 수치 측정 | ADR-007 캐시 도입 전후 성능 비교 |
| 09.16 ~ 09.22 | 테스트 전략 수립: 단위테스트(Service 계층, JUnit5+Mockito, 커버리지 목표 70%) + 통합테스트(Testcontainers로 DB/Redis 띄워 API 단위 3~5개 검증) | - | 회원/상품/주문 서비스 단위테스트 + 핵심 API 통합테스트 | ADR-008 테스트 전략 |

---

## Phase 3. 프론트엔드 기본기 + API 연동 (09.23 ~ 10.20)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 09.23 ~ 09.29 | React + Vite 기본 문법, 컴포넌트/상태관리(useState/useEffect) | - | - | - |
| 09.30 ~ 10.06 | API 연동 (fetch/axios, 인증 토큰 처리) | CORS, 브라우저 보안 기초 | 상품 목록/상세 페이지 | ADR-009 프론트-백엔드 연동 방식 |
| 10.07 ~ 10.13 | 장바구니/주문 화면 구현 (쿠폰 적용 UI 포함) | - | 장바구니, 주문 플로우 UI, 쿠폰 적용 화면 | - |
| 10.14 ~ 10.20 | 관리자 페이지 기본 구현 | - | 상품/주문 관리 화면 | - |

---

## Phase 4. 메시징 & 검색 (10.21 ~ 11.17)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 10.21 ~ 10.27 | Kafka Lab (Producer/Consumer, Partition) | Thread, 동시성 이론 | 주문 이벤트 발행 | ADR-010 Kafka 도입 |
| 10.28 ~ 11.03 | Outbox 패턴 적용 | 분산 트랜잭션 이론 | 주문-재고 동기화 | ADR-011 Outbox 패턴 |
| 11.04 ~ 11.10 | Elasticsearch Lab (역인덱스, 검색 쿼리) | - | 상품 검색 기능 | ADR-012 검색 엔진 도입 |
| 11.11 ~ 11.17 | RabbitMQ Lab (Kafka와 비교) | - | 알림 기능 (선택) | ADR-013 메시지 큐 선택 비교 |

---

## Phase 5. 아키텍처 고도화 (11.18 ~ 12.15)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 11.18 ~ 11.24 | 이벤트 기반 아키텍처 정리 | CAP 이론, 분산 시스템 기초 | 이벤트 흐름 재정리 | ADR-014 이벤트 기반 아키텍처 |
| 11.25 ~ 12.01 | CQRS 적용 검토 | - | 주문 조회/명령 분리 (선택) | ADR-015 CQRS 도입 여부 |
| 12.02 ~ 12.08 | MSA 분리 설계 (서비스 경계 정하기) | Saga 패턴 이론 | 주문/결제 서비스 분리 | ADR-016 MSA 분리 |
| 12.09 ~ 12.15 | DB 샤딩 개념 검토 | 샤딩 키 설계 이론 | 개념 검증 수준 (선택) | ADR-017 샤딩 전략 (검토) |

---

## Phase 6. 인프라 & CI/CD (12.16 ~ 2027.01.12)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 12.16 ~ 12.22 | Kubernetes 기초 Lab | - | 서비스 K8s 배포 | ADR-018 K8s 도입 |
| 12.23 ~ 12.29 | Gateway, Config Server 도입 + Rate Limiting 적용 | - | MSA 서비스 간 라우팅, API Rate Limiting | ADR-019 Gateway/Config Server / ADR-019A Rate Limiting |
| 12.30 ~ 01.05 | AWS Lab (EC2, RDS, S3, ECS) + S3 이미지 업로드 기능 (presigned URL) | - | 클라우드 배포 전환, 상품 이미지 업로드 | ADR-020 클라우드 인프라 전환 / ADR-020A S3 이미지 업로드 |
| 01.06 ~ 01.12 | GitHub Actions CI/CD 구축 | Contract Testing 개념 | 자동 배포 파이프라인 | ADR-021 CI/CD 파이프라인 |

---

## Phase 7. 관측성 & 마무리 (01.13 ~ 02.09)

| 기간 | Track A | Track B | Commerce 적용 | ADR |
|---|---|---|---|---|
| 01.13 ~ 01.19 | Prometheus + Grafana | - | 메트릭 대시보드 구축 | ADR-022 모니터링 도입 |
| 01.20 ~ 01.26 | OpenTelemetry (분산 추적) | - | MSA 간 요청 추적 | ADR-023 분산 추적 도입 |
| 01.27 ~ 02.02 | Testcontainers 통합 테스트 완성 | - | 전체 CI 파이프라인에 통합 | - |
| 02.03 ~ 02.09 | C4 모델 아키텍처 다이어그램 정리 + 정산 배치 (Spring Scheduler, 일별 매출 집계) | - | 전체 시스템 다이어그램, 정산 배치 기능 | ADR-024 정산 배치 처리 |

---

## Phase 8. 이직 준비 마무리 (02.10 ~ 03.02)

| 기간 | 내용 |
|---|---|
| 02.10 ~ 02.16 | 알고리즘 막바지 스퍼트 (실전 기출 유형 반복) |
| 02.17 ~ 02.23 | 이력서에 ADR 기반 프로젝트 스토리 반영 |
| 02.24 ~ 03.02 | 시스템 설계 면접 연습 + 모의 기술 면접 |

---

## Track C. 알고리즘 상세 계획

**플랫폼**: LeetCode 메인 + 프로그래머스 병행 (백준은 2026.04.28 서비스 종료 후 아직 채점 기능 미복구라 제외)
**루틴**: 평일 1문제, 주말 몰아서 2~3문제 (주 5~7문제 목표, 못 채워도 괜찮음)
**원칙**: 못 풀면 30분 안에 답 보고 넘어가기 — 시간 태우는 게 목적이 아니라 패턴 누적이 목적

| 기간 | 난이도/주제 | 목표 | 추천 문제 (LeetCode / 프로그래머스) |
|---|---|---|---|
| 07.22 ~ 08.25 (Phase 0~1) | 구현, 문자열, 정렬, 완전탐색 | 감 잡기, Easy 문제 막힘 없이 풀기 | LC 1. Two Sum, LC 344. Reverse String, LC 242. Valid Anagram, LC 88. Merge Sorted Array, LC 46. Permutations / (프로그래머스) 완주하지 못한 선수, 문자열 내 마음대로 정렬하기, 소수 찾기, 폰켓몬 |
| 08.26 ~ 09.22 (Phase 2) | 이분탐색, 투 포인터, 그리디 | 이분탐색/그리디 패턴 30문제 이상 | LC 704. Binary Search, LC 34. Find First and Last Position of Element, LC 167. Two Sum II, LC 11. Container With Most Water, LC 435. Non-overlapping Intervals / (프로그래머스) 입국심사, 큰 수 만들기, 조이스틱 |
| 09.23 ~ 10.20 (Phase 3) | 스택/큐, 해시, 시뮬레이션 | 프론트 병행이라 유지 위주로 페이스 낮춰도 됨 | LC 20. Valid Parentheses, LC 232. Implement Queue using Stacks, LC 739. Daily Temperatures, LC 49. Group Anagrams / (프로그래머스) 기능개발, 프린터, 다리를 지나는 트럭, 신고 결과 받기 |
| 10.21 ~ 11.17 (Phase 4) | DFS/BFS, 백트래킹 | 그래프 탐색 30문제 이상 | LC 200. Number of Islands, LC 994. Rotting Oranges, LC 79. Word Search, LC 51. N-Queens / (프로그래머스) 타겟 넘버, 네트워크, 여행경로 |
| 11.18 ~ 12.15 (Phase 5) | DP (냅색, LIS, LCS) | DP 패턴 20문제 이상 | LC 70. Climbing Stairs, LC 322. Coin Change, LC 300. Longest Increasing Subsequence, LC 416. Partition Equal Subset Sum, LC 1143. Longest Common Subsequence / (프로그래머스) N으로 표현, 정수 삼각형 |
| 12.16 ~ 2027.01.12 (Phase 6) | 그래프 심화 (다익스트라, 유니온파인드, 위상정렬) | 인프라 파트 시간 뺏겨서 페이스 낮춤 — 유지만 목표 | LC 743. Network Delay Time, LC 547. Number of Provinces, LC 207. Course Schedule, LC 1584. Min Cost to Connect All Points / (프로그래머스) 가장 먼 노드, 순위 |
| 01.13 ~ 02.09 (Phase 7) | 약점 유형 복습 위주 | 약점 유형 집중 복습 | 위 목록 중 못 풀었던 문제 재도전 + LeetCode Top Interview 150 중 취약 유형 추가 풀이 |
| 02.10 ~ 02.16 (Phase 8) | 실전 시간 재기 | 제한시간 내 풀이 연습 | (프로그래머스) 위장, 전화번호 목록, 베스트앨범, 실패율 / LeetCode Top Interview 150에서 최근 대기업 기출과 유사한 유형 위주 반복 |

**막히면 우선순위**: DFS/BFS, DP, 그리디, 이분탐색 — 이 4개가 실무 코테에서 가장 자주 나옴. 시간 없으면 이 4개만이라도 확실히.

---

## 우선순위 (일정 밀릴 경우 커트라인)

**필수 (반드시 완료)**
JPA, 재고 동시성 제어, Security, API 설계, Docker, Redis, 결제 모듈, 테스트 전략, 프론트 기본+연동, Kafka, K8s 기초, CI/CD, 알고리즘

**권장 (여유 있으면)**
Elasticsearch, RabbitMQ, CQRS, MSA 분리, Gateway/Config Server, Rate Limiting, AWS, S3 이미지 업로드, 정산 배치, 모니터링/추적

**선택 (완전히 빼도 무방)**
DB 샤딩, RabbitMQ vs Kafka 비교, C4 다이어그램 완성도, 쿠폰/할인 시스템

---

## 매주 체크리스트
- [ ] 이번 주 Track A 기술 Lab 실습 완료
- [ ] Commerce에 실제 적용
- [ ] ADR 작성 (배경/대안/결정/적용/결과)
- [ ] 알고리즘 문제 최소 3~5개
- [ ] (해당 주라면) Track B 이론 정리 후 ADR에 근거로 인용

## 밀렸을 때 대응 원칙
- 하루 이틀 밀리는 건 정상 — 그 주 안에만 따라잡으면 됨
- 한 주를 통째로 못 했다면: 그 주 항목은 "권장/선택" 등급이면 스킵하고 다음 주로, "필수" 등급이면 다음 주와 합쳐서 진행
- 2주 이상 밀리면 이 로드맵 가지고 다시 점검 요청하기 (일정 재조정)
