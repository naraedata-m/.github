# Narae DataM

> **AI 데이터 플랫폼**
> AI-Native Data Platform for the Enterprise

정형·반정형·비정형 데이터를 통합 처리하는 차세대 데이터 플랫폼입니다.
On-premise 환경에서 안전하게, AI 워크로드에 최적화된 형태로 데이터를 다룹니다.

---

## 🎯 What we build

| Area | Description |
|------|-------------|
| 🧠 **AI Data Platform** | 정형·반정형·비정형 데이터 통합 처리 |
| 🏞️ **Data Lakehouse** | Lake의 유연성 + Warehouse의 분석력 결합 |
| ⚡ **Distributed Query** | MPP SQL 엔진 기반 수억~수십억 건 고속 분석 |
| 🗄️ **Object Storage** | AI 워크로드 전용 고성능 온프레미스 스토리지 |
| 🔌 **AI/ML Integration** | Snowflake · AI/ML 연동 국내 유일 |

<br>

## 🧩 Platform Architecture

```
  Data Sources                AI Data Platform              Integrations
 ─────────────              ──────────────────             ──────────────
  계정계 DB        ┐                                   ┌      Snowflake ❄
  기간계 DB        ├──→     Trino · BIDB · AISTOR     ──→    BI Tools
  RDW              ┘                                   └      AI / ML
```

<br>

## ⚙️ Core Components

- **Query Engine (Trino)** — 분산 MPP SQL 엔진. 수억~수십억 건 쿼리를 안정적으로 처리
- **Meta Store (TarantulaBIDB)** — Iceberg 카탈로그 저장 및 조회 전용 Bridge 자체 개발
- **Object Storage (Tarantula AISTOR)** — AI 및 대규모 워크로드를 위한 온프레미스 고성능 스토리지
- **Hybrid Architecture** — On-premise 기반으로 민감 데이터 안전 보관 + 클라우드 연동 동시 지원

<br>

## 📊 Data Evolution

```
1세대 (BI)              2세대 (Big Data)           3세대 (AI) ← We are here
───────────             ────────────────           ─────────────────────
Data Warehouse    →     Data Lake            →     Data Lakehouse
정형 데이터 분석          비정형 데이터 저장          정형 + 비정형 + 반정형
```

<br>

## 🏆 Why Narae DataM

- ✅ **상용 대비 약 90% 비용 절감** — 같은 데이터, 287MB로 처리 (Snowflake 528MB 대비)
- ✅ **국내 유일** — Snowflake · AI/ML 모두 연동되는 솔루션
- ✅ **민감 데이터 안전** — On-premise 기반 데이터 주권 확보
- ✅ **검증된 안정성** — Oracle · Snowflake 등 글로벌 기업과 PoC로 검증

<br>

## 📈 Performance — PoC Results (2024.04)

수억~수십억 건 쿼리 처리 성능 비교 (단위: 초)

| Query Workload | A사 | B사 | **Narae DataM** |
|----------------|-----|-----|-----------------|
| 하루 집계 (천만 건) | 8 | 0.7 | **0.4** 🥇 |
| 한달 집계 (수억 건) | 13 | 1 | **0.8** 🥇 |
| A·B 조인 한달 | 29 | 3.3 | **2.5** 🥇 |

<br>

## 🤝 Trusted by

대한민국 주요 증권사·공공기관이 선택한 데이터 플랫폼

```
NEXTRADE 증권거래소  ·  하나증권  ·  메리츠증권  ·  KB증권
미래에셋증권  ·  대신증권  ·  교보증권  ·  IBK투자증권
대통령기록관  ·  국가기록원  ·  삼성생명  ·  코레일
```

<br>

## 🏢 About

**(주)나래데이터** — 데이터의 가치를 아는 기업

데이터 플랫폼 솔루션 공급, 데이터 전환 컨설팅, IT 인프라 구축을 전문으로 합니다.

🌐 [naraedata.com](http://naraedata.com) · 📞 070-8861-6806 · 📍 서울 영등포구 선유서로25길 28

---

<div align="center">

<sub>© NARAE DATA Co., Ltd. · Value of Data</sub>

</div>
