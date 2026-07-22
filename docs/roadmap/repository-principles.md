# 📁 Repository Principles

> Version: **1.0**
> Status: **Frozen**
> Last Updated: **2026-07-22**

---

# 📌 목적

Repository를 일관되고 유지보수 가능하게 운영하기 위한 원칙을 정의한다.

구조보다 내용을 우선하며,

예상되는 미래보다 실제 운영 경험을 기반으로 개선한다.

---

# GitHub 운영 원칙

GitHub는 단순한 코드 저장소가 아닌,

**개발 지식을 관리하는 Developer Wiki**로 운영한다.

모든 개발 기록은 GitHub를 기준으로 관리한다.

관리 대상

- 로드맵
- 학습 문서
- 실습 기록
- Lab 프로젝트
- Architecture
- ADR
- Benchmark
- Troubleshooting
- 회고

블로그와 프로젝트는 GitHub의 내용을 기반으로 한다.

---

# Repository 구성

현재 운영하는 Repository는 다음과 같다.

```text
developer-roadmap
developer-labs
commerce-platform
```

각 Repository는 하나의 역할만 가진다.

---

# Repository 역할

## developer-roadmap

개발 지식과 학습 기록을 관리하는 저장소이다.

관리 대상

- 로드맵
- 학습 문서
- Architecture
- ADR
- 회고
- 운영 원칙

관리하지 않는 것

- 실습 코드
- 프로젝트 코드
- 운영 서비스 코드

---

## developer-labs

기술을 검증하기 위한 실험 저장소이다.

관리 대상

- PoC
- 기술 검증
- Benchmark
- 샘플 프로젝트
- 실험 코드

관리하지 않는 것

- 실제 서비스 기능
- 장기 운영 코드

---

## commerce-platform

검증된 기술을 적용하는 메인 프로젝트이다.

관리 대상

- Backend
- Frontend
- Infrastructure
- 운영 문서
- 실제 서비스 코드

검증된 기술만 적용한다.

---

# Repository 관계

```text
Roadmap

↓

Study

↓

Lab

↓

Main Project

↓

Blog
```

---

# developer-roadmap 구조

```text
developer-roadmap/

README.md

docs/
├── roadmap/
├── fundamentals/
├── backend/
├── frontend/
├── infrastructure/
├── architecture/
├── software-engineering/
├── ai/
├── retrospective/
└── ideas/

templates/
```

운영 원칙

- 문서는 항상 해당 분야에서 관리한다.
- 처음부터 세분화하지 않는다.
- 문서가 충분히 많아질 때만 하위 폴더를 추가한다.

---

# ADR 운영

ADR은 Architecture 아래에서 관리한다.

```text
docs/
└── architecture/
    └── adr/
        ADR-0001-use-jpa.md
        ADR-0002-use-jwt.md
        ADR-0003-use-docker.md
```

규칙

- 번호는 순차적으로 증가한다.
- 파일명은 kebab-case를 사용한다.
- 이미 사용한 번호는 재사용하지 않는다.

---

# Ideas 운영

새로운 아이디어가 생겼다고 바로 로드맵이나 운영 원칙을 수정하지 않는다.

먼저 `docs/ideas/`에 기록한다.

충분히 검토되고 반복적으로 필요성이 확인되면

로드맵 또는 관련 문서에 반영한다.

---

# Lab 운영

모든 Lab은 가능한 한 일관된 구조를 유지한다.

기본 구조

```text
README.md
src/
```

필요한 경우

```text
docs/
benchmark/
docker/
images/
```

필요한 디렉터리만 추가한다.

---

# 문서 규칙

## 파일명

모든 문서는 kebab-case를 사용한다.

예시

```text
spring-core.md
spring-security.md
jpa-basic.md
clean-architecture.md
```

---

## 템플릿

공통 문서는 `templates` 아래의 템플릿을 사용한다.

```text
study-template.md
adr-template.md
retrospective-template.md
```

가능한 한 템플릿을 기반으로 작성한다.

---

# README 운영

README는 저장소의 대시보드 역할을 한다.

초기에는 다음 내용만 유지한다.

- 저장소 목적
- 현재 진행 중인 내용
- Repository 소개

필요할 때만 내용을 확장한다.

---

# 구조 변경 원칙

Repository와 폴더 구조는 가능한 한 안정적으로 유지한다.

새로운 기술이나 아이디어가 생겼다고 구조를 변경하지 않는다.

다음 조건을 모두 만족하는 경우에만 구조 변경을 검토한다.

1. 기존 구조 안에서 해결할 수 없는가?
2. 운영 원칙과 충돌하지 않는가?
3. 동일한 문제가 반복적으로 발생하는가?

세 가지 조건을 모두 만족할 때만 변경한다.

---

# 운영 원칙

항상 다음 원칙을 따른다.

- GitHub는 Source of Truth이다.
- 블로그는 GitHub에서 충분히 검증된 내용을 기반으로 작성한다.
- 프로젝트에는 검증된 기술만 적용한다.
- 로드맵은 쉽게 수정하지 않는다.
- 새로운 아이디어는 먼저 `docs/ideas/`에 기록한다.
- 문서는 주제 기준으로 관리한다.
- 폴더는 처음부터 세분화하지 않는다.
- 구조보다 내용을 우선한다.
- 구조는 예상되는 미래를 위해 변경하지 않는다.
- 운영 규칙은 실제 운영에서 반복적으로 필요성이 확인된 경우에만 추가하거나 변경한다.

---

# 최종 목표

GitHub는

**몇 년이 지나도 필요한 내용을 빠르게 찾을 수 있는 Developer Wiki**를 목표로 한다.

블로그는

GitHub에서 충분히 정리되고 검증된 내용을 바탕으로,

실제 경험과 문제 해결 과정을 공유하는 공간으로 운영한다.
