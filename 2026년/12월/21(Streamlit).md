# 26.12.21 TIL

# Streamlit을 활용한 데이터 분석 웹앱 구현

> 출처: Lv2.ML.Streamlit p.1~33

## p.1 표지

- Streamlit / Data Science – Lv2

![p.1 그림 1](images/Lv2.ML.Streamlit_p1_1v.png)

## p.2 Streamlit을 활용한 데이터 분석 웹앱 구현

![p.2 그림 1](images/Lv2.ML.Streamlit_p2_1v.png)

## p.3 학습 목표와 목차

**학습 목표**
- 웹 애플리케이션의 기본 개념과 Streamlit의 역할 및 동작 방식을 이해할 수 있다.
- Streamlit 개발 환경을 구성하고 간단한 웹앱을 실행할 수 있다.
- Streamlit의 기본 컴포넌트를 활용하여 텍스트, 데이터, 그래프 및 사용자 입력 화면을 구성할 수 있다.
- 사용자가 업로드한 CSV 데이터를 처리하고 시각화할 수 있다.
- 기존 데이터 분석 및 머신러닝 코드를 Streamlit과 연결하여 사용자가 직접 활용할 수 있는 웹앱을 구현할 수 있다.
- Streamlit의 재실행 방식과 상태 관리, 배포의 기본 개념을 이해할 수 있다.

**목차**
1. Streamlit의 이해
2. 개발 환경 및 기본 사용법
3. 인터랙티브 웹앱 구성
4. 데이터 분석 웹앱 실습
5. 활용

**실습 파일**: app.py, Lv2.streamlit.ipynb
**연관 Notion 자료**: [DS 2] 실전 머신러닝 – Data Science – Lv2 실전 머신러닝 - Streamlit

## p.4 Streamlit의 이해 – 데이터 분석에서 웹 애플리케이션으로

- Python, Pandas, Scikit-learn, Statsmodels 등을 이용한 데이터 분석, 예측 모델 구축
  - but 모든 사용자가 Python을 사용할 수 있는 것은 아님.
- **웹 애플리케이션(Web Application, 웹앱)**: 사용자가 웹 브라우저를 통해 데이터를 입력하거나 프로그램의 기능을 이용하고 결과를 확인할 수 있도록 구현한 애플리케이션

| 구분 | 방식 |
|---|---|
| Python 분석 환경 | 사용자가 직접 코드를 작성하거나 실행하여 결과를 확인 |
| 데이터 분석 웹앱 | 사용자가 웹 화면에서 데이터를 입력하고 분석 결과를 확인 |

→ 데이터 분석 웹앱을 구현하면 **비개발자도 분석 기능과 예측 모델을 손쉽게 활용 가능**

![p.4 그림 2](images/Lv2.ML.Streamlit_p4_2v.png)

![p.4 그림 3](images/Lv2.ML.Streamlit_p4_3v.png)

## p.5 Streamlit이란

- **Streamlit**: Python 코드를 기반으로 데이터 분석, 머신러닝, AI 서비스를 위한 인터랙티브 웹 애플리케이션을 손쉽게 구축할 수 있도록 지원하는 오픈소스 프레임워크

![p.5 그림 2](images/Lv2.ML.Streamlit_p5_2v.png)

## p.6 Streamlit의 주요 특징과 활용 분야

**주요 특징**
- ✓ Python만으로 웹 애플리케이션 구성 가능
- ✓ HTML, CSS, JavaScript에 대한 깊은 지식 없이도 웹 화면을 구현
- ✓ Pandas, Matplotlib, Plotly, Scikit-learn 등 기존 Python 라이브러리와 연동
- ✓ 버튼, 슬라이더, 파일 업로드 등 사용자 입력 기능 제공
- ✓ 데이터 분석 대시보드와 머신러닝 모델의 프로토타입을 빠르게 제작할 때 활용

**주요 활용 분야**

| 활용 분야 | 웹앱 구현 예시 |
|---|---|
| 데이터 분석 | CSV 업로드 기반 EDA 서비스 |
| 프로덕트 분석 | KPI, 퍼널, 리텐션 대시보드 |
| 머신러닝 | 고객 이탈 예측, 주택 가격 예측 |
| 시계열 분석 | 매출액, 방문자 수 예측 |
| 생성형 AI | 챗봇, RAG 기반 질의응답 서비스 |

## p.7 Streamlit 작동 구조 – Client와 Server

- ✓ Streamlit은 사용자의 웹 브라우저와 서버에서 실행되는 Python 코드 사이를 연결

| 구성 | 역할 |
|---|---|
| Client | 사용자가 웹 화면을 통해 데이터를 입력하고 결과 확인 |
| Server | Python 코드를 실행하고 데이터를 처리하거나 모델을 학습 |
| Streamlit | 사용자 입력을 Python 코드와 연결하고 실행 결과를 웹 화면으로 전달 |

![p.7 그림 2](images/Lv2.ML.Streamlit_p7_2v.png)

## p.8 참고 Web – 구조

![p.8 그림 2](images/Lv2.ML.Streamlit_p8_2v.png)

## p.9 참고 Web – 구조 (동일 장비)

- 동일 장비: 127.0.0.1
- Database

![p.9 그림 2](images/Lv2.ML.Streamlit_p9_2v.png)

![p.9 그림 3](images/Lv2.ML.Streamlit_p9_3v.png)

## p.10 Streamlit 설치 및 개발 환경 구성

- Windows, VS Code 및 Python 가상환경 이용

**1. 프로젝트 폴더 생성**

```text
streamlit_project/
app.py
AirPassengers.csv
requirements.txt
.venv/
```

**2. Python 가상환경 생성**

```bash
python -m venv .venv
```

Windows PowerShell에서 가상환경 활성화

```powershell
.\.venv\Scripts\Activate.ps1
```

**3. 라이브러리 설치**

```bash
python -m pip install streamlit pandas matplotlib statsmodels
```

| 라이브러리 | 용도 |
|---|---|
| streamlit | 웹앱 구현 |
| pandas | 데이터 불러오기 및 전처리 |
| matplotlib | 데이터 시각화 |
| statsmodels | 통계 모델 및 시계열 예측 |

## p.11 설치 확인

**4_1. 설치 확인**

```bash
python -m streamlit --version
```

**4_2. 설치 확인 예제 실행**

```bash
python -m streamlit hello
```

- Streamlit에서 제공하는 기본 예제 웹앱 실행 → 설치가 정상적으로 완료

![p.11 그림 3](images/Lv2.ML.Streamlit_p11_3v.png)

## p.12 Streamlit 웹앱 실행

**1. app.py 파일 작성**

```python
import streamlit as st
st.title("My First Streamlit App")
st.header("데이터 분석 웹앱")
st.write("안녕하세요. Streamlit입니다.")
st.write("Python으로 웹앱을 구현합니다.")
```

**2. VS Code 터미널에서 실행**

```bash
streamlit run app.py
```

**3. 웹 브라우저에서 실행 결과 확인**: http://localhost:8501

![p.12 그림 2](images/Lv2.ML.Streamlit_p12_2v.png)

## p.13 일반 Python 프로그램과의 실행 방식 비교

| 구분 | 일반 Python | Streamlit |
|---|---|---|
| 실행 명령 | python app.py | streamlit run app.py |
| 결과 출력 | 터미널 등 | 웹 브라우저 |
| 실행 방식 | 코드 실행 후 종료 가능 | 웹 서버 실행 상태 유지 |
| 사용자 입력 | input() 등 | 버튼, 슬라이더, 입력창 등 |

## p.14 실행 종료

- ✓ 하단 터미널 창 안쪽 마우스로 한 번 클릭
- ✓ 키보드 Ctrl + C 키 → 서버가 정상적으로 종료
- (다시 실행) `streamlit run app.py`

![p.14 그림 2](images/Lv2.ML.Streamlit_p14_2v.png)

![p.14 그림 3](images/Lv2.ML.Streamlit_p14_3v.png)

## p.15 Streamlit의 기본 출력 컴포넌트

- **컴포넌트(Component)**
  - ✓ 웹 애플리케이션의 화면을 구성하는 개별적인 UI 요소.
  - ✓ Streamlit에서는 Python 함수를 이용하여 다양한 화면 구성 요소 생성

| 함수 | 기능 |
|---|---|
| st.title() | 페이지 제목 |
| st.header() | 주요 섹션 제목 |
| st.subheader() | 하위 섹션 제목 |
| st.write() | 텍스트 및 다양한 객체 출력 |
| st.markdown() | Markdown 형식 출력 |
| st.dataframe() | 인터랙티브 데이터 테이블 출력 |
| st.table() | 정적인 데이터 테이블 출력 |
| st.metric() | 핵심 성과 지표 출력 |
| st.line_chart() | 선 그래프 출력 |
| st.bar_chart() | 막대 그래프 출력 |
| st.pyplot() | Matplotlib 그래프 출력 |

## p.16 Python 실습 – 데이터 및 분석 결과 출력

```python
import streamlit as st
import pandas as pd
df = pd.DataFrame({
    "month": ["Jan", "Feb", "Mar", "Apr"],
    "sales": [120, 135, 128, 150]
})
st.title("월별 매출 분석")
st.metric("총 매출액", df["sales"].sum())
st.dataframe(df)
st.line_chart(df.set_index("month"))
```

![p.16 그림 2](images/Lv2.ML.Streamlit_p16_2v.png)

## p.17 Python 실습 – 효율적인 실습 세팅

**Always rerun 설정**
- ✓ 코드 저장 후 자동 실행
- ✓ 코드를 수정하고 매번 브라우저에서 새로고침(F5)을 누를 필요 없음
- ✓ 브라우저 오른쪽 상단의 Deploy 버튼 옆 점 3개(⋮)를 클릭
- ✓ Auto rerun 오른쪽 토글 스위치를 클릭해 활성화
- ✓ VS Code에서 코드를 수정 후 저장(Ctrl + S)하면 브라우저 화면에 자동 반영

![p.17 그림 2](images/Lv2.ML.Streamlit_p17_2v.png)

## p.18 인터랙티브 웹앱 구성 – 사용자 입력과 위젯(Widget)

- **위젯(Widget)**: 사용자가 웹 화면에서 값을 입력하거나 선택하고, 프로그램의 특정 기능을 실행할 수 있도록 하는 인터랙티브 UI 요소
- Streamlit의 주요 입력 위젯 (아래 그림 참고)

![p.18 그림 2](images/Lv2.ML.Streamlit_p18_2v.png)

![p.18 그림 4](images/Lv2.ML.Streamlit_p18_4v.png)

## p.19 Python 실습 – 사용자 입력을 변수로 전달

```python
import streamlit as st
st.title("사용자 입력 실습")
name = st.text_input("이름을 입력하세요")
period = st.selectbox(
    "예측 기간을 선택하세요",
    [1, 3, 6, 12]
)
if st.button("확인"):
    st.write(f"{name}님, 안녕하세요.")
    st.write(f"예측 기간: {period}개월")
```

- ✓ 사용자가 웹 화면에서 입력하거나 선택한 값이 Python의 변수로 전달
  - → 해당 값을 데이터 분석 및 AI 모델의 입력값이나 설정값으로 활용

![p.19 그림 2](images/Lv2.ML.Streamlit_p19_2v.png)

## p.20 인터랙티브 웹앱 구성 – Rerun

- **Rerun(스크립트 재실행)**: Streamlit은 기본적으로 사용자가 위젯의 값을 변경하거나 버튼을 누를 때 Python 스크립트를 **처음부터 다시 실행**
- Streamlit 작동 방식에 대한 중요한 개념

![p.20 그림 2](images/Lv2.ML.Streamlit_p20_2v.png)

## p.21 Python 실습 – 회귀직선의 변화

```python
import streamlit as st
import numpy as np
import pandas as pd
st.title("회귀직선 시뮬레이션")
b0 = st.slider("절편", 20, 80, 50)
b1 = st.slider("기울기", -5.0, 5.0, 3.0)
x = np.arange(0, 11)
y = b0 + b1 * x
df = pd.DataFrame({"X": x, "Y": y})
st.write(f"Y = {b0} + ({b1})X")
st.line_chart(df.set_index("X"))
```

- ✓ 슬라이더의 값을 변경하여 회귀직선이 어떻게 달라지는지 확인

![p.21 그림 2](images/Lv2.ML.Streamlit_p21_2v.png)

## p.22 인터랙티브 웹앱 구성 – 웹 화면 레이아웃 구성

- **레이아웃(Layout)**: 웹 화면에서 제목, 입력 요소, 데이터 테이블, 그래프 등의 컴포넌트를 배치하는 구조
- Streamlit은 데이터 분석 대시보드를 효과적으로 구성하기 위한 다양한 레이아웃 기능을 제공

| 함수 | 주요 기능 |
|---|---|
| st.sidebar | 화면 왼쪽에 별도의 입력 영역 구성 |
| st.columns() | 화면을 여러 개의 열로 분할 |
| st.tabs() | 탭을 이용한 화면 구성 |
| st.expander() | 펼치거나 접을 수 있는 영역 구성 |
| st.container() | 여러 컴포넌트를 하나의 영역으로 구성 |
| st.set_page_config() | 페이지 제목, 화면 너비 등의 설정 |

![p.22 그림 2](images/Lv2.ML.Streamlit_p22_2v.png)

## p.23 Python 실습 – 대시보드 레이아웃

```python
import streamlit as st
st.set_page_config(layout="wide")
st.title("데이터 분석 대시보드")
period = st.sidebar.selectbox(
    "예측 기간",
    [1, 3, 6, 12]
)
col1, col2, col3 = st.columns(3)
col1.metric("방문자 수", 10000)
col2.metric("구매 고객 수", 900)
col3.metric("구매 전환율", "9%")
tab1, tab2 = st.tabs(["데이터", "분석 결과"])
with tab1:
    st.write("원본 데이터 표시 영역")
with tab2:
    st.write("분석 결과 표시 영역")
with st.expander("상세 설명"):
    st.write("분석 방법 및 모델 설명")
```

![p.23 그림 2](images/Lv2.ML.Streamlit_p23_2v.png)

## p.24 데이터 분석 웹앱 실습 – CSV 파일 업로드 / 데이터 확인

- **파일 업로드(File Upload)**
  - ✓ 사용자가 자신의 컴퓨터에 저장된 파일을 웹 애플리케이션으로 전달하는 기능
  - ✓ `st.file_uploader()`를 통해 구현

![p.24 그림 2](images/Lv2.ML.Streamlit_p24_2v.png)

## p.25 CSV 파일 업로드 / 데이터 확인 코드

```python
import streamlit as st
import pandas as pd
st.title("CSV 데이터 분석")
uploaded_file = st.file_uploader(
    "CSV 파일을 업로드하세요",
    type=["csv"]
)
if uploaded_file is not None:
    df = pd.read_csv(uploaded_file)
    st.success("파일 업로드 완료")
    st.subheader("데이터 미리보기")
    st.dataframe(df.head())
    st.subheader("기초 통계량")
    st.dataframe(df.describe())
else:
    st.info("CSV 파일을 업로드하세요.")
```

- ex, AirPassengers.csv 파일 업로드

![p.25 그림 2](images/Lv2.ML.Streamlit_p25_2v.png)

## p.26 CSV 파일 업로드 코드 설명

(코드는 p.25와 같음)

| 코드 | 설명 |
|---|---|
| st.file_uploader() | 사용자가 파일 선택 → 업로드할 수 있는 화면 제공 |
| type=["csv"] | 업로드 가능한 파일 형식 지정 |
| uploaded_file | 업로드된 파일 객체 |
| if uploaded_file is not None | 파일이 업로드되었는지 확인 |
| pd.read_csv(uploaded_file) | 업로드된 파일을 DataFrame으로 변환 |

- ✓ 파일 업로드 기능을 활용하여 특정 데이터에만 의존하지 않고 사용자가 제공하는 데이터를 분석하는 웹앱 구현 가능
- ✓ but … 분석 기능에서 요구하는 컬럼과 데이터 유형이 일치하는지는 별도로 확인, 검증 필요

## p.27 AirPassengers 실습 – 데이터셋 소개

- **AirPassengers 데이터셋**: 1949년 1월부터 1960년 12월까지의 월별 국제선 항공 승객 수를 기록한 대표적인 시계열 데이터셋

| 항목 | 내용 |
|---|---|
| 데이터 수 | 144개 |
| 관측 기간 | 1949.01 ~ 1960.12 |
| 관측 주기 | 월 단위 |
| 데이터 특성 | 증가 추세 및 계절성 |
| 분석 목적 | 미래 항공 승객 수 예측 |

| 컬럼 | 의미 |
|---|---|
| Unnamed: 0 | 행 번호 |
| time | 데이터 관측 시점 |
| value | 해당 월의 항공 승객 수(천 명) |

- time 예시: 1949.000000, 1949.083333, 1949.166667, 1949.250000, 1949.333333

![p.27 그림 2](images/Lv2.ML.Streamlit_p27_2v.png)

## p.28 AirPassengers 실습 – 데이터 전처리 및 시각화

```python
def preprocess(data):
    year = data["time"].astype(int)
    month = (
        (data["time"] - year) * 12
    ).round().astype(int) + 1
    data["date"] = pd.to_datetime({
        "year": year,
        "month": month,
        "day": 1
    })
    data = data[["date", "value"]]
    data = data.sort_values("date")
    data = data.set_index("date")
    return data.asfreq("MS")
```

**날짜 변환**

| 단계 | 설명 |
|---|---|
| 연도 계산 | time의 정수 부분 추출 |
| 월 계산 | 소수 부분에 12를 곱하여 월 계산 |
| 날짜 생성 | 연도, 월, 일을 조합 |
| 컬럼 선택 | date와 value만 남김 |
| 인덱스 설정 | date를 DataFrame의 인덱스로 설정 |
| asfreq("MS") | 매월 첫째 날을 기준으로 월간 관측 주기 설정 |

- 원본 데이터: 연도와 소수 부분으로 표현
- 변환 데이터: 날짜 인덱스를 사용하는 시계열 데이터

![p.28 그림 3](images/Lv2.ML.Streamlit_p28_3v.png)

## p.29 Streamlit과 연결

```python
if uploaded_file is not None:
    raw_data = pd.read_csv(uploaded_file)
    data = preprocess(raw_data)
    st.subheader("시계열 데이터")
    st.dataframe(data)
    st.subheader("월별 항공 승객 수")
    st.line_chart(data["value"])
```

- 시간의 흐름에 따른 장기적인 증가 추세와 반복적인 계절 패턴 확인

![p.29 그림 2](images/Lv2.ML.Streamlit_p29_2v.png)

## p.30 Streamlit 리뷰

| 개념 | 설명 |
|---|---|
| Streamlit | Python 기반의 데이터 분석 및 AI 웹앱 구현 프레임워크 |
| Client / Server | 사용자 화면과 Python 실행 환경 |
| Component | 웹 화면을 구성하는 요소 |
| Widget | 사용자 입력을 받는 UI 요소 |
| Rerun | 사용자 입력에 따른 스크립트 재실행 |
| Layout | 웹 화면의 구성 요소 배치 |
| Session State | 재실행 과정에서 사용자별 상태 유지 |
| Caching | 반복적인 연산 방지 및 결과 재사용 |
| Deployment | 웹앱을 다른 사용자가 이용할 수 있도록 제공 |

## p.31 Streamlit 리뷰 (그림)

![p.31 그림 2](images/Lv2.ML.Streamlit_p31_2v.png)

## p.32 실습 과제 – 시계열 데이터 예측 웹앱 완성하기

**구현 기능**

| 기능 | 사용 도구 |
|---|---|
| 사용자 파일 업로드 | st.file_uploader() |
| 시계열 데이터 전처리 | Pandas |
| 분석 지표 표시 | st.metric() |
| 원본 데이터 확인 | st.dataframe() |
| 시계열 데이터 시각화 | st.line_chart() |
| 예측 기간 선택 | st.selectbox() |
| 예측 모델 학습 | ARIMA |
| 실제값 및 예측값 시각화 | Matplotlib |
| 예측 결과 다운로드 | st.download_button() |
| 예측 결과 유지 | st.session_state |

**웹앱 화면 구성**

![p.32 그림 2](images/Lv2.ML.Streamlit_p32_2v.png)

![p.32 그림 4](images/Lv2.ML.Streamlit_p32_4v.png)

## p.33 실습 과제 – 추가 구현 기능

| 추가 구현 기능 | 사용 도구 |
|---|---|
| ✓ 웹앱의 제목과 설명 변경 | st.title(), st.write() |
| ✓ 평균, 최솟값, 최댓값을 화면에 출력 | st.metric() |
| ✓ 원본 데이터와 기초 통계량을 별도 탭에 출력 | st.tabs() |
| ✓ 사용자가 ARIMA의 p, d, q 값을 선택하도록 구현 | st.number_input() |
| ✓ 실제 데이터의 특정 기간만 선택하여 시각화 | st.date_input() |
| ✓ 예측 결과 및 그래프 다운로드 기능 구현 | st.download_button() |
| ✓ ARIMA와 SARIMA 모델의 예측 결과 비교 | 모델 선택 위젯 |
