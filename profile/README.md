<div align="center">

# ☠️ Batch Engineering Study
### Spring Batch 5 기반 실전 배치 스터디

> **Learn the mechanism. Build the pipeline. Prove it with execution.**

<br/>

![Spring Batch](https://img.shields.io/badge/Spring%20Batch-5.0+-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Study Mode](https://img.shields.io/badge/Study-Project%20Driven-111827?style=for-the-badge)
![PR Review](https://img.shields.io/badge/Review-PR%20First-7C3AED?style=for-the-badge)
![Jira](https://img.shields.io/badge/Jira-Task%20Managed-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-Docs%20%26%20Notes-000000?style=for-the-badge&logo=notion&logoColor=white)

<br/>
<br/>

<a href="https://www.inflearn.com/course/%EC%A3%BD%EC%9D%8C%EC%9D%98-spring-batch/dashboard?cid=335613" target="_blank">
  <img src="https://img.shields.io/badge/Common%20Course-Death%20Spring%20Batch%205-0F172A?style=for-the-badge" />
</a>

</div>

---

## Table of Contents

- [Overview](#overview)
- [Study Goal](#study-goal)
- [Operating Principles](#operating-principles)
- [Study Flow](#study-flow)
- [Project Theme](#project-theme)
- [Weekly Curriculum](#weekly-curriculum)
- [Batch Jobs](#batch-jobs)
- [Team Roles](#team-roles)
- [PR & Review Policy](#pr--review-policy)
- [Repository Structure](#repository-structure)

---

## Overview

본 스터디는 Spring Batch 5를 기반으로  
**실전 배치 시스템을 설계·구현·검증하는 프로젝트형 스터디**다.

운영 방식은 단순하다.

- 매주 공통 강의에서 **섹션 1개**를 함께 학습한다.
- 학습한 내용을 바로 프로젝트에 반영한다.
- 각자 담당 Job 또는 Step을 구현한다.
- PR 리뷰를 통해 설계와 실행 가능성을 검증한다.
- 발표에서 구현보다 **설계 의도와 운영 관점**을 설명한다.

즉, 이 저장소는 단순 학습 기록이 아니라  
**공모전 제출 가능한 수준의 배치 엔지니어링 아카이브**를 목표로 한다.

---

## Study Goal

이 스터디의 핵심 목표는 아래와 같다.

1. Spring Batch 5의 핵심 개념을 실전 구현 수준으로 체득한다.
2. Chunk / Tasklet / Flow / Partitioning 선택 기준을 명확히 익힌다.
3. 재실행 가능하고 운영 가능한 배치 구조를 설계한다.
4. 측정 기반으로 성능 개선 여부를 판단한다.
5. 공모전 프로젝트에 적용 가능한 데이터 파이프라인을 완성한다.

---

## Operating Principles

### 배치 구현에는 AI를 사용하지 않는다
핵심 구현부는 각자 직접 설계하고 작성한다.

### 기획과 문서화에는 AI를 적극 활용한다
다음 영역은 AI 활용 가능하다.

- 서비스 기획
- 외부 API 조사
- 문서화
- 발표 자료 정리
- 구조 초안 비교

### 협업 도구
- **Jira**: Task / Ticket 관리
- **Notion**: 문서, 회의록, 설계 정리
- **GitHub**: 코드 리뷰, PR, 이슈 기반 운영

---

## Study Flow

### 스터디 전
- 공통 강의 섹션 1개 수강
- 담당 Job / Step 구현
- 스터디 **2일 전까지 PR 생성**
- 리뷰 반영
- 발표 준비

### 스터디 당일
- **5분** 구현 방식 설명
- **10분** 질의응답
- 필요 시 시간 유동 조절

### 발표 시 중점
- 왜 이 구조를 선택했는가
- 왜 Tasklet / Chunk / Partitioning 중 그것을 택했는가
- 재실행 가능성은 어떻게 보장했는가
- 장애 시 어디를 보고 복구할 수 있는가
- 성능 측정 후 어떤 확장 전략을 고려했는가

---

## Project Theme

### 공모전 주제
**내가 사는 지역 vs 대전 비교**

서비스 목표는 사용자가 자신의 현재 거주 지역과 대전을 비교해  
정착 가능성을 데이터 기반으로 판단할 수 있도록 돕는 것이다.

핵심 비교 항목은 다음과 같다.

- 주거비
- 생활비
- 일자리
- 청년 정책
- 지역 추천 점수

실시간 API가 직접 무거운 계산을 수행하지 않고,  
배치가 미리 생성한 **snapshot 데이터**를 조회하는 구조를 지향한다.

---

## Weekly Curriculum

| Week | Section | Core Keywords | Project Output | PR Focus |
|---|---|---|---|---|
| 1 | SYSTEM INIT | 학습 원칙, 환경 점검, 공통 기준 | 개발 환경, 공통 규약, 패키지 구조 | 공통 룰과 실행 기준 수립 |
| 2 | SYSTEM BUILD | Step Type, Job Parameter, Scope, Listener | 샘플 Job, Listener, 파라미터 주입 | 구조 선택 근거 명시 |
| 3 | SYSTEM EXECUTE | Flat File, JSON Reader/Writer | 파일 기반 원천 수집 파이프라인 | 파일 입출력 및 검증 구조 |
| 4 | SYSTEM DOMINATE | RDB, NoSQL, Delegating Reader/Writer | DB 적재, 원천/정규화 테이블 반영 | 저장 전략과 입출력 구조 |
| 5 | SYSTEM TAKEOVER | ItemStream, Processor, FaultTolerant | 가공 로직, skip/retry 적용 | 예외 처리와 재실행 가능성 |
| 6 | SYSTEM CONQUER | Job Meta, Run, REST, Flow | Job 실행 진입점, 분기 흐름 | 실행 제어와 상태 관리 |
| 7 | SYSTEM WARFARE | Multi-thread, Partitioning, Remote | 병렬 처리 실험, 성능 비교 | 병렬화 근거와 측정 결과 |
| 8 | SYSTEM TERMINATE | Batch Test | 테스트 코드, 회귀 검증 | 안정화 및 검증 보고 |

---

## Batch Jobs

| Job | Description | Owner |
|---|---|---|
| Job1 | 주거비 데이터 수집·가공 | 형서 |
| Job2 | 생활비 지수 산출 | 예찬 |
| Job3 | 일자리 데이터 수집·분석 | 본문 |
| Job4 | 청년 정책 데이터 갱신 | 준희 |
| Job5 | 동네 종합 점수 산출 | 도연 |
| Job6 | 확장/실험 Job | 도연 |

---

## Team Roles

<table>
  <tr>
    <td align="center" width="20%">
      <b>형서</b><br/>
      <sub>Job1 · Housing Pipeline</sub><br/><br/>
      주거비 데이터 수집·가공<br/>
      지역별 원천 수집 및 snapshot 생성
    </td>
    <td align="center" width="20%">
      <b>예찬</b><br/>
      <sub>Job2 · Living Cost Index</sub><br/><br/>
      생활비 지수 산출<br/>
      비교 지표 및 이상 탐지
    </td>
    <td align="center" width="20%">
      <b>본문</b><br/>
      <sub>Job3 · Job Market</sub><br/><br/>
      일자리 데이터 수집·분석<br/>
      직무 분류 및 연봉 정규화
    </td>
    <td align="center" width="20%">
      <b>준희</b><br/>
      <sub>Job4 · Policy Pipeline</sub><br/><br/>
      청년 정책 수집·정규화<br/>
      조건 파싱 및 인덱싱 요청
    </td>
    <td align="center" width="20%">
      <b>도연</b><br/>
      <sub>Job5·6 · Score & Experiment</sub><br/><br/>
      지역 종합 점수 산출<br/>
      실험 Job 및 성능 검증
    </td>
  </tr>
</table>

---

## PR & Review Policy

### PR 생성 시점
- 스터디 **2일 전까지 PR 생성**

### PR 필수 포함 항목
- 구현 목적
- 강의 내용과의 연결
- Job / Step 구조
- 재실행 가능성
- 테스트 결과
- 리뷰 포인트
- 발표 준비 메모

### 리뷰 기준
- 흐름이 목적에 맞는가
- Step 분리가 논리적인가
- 멱등성과 재실행 가능성이 고려되었는가
- 운영 시 추적 가능한가
- 병목 가능성이 보이는가
- 구현보다 설계 의도가 분명한가

---

## Repository Structure

```bash
.
├── .github/
│   ├── pull_request_template.md
│   └── ISSUE_TEMPLATE/
│       ├── 01_weekly-study.yml
│       ├── 02_job-implementation.yml
│       ├── 03_performance-experiment.yml
│       └── config.yml
├── docs/
│   └── course-bookmark.html
├── batch/
│   ├── job1-housing/
│   ├── job2-living-cost/
│   ├── job3-job-market/
│   ├── job4-policy/
│   ├── job5-region-score/
│   └── job6-experimental/
└── README.md
