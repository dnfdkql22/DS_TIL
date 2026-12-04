# 26.12.04 TIL

> 출처: Ds.Lv1.DB_SQL p.43~80 (SQL & Database · SQL 쿼리 실습)
> ※ 실습 쿼리는 MariaDB(MySQL) 문법 기준이에요. PostgreSQL에서는 `ENGINE = InnoDB`를 빼고, `USE` 대신 DB 연결을 바꿔요.

## p.43 CREATE DATABASE와 USE — 데이터베이스 생성과 선택

CREATE DATABASE는 데이터베이스를 만들고, USE는 현재 작업할 데이터베이스를 선택

```sql
CREATE DATABASE IF NOT EXISTS sql_class
CHARACTER SET utf8mb4;
USE sql_class;
```

| 구문 | 의미 |
| --- | --- |
| `CREATE DATABASE sql_class` | sql_class라는 데이터베이스 생성 |
| `IF NOT EXISTS` | 같은 이름이 없을 때 생성 |
| `CHARACTER SET utf8mb4` | 한글 등을 저장할 수 있는 문자 집합 지정 |
| `USE sql_class` | 이후 작업할 데이터베이스 선택 |

```sql
SELECT DATABASE();
```
→ 현재 선택된 데이터베이스를 확인

## p.44~45 자료형과 제약조건 이해하기

테이블을 만들 때는 열 이름뿐 아니라 어떤 종류의 값을 저장할지도 지정해야 함

| 자료형 | 의미 | 실습의 사용 |
| --- | --- | --- |
| `INT` | 정수 | 승객 ID |
| `TINYINT` | 작은 범위의 정수 | 생존 여부, 객실 등급 |
| `VARCHAR(n)` | 최대 n자의 가변 길이 문자열 | 승객 이름 |
| `CHAR(n)` | 고정 길이 문자열 | 항구 코드 |
| `DECIMAL(p, s)` | 전체 p자리 중 소수 s자리인 정확한 십진수 | 나이, 운임 |

- ex, `DECIMAL(8, 2)`는 전체 8자리 중 소수점 아래 2자리까지 저장
- 소수점 기호와 부호는 이 자릿수에 포함하지 않음

| 제약조건 | 의미 |
| --- | --- |
| `PRIMARY KEY` | 행을 고유하게 식별하며 중복과 NULL을 허용하지 않음 |
| `NOT NULL` | NULL을 허용하지 않음 |
| `FOREIGN KEY` | 다른 테이블의 키와 연결하여 참조 관계를 관리 |
| `DEFAULT` | 값을 생략했을 때 사용할 기본값 |

- TINYINT 자체가 0과 1만 허용하는 것은 아님
- 이번 실습에서는 survived에 0과 1을 입력한다는 규칙 사용
- 테이블의 자료형과 제약조건은 CREATE TABLE에서 정의

## p.46 CREATE TABLE — 테이블 만들기

**항구 정보 저장 테이블 생성**
```sql
CREATE TABLE ports (
    port_code CHAR(1) PRIMARY KEY,
    port_name VARCHAR(30) NOT NULL
) ENGINE = InnoDB;
```

**승객 테이블 생성**
```sql
CREATE TABLE titanic (
    passenger_id INT PRIMARY KEY,
    survived TINYINT NOT NULL,
    pclass TINYINT NOT NULL,
    passenger_name VARCHAR(50) NOT NULL,
    sex VARCHAR(10) NOT NULL,
    age DECIMAL(4, 1),
    fare DECIMAL(8, 2) NOT NULL,
    embarked CHAR(1),
    FOREIGN KEY (embarked)
        REFERENCES ports(port_code)
) ENGINE = InnoDB;
```

**설명**
- 괄호 안에 각 열의 이름, 자료형, 제약조건을 작성
- age와 embarked에는 NOT NULL을 지정하지 않아 결측값을 허용
- embarked에 값이 있다면 ports.port_code에 존재하는 코드여야 함
- 참조 대상인 ports를 먼저 생성
- InnoDB는 이번 실습의 외래키와 트랜잭션을 지원하는 저장 엔진

**테이블 구조 확인**
```sql
DESCRIBE titanic;
```

## p.47~48 INSERT INTO — 데이터 입력하기

INSERT INTO 명령어로 테이블에 새로운 행 추가
```sql
INSERT INTO 테이블명 (열1, 열2) VALUES (값1, 값2);
```
- 열과 값의 개수 및 순서가 일치해야 하며, 여러 행은 쉼표로 연결하여 입력할 수 있음

**항구 데이터 입력**
```sql
INSERT INTO ports (port_code, port_name)
VALUES
    ('S', 'Southampton'),
    ('C', 'Cherbourg'),
    ('Q', 'Queenstown');
```

**승객 데이터 입력**
```sql
INSERT INTO titanic (
    passenger_id, survived, pclass, passenger_name, sex, age, fare, embarked)
VALUES
    (1,  0, 3, 'Braund',    'male',   22,   7.25, 'S'),
    (2,  1, 1, 'Cumings',   'female', 38,  71.28, 'C'),
    (3,  1, 3, 'Heikkinen', 'female', 26,   7.93, 'S'),
    (4,  1, 1, 'Futrelle',  'female', 35,  53.10, 'S'),
    (5,  0, 3, 'Allen',     'male',   35,   8.05, 'S'),
    (6,  0, 3, 'Moran',     'male', NULL,   8.46, 'Q'),
    (7,  0, 1, 'McCarthy',  'male',   54,  51.86, 'S'),
    (8,  0, 3, 'Palsson',   'male',    2,  21.08, 'S'),
    (9,  1, 3, 'Johnson',   'female', 27,  11.13, 'S'),
    (10, 1, 2, 'Nasser',    'female', 14,  30.07, NULL);
```

**주의**
- NULL에는 따옴표를 붙이지 않음
- 'NULL'은 결측값이 아니라 문자열
- 같은 입력문을 다시 실행하면 기본키 중복 오류가 발생

**입력 결과 확인** → 승객 10행 확인
```sql
SELECT *
FROM titanic
ORDER BY passenger_id;
```

## p.49 SELECT와 FROM — 원하는 열 조회하기

- **SELECT**: 어떤 열을 가져올 것인가?
- **FROM**: 어느 테이블에서 가져올 것인가?

```sql
SELECT passenger_name, age
FROM titanic;
```
- 이름과 나이 두 열을 조회
- 모든 열을 조회하려면 `*`를 사용

```sql
SELECT * FROM titanic;
```
- 처음 데이터를 살펴볼 때는 `SELECT *`가 편리
- but 필요한 열이 정해져 있으면 열 이름을 명시하는 습관 필요

## p.50 AS — 별칭과 계산 결과 표시하기

- AS 구문을 통해 조회 결과의 열이나 쿼리 안의 테이블에 임시 이름을 붙임
- 원본 이름을 변경하는 구문은 아님

```sql
SELECT
    passenger_name AS name,
    fare AS original_fare,
    ROUND(fare * 1.1, 2) AS increased_fare
FROM titanic;
```
- passenger_name을 결과에서 name으로 표시
- 운임의 1.1배를 계산
- `ROUND(값, 2)`는 소수 둘째 자리로 반올림
- 계산한 결과를 increased_fare라는 이름으로 표시

> Q. 이 쿼리를 실행하면 원본 fare가 10% 증가???

## p.51 WHERE — 조건에 맞는 행 선택하기

WHERE : 조건을 만족하는 행만 조회하도록 필터링

```sql
SELECT passenger_id, passenger_name, age
FROM titanic
WHERE age >= 30
ORDER BY passenger_id;
```

**주요 비교 연산자**

| 연산자 | 의미 |
| --- | --- |
| `=` | 같다 |
| `<>` 또는 `!=` | 같지 않다 |
| `>` / `<` | 크다 / 작다 |
| `>=` / `<=` | 크거나 같다 / 작거나 같다 |

**생존자만 조회** → 결과: ID 2, 3, 4, 9, 10
```sql
SELECT passenger_id, passenger_name
FROM titanic
WHERE survived = 1
ORDER BY passenger_id;
```
- SQL에서 같은지 비교할 때는 Python의 `==`가 아니라 `=`를 사용

## p.52~53 AND와 OR — 여러 조건 결합하기

- **AND**: 두 조건을 모두 만족
- **OR**: 두 조건 중 하나 이상 만족
- 두 연산자는 여러 조건을 하나의 검색 조건으로 연결

**여성이면서 30세 이상인 승객** → 결과: ID 2, 4
```sql
SELECT passenger_id, passenger_name, sex, age
FROM titanic
WHERE sex = 'female' AND age >= 30
ORDER BY passenger_id;
```

**1등급 또는 2등급 승객** → 결과: ID 2, 4, 7, 10
```sql
SELECT passenger_id, passenger_name, pclass
FROM titanic
WHERE pclass = 1 OR pclass = 2
ORDER BY passenger_id;
```

**조건이 섞이면 괄호로 의도를 명확히 표현**
```sql
SELECT passenger_id, passenger_name
FROM titanic
WHERE sex = 'female'
  AND (pclass = 1 OR pclass = 2)
ORDER BY passenger_id;
```
- AND가 OR보다 먼저 계산
- 괄호를 생략하면 의도와 다른 조건이 될 수 있음

## p.54 IN과 BETWEEN — 목록과 범위로 필터링하기

- **IN**: 지정한 값 중 하나에 해당하는지 검사
- **BETWEEN**: 범위 안에 있는지 검사

```sql
SELECT passenger_id, passenger_name, pclass
FROM titanic
WHERE pclass IN (1, 2)
ORDER BY passenger_id;
```
→ `pclass = 1 OR pclass = 2`와 같은 의미

```sql
SELECT passenger_id, passenger_name, age
FROM titanic
WHERE age BETWEEN 20 AND 35
ORDER BY passenger_id;
```
→ 결과: ID 1, 3, 4, 5, 9
- `BETWEEN 20 AND 35`는 20과 35를 모두 포함
- `WHERE age >= 20 AND age <= 35` 조건과 같은 의미

## p.55 LIKE — 문자열 패턴 검색하기

LIKE : 문자열이 지정한 패턴과 일치하는지 검사

| 와일드카드 | 의미 |
| --- | --- |
| `%` | 0개 이상의 임의 문자 |
| `_` | 정확히 한 개의 임의 문자 |

**이름이 M으로 시작하는 승객 찾기** → 결과: Moran, McCarthy
```sql
SELECT passenger_id, passenger_name
FROM titanic
WHERE passenger_name LIKE 'M%'
ORDER BY passenger_id;
```

**이름에 son이 포함된 승객 찾기** → 결과: Palsson, Johnson
```sql
SELECT passenger_id, passenger_name
FROM titanic
WHERE passenger_name LIKE '%son%'
ORDER BY passenger_id;
```
- 주의: 문자열의 대소문자 구분은 문자 비교 규칙인 Collation에 영향을 받음

## p.56 IS NULL — 결측값 조회하기

NULL : 값이 없거나 알려져 있지 않음을 의미. 숫자 0이나 빈 문자열 `''`과는 다름

**나이를 알 수 없는 승객 조회** → 결과: ID 6, Moran
```sql
SELECT passenger_id, passenger_name, age
FROM titanic
WHERE age IS NULL;
```

**나이가 있는 승객만 조회** → 결과: 9명
```sql
SELECT passenger_id, passenger_name, age
FROM titanic
WHERE age IS NOT NULL
ORDER BY passenger_id;
```

| 잘못된 표현 | 올바른 표현 |
| --- | --- |
| `WHERE age = NULL` | `WHERE age IS NULL` |

- NULL 검사는 일반적인 동등 비교가 아니라 IS NULL 또는 IS NOT NULL을 사용
- `WHERE age >= 20`은 나이가 NULL인 행을 포함하지 않음 ← 조건의 결과가 참인 행만 조회

## p.57 DISTINCT — 조회 결과의 중복 제거하기

DISTINCT는 조회 결과에서 중복된 행을 제거. 원본 테이블의 데이터를 삭제하는 것은 아님

```sql
SELECT DISTINCT pclass
FROM titanic
ORDER BY pclass;
```
→ 결과: 1, 2, 3

여러 열을 지정하면 열 조합 전체를 기준으로 중복을 제거
```sql
SELECT DISTINCT pclass, sex
FROM titanic
ORDER BY pclass, sex;
```

| pclass | sex |
| --- | --- |
| 1 | female |
| 1 | male |
| 2 | female |
| 3 | female |
| 3 | male |

- 각 열의 중복을 따로 제거하는 것이 아니라, (pclass, sex) 조합의 중복을 제거

## p.58 ORDER BY와 LIMIT — 정렬과 행 수 제한

**ORDER BY** : 결과의 행 순서 결정
- ASC: 오름차순, 기본값
- DESC: 내림차순
- ORDER BY가 없으면 조회 순서는 보장되지 않음

```sql
SELECT passenger_id, passenger_name, fare
FROM titanic
ORDER BY fare DESC, passenger_id ASC;
```
→ 운임이 같으면 승객 ID가 작은 순서로 정렬

**LIMIT** : 반환할 행 수 제한. 상위, 하위 데이터를 구하려면 정렬 기준과 함께 사용

**운임이 높은 상위 3명**
```sql
SELECT passenger_id, passenger_name, fare
FROM titanic
ORDER BY fare DESC, passenger_id ASC
LIMIT 3;
```

| passenger_id | passenger_name | fare |
| --- | --- | --- |
| 2 | Cumings | 71.28 |
| 4 | Futrelle | 53.10 |
| 7 | McCarthy | 51.86 |

## p.59 집계 함수 — 여러 행을 하나의 값으로 요약

| 함수 | 의미 |
| --- | --- |
| `COUNT(*)` | 전체 행 수 |
| `COUNT(열)` | 해당 열이 NULL이 아닌 행 수 |
| `SUM(열)` | 합계 |
| `AVG(열)` | 평균 |
| `MIN(열)` | 최솟값 |
| `MAX(열)` | 최댓값 |

```sql
SELECT
    COUNT(*) AS total_count,
    COUNT(age) AS known_age_count,
    ROUND(AVG(age), 2) AS avg_age,
    MIN(age) AS min_age,
    MAX(age) AS max_age
FROM titanic;
```

**중요 포인트**
- `COUNT(*)`는 나이가 없어도 승객 한 명으로 count
- `COUNT(age)`는 나이가 있는 승객만 count
- `AVG(age)`는 NULL을 제외한 9명의 평균을 구함 ← 나이를 모른다고 0세로 처리하는 것은 아님
- 일반적인 숫자 집계 함수는 NULL을 제외하고 계산

## p.60~61 GROUP BY — 그룹별 집계하기

GROUP BY : 같은 값을 가진 행들을 그룹으로 묶고, 그룹별로 집계할 때 사용
- 그룹별 집계 = '그룹을 구분하는 열'과 '그룹을 요약하는 집계값'을 조회

**객실 등급별 승객 수**
```sql
SELECT
    pclass,
    COUNT(*) AS passenger_count
FROM titanic
GROUP BY pclass
ORDER BY pclass;
```

| pclass | passenger_count |
| --- | --- |
| 1 | 3 |
| 2 | 1 |
| 3 | 6 |

**성별 인원과 평균 나이**
```sql
SELECT
    sex,
    COUNT(*) AS passenger_count,
    ROUND(AVG(age), 2) AS avg_age
FROM titanic
GROUP BY sex
ORDER BY sex;
```

| sex | passenger_count | avg_age |
| --- | --- | --- |
| female | 5 | 28.00 |
| male | 5 | 28.25 |

**GROUP BY 응용 — 객실 등급별 생존율**
```sql
SELECT
    pclass,
    COUNT(*) AS passenger_count,
    SUM(survived) AS survivor_count,
    ROUND(AVG(survived) * 100, 2) AS survival_rate
FROM titanic
GROUP BY pclass
ORDER BY pclass;
```

| pclass | passenger_count | survivor_count | survival_rate |
| --- | --- | --- | --- |
| 1 | 3 | 2 | 66.67 |
| 2 | 1 | 1 | 100.00 |
| 3 | 6 | 2 | 33.33 |

**왜 AVG(survived)가 생존율?**
- 생존 여부가 0 또는 1이고 결측값이 없으므로 다음 관계가 성립
- 평균 생존 여부 = 생존 여부 값의 합 ÷ 승객 수 = 생존자 수 ÷ 승객 수
- 여기에 100을 곱하면 백분율(= 생존율)

## p.62~63 HAVING — 집계 결과에 조건 적용하기

- **WHERE**: 그룹을 만들기 전, 개별 행을 필터링
- **HAVING**: 집계한 그룹에 조건 적용
- HAVING은 COUNT, AVG 등 집계 결과를 조건으로 사용할 수 있음

**승객이 3명 이상인 객실 등급** → 결과: 1등급 3명, 3등급 6명
```sql
SELECT
    pclass,
    COUNT(*) AS passenger_count
FROM titanic
GROUP BY pclass
HAVING COUNT(*) >= 3
ORDER BY pclass;
```

**18세 이상 승객만 대상으로, 해당 승객이 3명 이상인 등급** → 결과: 1등급 3명, 3등급 4명
```sql
SELECT
    pclass,
    COUNT(*) AS adult_count
FROM titanic
WHERE age >= 18
GROUP BY pclass
HAVING COUNT(*) >= 3
ORDER BY pclass;
```

**해석 순서**
1. WHERE: 18세 이상 승객 선택
2. GROUP BY: 객실 등급별로 묶기
3. HAVING: 인원이 3명 이상인 그룹 선택

## p.64 SELECT 문장의 작성 순서

```sql
SELECT
    pclass,
    COUNT(*) AS passenger_count
FROM titanic
WHERE age >= 18
GROUP BY pclass
HAVING COUNT(*) >= 3
ORDER BY passenger_count DESC
LIMIT 2;
```

| 작성 순서 | 역할 |
| --- | --- |
| SELECT | 출력할 열과 계산식 |
| FROM | 데이터를 가져올 테이블 |
| WHERE | 개별 행의 조건 |
| GROUP BY | 그룹을 나누는 기준 |
| HAVING | 집계한 그룹의 조건 |
| ORDER BY | 결과 정렬 기준 |
| LIMIT | 반환할 행 수 |

(이 순서는 MariaDB의 SELECT 문법에 따른 것)

**논리적으로 이해하는 순서**
> FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

- 이는 결과를 이해하기 위한 개념적 순서임
- DBMS의 실제 물리적 실행 순서가 아님

---

## p.65~66 SQL - JOIN

JOIN : 공통 컬럼이나 특정 조건을 기준으로 두 개 이상의 테이블을 연결해 하나의 결과로 조회하는 기능

- **내부 조인 (INNER JOIN)**
  - 두 테이블을 연결할 때 가장 많이 사용
  - 조인 → 통상적으로 내부 조인을 의미
  - 두 테이블에 모두 데이터가 있어야만 결과 생성
- **외부 조인 (OUTER JOIN)**
  - 한쪽에만 데이터가 있어도 결과 생성
  - LEFT OUTER JOIN: 왼쪽 테이블의 모든 값이 출력
  - RIGHT OUTER JOIN: 오른쪽 테이블의 모든 값이 출력
  - FULL OUTER JOIN: 왼쪽, 오른쪽 외부 조인이 합쳐진 것

![p.65 그림 1](images/Ds.Lv1.DB_SQL_p65_1v.png)

![p.65 그림 3](images/Ds.Lv1.DB_SQL_p65_3v.png)

![p.66 그림 1](images/Ds.Lv1.DB_SQL_p66_1v.png)

참고: https://www.hanbit.co.kr/channel-h/view/7534

## p.67~68 INNER JOIN — 두 테이블에서 일치하는 데이터 연결하기

```sql
SELECT passenger_id, passenger_name, embarked
FROM titanic
ORDER BY passenger_id;

SELECT * FROM ports
ORDER BY port_code;
```
- 승객 테이블에는 항구 코드만 있습니다. 항구 이름은 ports에 있습니다.
- Q. 승객과 항구 이름을 함께 조회하려면? → 두 테이블의 코드를 연결하면 승객과 항구 이름을 함께 조회

```sql
SELECT
    t.passenger_id,
    t.passenger_name,
    t.embarked,
    p.port_name
FROM titanic AS t
INNER JOIN ports AS p
    ON t.embarked = p.port_code
ORDER BY t.passenger_id;
```

| 구문 | 의미 |
| --- | --- |
| `titanic AS t` | titanic을 쿼리 안에서 t로 부름 |
| `ports AS p` | ports를 p로 부름 |
| `ON` | 두 테이블의 행을 연결하는 조건 |
| `t.embarked` | 승객 테이블의 항구 코드 |
| `p.port_code` | 항구 테이블의 항구 코드 |

- INNER JOIN은 연결 조건이 일치하는 행만 반환
- 위 쿼리에서는 항구가 NULL인 ID 10이 제외 → 9행 반환

## p.69~70 LEFT JOIN — 왼쪽 테이블의 행을 모두 유지하기

항구를 모르는 승객도 결과에 남기려면 LEFT JOIN 사용
```sql
SELECT
    t.passenger_id,
    t.passenger_name,
    t.embarked,
    p.port_name
FROM titanic AS t
LEFT JOIN ports AS p
    ON t.embarked = p.port_code
ORDER BY t.passenger_id;
```
- 왼쪽 테이블인 titanic의 모든 승객 유지
- 일치하는 항구가 있으면 항구 이름을 붙임
- 일치하는 항구가 없으면 오른쪽 테이블의 열은 NULL로 표시

| 조인 방식 | 쿼리 결과 |
| --- | --- |
| INNER JOIN | 항구가 연결되는 승객 9명 |
| LEFT JOIN | 전체 승객 10명 |
| ID 10의 항구 이름 | LEFT JOIN에서 NULL로 표시 |

**연결되는 항구 정보가 없는 승객만 찾기** → 결과: ID 10, Nasser
```sql
SELECT
    t.passenger_id,
    t.passenger_name
FROM titanic AS t
LEFT JOIN ports AS p
    ON t.embarked = p.port_code
WHERE p.port_code IS NULL;
```
- 조인은 일치하는 행 조합을 생성
- 오른쪽 테이블에 같은 코드가 여러 번 존재하면 결과 행이 늘어날 수 있음
- 위 쿼리에서 port_code가 기본키이므로 승객 한 명에 항구가 최대 하나 연결됨

## p.71~72 RIGTH JOIN — 오른쪽 테이블의 행을 모두 유지하기

**실습을 위한 예제 데이터 (쿼리 실행, 생성/입력)**
```sql
CREATE TABLE titanic_demo (
    passenger_id INTEGER PRIMARY KEY,
    passenger_name VARCHAR(50) NOT NULL,
    embarked VARCHAR(1)
);

CREATE TABLE ports_demo (
    port_code VARCHAR(1) PRIMARY KEY,
    port_name VARCHAR(50) NOT NULL
);

INSERT INTO titanic_demo
    (passenger_id, passenger_name, embarked)
VALUES
    (1, 'Anna',   'S'),
    (2, 'James',  'S'),
    (3, 'Maria',  'C'),
    (4, 'Nasser', NULL);

INSERT INTO ports_demo (port_code, port_name)
VALUES
    ('S', 'Southampton'),
    ('C', 'Cherbourg'),
    ('Q', 'Queenstown');
```

**titanic_demo : 승객 정보**

| passenger_id | passenger_name | embarked |
| --- | --- | --- |
| 1 | Anna | S |
| 2 | James | S |
| 3 | Maria | C |
| 4 | Nasser | NULL |

**ports_demo : 항구 정보** (Queenstown 항구에는 탑승객 없음)

| port_code | port_name |
| --- | --- |
| S | Southampton |
| C | Cherbourg |
| Q | Queenstown |

**등록된 모든 항구와 해당 항구에서 탑승한 승객 조회** (탑승한 승객이 없는 항구도 결과에 포함)
```sql
SELECT
    p.port_code,
    p.port_name,
    t.passenger_id,
    t.passenger_name
FROM titanic_demo AS t
RIGHT JOIN ports_demo AS p
    ON t.embarked = p.port_code
ORDER BY p.port_code, t.passenger_id;
```

| port_code | port_name | passenger_id | passenger_name |
| --- | --- | --- | --- |
| C | Cherbourg | 3 | Maria |
| Q | Queenstown | NULL | NULL |
| S | Southampton | 1 | Anna |
| S | Southampton | 2 | James |

- RIGHT JOIN은 오른쪽 테이블인 ports_demo의 모든 행을 유지
- 연결되는 승객이 없으면 승객 정보는 NULL로 표시
- Southampton에 승객 2명이 연결되므로 해당 항구는 결과에 2행으로 나타남
- Nasser는 연결되는 항구가 없으므로 이번 결과에 포함되지 않음

## p.73 탑승한 승객이 없는 항구 찾기

RIGHT JOIN 결과에서 연결된 승객이 없는 행만 추출 → 결과: Q, Queenstown
```sql
SELECT
    p.port_code,
    p.port_name
FROM titanic_demo AS t
RIGHT JOIN ports_demo AS p
    ON t.embarked = p.port_code
WHERE t.passenger_id IS NULL
ORDER BY p.port_code;
```
- t.passenger_id는 승객 테이블의 기본키이므로 원래 데이터에서는 NULL이 될 수 없음
- 조인 결과에서 이 값이 NULL이라는 것은 연결되는 승객이 없었다는 의미

**동일한 결과의 LEFT JOIN 문** (테이블의 좌우 순서를 바꾸어 RIGHT JOIN을 LEFT JOIN으로 표현)
```sql
SELECT
    p.port_code,
    p.port_name
FROM ports_demo AS p
LEFT JOIN titanic_demo AS t
    ON p.port_code = t.embarked
WHERE t.passenger_id IS NULL
ORDER BY p.port_code;
```

## p.74 UNION — 두 조회 결과의 행을 합치기

다음 두 명단을 하나로 합치기
- 명단 A: Southampton에서 탑승한 승객 → Anna, James
- 명단 B: 승객 ID가 2 이상인 승객 → James, Maria, Nasser

```sql
SELECT passenger_id, passenger_name
FROM titanic_demo
WHERE embarked = 'S'
UNION
SELECT passenger_id, passenger_name
FROM titanic_demo
WHERE passenger_id >= 2
ORDER BY passenger_id;
```

| passenger_id | passenger_name |
| --- | --- |
| 1 | Anna |
| 2 | James |
| 3 | Maria |
| 4 | Nasser |

- UNION은 두 SELECT 결과를 행 방향으로 합침
- 두 명단에 모두 포함된 James는 중복을 제거하여 한 번만 표시
- 서로 다른 테이블의 조회 결과뿐 아니라, 같은 테이블의 서로 다른 조건으로 조회한 결과도 합칠 수 있음

**사용 조건**
- 두 SELECT의 열 개수가 같아야 함
- 같은 위치의 열은 서로 호환되는 자료형이어야 함
- 열 이름이 아니라 열의 순서대로 결합
- 중복 여부는 선택한 모든 열의 값이 같은지로 판단

## p.75 UNION ALL — 중복을 유지하며 합치기

앞의 쿼리에서 UNION을 UNION ALL로 변경
```sql
SELECT passenger_id, passenger_name
FROM titanic_demo
WHERE embarked = 'S'
UNION ALL
SELECT passenger_id, passenger_name
FROM titanic_demo
WHERE passenger_id >= 2
ORDER BY passenger_id;
```

| passenger_id | passenger_name |
| --- | --- |
| 1 | Anna |
| 2 | James |
| 2 | James |
| 3 | Maria |
| 4 | Nasser |

| 구분 | UNION | UNION ALL |
| --- | --- | --- |
| 결합 방식 | 행을 합치고 중복 제거 | 모든 행을 그대로 합침 |
| James 표시 횟수 | 1회 | 2회 |
| 전체 결과 | 4행 | 5행 |
| 활용 예 | 여러 명단에서 중복 없는 대상 목록 생성 | 월별 거래, 로그를 누락 없이 통합 |

→ 중복을 없애야 하는지 vs 발생한 기록을 모두 보존해야 하는지

## p.76~77 JOIN vs UNION

- **JOIN**: 관련 있는 행을 연결하여 정보를 함께 조회
- **UNION**: 같은 구조의 조회 결과를 행으로 합쳐 하나의 목록 생성

| 비교 항목 | JOIN | UNION |
| --- | --- | --- |
| 결합 관점 | 연결된 정보를 옆으로 붙여 조회 | 조회 결과를 위아래로 이어 붙임 |
| 예시 | 승객 정보에 항구 이름 연결 | 두 승객 명단을 하나로 통합 |
| 연결 기준 | 일반적으로 ON 조건 사용 | 행을 연결하는 조건 없이 결과를 합침 |
| 열 구성 | 양쪽 테이블의 열 구성이 달라도 가능 | 조회한 열 개수와 대응 자료형이 맞아야 함 |
| 결과 행 수 | 연결 관계와 JOIN 종류에 따라 달라짐 | ALL은 두 결과의 행 수 합계, UNION은 중복 제거 |
| 중복 처리 | 동일한 결과 행이 생겨도 자동 제거하지 않음 | UNION은 제거, UNION ALL은 유지 |

**확인**
1. 항구 정보가 없는 승객까지 포함하여 조회하려면? → 승객 테이블을 왼쪽에 놓고 **LEFT JOIN**
2. 승객이 없는 항구까지 포함하여 조회하려면? → 항구 테이블을 오른쪽에 놓고 **RIGHT JOIN**
3. 두 승객 명단을 합치되 같은 승객을 한 번만 표시하려면? → 승객 ID와 이름을 조회하여 **UNION**
4. 두 조회 결과를 중복 제거 없이 모두 유지하려면? → **UNION ALL**

---

## p.78 Subquery — 다른 SQL문 안에 포함된 조회 쿼리

- 서브쿼리(Subquery) : 다른 SQL 문 안에 포함된 쿼리
- 서브쿼리의 조회 결과를 바깥 쿼리에서 활용
- 어느 절에 위치하는지에 따라 결과를 사용하는 역할이 달라짐

| 위치 | 서브쿼리의 역할 | 예시 |
| --- | --- | --- |
| WHERE절 | 행을 선택하기 위한 조건의 비교 대상 | 전체 평균 운임보다 비싼 승객 조회 |
| FROM절 | 바깥 쿼리가 조회하는 중간 결과 테이블 | 항구별 평균 운임을 구한 뒤, 평균이 30을 넘는 항구 조회 |
| SELECT절 | 결과에 표시할 하나의 값 | 각 승객의 운임 옆에 전체 평균 운임 표시 |

> WHERE는 '조건에 사용', FROM은 '조회 대상으로 사용', SELECT는 '출력할 값으로 사용'

## p.79 WHERE절 서브쿼리 — 전체 평균 운임보다 비싼 운임을 지불한 승객

```sql
SELECT
    passenger_id,
    passenger_name,
    fare
FROM titanic
WHERE fare > (
    SELECT AVG(fare)
    FROM titanic
)
ORDER BY fare DESC;
```

| passenger_id | passenger_name | fare |
| --- | --- | --- |
| 2 | Cumings | 71.28 |
| 4 | Futrelle | 53.10 |
| 7 | McCarthy | 51.86 |
| 10 | Nasser | 30.07 |

**쿼리의 논리적 해석**
1. 내부 쿼리의 결과는 평균 운임 27.021
2. 외부 쿼리는 fare > 27.021인 승객을 조회

- 내부 쿼리에서 전체 승객의 평균 운임을 구한 후, 바깥 쿼리에서 각 승객의 운임을 전체 평균과 비교
- 평균보다 비싼 운임을 지불한 승객만 조회
- 평균값을 사람이 계산하여 코드에 직접 넣지 않고, 데이터에 따라 비교 기준이 달라지도록 적용

## p.80 FROM절 서브쿼리 — 조회 결과를 테이블처럼 사용하기

항구별 평균 운임을 계산한 뒤, 평균 운임이 30을 초과하는 항구 조회
```sql
SELECT
    port_summary.embarked,
    port_summary.avg_fare
FROM (
    SELECT
        embarked,
        AVG(fare) AS avg_fare
    FROM titanic
    WHERE embarked IS NOT NULL
    GROUP BY embarked
) AS port_summary
WHERE port_summary.avg_fare > 30
ORDER BY port_summary.avg_fare DESC;
```

**쿼리 해석**
1. 내부 쿼리에서 항구별 평균 운임 계산
2. 결과를 embarked, avg_fare 두 열을 가진 중간 결과 테이블로 사용
3. 이 결과에 port_summary라는 별칭을 붙임
4. 바깥 쿼리에서 평균 운임이 30을 초과하는 행만 선택

- 바깥 쿼리의 조회 대상은 원본 titanic이 아니라 서브쿼리의 결과
- FROM절 서브쿼리 결과는 여러 행과 여러 열을 가질 수 있음
- 이 결과를 **파생 테이블(Derived Table)**이라 함 (실제 테이블을 새로 생성하여 저장하는 것은 아님)
