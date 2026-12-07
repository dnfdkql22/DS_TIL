# 26.12.07 TIL

# 쿼리 최적화 (p.1~27) + SQL 최적화 정리

> 출처: Ds.Lv2.쿼리최적화 p.1~27 (Data Science – Lv2)
> 실습 환경: PostgreSQL · pgAdmin Query Tool, 스키마 `query_lab`
> ※ 결과 표의 숫자는 교재 예제 데이터로 직접 실행해 확인한 값입니다.

---

## p.1~3 과목 소개와 학습 목표

**Data Science – Lv2 목차 (p.2)**
1. SQL 쿼리 최적화
2. 추론 통계 & 실험 설계
3. 프로덕트 분석
4. 실전 머신러닝
5. BI 도구
6. 프로젝트

**쿼리 최적화 목차 (p.3)**
- 쿼리 최적화, 실행계획
- 복수 테이블 결합
- 중첩 서브쿼리와 CTE
- 윈도우 함수와 비즈니스 분석
- 실행계획 비교

**학습 목표**
- CTE와 중첩 서브쿼리의 구조적 차이와 최적화 특성 이해
- 가독성, 재사용성, 실행 계획 관점에서 적합한 쿼리 구조 선택
- 윈도우 함수의 작동 구조를 이해하고, 함수별 기능의 작동 원리를 집계 함수와 비교하여 설명
- 윈도우 함수를 활용하여 분석 쿼리를 작성하고, 분석 결과를 비즈니스 지표 관점에서 해석
- 복수 테이블을 결합하여 비즈니스 요구에 맞는 데이터셋을 구성하고, 결합 조건과 필터링 로직의 적절성 판단

> 쿼리 최적화 — 분석 쿼리 설계와 실행계획 개선
> **"빠른 SQL" + 비즈니스 요구에 맞는 정확한 결과 생성**

---

## p.4 실습 상황 — 온라인 교육 서비스 주문 데이터

- **비즈니스 상황**
  - 온라인 교육 서비스에서 고객이 강의 상품 구매
  - 고객별 구매금액, 상품별 매출, 월별 매출 변화와 고객 순위 분석

| 테이블 | 한 행 | 주요 열 |
|---|---|---|
| customers | 고객 한 명 | 고객 ID, 이름, 지역 |
| products | 강의 상품 하나 | 상품 ID, 상품명 |
| orders | 주문 한 건 | 주문 ID, 고객 ID, 주문일, 상태 |
| order_items | 주문에 포함된 상품 한 종류 | 주문 ID, 상품 ID, 수량, 구매 당시 단가 |

- **관계**
  - 고객 한 명은 여러 번 주문 가능
  - 주문 하나에는 여러 상품 포함 가능
  - 같은 상품은 여러 주문에서 판매 가능
- **주요 지표 정의**
  - 매출: 완료된 주문의 수량 × 구매 당시 단가 합계
  - 취소 주문: 매출에서 제외
  - 평균 주문금액: 매출 ÷ 완료 주문 수
  - 금액 단위: 천 원(편의를 위해)
  - (할인, 세금, 환불 등의 사항은 고려하지 않음)

---

## p.5~10 개념 이해

### p.5 쿼리 최적화 · 옵티마이저
- **쿼리 최적화(Query Optimization)**
  - 원하는 결과를 정확하게 얻으면서, 실행시간과 자원 사용을 줄이도록 쿼리와 실행 방식을 개선하는 과정
    = 같은 결과를 더 효율적으로 구하는 방법을 찾는 것
  - 불필요한 데이터 조회, 반복 계산, 정렬 등을 줄여 처리 효율 향상
  - ※ 짧은 쿼리 = 빠른 쿼리 ?
- **옵티마이저(Optimizer)**
  - SQL을 실행할 여러 방법을 비교하여, 비용이 낮을 것으로 예상되는 실행계획을 선택하는 DBMS의 구성요소
  - 데이터 통계정보, 인덱스, 조회 조건, 테이블 간 관계 등을 고려하여 판단
    = 통계정보를 바탕으로 한 예상

### p.6 실행계획 · 인덱스
- **실행계획(Execution Plan)**
  - DBMS가 SQL을 처리하기 위해 선택한 데이터 접근 방법과 처리 단계를 나타낸 계획
  - 포함 내용: 테이블 읽기, 인덱스 사용, 조인, 필터링, 집계, 정렬 등의 방법
- **인덱스(Index)**
  - 특정 열의 값을 이용하여 원하는 데이터에 빠르게 접근할 수 있도록 만든 별도의 자료구조
  - 조건 검색, 조인, 정렬 등의 작업을 효율적으로 처리하도록 지원
  - ※ 별도의 저장 공간 사용 → 데이터 추가, 수정, 삭제 시 유지 비용 발생

| 명령 | 의미 |
|---|---|
| `EXPLAIN` | 예상 실행계획 확인 |
| `EXPLAIN ANALYZE` | 실제로 실행하고 계획과 실행 통계 확인 |

### p.7 조인 · 중첩 서브쿼리
- **조인(JOIN)**
  - 둘 이상의 테이블에서 조건에 맞는 행들을 연결하여 하나의 조회 결과를 구성하는 연산
    ex, 고객 정보와 주문 정보를 고객 ID로 연결
  - 여러 테이블에 나뉜 정보를 결합하여 분석에 필요한 데이터셋 구성
- **중첩 서브쿼리(Nested Subquery)**
  - 다른 SQL문 안에 포함된 조회 쿼리, 서브쿼리 안에 또 다른 서브쿼리를 포함할 수도 있음
  - 내부 쿼리의 결과를 바깥 쿼리의 조건/조회 대상/출력값으로 활용
    = 먼저 구한 쿼리 결과를 다음 쿼리로 전달, 계산의 재료로 사용
  - ※ 중첩이 깊어지면 가독성이 떨어질 수 있음 → 계산 단계와 조건을 파악하기 어려워질 수 (있음)

### p.8 CTE · 뷰
- **CTE (Common Table Expression, 공통 테이블 표현식)**
  - WITH절 사용, 하나의 SQL문에서 활용할 중간 조회 결과에 이름을 붙여 사용
    ex, 주문별 매출, 고객별 매출 등 계산 단계에 이름을 붙여 활용
  - 주요 역할: 복잡한 계산을 단계별로 구분하고, 같은 SQL문 안에서 이름으로 다시 참조
  - ※ CTE는 영구적으로 저장되는 테이블이 아님
- **뷰(View)**
  - 조회 쿼리에 이름을 붙여, 테이블처럼 조회할 수 있도록 만든 데이터베이스 객체
  - 주요 역할: 자주 사용하는 조회 로직을 여러 SQL문에서 재사용
  - ※ 일반 뷰는 조회문을 저장, 조회 결과 데이터 자체가 별도로 저장되는 것은 아님

### p.9 Table vs View vs CTE

| 구분 | Table (테이블) | View (뷰) | CTE |
|---|---|---|---|
| 개념 | 실제 데이터를 저장하는 객체 | 쿼리로 정의된 가상 테이블 | 쿼리 내에서 정의하는 임시 결과 집합 |
| 데이터 저장 | 실제 데이터 저장, 디스크에 물리적 저장 | 쿼리 정의만 저장 | 실행 중 메모리 공간에 저장 |
| 객체 수명 | 영구적(Drop 전까지) | 영구적(Drop 전까지) | 해당 SQL 문이 실행되는 동안 |
| 재사용 | 여러 쿼리에서 가능 | 여러 쿼리에서 가능 | 동일 SQL 문 내에서 가능 |
| 생성 방법 | `CREATE TABLE` | `CREATE VIEW` | `WITH` |
| 주요 목적 | 데이터 저장 및 관리 | 복잡한 쿼리 재사용, 접근 제어 | 복잡한 쿼리의 구조화 및 가독성 향상 |

### p.10 윈도우 함수
- **윈도우 함수(Window Function)**
  - 현재 행과 관련된 여러 행을 대상으로 계산하면서, 개별 행을 유지한 채 계산 결과를 함께 표시하는 함수
    ex, 개별 주문을 그대로 보여 주면서 고객별 총구매금액 함께 표시
  - 주요 역할: 순위, 그룹별 합계/평균, 누적합, 이동평균, 이전 행 비교
- cf, **GROUP BY**: 여러 행을 그룹별 요약 행으로 줄임
  **윈도우 함수 `OVER`**: 입력 행을 유지하면서 계산값 추가

---

## p.11~14 실습 테이블 생성 · 데이터 입력 (pgAdmin Query Tool)

### p.11 테이블 생성

```sql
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
);
CREATE TABLE order_items (
order_id INTEGER REFERENCES orders(order_id),
product_id INTEGER REFERENCES products(product_id),
quantity INTEGER NOT NULL CHECK (quantity > 0),
unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0),
PRIMARY KEY (order_id, product_id)
);
```

![p.11 그림 1](images/Ds.Lv2.쿼리최적화_p11_1v.png)

### p.12 새 Query Tool에서 스키마 먼저 지정
- 새 Query Tool을 열어 다음 문장을 먼저 실행

```sql
SET search_path TO query_lab;
```

![p.12 그림 1](images/Ds.Lv2.쿼리최적화_p12_1v.png)

![p.12 그림 3](images/Ds.Lv2.쿼리최적화_p12_3v.png)

### p.13 데이터 입력

```sql
INSERT INTO customers VALUES
(1, '민수', '서울'),
(2, '서연', '서울'),
(3, '지훈', '부산'),
(4, '유진', '부산');
INSERT INTO products VALUES
(101, 'SQL 입문'),
(102, 'Python 입문'),
(103, '통계 입문');
INSERT INTO orders VALUES
(1, 1, '2026-01-05', 'completed'),
(2, 2, '2026-01-20', 'completed'),
(3, 1, '2026-02-05', 'completed'),
(4, 3, '2026-02-20', 'completed'),
(5, 1, '2026-03-05', 'completed'),
(6, 2, '2026-03-20', 'completed'),
(7, 3, '2026-03-25', 'cancelled');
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
```

![p.13 그림 1](images/Ds.Lv2.쿼리최적화_p13_1v.png)

### p.14 테이블 관계 (ERD)
- customers → orders → order_items ← products (FK로 연결)

![p.14 그림 2](images/Ds.Lv2.쿼리최적화_p14_2v.png)

![p.14 그림 4](images/Ds.Lv2.쿼리최적화_p14_4v.png)

![p.14 그림 5](images/Ds.Lv2.쿼리최적화_p14_5v.png)

![p.14 그림 7](images/Ds.Lv2.쿼리최적화_p14_7v.png)

---

## 1. 쿼리 최적화, 실행계획 (p.15~18)

### p.15 쿼리 최적화의 관점
- **쿼리 최적화**: 같은 업무 요구를 정확하고 효율적으로 처리하도록 쿼리를 개선하는 과정

| 관점 | 체크 사항 |
|---|---|
| 정확성 | 원하는 고객·주문이 빠지거나 중복되지 않았는가? |
| 가독성 | 쿼리의 계산 단계와 목적을 이해할 수 있는가? |
| 유지보수성 | 조건이나 지표가 바뀌었을 때 수정하기 쉬운가? |
| 실행 효율 | 불필요하게 많은 행을 읽거나 반복 계산하지 않는가? |

- 실행시간이 개선? **정확한 결과가 중요**
- 짧은 쿼리가 반드시 빠르지는 않음
- → 결과의 정확성을 확인하고, 구조를 개선한 뒤, 실행계획과 시간을 비교

### p.16 SQL 작성 순서와 논리적 처리 순서

**보통의 SQL 작성 순서**
```sql
SELECT ...
FROM ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...;
```

**논리적 처리 순서**

| 단계 | 역할 |
|---|---|
| FROM · JOIN | 조회할 데이터 구성 |
| WHERE | 개별 행 필터링 |
| GROUP BY, 집계 | 그룹별 요약값 계산 |
| HAVING | 그룹을 필터링 |
| 윈도우 함수 | 남은 결과 행을 기준으로 순위, 누적값 등 계산 |
| SELECT | 출력할 열 구성 |
| ORDER BY | 최종 결과 정렬 |

- 위 순서는 쿼리 해석을 위한 **논리적 흐름**
- 실제 테이블 접근 순서와 조인 방식은 **옵티마이저가 결정**
- **옵티마이저**: 데이터의 통계정보, 인덱스, 조건 등을 바탕으로 여러 실행 방법 중 비용이 낮을 것으로 예상되는 계획을 선택하는 구성요소

### p.17 EXPLAIN — DBMS가 선택한 실행 방법 확인하기

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1;
```
- **실행 계획 예측**: 실제로 SELECT 쿼리를 실행하지 않고, DBMS가 이 쿼리를 어떤 순서와 방법으로 처리할 것인지 계획만 확인

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1;
```
- **실제 실행 및 상세 통계**: 쿼리를 실제로 끝까지 실행한 뒤, 처음 세웠던 계획이 맞았는지 비교하고 실제 소요 시간과 메모리, 디스크 사용량 등 상세히 확인

![p.17 그림 1](images/Ds.Lv2.쿼리최적화_p17_1v.png)

![p.17 그림 3](images/Ds.Lv2.쿼리최적화_p17_3v.png)

### p.18 실행계획 읽는 법

| 항목 | 의미 |
|---|---|
| `Seq Scan` | 테이블을 순차적으로 읽음 |
| `Index Scan` | 인덱스를 이용하여 필요한 행에 접근 |
| `Filter` | 읽은 행에 적용한 조건 |
| `rows` | 예상 또는 실제 출력 행 수 |
| `cost` | 옵티마이저의 추정 비용, 시간 단위가 아님 |
| `actual time` | 실제 측정 시간, 밀리초 단위 |
| `loops` | 해당 노드의 반복 실행 횟수 |
| `Buffers` | 캐시 접근·읽기 등 버퍼 사용 정보 |

- 노드가 반복 실행되면 actual time, actual rows는 **회당 평균**으로 표시
- 작은 테이블에서는 인덱스보다 Seq Scan이 합리적일 수 있음
- 실행계획과 시간은 데이터, 통계정보, 환경에 따라 달라짐

![p.18 그림 1](images/Ds.Lv2.쿼리최적화_p18_1v.png)

---

## 2. 복수 테이블 결합과 데이터 정확성 (p.19~24)

### p.19~20 테이블 결합 — 고객별 구매 상세 만들기
- **비즈니스 요구**: 완료된 주문에 대해 누가, 언제, 어떤 상품을, 얼마에 구매했는지 확인

```sql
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

**결과 (8행)**

| customer_name | order_id | order_date | product_name | quantity | unit_price | line_sales |
|---|---|---|---|---|---|---|
| 민수 | 1 | 2026-01-05 | SQL 입문 | 1 | 50 | 50 |
| 민수 | 1 | 2026-01-05 | Python 입문 | 1 | 50 | 50 |
| 서연 | 2 | 2026-01-20 | 통계 입문 | 2 | 100 | 200 |
| 민수 | 3 | 2026-02-05 | SQL 입문 | 2 | 50 | 100 |
| 지훈 | 4 | 2026-02-20 | Python 입문 | 2 | 50 | 100 |
| 민수 | 5 | 2026-03-05 | 통계 입문 | 1 | 100 | 100 |
| 서연 | 6 | 2026-03-20 | SQL 입문 | 1 | 50 | 50 |
| 서연 | 6 | 2026-03-20 | Python 입문 | 1 | 50 | 50 |

- **확인 사항**
  - 결과는 총 8행
  - 완료 주문은 6건
  - 결과 한 행은 **주문에 포함된 상품 한 종류** (주문 한 건이 아님)
  - JOIN을 작성하기 전에 **결과 한 행이 의미하는 바**를 명확히 해야

**p.20 조인 흐름**

![p.20 그림 1](images/Ds.Lv2.쿼리최적화_p20_1v.png)

### p.21 JOIN 이후 COUNT(*)가 주문 수와 다른 이유 이해

```sql
SELECT
COUNT(*) AS joined_rows,
COUNT(DISTINCT o.order_id) AS
completed_orders,
SUM(i.quantity * i.unit_price) AS
total_sales
FROM orders AS o
JOIN order_items AS i
ON o.order_id = i.order_id
WHERE o.status = 'completed';
```

| joined_rows | completed_orders | total_sales |
|---|---|---|
| 8 | 6 | 700 |

- 주문 하나에 상품이 여러 개 있으면 주문 ID가 여러 행에 나타남
- `COUNT(*)`는 조인 결과의 **행 수**를 계산
- 주문 수가 필요하면 주문 ID의 **고유 개수**를 계산해야
- **주의**
  - DISTINCT를 무조건 추가하면 해결되는 것이 아니고,
  - 합계/평균 계산에서도 결과 행의 단위가 맞는지 확인해야 함

### p.22 분석용 기준 데이터 — 주문별 매출 만들기 (VIEW)

```sql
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
SELECT *
FROM completed_order_sales
ORDER BY order_id;
```

| order_id | customer_id | order_date | order_sales |
|---|---|---|---|
| 1 | 1 | 2026-01-05 | 100 |
| 2 | 2 | 2026-01-20 | 200 |
| 3 | 1 | 2026-02-05 | 100 |
| 4 | 3 | 2026-02-20 | 100 |
| 5 | 1 | 2026-03-05 | 100 |
| 6 | 2 | 2026-03-20 | 100 |

- VIEW는 조회문을 이름으로 저장하여 다시 사용할 수 있게 마련
- 일반 뷰는 결과 데이터를 별도로 저장하지 않음
- 본 실습에서는 공통 SQL의 반복을 줄이기 위한 실습 도구로 사용

![p.22 페이지 전체](images/Ds.Lv2.쿼리최적화_p22_page.png)

### p.23 잘못된 결합 확인 — 중복 집계

```sql
SELECT SUM(s.order_sales) AS wrong_total
FROM completed_order_sales AS s
JOIN order_items AS i
ON s.order_id = i.order_id;
```

- 주문 단위로 계산한 금액을 상세 행에 다시 연결한 뒤 합산하면 **중복 집계**가 발생할 수 있음
- 결과는 700이 아니라 **900**
  - 주문 1과 주문 6의 매출(각 100)이 각각 상품 수(2개)만큼 반복되어 더해졌기 때문 → 700 + 100 + 100 = 900

### p.24 LEFT JOIN과 필터 위치 — 구매하지 않은 고객도 포함하기
- **비즈니스 요구**: 모든 고객을 표시하고, 3월 완료 주문이 있으면 주문 정보를 함께 표시

❌ 조건을 WHERE에 둔 경우
```sql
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
```
→ 결과 2행(민수 5, 서연 6)만 나옴. 주문이 없는 고객은 `o.status`가 NULL이라 WHERE에서 제거되어 **LEFT JOIN이 INNER JOIN처럼 동작**

✅ 요구에 맞는 구문 — 연결할 주문의 조건을 ON에 작성
```sql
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

| customer_id | customer_name | order_id |
|---|---|---|
| 1 | 민수 | 5 |
| 2 | 서연 | 6 |
| 3 | 지훈 | NULL |
| 4 | 유진 | NULL |

- **ON**: 어떤 주문을 연결할 것인가
- **WHERE**: 결합 후 어떤 행을 남길 것인가

---

## 3. 중첩 서브쿼리와 CTE (p.25~27)

### p.25 중첩 서브쿼리 — 계산 결과를 안쪽에서 바깥쪽으로 활용하기
- **비즈니스 요구**: 완료 주문 매출을 고객별로 합산하고, 누적 구매금액이 250 이상인 고객 찾기

```sql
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

- **논리적 해석**
  1. 완료 주문별 매출 계산
  2. 고객별 매출 합산
  3. 합계가 250 이상인 고객 선택

| customer_id | total_sales |
|---|---|
| 1 | 300 |
| 2 | 300 |

- 짧은 계산에는 서브쿼리가 간결
- 중첩이 깊어지면 각 단계의 목적과 조건을 파악하기 어려워질 수 있음

### p.26 CTE의 주요 특징
- **CTE(Common Table Expression, 공통 테이블 표현식)**
  - SQL 쿼리 실행 중에만 존재하는 임시 이름 부여 결과 집합(테이블)
  - WITH 키워드로 정의해 복잡한 쿼리를 읽기 쉽고 구조화
- **주요 특징**
  - **가독성, 유지보수 향상**: 중첩된 서브쿼리를 단계별로 분리, 쿼리 흐름을 쉽게 파악할 수 있음
  - **동일 쿼리 내 재사용 및 연쇄 정의**: 쉼표(,)로 여러 CTE를 나열할 수 있으며, 앞서 정의한 CTE를 뒤의 CTE나 메인 쿼리에서 다시 참조할 수 있음
  - **재귀 쿼리 지원**: 자기 자신을 참조하는 재귀 CTE(WITH RECURSIVE 등)를 통해 조직도나 카테고리 같은 계층, 트리 구조를 조회할 수 있음
  - **임시 테이블과의 차이: 생명 주기**
    - CTE는 해당 단일 쿼리가 실행되는 동안만 유지
    - 임시 테이블은 세션이나 연결 유지 기간 동안 유지할 수 있음

### p.27 CTE — 계산 단계에 이름 붙이기
- **비즈니스 요구**: (p.25와 동일) 완료 주문 매출을 고객별로 합산하고, 누적 구매금액이 250 이상인 고객 찾기
- 앞의 중첩 서브쿼리를 CTE로 작성 → 결과는 앞의 중첩 서브쿼리와 동일

```sql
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

- **CTE**: WITH를 이용하여 하나의 SQL문에서 사용할 중간 조회 결과에 이름을 붙이기
  - `order_summary`: 주문별 매출
  - `customer_summary`: 고객별 매출
  - 최종 SELECT: 구매금액 조건 적용

![p.27 그림 2](images/Ds.Lv2.쿼리최적화_p27_2v.png)

---

## ⚡ SQL 최적화 핵심 정리 (p.1~27 + 실무 팁)

> 교재 내용을 바탕으로, 실무에서 자주 쓰는 SQL 최적화 원칙을 덧붙여 정리 (PostgreSQL 기준)

### 1) 최적화 순서: 정확성 → 구조 → 실행계획
1. **결과가 맞는지 먼저 확인** — 행 수, 고유 키 개수, 합계를 검증 (예: `COUNT(*)` vs `COUNT(DISTINCT order_id)`)
2. **쿼리 구조 개선** — 단계별로 나누고(CTE), 필요한 데이터만 읽기
3. **실행계획 비교** — `EXPLAIN (ANALYZE, BUFFERS)`로 개선 전후의 실제 시간·읽은 행·버퍼 비교

### 2) 정확성을 지키는 JOIN 습관
| 체크 | 설명 |
|---|---|
| 결과 한 행의 단위(grain) 정하기 | 고객 1명? 주문 1건? 주문 상품 1개? |
| 1:N 조인 뒤 합계 주의 | 주문 단위 금액을 상세 행(order_items)과 다시 붙이면 중복 집계 (p.23: 700 → 900) |
| 집계 후 조인 | 상세 테이블은 **먼저 GROUP BY로 단위를 맞춘 뒤** 조인 |
| DISTINCT로 덮지 않기 | 중복의 원인(조인 조건·단위)을 고쳐야 함 |
| LEFT JOIN 조건 위치 | 오른쪽 테이블 조건은 **ON**에, WHERE에 두면 INNER JOIN처럼 됨 (p.24) |

### 3) 실행 효율을 높이는 작성법
- **필요한 열만 SELECT** — `SELECT *` 대신 열 이름을 적어 읽는 데이터량 줄이기
- **필터는 최대한 일찍** — 집계 전에 줄일 수 있는 조건은 HAVING이 아니라 WHERE에
- **인덱스를 탈 수 있는 조건(SARGable)으로 쓰기**
  - ❌ `WHERE EXTRACT(MONTH FROM order_date) = 3` (열에 함수를 씌우면 인덱스 사용 어려움)
  - ✅ `WHERE order_date >= DATE '2026-03-01' AND order_date < DATE '2026-04-01'` (교재 p.24 방식)
- **자주 조회·조인하는 열에 인덱스** — 예: `orders(customer_id)`, `order_items(order_id)`
  - 단, 인덱스는 저장 공간과 INSERT·UPDATE·DELETE 비용이 늘어남 (p.6)
  - 작은 테이블은 Seq Scan이 더 빠를 수 있음 (p.18)
- **존재 여부만 확인할 때는 `EXISTS`** — 조인 후 DISTINCT보다 중복이 생기지 않고 효율적
- **같은 계산 반복 피하기** — CTE·뷰로 한 번 계산한 결과에 이름을 붙여 재사용

### 4) 서브쿼리 vs CTE vs 뷰 선택 기준
| 상황 | 추천 |
|---|---|
| 한 번 쓰는 짧은 계산 | 서브쿼리 |
| 여러 단계 계산, 가독성·수정 편의 중요 | CTE (`WITH`) |
| 여러 쿼리에서 같은 로직 반복 사용 | 뷰 (`CREATE VIEW`) |
| 계층·트리 구조 조회 | 재귀 CTE (`WITH RECURSIVE`) |

- 참고: PostgreSQL 12부터는 한 번만 참조되는 CTE를 옵티마이저가 서브쿼리처럼 풀어서(inline) 최적화함. 결과를 한 번만 계산해 고정하고 싶으면 `WITH 이름 AS MATERIALIZED (...)`를 씀
- 구조만 바꾼 쿼리는 결과가 같아야 함 → p.25 서브쿼리와 p.27 CTE 결과가 같은지 비교로 검증

### 5) 실행계획 볼 때 체크 포인트
- `rows`(예상) vs `actual rows`(실제)가 크게 다르면 → 통계정보가 오래됨 → `ANALYZE 테이블명;`
- 큰 테이블에 `Seq Scan` + `Filter`로 대부분의 행을 버린다면 → 인덱스 검토
- `cost`는 시간이 아닌 **추정 비용**, 실제 시간은 `actual time`(ms)
- `loops`가 크면 안쪽 노드가 여러 번 반복된 것 → 실제 총시간 ≈ actual time × loops
