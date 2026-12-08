# 26.12.08 TIL

# 쿼리 최적화 (p.28~50) + 내 실습 코드

> 출처: Ds.Lv2.쿼리최적화 p.28~50 (Data Science – Lv2) · 💻 내 실습 코드: `Lv2.SQL최적화.sql`
> p.1~27은 26.12.07 TIL에 정리됨. 실습 코드 중 p.1~27 부분은 맨 아래 「💻 내 실습 코드 — 앞부분」에 모아 둠
> ※ 결과 표의 숫자는 교재 예제 데이터로 PostgreSQL에서 직접 실행해 확인한 값

---

## 3. 중첩 서브쿼리와 CTE (이어서)

### p.28 CTE와 중첩 서브쿼리 — 구조 선택 기준

| 비교 기준 | 중첩 서브쿼리 | CTE |
|---|---|---|
| 표현 방식 | 필요한 위치에 쿼리를 포함 | WITH에서 이름을 붙여 정의 |
| 가독성 | 짧은 쿼리에 간결 | 여러 계산 단계를 구분하기 좋음 |
| 재사용 | 같은 내용을 반복 작성하기 쉬움 | 한 SQL문에서 이름으로 여러 번 참조 가능 |
| 사용 범위 | 해당 쿼리의 문맥 | 해당 SQL문 |
| 실행 성능 | 실행계획에 따라 결정 | 실행계획에 따라 결정 |

- **선택 예시**
  - 평균값 하나를 WHERE에서 비교 → 짧은 서브쿼리
  - 주문 집계 → 고객 집계 → 순위 산출 → CTE
  - 같은 중간 결과를 한 SQL문에서 여러 번 참조 → CTE 고려
  - 여러 SQL문에서 공통 정의 사용 → VIEW 등 별도 구조 고려

### p.29 CTE의 최적화 특성 — 항상 결과를 저장?
- PostgreSQL에서 일반적인 비재귀, 부작용 없는 SELECT CTE는 **바깥 쿼리와 통합되어 최적화**될 수 있음

| 형태 | 의미 |
|---|---|
| 일반 CTE | 참조 횟수와 쿼리 특성에 따라 처리 |
| `AS MATERIALIZED` | CTE 결과를 별도로 계산해 사용하도록 지정 |
| `AS NOT MATERIALIZED` | 통합 가능한 CTE를 바깥 쿼리와 통합하도록 지정 |

- 일반적으로 한 번 참조하는 CTE는 통합될 수 있음
- 여러 번 참조하는 CTE는 기본적으로 결과를 별도로 계산하여 공유하는 방식이 사용
- NOT MATERIALIZED는 불필요한 행의 처리를 줄일 수 있지만, 계산이 반복될 수도 있음 - 주의
- 재귀 CTE나 부작용이 있는 CTE 등에는 같은 규칙을 적용할 수 없음
- **CTE는 가독성을 높이는 도구**
- 속도 개선 여부는 CTE라는 문법 자체가 아니라 **실제 실행계획으로 판단**

---

## 4. 윈도우 함수를 활용한 비즈니스 분석 (p.30~41)

### p.30 윈도우 함수(Window Function)
- 행과 행 간의 관계를 쉽게 정의하기 위해 만든 함수
- 기존의 행(Row)을 그대로 유지하면서 집계나 순위 등의 계산 결과를 함께 출력할 수 있는 기능 제공

```sql
함수명(컬럼) OVER (
[PARTITION BY 그룹화할_컬럼]  -- 그룹을 나누는 기준 (생략 시 전체가 하나의 그룹)
[ORDER BY 정렬할_컬럼]         -- 그룹 내에서 정렬하는 기준
)
```

```sql
SELECT
name,
department,
salary,
-- 부서별로 급여가 높은 순서대로 순위 매기기
RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank,
-- 부서별 평균 급여 계산해서 각 행에 붙이기
AVG(salary) OVER (PARTITION BY department) AS dept_avg_salary
FROM employees;
```
- 부서(department)별 직원 급여(salary) 데이터를 조회하며, 각 직원의 급여 옆에 부서 내 급여 순위와 부서 평균 급여를 함께 조회하는 쿼리
- 윈도우 함수의 핵심은 **OVER() 절** → OVER() 안에 데이터를 어떻게 나누고 정렬할지 기준을 정의

### p.31 주요 윈도우 함수 종류
- **순위 함수**: `ROW_NUMBER()` (고유 번호), `RANK()` (동점 시 공동 순위 후 건너뜀), `DENSE_RANK()` (동점 시 공동 순위 후 다음 순위 이어감)
- **집계 함수**: `SUM()`, `AVG()`, `COUNT()`, `MAX()`, `MIN()` 등을 OVER()와 함께 사용하여 누적 합계나 이동 평균 계산
- **행 순서(탐색) 함수**: `LAG()` (이전 행의 값), `LEAD()` (다음 행의 값), `FIRST_VALUE()` (첫 번째 값), `LAST_VALUE()` (마지막 값)
- **비율 함수**: `PERCENT_RANK()` (백분위 순위), `NTILE(N)` (전체를 N개 등급으로 분할)

**일반 집계 함수(GROUP BY)와의 차이**

| 구분 | 윈도우 함수 (OVER) | 일반 집계 함수 (GROUP BY) |
|---|---|---|
| 결과 행 수 | 원본 테이블의 행 수 그대로 유지 | 그룹화된 기준에 따라 행 수가 줄어듦 |
| 개별 데이터 조회 | 그룹 집계값과 개별 행의 상세 컬럼 동시 조회 가능 | GROUP BY에 명시되지 않은 일반 컬럼 조회 불가 |
| 주요 활용처 | 그룹 내 순위, 누적 합계, 전월 대비 증감률 계산 | 단순 요약 통계 (부서별 총합, 일별 매출액 등) |

### p.32 집계 함수와 윈도우 함수 — 행을 줄이는가, 유지하는가?

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 고객별 매출 합계 — 일반 집계
SELECT
    customer_id,
    SUM(order_sales) AS customer_sales
FROM completed_order_sales
GROUP BY customer_id
ORDER BY customer_id;

-- 개별 주문과 고객별 매출 합계를 함께 표시 — 윈도우 함수
SELECT
    order_id,
    customer_id,
    order_sales,
    SUM(order_sales) OVER (
        PARTITION BY customer_id
    ) AS customer_sales
FROM completed_order_sales
ORDER BY customer_id, order_id;
```

| GROUP BY 결과 customer_id | customer_sales |
|---|---|
| 1 | 300 |
| 2 | 300 |
| 3 | 100 |

| order_id | customer_id | order_sales | customer_sales (OVER) |
|---|---|---|---|
| 1 | 1 | 100 | 300 |
| 3 | 1 | 100 | 300 |
| 5 | 1 | 100 | 300 |
| 2 | 2 | 200 | 300 |
| 6 | 2 | 100 | 300 |
| 4 | 3 | 100 | 100 |

- GROUP BY: 그룹별로 행 요약 (6행 → 3행)
- OVER: 입력 행을 유지하면서 관련 행들을 이용한 계산값 붙임 (6행 유지)

### p.33 OVER의 구조 — 계산 대상, 순서, 범위

```sql
SUM(order_sales) OVER (
PARTITION BY customer_id
ORDER BY order_date, order_id
ROWS BETWEEN UNBOUNDED
PRECEDING AND CURRENT ROW
)
```

| 구문 | 역할 | 예 |
|---|---|---|
| PARTITION BY | 계산할 그룹 구분 | 고객별로 구분 |
| ORDER BY | 그룹 내부 계산 순서 | 주문일/주문 ID 순 |
| ROWS ... | 현재 행에서 계산에 포함할 범위 | 첫 행부터 현재 행까지 |

- 고객별로 주문을 모으고, 날짜순으로 나열, 첫 주문부터 현재 주문까지 금액을 더함 (민수 100 → 200 → 300)
- **OVER 내부의 ORDER BY는 계산 순서, 쿼리 마지막 ORDER BY는 출력 순서**

### p.34 ROW_NUMBER · RANK · DENSE_RANK — 동점 처리 비교

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- ROW_NUMBER · RANK · DENSE_RANK — 동점 처리 비교
WITH customer_sales AS (
    SELECT
        customer_id,
        SUM(order_sales) AS total_sales
    FROM completed_order_sales
    GROUP BY customer_id
)
SELECT
    customer_id,
    total_sales,
    ROW_NUMBER() OVER (
        ORDER BY total_sales DESC, customer_id
    ) AS row_no,
    RANK() OVER (
        ORDER BY total_sales DESC
    ) AS sales_rank,
    DENSE_RANK() OVER (
        ORDER BY total_sales DESC
    ) AS dense_sales_rank
FROM customer_sales
ORDER BY total_sales DESC, customer_id;
```

| customer_id | total_sales | row_no | sales_rank | dense_sales_rank |
|---|---|---|---|---|
| 1 | 300 | 1 | 1 | 1 |
| 2 | 300 | 2 | 1 | 1 |
| 3 | 100 | 3 | 3 | 2 |

| 함수 | 동점 처리 |
|---|---|
| ROW_NUMBER | 모든 행에 서로 다른 번호 |
| RANK | 동점은 같은 순위, 다음 순위는 건너뜀 |
| DENSE_RANK | 동점은 같은 순위, 다음 순위는 연속 |

- **비즈니스 판단**
  - 고객 2명을 반드시 선정 → ROW_NUMBER와 명확한 동점 처리 기준 마련
  - 동일 구매금액 고객을 같은 순위로 취급 → RANK 또는 DENSE_RANK
  - ※ RANK의 ORDER BY에 고유한 고객 ID까지 넣으면 구매금액이 같아도 동점으로 처리되지 않음

### p.35 윈도우 계산 결과로 필터링하기
- **비즈니스 요구**: 고객별로 가장 최근 완료 주문 한 건을 조회

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 윈도우 계산 결과로 필터링하기
-- 비즈니스 요구 : 고객별로 가장 최근 완료 주문 한 건을 조회
WITH ranked_orders AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        order_sales,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC, order_id DESC
        ) AS rn
    FROM completed_order_sales
)
SELECT
    customer_id,
    order_id,
    order_date,
    order_sales
FROM ranked_orders
WHERE rn = 1
ORDER BY customer_id;
```

| customer_id | order_id | order_date | order_sales |
|---|---|---|---|
| 1 | 5 | 2026-03-05 | 100 |
| 2 | 6 | 2026-03-20 | 100 |
| 3 | 4 | 2026-02-20 | 100 |

- 고객별로 최근 주문부터 번호 부여 → 바깥 쿼리에서 번호가 1인 행만 선택
- 같은 SELECT 수준의 WHERE에서는 윈도우 계산 결과를 직접 필터링할 수 없으므로 **CTE나 서브쿼리 사용**

### p.36 SUM OVER — 매출 기여도 계산
- **비즈니스 요구**: 고객별 구매금액이 전체 매출에서 차지하는 비중 구하기

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- SUM OVER — 매출 기여도 계산
-- 비즈니스 요구 : 고객별 구매금액이 전체 매출에서 차지하는 비중 구하기
WITH customer_sales AS (
    SELECT
        customer_id,
        SUM(order_sales) AS total_sales
    FROM completed_order_sales
    GROUP BY customer_id
)
SELECT
    customer_id,
    total_sales,
    SUM(total_sales) OVER () AS overall_sales,
    ROUND(
        100.0 * total_sales
        / NULLIF(SUM(total_sales) OVER (), 0),
        2
    ) AS sales_share_pct
FROM customer_sales
ORDER BY customer_id;
```

| customer_id | total_sales | overall_sales | sales_share_pct |
|---|---|---|---|
| 1 | 300 | 700 | 42.86 |
| 2 | 300 | 700 | 42.86 |
| 3 | 100 | 700 | 14.29 |

- **해석**
  - 고객 1과 고객 2가 전체 매출의 약 85.71%를 차지
  - 특정 고객에게 매출이 집중되어 있는지 확인 (표시값은 반올림되므로 비중 합계가 정확히 100이 아닐 수 있음)
- `NULLIF(..., 0)`: 분모가 0일 때 나눗셈 오류 방지
- 매출 비중은 이익률이나 고객의 미래 가치를 의미하는 것은 아님

### p.37 누적합 — 월별 매출과 누적 매출

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 누적합 — 월별 매출과 누적 매출
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date)::date AS sales_month,
        SUM(order_sales) AS monthly_sales
    FROM completed_order_sales
    GROUP BY DATE_TRUNC('month', order_date)::date
)
SELECT
    sales_month,
    monthly_sales,
    SUM(monthly_sales) OVER (
        ORDER BY sales_month
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS cumulative_sales
FROM monthly_sales
ORDER BY sales_month;
```

| sales_month | monthly_sales | cumulative_sales |
|---|---|---|
| 2026-01-01 | 300 | 300 |
| 2026-02-01 | 200 | 500 |
| 2026-03-01 | 200 | 700 |

- **해석**: 2월까지의 누적 매출은 500, 3월까지의 누적 매출은 700. 누적 매출은 조회에 포함된 첫 달부터 계산
- `DATE_TRUNC('month', ...)`는 날짜를 월 단위로 묶는 데 사용
- 매출액이 음수가 없는 이 예제에서는 누적 매출 감소 없음 → **누적값 증가만으로 성장세를 판단하면 안 됨**

### p.38 LAG — 이전 행의 값 가져오기
- 현재 행을 기준으로 이전 행(앞선 행)의 값을 가져오는 윈도우 함수

```sql
LAG(가져올_컬럼, 몇_칸_앞, 기본값) OVER (PARTITION BY 그룹_기준 ORDER BY 정렬_기준)
```
- 가져올_컬럼: 이전 행에서 참조할 데이터 컬럼명 (필수)
- 몇_칸_앞 (offset): 몇 번째 이전 행을 가져올지 지정 (생략 시 기본값 1)
- 기본값 (default): 이전 행이 없을 때(첫 번째 행 등) 반환할 값 (생략 시 NULL)
- PARTITION BY: 그룹별로 나누어 각각 계산할 때 사용 (선택)
- ORDER BY: '이전'의 순서를 결정하는 정렬 기준 (필수)
- **활용 팁**
  - 그룹별 이전 값 (PARTITION BY): ex, 고객별(user_id) 이전 구매일을 구할 때는 `LAG(order_date) OVER (PARTITION BY user_id ORDER BY order_date)`처럼 작성하면 다른 고객의 데이터와 섞이지 않음
  - 데이터 분석 및 시계열 피처 생성: 머신러닝 시계열 데이터 전처리 시, 직전 시점의 값(lag_1, lag_7 등)을 파생 변수(Feature)로 만들 때 SQL 단계에서 가장 많이 사용

### p.39 LAG — 전월 대비 매출 증감률

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- LAG : 현재 행을 기준으로 이전 행(앞선 행)의 값을 가져오는 윈도우 함수
-- 전월 대비 매출 증감률
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date)::date AS sales_month,
        SUM(order_sales) AS monthly_sales
    FROM completed_order_sales
    GROUP BY DATE_TRUNC('month', order_date)::date
),
compared AS (
    SELECT
        sales_month,
        monthly_sales,
        LAG(monthly_sales) OVER (
            ORDER BY sales_month
        ) AS previous_sales
    FROM monthly_sales
)
SELECT
    sales_month,
    monthly_sales,
    previous_sales,
    monthly_sales - previous_sales AS sales_change,
    ROUND(
        100.0 * (monthly_sales - previous_sales)
        / NULLIF(previous_sales, 0),
        2
    ) AS growth_rate_pct
FROM compared
ORDER BY sales_month;
```

| sales_month | monthly_sales | previous_sales | sales_change | growth_rate_pct |
|---|---|---|---|---|
| 2026-01-01 | 300 | NULL | NULL | NULL |
| 2026-02-01 | 200 | 300 | -100 | -33.33 |
| 2026-03-01 | 200 | 200 | 0 | 0.00 |

- 2월 매출은 1월보다 약 33.33% 감소, 3월 매출은 2월과 동일
- 첫 달은 비교할 이전 값이 없으므로 NULL
- ⚠ **주의!!!** LAG는 '이전 달'이 아니라 **정렬된 결과의 이전 행**을 가져옴
  - 실습 데이터에서는 1, 2, 3월이 모두 있어 전월 비교 가능
  - 매출이 없는 달이 누락되어 있다면, 달력 테이블이나 generate_series로 월 목록을 만든 뒤 0을 채워야 정확한 전월 비교 가능

### p.40 이동평균 — 최근 기간의 흐름 살펴보기

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 이동평균 — 최근 기간의 흐름 살펴보기
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date)::date AS sales_month,
        SUM(order_sales) AS monthly_sales
    FROM completed_order_sales
    GROUP BY DATE_TRUNC('month', order_date)::date
)
SELECT
    sales_month,
    monthly_sales,
    ROUND(
        AVG(monthly_sales) OVER (
            ORDER BY sales_month
            ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
        ),
        2
    ) AS moving_avg_2months
FROM monthly_sales
ORDER BY sales_month;
```

| sales_month | monthly_sales | moving_avg_2months |
|---|---|---|
| 2026-01-01 | 300 | 300.00 |
| 2026-02-01 | 200 | 250.00 |
| 2026-03-01 | 200 | 200.00 |

- 현재 행과 이전 행의 평균 (`ROWS BETWEEN 1 PRECEDING AND CURRENT ROW`)
- 첫 행은 이전 행이 없으므로 현재 값만 평균에 포함
- 월이 연속되어 있으므로 본 예제에서는 최근 2개월 평균으로 해석 가능

### p.41 윈도우 함수 정리

| 기능 | 함수 |
|---|---|
| 행 번호 | ROW_NUMBER |
| 동점 순위 | RANK, DENSE_RANK |
| 그룹 합계/평균 | SUM, AVG + OVER |
| 누적합/이동평균 | SUM, AVG + 프레임 |
| 이전 행 비교 | LAG |
| 다음 행 비교 | LEAD |

---

## 5. 실행계획 기반 비교 (p.42~47)

### p.42 실행계획 실습 — 10만 행 테이블
- 실습을 위한 10만 행의 테이블 생성: 고객 ID 1~1000, 고객별로 100행씩 존재
- `ANALYZE`: 옵티마이저가 사용할 통계정보 갱신
- **Q. 고객 42의 100행만 조회 vs 전체 10만 행 처리?**

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 실습을 위한 10만 행의 테이블 생성
CREATE TABLE orders_perf (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date DATE NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
);

-- 데이터 입력 
INSERT INTO orders_perf
    (order_id, customer_id, order_date, amount)
SELECT
    g,
    (g % 1000) + 1,
    DATE '2026-01-01' + (g % 365),
    ((g % 100) + 1) * 10
FROM generate_series(1, 100000) AS s(g);

ANALYZE orders_perf; -- <--  테이블의 통계 정보 갱신
```

### p.43~45 인덱스 전후 — 접근 방식 확인하기

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
-- 인덱스 생성 전
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, customer_id, amount
FROM orders_perf
WHERE customer_id = 42;

-- 인덱스 생성
CREATE INDEX idx_orders_perf_customer
ON orders_perf(customer_id);

ANALYZE orders_perf;

-- 인덱스 생성 
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, customer_id, amount
FROM orders_perf
WHERE customer_id = 42;
```

**체크 사항 (p.43)**

| 항목 | 확인할 것 |
|---|---|
| 접근 방식 | Seq Scan에서 Index Scan 또는 Bitmap 계열로 변경? |
| 조건 처리 | Index Cond가 나타나는가? |
| 실제 결과 | 두 쿼리 모두 100행? |
| 버퍼 사용 | 접근한 버퍼 수가 어떻게 달라졌는가? |
| 실행시간 | 반복 측정에서 어떤 경향을 보이는가? |

- **인덱스**
  - 조건에 맞는 일부 행을 찾을 때 도움
  - 많은 행을 조회하는 경우 순차 읽기가 더 유리할 수도
  - 저장 공간과 데이터 변경 시 유지 비용 발생

![p.44 그림 1](images/Ds.Lv2.쿼리최적화_p44_1v.png)

![p.44 그림 3](images/Ds.Lv2.쿼리최적화_p44_3v.png)

**실습 결과 정리 (p.45)**

| 비교 항목 | 인덱스 생성 전 | 인덱스 생성 후 | 변화 |
|---|---|---|---|
| 스캔 방식 | Seq Scan (순차 스캔) | Bitmap Index Scan + Bitmap Heap Scan | 전체 테이블 읽기 → 인덱스로 위치만 찾아 읽기 |
| 예상 비용(cost) | 0.00..1887.00 | 5.07..271.71 | 옵티마이저가 계산한 작업 비용 대폭 감소 |
| 버려진 행 수 | Rows Removed by Filter: 99900 | 없음 (인덱스로 바로 100건 추출) | 불필요하게 읽고 버리는 99,900건 제거 |
| 읽은 블록 수 (Buffers) | shared hit=637 (637블록) | hit=100 + read=2 (총 102블록) | 디스크/메모리에서 읽는 데이터 양 약 1/6로 감소 |
| 실행 시간 | 4.640 ms | 1.268 ms | 약 73% 단축 (3.6배 향상) |

- `Rows Removed by Filter`: 디스크나 메모리에서 데이터를 일단 읽어온 뒤, WHERE 조건에 맞지 않아 탈락시킨 행의 개수
- 직접 실행해 봐도 cost(1887.00 → 271.71)와 블록 수(637 → 102)는 교재와 같고, 실행 시간만 컴퓨터마다 다름

### p.46 중첩 서브쿼리와 CTE — 실행계획 비교
- 인덱스를 생성한 상태에서 A(FROM절 서브쿼리)와 B(일반 CTE) 비교

💻 내 실습 코드 (Lv2.SQL최적화.sql)
```sql
---인덱스를 생성한 상태에서 아래 두 쿼리 비교
-- A. FROM절 서브쿼리
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM (
    SELECT order_id, customer_id, amount
    FROM orders_perf
) AS s
WHERE customer_id = 42;

-- B. 일반 CTE
EXPLAIN (ANALYZE, BUFFERS)
WITH s AS (
    SELECT order_id, customer_id, amount
    FROM orders_perf
)
SELECT *
FROM s
WHERE customer_id = 42;
```

- **체크 포인트**
  - A와 B는 통합되어 비슷한 실행계획이 나올 수 있음 (직접 실행: 둘 다 Bitmap Index Scan → 100행, 102블록)
  - C(`AS MATERIALIZED`)에서, CTE의 전체 결과를 만든 뒤 외부 조건을 적용하는 구조 관찰
  - CTE 내부 10만 행과 최종 결과 100행의 차이 확인
  - CTE Scan, Filter, Rows Removed by Filter 등 확인

### p.47 개선 효과 기록 — 결과와 계획을 함께 비교하기

| 실습 기록 양식 | 서브쿼리 | 일반 CTE |
|---|---|---|
| 실제 결과 행 수 | | |
| 결과 내용 동일 여부 | | |
| 주요 실행계획 노드 | | |
| 필터가 적용되는 위치 | | |
| 버퍼 사용 정보 | | |
| 실행시간 | | |
| 선택한 구조와 이유 | | |

- **측정 원칙**
  - 같은 데이터와 같은 조건으로 비교
  - 동일 결과가 나오는지 먼저 확인
  - 여러 번 실행, 캐시와 실행 순서의 영향 고려
  - 한 번의 미세한 시간 차이만으로 우열을 결정하지 않음
  - 노드별 시간을 단순 합산하지 않음. 상위 노드 시간에는 하위 작업이 포함될 수 있음

---

## 종합 실습 — 고객별 구매 현황과 매출 순위 (p.48~49)

- **비즈니스 요구**: 모든 고객의 완료 주문 수, 누적 구매금액, 평균 주문금액, 전체 매출 순위 조회 (구매하지 않은 고객 포함)
- **세부 조건**
  - 취소 주문 제외 / 완료 주문만을 기준으로 계산
  - 고객 한 명당 한 행
  - 미구매 고객의 주문 수와 매출은 0, 평균 주문금액은 NULL
  - 같은 구매금액은 같은 순위
- **SQL 유의 사항**
  - `COUNT(*)` 대신 `COUNT(s.order_id)`를 사용하여 미구매 고객을 0건으로 계산
  - `AVG(s.order_sales)`는 주문 한 건당 금액의 평균
  - 전체 고객을 포함한 순위이므로 미구매 고객도 순위에 포함

✍️ 예시 풀이 (교재에 정답 코드가 없어 교재 문법으로 작성, 예상 결과와 일치 확인)
```sql
WITH customer_summary AS (
    SELECT
        c.customer_id,
        c.customer_name,
        COUNT(s.order_id)                AS order_count,
        COALESCE(SUM(s.order_sales), 0) AS total_sales,
        ROUND(AVG(s.order_sales), 2)     AS avg_order_value
    FROM customers AS c
    LEFT JOIN completed_order_sales AS s
        ON c.customer_id = s.customer_id
    GROUP BY c.customer_id, c.customer_name
)
SELECT
    customer_id, customer_name, order_count, total_sales, avg_order_value,
    DENSE_RANK() OVER (ORDER BY total_sales DESC) AS sales_rank
FROM customer_summary
ORDER BY sales_rank, customer_id;
```

**(예상 결과)**

| customer_id | customer_name | order_count | total_sales | avg_order_value | sales_rank |
|---|---|---|---|---|---|
| 1 | 민수 | 3 | 300 | 100.00 | 1 |
| 2 | 서연 | 2 | 300 | 150.00 | 1 |
| 3 | 지훈 | 1 | 100 | 100.00 | 2 |
| 4 | 유진 | 0 | 0 | NULL | 3 |

- **비즈니스 해석**
  - 민수와 서연의 누적 구매금액은 동일
  - 민수는 더 자주 구매, 서연은 주문당 구매금액이 더 큼 → 동일한 매출 고객이라도 구매 패턴은 다를 수 있음
  - 유진은 완료 주문이 없으므로 평균 주문금액 계산 불가
- 풀이 포인트: LEFT JOIN(미구매 고객 포함) · COUNT(열)(NULL 제외 → 0건) · COALESCE(합계 NULL → 0) · DENSE_RANK(1, 1, 2, 3)
  - `COALESCE`를 빼면 유진의 합계가 NULL → PostgreSQL 내림차순 정렬에서 NULL이 맨 앞이라 유진이 1위가 되는 오류

---

## 💻 내 실습 코드 — 앞부분 (p.11~27, 26.12.07 TIL 내용)

> `Lv2.SQL최적화.sql`의 앞부분. 교재 쪽별로 나눔 (결과는 26.12.07 TIL 참고)

**p.11~13 테이블 생성 · 데이터 입력**
```sql
-- 테이블 생성
CREATE SCHEMA IF NOT EXISTS query_lab;

SET search_path TO query_lab;
CREATE SCHEMA IF NOT EXISTS query_lab;

SET search_path TO query_lab;

CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    customer_name VARCHAR(30) NOT NULL,
    region VARCHAR(20) NOT NULL
);

CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
    order_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (status IN ('completed', 'cancelled'))
    -- CHECK (...): 데이터를 INSERT하거나 UPDATE할 때 괄호 안의 조건식이 참인지 검사
    -- tatus IN ('completed', 'cancelled'): status 값이 목록에 있는 'completed'나 'cancelled' 중 
       -- 하나와 일치하는지 확인
);

CREATE TABLE order_items (
    order_id INTEGER REFERENCES orders(order_id),
    product_id INTEGER REFERENCES products(product_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id)
);



-- 데이터 입력
INSERT INTO customers VALUES
    (1, '민수', '서울'),
    (2, '서연', '서울'),
    (3, '지훈', '부산'),
    (4, '유진', '부산');

SELECT * FROM customers
    

INSERT INTO products VALUES
    (101, 'SQL 입문'),
    (102, 'Python 입문'),
    (103, '통계 입문');
SELECT * FROM products

INSERT INTO orders VALUES
    (1, 1, '2026-01-05', 'completed'),
    (2, 2, '2026-01-20', 'completed'),
    (3, 1, '2026-02-05', 'completed'),
    (4, 3, '2026-02-20', 'completed'),
    (5, 1, '2026-03-05', 'completed'),
    (6, 2, '2026-03-20', 'completed'),
    (7, 3, '2026-03-25', 'cancelled');
SELECT * FROM orders

INSERT INTO order_items VALUES
    (1, 101, 1, 50),
    (1, 102, 1, 50),
    (2, 103, 2, 100),
    (3, 101, 2, 50),
    (4, 102, 2, 50),
    (5, 103, 1, 100),
    (6, 101, 1, 50),
    (6, 102, 1, 50),
    (7, 103, 9, 100);

-- select * from customers
-- select * from order_items
```

**p.17~18 EXPLAIN — 실행계획 확인**
```sql
-- 실행 계획 확인
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1;

-- 실제 실행 및 상세 통계
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1;
```

**p.19~20 복수 테이블 결합 — 고객별 구매 상세 만들기**
```sql
-- 비즈니스 요구 : 완료된 주문에 대해 누가, 언제, 어떤 상품을, 얼마에 구매했는지 확인
SELECT
    c.customer_name,
    o.order_id,
    o.order_date,
    p.product_name,
    i.quantity,
    i.unit_price,
    i.quantity * i.unit_price AS line_sales
FROM customers AS c
JOIN orders AS o
    ON c.customer_id = o.customer_id
JOIN order_items AS i
    ON o.order_id = i.order_id
JOIN products AS p
    ON i.product_id = p.product_id
WHERE o.status = 'completed'
ORDER BY o.order_id, i.product_id;
```

**p.21 JOIN 이후 COUNT(*)가 주문 수와 다른 이유** → 결과: joined_rows 8, completed_orders 6, total_sales 700
```sql
-- JOIN 이후 COUNT(*)가 주문 수와 다른 이유 
SELECT
    COUNT(*) AS joined_rows,
    COUNT(DISTINCT o.order_id) AS completed_orders,
    SUM(i.quantity * i.unit_price) AS total_sales
FROM orders AS o
JOIN order_items AS i
    ON o.order_id = i.order_id
WHERE o.status = 'completed';
```

**p.22 분석용 기준 데이터 — 주문별 매출 만들기 (VIEW)**
```sql
-- 분석용 기준 데이터 — 주문별 매출 만들기
CREATE VIEW completed_order_sales AS
SELECT
    o.order_id,
    o.customer_id,
    o.order_date,
    SUM(i.quantity * i.unit_price) AS order_sales
FROM orders AS o
JOIN order_items AS i
    ON o.order_id = i.order_id
WHERE o.status = 'completed'
GROUP BY
    o.order_id,
    o.customer_id,
    o.order_date;
-- select * from completed_order_sales
```

**p.23 잘못된 결합 확인** → 결과: wrong_total 900 (정답 700)
```sql
-- 분석용 기준 데이터 — 주문별 매출 만들기 : 잘못된 결합 확인
-- 이미 주문 단위로 집계한 매출액을 주문 상세 테이블과 다시 JOIN하면서 매출액이 중복 집계되기 때문
-- completed_order_sales는 GROUP BY를 통해 주문별 매출액을 계산한 View
SELECT SUM(s.order_sales) AS wrong_total
FROM completed_order_sales AS s
JOIN order_items AS i
    ON s.order_id = i.order_id;
```

**p.24 LEFT JOIN과 필터 위치** → WHERE: 2행 / ON: 4행 (지훈·유진 order_id NULL)
```sql
-- LEFT JOIN과 필터 위치 — 구매하지 않은 고객도 포함하기
-- 비즈니스 요구 : 모든 고객을 표시하고, 3월 완료 주문이 있으면 주문 정보를 함께 표시
-- 잘못된 쿼리
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.status = 'completed'
  AND o.order_date >= DATE '2026-03-01'
  AND o.order_date < DATE '2026-04-01'
ORDER BY c.customer_id, o.order_id;

-- 요구에 맞는 구문, 연결할 주문의 조건을 ON에 작성
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
   AND o.status = 'completed'
   AND o.order_date >= DATE '2026-03-01'
   AND o.order_date < DATE '2026-04-01'
ORDER BY c.customer_id, o.order_id;
```

**p.25 중첩 서브쿼리** → 결과: 고객 1(300), 2(300)
```sql
-- 중첩 서브쿼리 — 계산 결과를 안쪽에서 바깥쪽으로 활용하기
-- 비즈니스 요구 : 완료 주문 매출을 고객별로 합산하고, 누적 구매금액이 250 이상인 고객 찾기
SELECT
    customer_id,
    total_sales
FROM (
    SELECT
        customer_id,
        SUM(order_sales) AS total_sales
    FROM (
        SELECT
            o.order_id,
            o.customer_id,
            SUM(i.quantity * i.unit_price) AS order_sales
        FROM orders AS o
        JOIN order_items AS i
            ON o.order_id = i.order_id
        WHERE o.status = 'completed'
        GROUP BY o.order_id, o.customer_id
    ) AS order_summary
    GROUP BY customer_id
) AS customer_summary
WHERE total_sales >= 250
ORDER BY customer_id;
```

**p.27 CTE — 계산 단계에 이름 붙이기** → 결과: 중첩 서브쿼리와 동일
```sql
-- CTE — 계산 단계에 이름 붙이기
-- 비즈니스 요구 : 완료 주문 매출을 고객별로 합산하고, 누적 구매금액이 250 이상인 고객 찾기

WITH order_summary AS (
    SELECT
        o.order_id,
        o.customer_id,
        SUM(i.quantity * i.unit_price) AS order_sales
    FROM orders AS o
    JOIN order_items AS i
        ON o.order_id = i.order_id
    WHERE o.status = 'completed'
    GROUP BY o.order_id, o.customer_id
),
customer_summary AS (
    SELECT
        customer_id,
        SUM(order_sales) AS total_sales
    FROM order_summary
    GROUP BY customer_id
)
SELECT
    customer_id,
    total_sales
FROM customer_summary
WHERE total_sales >= 250
ORDER BY customer_id;
```
