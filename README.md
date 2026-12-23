# 📈 Stock-Data-Pipeline

S&P 500 구성 종목의 일별 주가 데이터를 자동 수집하여 PostgreSQL에 적재하는 ETL 파이프라인입니다.

## 프로젝트 목적

주가 데이터를 지속적으로 수집하고 관리하는 과정에서 발생하는
데이터 누락, 중복 적재, 원천 데이터 정정 등의 문제에 대응하고,
안정적으로 운영할 수 있는 ETL 파이프라인을 구축하는 것을 목표로 한다.

이를 위해 종목별 증분 수집, 데이터 품질 검증, 트랜잭션 관리,
재시도 및 실행 이력 관리 기능을 구현하였다.

## Tech Stack

### Data Pipeline & Logic
- **Python**
- **yfinance**
- **Pandas**

### Database & ORM
- **PostgreSQL**
- **SQLAlchemy**
- **psycopg2**

### Testing & Operations
- **Git / GitHub**
- **pytest**
- **dotenv**
- **Windows Task Scheduler**

## 운영 결과

약 4개월간 Windows Task Scheduler를 활용하여
주가 데이터 ETL 파이프라인을 운영하였다.

| 항목 | 결과 |
|---|---:|
| 수집 종목 수 | 503개 |
| 백필 주가 처리 건수 | 1,414,578건 |
| 백필 파생 지표 처리 건수 | 1,414,578건 |
| 백필 소요 시간 | 약 25분 |
| 증분 수집 소요 시간 중앙값 | 약 9분 9초 |

※ 백필은 완료된 실행 1회, 증분 수집은 503종목·1,509행을
처리하고 수집 실패가 없었던 실행 61회의 로그를 기준으로 측정하였다.

실행 로그 분석 결과, 전체 처리 시간의 대부분이 Extract 단계에서 소요되었다. 현재 종목별 순차 요청 방식과 API 호출 간 대기시간을 적용하고 있으며, 향후 API 요청 제한을 고려한 수집 방식 최적화를 검토할 예정이다.

## Architecture
```mermaid
flowchart TD
    W[Windows Task Scheduler]

    W --> |Weekly| E1
    W --> |After Market Close| E2

    subgraph CompanyETL["Company ETL"]
        E1[Extract Tickers]
        Wiki[Wikipedia S&P 500] --> E1
        E1 --> C1[Extract Company Info]
        Y1[yfinance] --> C1
        C1 --> L1[Load Company Info]
    end

    subgraph StockETL["Stock ETL"]
        E2[Load Active Tickers]
        E2 --> R[조회 시작일 결정]
        R --> C{저장된 거래일이<br/>2개 이상인가?}

        C --> |No| B[Backfill<br/>2015-01-01부터]
        C --> |Yes| I[Incremental<br/>최근 2개 거래일 포함]

        B --> Y2[yfinance]
        I --> Y2

        Y2 --> T1[데이터 정제 및 OHLC 검증]
        T1 --> T2[파생 지표 계산]
        T2 --> L2[Load Stock Data<br/>Single Transaction]
    end

    subgraph DB["PostgreSQL"]
        D1[(company)]
        D2[(daily_stock_price)]
        D3[(daily_stock_indicator)]
        J[(etl_job_history)]
        E[(etl_error_log)]
    end

    L1 --> |Upsert / Deactivate| D1
    D1 --> |Active Tickers| E2
    D2 --> |거래일 이력| R
    D2 --> |증분 계산용 과거 데이터| T2

    L2 --> |Upsert| D2
    L2 --> |Upsert| D3

    CompanyETL -. 실행 이력 .-> J
    StockETL -. 실행 이력 .-> J
    CompanyETL -. 오류 기록 .-> E
    StockETL -. 오류 기록 .-> E

    style CompanyETL fill:#fff7e6,stroke:#d4a373,color:#333
    style StockETL fill:#e6f0ff,stroke:#6495ed,color:#333
    style DB fill:#e8f5e9,stroke:#66bb6a,color:#333
```

## DB Schema
```mermaid
erDiagram
    company ||--o{ daily_stock_price : has
    daily_stock_price ||--o| daily_stock_indicator : has
    etl_job_history ||--o{ etl_error_log : has
    company {
        VARCHAR ticker PK
        VARCHAR company_name
        VARCHAR sector
        VARCHAR industry
        VARCHAR country
        VARCHAR exchange
        BOOLEAN is_active
    }
    daily_stock_price {
        VARCHAR ticker PK,FK
        DATE trade_date PK
        NUMERIC open_price
        NUMERIC high_price
        NUMERIC low_price
        NUMERIC close_price
        NUMERIC adj_close_price
        BIGINT volume
        BOOLEAN ohlc_valid
        TIMESTAMPTZ created_at
    }
    daily_stock_indicator {
        VARCHAR ticker PK,FK
        DATE trade_date PK,FK
        NUMERIC daily_return 
        NUMERIC volume_change_rate 
        NUMERIC ma5 
        NUMERIC ma20 
        NUMERIC ma60 
        NUMERIC ma120
        TIMESTAMPTZ created_at
    }
    etl_job_history {
        BIGSERIAL job_id PK
        VARCHAR job_name
        TIMESTAMPTZ started_at
        TIMESTAMPTZ ended_at
        VARCHAR job_status
        INT total_tickers 
        INT success_tickers
        INT failed_tickers
    }
    etl_error_log {
        BIGSERIAL error_id PK
        BIGINT job_id FK
        VARCHAR ticker
        VARCHAR pipeline_step
        VARCHAR task_name
        VARCHAR error_type
        TEXT error_msg
        TIMESTAMPTZ occurred_at
    }
```

- **is_active**: 현재 S&P 500 구성 종목과 과거 구성 종목을 구분하며, 구성에서 제외된 종목의 과거 데이터는 삭제하지 않는다.
- **ohlc_valid**: yfinance가 반환하는 원천 데이터의 OHLC 이상 여부를 기록하여, 이상 데이터를 삭제하지 않고 추적할 수 있도록 한다.
- **(ticker, trade_date) 복합 PK**: 종목별 거래일을 유일하게 식별하여 동일 종목의 동일 거래일 데이터 중복 적재를 방지한다.

## Backfill / Incremental 전략

종목별 기존 적재 이력을 기준으로 최초 수집과 증분 수집을 구분한다.
매 실행마다 전체 기간을 다시 수집하는 비용을 줄이면서,
최근 데이터의 소급 정정도 반영하도록 일부 구간을 중복 조회한다.

### 수집 범위 결정

`company` 테이블에서 `is_active = TRUE`인 종목을 대상으로,
`daily_stock_price`에 저장된 거래일을 조회하여 수집 시작일을 결정한다.

| 구분 | 적용 조건 | 수집 시작일 |
|---|---|---|
| Backfill | 기존 적재 데이터가 2개 거래일 미만 | 2015-01-01 |
| Incremental | 기존 적재 데이터가 2개 거래일 이상 | DB에 저장된 두 번째로 최신인 거래일 |

백필 시작일은 `BACKFILL_START_DATE`, 재조회 거래일 수는
`REFRESH_LOOKBACK_DAYS`를 통해 설정할 수 있다.

수집 시작일은 종목별로 계산하므로, 신규 편입 종목의 백필과
기존 종목의 증분 수집을 동일한 실행에서 처리할 수 있다.

### 최근 구간 재수집 및 Upsert

yfinance의 과거 데이터가 이후 정정되는 사례를 확인하여,
증분 수집 시 기존에 저장된 최근 2개 거래일을 포함해 다시 조회한다.
재조회 범위는 `REFRESH_LOOKBACK_DAYS` 설정으로 조정할 수 있다.

수집 결과는 `(ticker, trade_date)`를 기준으로 Upsert한다.

- 기존에 없는 거래일은 새 행으로 추가한다.
- 이미 저장된 거래일은 재조회한 주가, 거래량, 검증 결과로 갱신한다.
- 파생 지표도 다시 계산하여 동일한 키를 기준으로 갱신한다.

이를 통해 동일 구간을 재실행해도 중복 행이 생성되지 않으며,
재조회 구간 내에서 발생한 원천 데이터의 정정을 반영한다.

### 증분 수집 시 파생 지표 계산

신규 수집 데이터만으로는 120일 이동평균 등을 계산할 수 없으므로,
증분 수집 대상 종목의 과거 주가를 DB에서 함께 조회한다.

현재 설정에서는 과거 119개 거래일과 재수집 구간 2개 거래일을 고려하여
최근 121개 거래일의 데이터를 조회한다.
이를 새로 수집한 데이터와 결합하고, 같은 거래일이 겹치면
새로 수집한 값을 우선 사용한다.

결합한 데이터로 수익률, 거래량 변화율, 이동평균을 계산한 뒤,
이번에 신규 수집하거나 재수집한 거래일의 결과만 적재한다.
계산에 필요한 관측치가 부족한 지표는 NULL로 저장한다.

### 복구 범위의 한계

재조회 범위보다 오래된 데이터의 정정이나 과거 누락은 현재 증분 수집만으로 복구하지 못하므로 별도 재수집이 필요하다

## Data Quality

### 검증 항목

| 검증 항목 | 검증 조건 | 처리 방식 |
|---|---|---|
| 결측치 검증 | 필수 컬럼에 결측치 존재 | 해당 행 제외 및 경고 로그 기록 |
| 종목별 유효 데이터 검증 | 결측치 제거 후 해당 종목의 모든 행이 제거됨 | 해당 종목 실패 처리 및 `NoValidPriceRows` 오류 기록 |
| OHLC 정합성 검증 | 시가 또는 종가가 저가~고가 범위를 벗어남 | 다른 DB 제약조건을 만족하면 `ohlc_valid = False`로 적재 |
| 가격 및 거래량 검증 | 가격 또는 거래량이 음수 | DB CHECK 제약조건으로 적재 거부 |
| 고가·저가 관계 검증 | `high_price < low_price` | DB CHECK 제약조건으로 적재 거부 |
| 중복 데이터 방지 | 동일한 `(ticker, trade_date)` 존재 | 복합 PK와 Upsert를 통해 기존 데이터 갱신 |

### 설계 원칙

- **행 단위와 종목 단위 검증**  
  일부 행에 결측치가 존재하는 경우 해당 행만 제외하고 나머지 데이터를 처리한다.
  결측치 제거 후 특정 종목의 유효 데이터가 하나도 남지 않는 경우에는
  해당 종목을 변환 실패로 처리하여 실제 적재 결과와 성공·실패 집계가
  일치하도록 한다.

- **이상 데이터의 조건부 보존**  
  원천 데이터의 소급 정정 가능성을 고려하여 시가·종가의 범위 위반은
  임의로 삭제하지 않고 `ohlc_valid` 컬럼에 검증 결과를 기록한다.

- **Python + DB 이중 검증**  
  Python 변환 단계에서 결측치와 OHLC 정합성을 검증하고,
  DB 제약조건을 통해 가격·거래량의 범위와 데이터 무결성을 검증한다.

- **추적 가능성**  
  검증 결과와 경고 로그를 활용하여 이상 데이터를 식별하고,
  종목별 처리 실패 원인을 오류 로그에 기록한다.

## Error Handling

### 기록 구조

ETL 실행 이력과 개별 오류 정보를 별도의 테이블로 관리하며,
`job_id`를 통해 두 테이블을 연결한다.

| 테이블 | 기록 내용 |
|---|---|
| `etl_job_history` | 실행 시작·종료 시각, 실행 상태, 전체·성공·실패 종목 수 |
| `etl_error_log` | 오류 발생 종목, 처리 단계, 작업명, 오류 유형 및 상세 메시지 |

### 오류 처리 전략

종목 단위로 처리할 수 있는 오류는 다른 종목의 처리에 영향을 주지 않도록
분리하고, 파이프라인 전체의 정상적인 실행이 어려운 경우 작업을 중단한다.

| 오류 유형 | 발생 단계 | 처리 방식 |
|---|---|---|
| API 호출 최종 실패 | Extract | 해당 종목 실패 처리 후 다음 종목 수집 |
| 유효 데이터 전체 제거 | Transform | 해당 종목 실패 처리 및 `NoValidPriceRows` 기록 |
| 처리되지 않은 예외 | Extract / Transform / Load | 전체 작업 실패 처리 및 예외 기록 |

종목별 오류는 `errors` 리스트에 수집한 후 적재 단계에서
`etl_error_log`에 일괄 저장한다.

### 실행 상태 관리

| 상태 | 판단 기준 |
|---|---|
| `running` | ETL 실행 시작 후 작업 진행 중 |
| `success` | 모든 대상 종목의 처리 성공 |
| `partial_success` | 일부 종목의 수집 또는 변환에 실패했으나 나머지 종목의 적재 완료 |
| `failed` | 수집 대상이 없거나, 적재 가능한 데이터가 없거나, 처리되지 않은 예외로 작업 중단 |

### 트랜잭션 및 롤백

주가 데이터와 파생 지표 간의 정합성을 유지하기 위해
`daily_stock_price`와 `daily_stock_indicator`의 적재 작업을
하나의 트랜잭션으로 처리한다.

- 두 테이블의 적재가 모두 성공하면 Commit한다.
- 적재 도중 DB 제약조건 위반 등의 예외가 발생하면 해당 트랜잭션
  전체를 Rollback한다.

이를 통해 주가 데이터만 갱신되고 파생 지표는 갱신되지 않는
부분 적재 문제를 방지한다.

다만 하나의 종목에서 발생한 제약조건 위반으로도 해당 실행의
전체 주가 및 파생 지표 적재가 롤백될 수 있다는 한계가 있다.

## Retry

### 재시도 대상
종목 단위(ticker)로 `yfinance API` 호출을 재시도 한다. 네트워크 타임아웃, rate limit(HTTP 429), 빈 데이터 반환 등의 일시적으로 발생할 수 있는 오류를 재시도 대상으로 한다.

### 재시도 정책
- **MAX_RETRIES = 3**: 동일 종목에 대해 최대 3회까지 시도한다.
- **RETRY_DELAY = 1**: 재시도 사이에 1초의 대기시간을 둔다.
- **최종 실패 처리**: 3회 모두 실패한 종목은 `errors`로 집계하고 해당 종목의 처리를 종료한다. 다른 종목의 처리는 계속하여 도중에 전체 ETL이 중단되지 않도록 한다.

## 실행 방법

Windows PowerShell 환경을 기준으로 작성하였다.

### 1. 사전 준비

- Python
- PostgreSQL
- Git

PostgreSQL 서버가 실행 중이어야 하며, `psql` 명령어를
사용할 수 있어야 한다.

### 2. 프로젝트 설치

```powershell
git clone https://github.com/wnjseo/stock-data-pipeline.git
Set-Location stock-data-pipeline

python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 3. 환경변수 설정

프로젝트 루트 디렉터리에 `.env` 파일을 생성하고
PostgreSQL 접속 정보를 입력한다.

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=stock_etl
DB_USER=your_user
DB_PW=your_password
```

### 4. 데이터베이스 초기화

데이터베이스 생성 권한이 있는 계정으로 `stock_etl`을 생성한다.
이미 존재하는 경우 생성 과정을 생략한다.

```powershell
psql -U your_user -d postgres -c "CREATE DATABASE stock_etl"
```

최초 실행 전에 테이블을 생성한다.

```powershell
psql -U your_user -d stock_etl -f sql/01_create_tables.sql
```

### 5. ETL 실행

최초 실행 시 회사 정보 ETL을 먼저 실행하여
주가 수집 대상이 되는 활성 종목 목록을 생성한다.

```powershell
# 회사 정보 ETL
python src/main_company.py

# 주가 정보 ETL
python src/main_stock.py
```

주가 정보 ETL은 종목별 기존 적재 이력에 따라
Backfill 또는 Incremental Load를 자동으로 수행한다.

### 6. 스케줄링

Windows 작업 스케줄러를 활용하여 ETL을 주기적으로 실행할 수 있다.

| 실행 파일 | 권장 실행 주기 |
|---|---|
| `src/main_company.py` | 주 1회 |
| `src/main_stock.py` | 미국 증시 거래일 장 마감 후 |

## 테스트

pytest를 활용하여 주가 데이터 변환 로직을 검증한다.

- 정상 OHLCV 데이터 처리
- 빈 데이터 처리
- 필수 컬럼 결측치 제거
- 시가·종가 범위 위반 감지 및 원본 값 보존
- 데이터 타입 변환

```powershell
python -m pytest -o pythonpath=src -v
```

## 발견한 실제 문제와 해결 방법

### yfinance MultiIndex 컬럼 반환
**문제**
`yfinance`가 단일 종목을 조회하더라도 MultiIndex 형태의 컬럼을 반환하여 기존 Transform 로직에서 컬럼을 정상적으로 참조하지 못하는 문제가 발생했다.

**해결 방법**
Extract 단계에서 MultiIndex 여부를 확인하고, MultiIndex인 경우 컬럼을 단일 레벨로 변환한 후 기존 Transform 로직을 수행하도록 처리했다.

### yfinance OHLC 정합성 오류
**문제**
백필 과정에서 `yfinance`가 반환한 데이터 중 1건에서 `open >= low`의 OHLC 정합성 조건을 만족하지 않는 데이터를 발견했다. 

**해결 방법**
OHLC 관계를 검증하고 조건을 만족하지 않는 데이터는 삭제하지 않고 `ohlc_valid = False`로 표시하여 추적할 수 있도록 했다.

### yfinance 과거 데이터 소급 정정 
**문제**
증분 수집 과정에서 기존에 `ohlc_valid = False`로 기록된 데이터를 다시 조회하였을 때, 일정 시간이 지난 후 해당 데이터가 `ohlc_valid = True`로 변경되는 것을 확인했다. 이를 통해 `yfinance`가 장마감 직후 반환한 과거 OHLC 데이터를 소급하여 정정할 수 있음을 발견했다.

**해결 방법**
증분 수집 시 최근 2개 거래일의 과거 데이터를 함께 재조회하고, 기존 데이터와 동일한 PK `(ticker, trade_date)`를 기준으로 `upsert`하여 이후 정정된 과거 데이터를 갱신할 수 있도록 했다. (관찰 결과 정정은 대부분 1일 내 발생하여 2일의 여유를 두었다)

### Volume = 0으로 인한 무한대(inf) 값
**문제**
수집 과정에서 거래량이 0인 종목이 존재하여 `volume_change_rate` 계산 과정에서 0으로 나누는 상황이 발생했고, 그 결과 `inf`가 생성되어 적재 과정에서 오류가 발생했다.

**해결 방법**
Transform 단계에서 `volume_change_rate` 계산 후 발생한 `inf` 값을 `NaN`으로 변환하여 적재 과정에서 오류가 발생하지 않도록 처리했다.

### S&P 500 구성 종목 변경 (합병)
**문제**
합병으로 종목이 변경된 경우, 합병 이전 종목의 ticker로 더 이상 OHLCV 데이터가 반환되지 않는 현상을 발견했다. 반면 신규 종목의 ticker로 조회하면 합병 이전 기업의 과거 데이터까지 함께 포함되어 있어, 종목과 실제 데이터 간 정합성이 어긋나는 문제가 발생했다.

**해결 방법**
합병일을 확인하여 신규 종목의 합병일 이전 데이터를 삭제하고, 합병일 이후 데이터만 유지하도록 일회성으로 수동 처리했다. 합병은 발생 빈도가 낮아 자동화 우선순위에서는 낮췄으나, 합병 이전 종목의 데이터 반환 중단을 감지 신호로 활용해 향후 자동 탐지 로직을 추가할 수 있다.

## 한계 및 향후 개선

### 한계
* **S&P 500 구성 종목 변경의 자동화 한계**<br>
  합병, 인수, 티커 변경, 상장폐지 등 S&P 500 구성 종목의 변경을 자동으로 처리하지 못하고 수동 처리에 의존한다.
* **로컬 실행 환경의 운영 한계**<br>
  현재 개인 PC의 Windows Task Scheduler를 통해 ETL을 실행하고 있어, PC 종료·절전이나 네트워크 단절이 발생하면 작업이 누락될 수 있다. 또한 원격 환경에서 ETL 상태를 모니터링하고 장애에 대응하기 어렵다.
* **기업 식별 모델의 한계**<br>
  `company` 테이블이 ticker를 기업의 고유 식별자로 사용하고 있어, 합병·티커 변경·상장·상장폐지처럼 기업과 ticker의 관계가 변경되는 상황을 세밀하게 관리하기 어렵다.
* **외부 데이터 품질 검증의 한계**<br>
  `yfinance`가 반환하는 데이터에는 논리적 OHLC 검증(`high >= low` 등)으로는 감지할 수 없는 오류가 존재할 수 있다. 따라서 원천 데이터의 정확성을 완전히 보장할 수 없다.
* **수정주가 소급 변경 반영의 한계**<br>
  배당·주식분할이 발생하면 원천 데이터의 과거 수정주가가 소급 변경되지만, 현재 증분 수집은 기존 적재 데이터 중 최근 2개 거래일만 재조회한다. 이로 인해 DB에 서로 다른 조정 기준의 가격이 혼재하여 재조회 시작일의 일간 수익률과 이동평균이 왜곡될 수 있다. 특히 주식분할의 경우 분할 비율에 따라 큰 오차가 발생할 수 있다.

### 향후 개선
* `corporate_action` 데이터를 활용해 합병, 인수, 티커 변경, 상장폐지 등 S&P 500 구성 종목의 변경을 자동으로 처리한다.
* Docker를 도입하여 환경 의존성 문제를 해결하고, AWS 등의 클라우드 환경으로 이전하여 상시 실행 환경을 구성한다. 이후 Airflow를 도입하여 스케줄링, 재시도, 모니터링을 관리한다.
* `company`(기업)와 `security`(증권/ticker)를 분리하여, 기업과 ticker 간 이력이 변경되는 상황을 관리할 수 있도록 데이터 모델을 개선한다.
* 추가적인 데이터 품질 검증 규칙을 도입하거나, 필요에 따라 yfinance 외 대체 데이터 소스를 검토한다.
* 배당·주식분할 이벤트를 감지하여 해당 종목의 과거 주가 데이터를 재수집하고, 수정주가 기반 파생 지표를 재계산하도록 개선한다.