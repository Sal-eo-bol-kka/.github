# Batch Engineering Study
### Spring Batch 5 기반 실전 데이터 파이프라인 설계·구현 스터디

> 단순 강의 수강이 아니라,  
> **실제 서비스 배치 아키텍처를 설계하고 구현하며 검증하는 엔지니어링 스터디**
> 를 지향한다.

---

## Overview

본 스터디는 Spring Batch 5를 기반으로 대용량 데이터 처리, 정제, 집계, 재실행 가능성, 운영 관측성까지 포함한  
**실전형 배치 시스템 설계 역량 확보**를 목표로 한다.

공통 강의를 주차별로 함께 수강하고,  
각 주차에서 다룬 개념을 즉시 프로젝트에 반영하여 **Job 단위로 실습·구현·리뷰**하는 방식으로 운영한다.

즉, 이 스터디의 핵심은 다음과 같다.

- 강의 내용을 단순 이해하는 수준에서 끝내지 않는다.
- 배치 구조를 직접 설계하고 구현한다.
- PR 리뷰를 통해 설계 의도와 재실행 가능성을 검증한다.
- 최종적으로 공모전 제출이 가능한 수준의 배치 파이프라인을 완성한다.

---

## Project Theme

### 공모전 주제
**내가 사는 지역 vs 대전 비교**

본 프로젝트는 사용자가 현재 거주 지역과 대전을 비교하여  
정착 가능성을 데이터 기반으로 판단할 수 있도록 돕는 서비스를 목표로 한다.

주요 비교 항목은 다음과 같다.

- 주거비
- 생활비
- 일자리
- 청년 정책
- 지역 추천 점수

서비스는 실시간 계산 중심이 아니라,  
배치가 주기적으로 생성한 **정제형 snapshot 데이터**를 기반으로 빠르게 응답하는 구조를 지향한다.

---

## Study Objective

이 스터디의 목표는 단순한 Spring Batch 문법 학습이 아니다.

### 핵심 목표
1. **Spring Batch 5 실전 설계 역량 확보**
2. **Chunk / Tasklet / Partitioning 선택 기준 체득**
3. **재실행 가능하고 운영 가능한 배치 구조 설계**
4. **공모전 수준의 데이터 파이프라인 구축**
5. **코드를 넘어서 설계 의도까지 설명 가능한 개발자 성장**

---

## Study Method

본 스터디는 **공통 강의 + 프로젝트 실습 + 코드 리뷰** 방식으로 진행한다.

### 진행 방식
- 매주 공통 강의에서 **섹션 1개**를 함께 수강
- 해당 주차 핵심 개념을 프로젝트에 반영
- 개인별 담당 Job 또는 Step 구현
- PR 기반 리뷰 진행
- 스터디 당일 구현 방식 및 설계 의도 발표

즉,  
**이론 학습 → 프로젝트 적용 → 리뷰 → 설명**의 흐름을 반복하며 학습한다.

---

## Weekly Flow

### 스터디 전
각 스터디원은 아래를 사전에 완료한다.

1. 해당 주차 공통 강의 섹션 수강
2. 자신이 맡은 Job 또는 Step 구현
3. 스터디 **2일 전까지 PR 생성**
4. 리뷰 반영
5. 발표 준비

### 스터디 당일
각자 다음 형식으로 발표한다.

- **5분**: 구현 방식 설명
- **10분**: 질의응답 및 설계 검토
- 필요 시 시간 유동 조절

발표에서는 단순 구현 결과보다 아래를 우선적으로 다룬다.

- 왜 이 구조를 선택했는가
- 왜 Chunk/Tasklet/Partitioning을 적용했는가
- 재실행 가능성은 어떻게 보장했는가
- 실패 시 어떤 기준으로 복구 가능한가
- 성능 측정 후 어떤 확장 전략을 고려할 것인가

---

## Operating Principles

### 1. 배치 구현에는 AI 사용 금지
배치 개발의 핵심 구현부는 반드시 각자 직접 설계하고 작성한다.

### 2. 기획·문서화·API 조사에는 AI 적극 활용
다음 영역은 AI 활용을 허용한다.

- 서비스 기획
- 외부 API 조사
- 문서화
- 발표 자료 정리
- 구조 비교 및 아이디어 확장

### 3. 협업 도구
- **Jira**: Task / Ticket 관리
- **Notion**: 문서, 회의록, 설계 정리

---

## Technical Direction

본 프로젝트의 배치는 단순 수집 파이프라인이 아니다.  
최종적으로는 다음과 같은 정제형 결과를 생성하기 위한 구조를 가진다.

### 최종 산출물
1. 서울 vs 대전 생활비 비교 데이터
2. 대전 행정동별 추천 점수 데이터
3. 사용자 조건별 정책 매칭 데이터
4. 직무별 대전 일자리 분석 데이터

즉, 실시간 API가 직접 무거운 계산을 수행하지 않고,  
배치가 사전에 생성한 snapshot을 조회하는 구조를 설계한다.

---

## Batch Jobs

### Job 1 — 주거비 데이터 수집·가공
- 국토부 전월세 실거래가 기반 수집
- 대전 및 비교 지역의 평균 월세/전세 지표 생성

**담당자:** 형서

---

### Job 2 — 생활비 지수 산출
- 물가, 식비, 교통비 등 생활비 데이터 수집
- 서울 vs 대전 비교 지수 생성
- 이상 변동 탐지

**담당자:** 예찬

---

### Job 3 — 일자리 데이터 수집·분석
- 지역별 채용 공고 수집
- 직무 분류 및 연봉 정규화
- 지역별 일자리 시장 분석

**담당자:** 본문

---

### Job 4 — 청년 정책 데이터 갱신
- 대전시 및 중앙정부 청년정책 수집
- 자격조건 정규화
- 신규/마감임박 정책 식별
- RAG 인덱싱 요청 생성

**담당자:** 준희

---

### Job 5 — 동네 종합 점수 산출
- Job1~4 결과를 fan-in
- 행정동별 추천 점수 계산
- 서빙용 추천 snapshot 생성

**담당자:** 도연

---

### Job 6 — 확장 실험 Job
- 금융결제원 API 연계 가능성 검토
- 데이터 확보 가능 시 모델 생성
- 처리 시간 측정 후 병렬 Job 확장 여부 판단

**담당자:** 도연

---

## Common Design Rules

모든 Job은 아래 원칙을 공통 적용한다.

### 공통 실행 파라미터
- `run_id`
- `snapshot_date`
- `cutoff_ts`
- `trigger_type` (`schedule`, `manual`, `backfill`)

### 공통 상태 관리
각 Job은 최소 아래 정보를 남긴다.

- 시작 시각
- 종료 시각
- 처리 건수
- 성공 건수
- 실패 건수
- 상태 (`SUCCESS`, `PARTIAL`, `FAILED`)

### 재실행 가능성 보장
같은 `snapshot_date`로 재실행해도 결과가 꼬이지 않아야 한다.

기본 원칙은 다음과 같다.

- 원천 수집: `UPSERT`
- 요약 snapshot: overwrite 또는 upsert
- 중복 이벤트: dedupe key로 차단
- 변경 감지: `content_hash` 기반 처리

---

## Review Standard

PR 리뷰에서는 코드 스타일보다 아래를 더 중요하게 본다.

### 중점 리뷰 항목
- 배치 흐름이 목적에 맞는가
- Step 분리가 논리적인가
- 상태 관리가 가능한가
- 재실행 가능성이 보장되는가
- 멱등성이 고려되었는가
- 병목 가능성이 보이는가
- 운영 시 추적 가능한 구조인가

---

## Performance Strategy

이 프로젝트는 처음부터 무조건 병렬화하지 않는다.

우선순위는 다음과 같다.

1. 데이터 확보 가능 여부 검토
2. 모델 설계
3. 실행 시간 측정
4. 병목 구간 확인
5. 병렬 Job 또는 Partitioning 확대 여부 결정

즉,  
**추측이 아니라 측정 기반으로 확장 전략을 결정**한다.

---

## Repository Structure

```bash
batch-study/
├── README.md
├── docs/
│   ├── architecture/
│   ├── jobs/
│   ├── api-research/
│   └── meeting-notes/
├── batch/
│   ├── job1-housing/
│   ├── job2-living-cost/
│   ├── job3-job-market/
│   ├── job4-policy/
│   ├── job5-region-score/
│   └── job6-experimental/
└── infra/
```

---

## Collaboration
### Jira

다음 단위로 티켓을 세분화한다.

- API 조사
- 도메인 모델링
- Reader 구현
- Processor 구현
- Writer 구현
- Step 테스트
- 성능 측정
- 문서화

### Notion

다음 내용을 관리한다.

- 서비스 기획
- 데이터 소스 조사
- 테이블 설계
- 플로우 정리
- 회의록
- 발표 자료
- 공모전 제출 자료

---

## Final Goal

이 스터디의 최종 목표는 아래 3가지다.

1. Spring Batch 5 기반 Job을 각자 직접 완성한다.
2. 공모전 출품이 가능한 수준의 배치 파이프라인을 구축한다.
3. 단순 구현자가 아니라, 설계와 운영까지 설명할 수 있는 배치 엔지니어로 성장한다.

---

## Motto

> Learn the mechanism.
> Build the pipeline.
> Prove it with execution.


---

## 주차별 PR 포커스

| Week | 섹션               | PR에 반드시 들어가야 할 내용                                     | 산출물 예시                                      |
| ---- | ---------------- | ----------------------------------------------------- | ------------------------------------------- |
| 1    | SYSTEM INIT      | 개발 환경, 코딩 규칙, 패키지 구조, 공통 실행 규약                        | 배치 공통 모듈, run parameter 규약,  Batch 설계      |
| 2    | SYSTEM BUILD     | Tasklet/Chunk 선택 근거, JobParameter, Scope, Listener 적용 | 샘플 Job 1개, Listener 로그, 파라미터 주입 구조          |
| 3    | SYSTEM EXECUTE   | 파일 입출력 구조, Reader/Writer 설계, 데이터 포맷 검증                | CSV/JSON Reader, 파일 기반 원천 적재                |
| 4    | SYSTEM DOMINATE  | DB/NoSQL 입출력 구조, raw/normalized 테이블 전략                | JDBC/JPA/Mongo 연동, 위임 Reader/Writer         |
| 5    | SYSTEM TAKEOVER  | Processor 변환 로직, ItemStream, skip/retry 정책            | Processor 구현, FaultTolerant 설정, 예외 처리       |
| 6    | SYSTEM CONQUER   | 메타데이터 저장소, Job 실행 진입점, Flow 분기                        | JobRepository, REST 실행, 상태별 분기              |
| 7    | SYSTEM WARFARE   | 병렬 처리 선택 근거, 파티셔닝 설계, 성능 측정 결과                        | Multi-threaded Step, Partitioning, 실행 시간 비교 |
| 8    | SYSTEM TERMINATE | 테스트 전략, 회귀 검증, 재실행 검증                                 | Spring Batch Test, 통합 테스트, 안정화 보고           |

---



[공통 강의 바로가기](https://www.inflearn.com/course/%EC%A3%BD%EC%9D%8C%EC%9D%98-spring-batch/dashboard?cid=335613)

