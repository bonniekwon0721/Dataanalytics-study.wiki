29/APR/2024

---

# 35. 날짜 데이터 EDA 1 - 데이터 살펴보기

## Import

```python
import pandas as pd
import numpy as np
```

## Data

```python
file_path = './data/grandhyattjeju_reviews.csv'
raw_data = pd.read_csv(file_path)
raw_data.head()
```

```python
raw_data.info()
```

## EDA

```python
df = raw_data.copy()
```

```python
df.describe(include='all').T
# 모든 것을 볼 수 있다.
```

# 36. 날짜 데이터 EDA  2 - 데이터 재구조화

## 날짜가 현제 타입이 string으로 되어있어 분석을 진행하기 어렵다. 분석을 수월하게 하기 위해 데이터 타입을 변경해줍니다.

### 리뷰 날짜

```python
print(df['리뷰 날짜'][0])
```

```python
df['리뷰 날짜'] = pd.to_datetime(df['리뷰 날짜'],format='%Y년 %m월 %d일')
df.head(1)
```

```python
df['리뷰 날짜']
```

이렇게 날짜의 데이터 타입을 String에서 datetype으로 변경 시 여러가지 구문을 통해 값을 측정하기가 수월하다. 아래는 예시.

```python
df['리뷰 날짜'].min()
```

```python
review_date_mask = (df['리뷰 날짜'] >= '2022-01-01') & (df['리뷰 날짜'] <= '2022-12-31')
df[review_date_mask].describe()
```

```python
# 리뷰 날짜의 요일을 알아보기
df['리뷰 작성 요일'] = df['리뷰 날짜'].dt.day_name().str.slice(0,3)
df.head(1)
```

```python
df['리뷰 작성 요일'].value_counts()
```

### 숙박 날짜

```python
print(df['숙박 날짜'][0])
```

```python
df['숙박 날짜'] = pd.to_datetime(df['숙박 날짜'], format='%Y년 %m월').dt.to_period('M') # 이렇게 하면 day 쪽 정보가 1 로 나오는 것이 사라지고 Month 까지만 표시된다.
```

```python
df.head()
```

# 37. 날짜 데이터 EDA  3 - 데이터 분석하기

## 숙박 날짜에서 월 부분만 추출하여 보겠습니다.

```python
# datetype에서 월 부분만 추출하기
df['숙박월'] = df['숙박 날짜'].dt.month
df.head(1)
```

```python
df['숙박월'].value_counts().sort_index()
```

```python
month_avg_rating = df.groupby('숙박월').mean(numeric_only=True) # 여기서 numeric_only=True 를 설정하게 되면 groupby 의 숫자열만 선택이 된다.
month_avg_rating.sort_values(by='종합 평점')
```

## 앞으로도 평점관련 분석을 많이 진행할 것이기 때문에 평점만 따로 담는 리스트를 생성합니다.

### Variables & Function

```python
# 앞으로도 평점관련 분석을 많이 할것이기 때문에 평점만 따로 담는 리스트를 생성합니다.
RATING_COLS = ['종합 평점','가격','장소','침대의 퀄리티','객실','청결도','서비스']
```

### 여행 유형

```python
df.groupby('여행 유형')[RATING_COLS].agg(['mean']).T
```

# 38. 이론 - NPS (Net Promoter Score)

## NPS 정의

### Net Promoter Score

: 순 고객 추천 지수

기존의 고객 만족 점수는 실제 우리 브랜드를 만족하는지에 대한 판단을 하기 어렵다고 판단하여 내놓은 다른 대안이다. 고객의 로열티라는게, 고객의 평점과 고객의 행동간에는 상관 관계가 낮다. 고객이 점수를 높게 준다고 해서 다음번에 꼭 찾아오는것은 아니더라는 의견에 의한 대안.

우리 브랜드가 얼마나 건강한지에 대한 지표로도 사용하고 있다.

## NPS 개념

- 1-6점: 비추천 고객
- 7-8점: 중립 고객
- 9-10점: 추천 고객

## 추천지수 ≠ 만족도. 그럼에도 소개하는 이유

### 트립 어드바이저 제공 데이터에는 “추천지수”가 없다???

현업이었다면 추천지수가 이미 있을 가능성이 매우 높다.

우리 회사가 얼마나 잘하고 있는지, 얼마나 고객이 우리 브랜드를 사랑하는지를 보는 것이기 때문에!

### 고객 만족조 조사의 고질적인 문제점

많은 사람들이 조사에 응하지 않고, 그냥 5점을 주고 말거나 한다.

1-3점을 준 사람들의 숫자를 응용하면 중요한 인사이트를 얻을 수 있다.

## NPS 개념을 접목한 이유

### “부정적인 리뷰”의 기준을 무엇으로 잡을 것인가?

## NPS 점수 평가 방법
도메인에 따라서 NPS점수 기준이 약간은 상이할 수 있다.

# 39. 이론 - Seaborn 라이브러리

## Python 데이터 시각화 라이브러리

- Matplotlib

세부적 제어가 가능하지만 커스터마이징 하는데 힘들다.

정적인 이미지 시각화

- Seaborn

커스터마이징 옵션은 제한적이다.

샘플 데이터셋을 제공한다. 

정적인 이미지 시각화

- Plotly

인터랙티브 웹 기반 시각화 라이브러리 ⇒ 상호 작용 가능한 시각화를 생성

## Seaborn 라이브러리

http://seaborn.pydata.org/api.html

## Seaborn 사용하기

### 1. 설치

```python
pip install seaborn
```

### 2. Import

```python
import seaborn as sns
```

### 3. Plot

```python
plt.figure(figsize=(8,4))
sns.histplot(data, bins=20, color='purple', kde=True)
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Seaborn Histogram')
plt.show()
```

### Seaborn 에서 제공하는 샘플 데이터 사용하기

https://github.com/mwaskom/seaborn-data

```python
df = sns.load_dataset('iris')
```

### Plot 그리는 방법

- 판다스 데이터프레임을 data파라미터에 전달하고, 데이터의 열 이름을 문자열로 x,y파라미터에 전달
- 판다스 데이터프레임의 열(시리즈)를 직접 x,y 파라미터에 전달

# 40. 월별 NPS 계산

## NPS

- 1,2,3점: 비 추천자 (Detractor)
- 4점: 중립 (Passive)
- 5점: 추천자 (Promoter)

```python
# NPS 기준으로 리뷰를 평점을 나누는 함수 만들기
def classify_nps(score):
    if score <= 3:
        return 'Detractor'
    elif score == 4:
        return 'Passive'
    else:
        return 'Promoter'
```

```python
df['NPS_Category'] = df['종합 평점'].apply(classify_nps)
df.head(1)
```

```python
df['NPS_Category'].value_counts(normalize=True)
```

```python
# 월별 리뷰 긍정 중립 부정을 알아보기 위해 groupby 하고 unstack 한다.
nps_counts = df.groupby(['숙박 날짜','NPS_Category']).size().unstack().fillna(0)
nps_counts['Total'] = nps_counts.sum(axis=1) # 긍정 중립 부정의 총 합을 구한다.
nps_counts['NPS_Score'] = (((nps_counts['Promoter'] - nps_counts['Detractor'])/nps_counts['Total']) * 100).astype(int) # NPS 스코어 계산 법.
nps_counts
```

# 41. Seaborn으로 월별 NPS 시각화 해보기

## EDA - Visualization

### NPS

```python
plt.figure(figsize=(12,6))
nps_counts['Date_String'] = nps_counts.index.strftime('%Y-%m') # seaborn 은 날짜형태의 데이터 타입을 받을 수 없다. 날짜 형태의 인덱스를 스트링 형태로 바꾸어야 함. 
sns.lineplot(x=nps_counts['Date_String'], y=nps_counts['NPS_Score'], marker='o', color='red') 
plt.title('월별 NPS점수')
plt.xlabel('년-월')
plt.xticks(rotation=45)
plt.ylabel('NPS점수')
plt.ylim(-100,100)
plt.grid(axis='both',linestyle='--')
plt.show()
```

# 42. 월별 종합/세부 평점 평균값 추이

## 세부 평점 항목과 ‘종합 평점’의 월별 평균값 시각화

```python
df.groupby('숙박 날짜')[RATING_COLS].mean().reset_index()
```

```python
# 평점의 변화 - 시계열

monthly_avg_rating_df = df.groupby('숙박 날짜')[RATING_COLS].mean().reset_index()
monthly_avg_rating_df['숙박 날짜'] = monthly_avg_rating_df['숙박 날짜'].astype(str)

plt.figure(figsize=(14,8))

for col in RATING_COLS:
    sns.lineplot(data=monthly_avg_rating_df, x='숙박 날짜', y=col, label=col)
plt.xlabel('숙박 날짜(년-월)')
plt.ylabel('평균 세부 평점')
plt.title('월별 종합/세부 평점의 변화')
plt.legend(title='평점 항목')
plt.xticks(rotation=45)
plt.show()
```

# 43. 월별  전체/부정적 리뷰 수 패턴 파악 1

## 월별 전체/부정적 리뷰수 패턴 파악

```python
# 그래프를 그리기 위한 데이터 준비
monthly_review_df = df.groupby('숙박 날짜').agg(
    전체_리뷰_수 = pd.NamedAgg(column='리뷰ID', aggfunc='count'),
    부정적_리뷰_수 = pd.NamedAgg(column='종합 평점', aggfunc=lambda x:(x <= 3).sum())
).reset_index()
monthly_review_df
```

```python
monthly_review_df['숙박 날짜'] = monthly_review_df['숙박 날짜'].astype(str)

plt.figure(figsize=(14,8))
sns.lineplot(data=monthly_review_df, x='숙박 날짜', y='전체_리뷰_수', label='전체 리뷰 수',marker='o')
sns.lineplot(data=monthly_review_df, x='숙박 날짜', y='부정적_리뷰_수', label='부정적 리뷰 수',marker='o')

plt.xticks(rotation=45)
plt.xlabel('숙박 날짜(년-월)')
plt.ylabel('리뷰 수')
plt.title('월별 리뷰 추이')
plt.show()
```

# 44. 월별 전체/부정적 리뷰 수 패턴 파악 2

### 윗 두개 데이터를 정규화 시켜보려고 한다. (그래프 추세 비교를 수월하게 하기 위하여)

- 데이터의 가장 작은 값 0, 큰 값 1로 조정한다.

```python
monthly_review_df['전체_리뷰_수_정규화'] = (monthly_review_df['전체_리뷰_수'] - monthly_review_df['전체_리뷰_수'].min()) / (monthly_review_df['전체_리뷰_수'].max() - monthly_review_df['전체_리뷰_수'].min())
monthly_review_df['부정적_리뷰_수_정규화'] = (monthly_review_df['부정적_리뷰_수'] - monthly_review_df['부정적_리뷰_수'].min()) / (monthly_review_df['부정적_리뷰_수'].max() - monthly_review_df['부정적_리뷰_수'].min())
monthly_review_df
```

```python
plt.figure(figsize=(14,8))
sns.lineplot(data=monthly_review_df, x='숙박 날짜', y='전체_리뷰_수_정규화', label='전체 리뷰 수_정규화',marker='o')
sns.lineplot(data=monthly_review_df, x='숙박 날짜', y='부정적_리뷰_수_정규화', label='부정적 리뷰 수_정규화',marker='o')

plt.xticks(rotation=45)
plt.xlabel('숙박 날짜(년-월)')
plt.ylabel('리뷰 수')
plt.title('월별 리뷰 추이')
plt.show()

# 데이터를 정규화해서 비교해보면 두 열이 양의 상관관계를 가지는지, 음의 상관관계를 가지는지를 비교하기가 수월하다.
```

# 45. 부정적 리뷰 세부 평점 항목의 월별 평균값 추이

## 부정적 리뷰에 대한 세부 평점 항목의 월별 평균값 시각화

```python
detractor_review_df = df[df['NPS_Category']=='Detractor']
monthly_avg_detractor_review_df = detractor_review_df.groupby('숙박 날짜')[RATING_COLS].mean().reset_index()
monthly_avg_detractor_review_df
```

```python
monthly_avg_detractor_review_df['숙박 날짜'] = monthly_avg_detractor_review_df['숙박 날짜'].astype(str)

plt.figure(figsize=(14,8))
for col in RATING_COLS:
    sns.lineplot(data=monthly_avg_detractor_review_df, x='숙박 날짜', y=col, label=col)
plt.xlabel('숙박 날짜 (년-월)')
plt.ylabel('평균 평점')
plt.title('부정적 리뷰의 월별 세부 평점 변화 (평균)') 
plt.xticks(rotation=45)  
plt.legend(title='평점 항목',loc='upper left')
plt.show()
```

# 46. 부정적 리뷰 종합/세부 평점 항목들 간의 상관관계

## 부정적 리부에서의 각 세부 평점 항목과 종합 평점간의 상관계수

[피어슨 상관 계수]

두 변수간의 선형 상관 관계의 강도와 방향을 측정한 수치

- 1: 완벽한 양의 선형 상관관계
- 0: 선형 상관 관계 없음
- -1: 완벽한 음의 선형 상관관계

```python
corr_matrix = detractor_review_df[RATING_COLS].corr()
corr_matrix
```

```python
plt.figure(figsize=(8,6))
sns.heatmap(corr_matrix, cmap='coolwarm', vmin=-1, vmax=1, annot=True, cbar_kws={'label':'상관계수'})
plt.title('부정적 리뷰에서의 세부 평점 및 종합 평점 간의 상관관계')
plt.yticks(rotation=45)
plt.show()
```

# 47. 호텔 리뷰 데이터 분석 결과

## 무엇을 더 할 수 있을까?

### 기타 내/외부 데이터와 결합하여 추가분석

- 객실 점유율, 투입 인원, 날씨(기온, 강수량) 등 => 다음 종합 평점 하락 시점 예측
    
    ⇒ 추가 액션 플랜 제시
    

### 서비스 문제?

추가 협업 : HR => 내부 직원 턴오버/신규 입사자 교육 기간 등등 서비스에 기점을 둔 데이터와 비교

### 청결도 문제?

추가 협업: 하우스키핑 => 외주업체 인원 배치/비용 데이터 추가 수집 및 분석

### 객실 문제?

추가 협업: 시설부/하우스키핑 => 객실 하자 발생 빈도수 + 리스크 분석/관리


# Chapter05

# 2. 공공데이터포털에서 데이터 수집

## 공공데이터 포털에서 검색하여 데이터 수집

1. 사이트 접속

https://www.data.go.kr/

2. 검색: ‘서울시 관서별 5대 범죄’

3. 데이터 다운로드

4. 파일이름 수정: 한글 없이, 특수문자 없이, 공백 없이

# 3. 데이터 분석 준비

1. 시작전 필요한 도구 (라이브러리, 패키지) 설치

```python
!pip install koreanize_matplotlib
```

1. 설치 후, 라이브러리 불러오기

```python
import pandas as pd # 파이썬에서 쓰는 데이터 분석 도구 (엑셀)
import numpy as np # 파이썬에서 쓰는 수치 연산 도구
import matplotlib.pyplot as plt # 파이썬 시각화 도구
import seaborn as sns
import koreanize_matplotlib # 파이썬 시각화 도구 한글 지원 도구

# 시각화 결과를 jupyter notebook 내부에 출력
%matplotlib inline
%config InlineBackend.figure_format = 'retina' # 시각화 그래프 고해상도 출력 옵션 
```

1. 데이터 불러오기

```python
# 셀 추가하는 단축키는 'b'
# 데이터 불러오기
seoul_crime_data = '/content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/Chapter5/data/seoul_crime_2021 .csv'
crime_raw_data = pd.read_csv(seoul_crime_data, encoding='euc-kr')
```

# 4. 데이터 클리닝

- null, nan, NaN, None
- 누락 데이터
- 의미 없는 데이터 확인 후 처리

```python
# 데이터의 전반적인 요약된 정보 확인
crime_raw_data.info()
```

```python
crime_raw_data.head()
```

```python
crime_raw_data.tail()
```

```python
# 죄종 컬럼에서 한 번이라도 등장한 값이 어떤게 있는지 확인
crime_raw_data['죄종'].unique()
```

```python
# '성범죄'로 데이터 통일
crime_raw_data['죄종'] = crime_raw_data['죄종'].replace(['강간,추행','강간'], '성범죄')
crime_raw_data['죄종']
```

```python
# 다시 데이터 확인
crime_raw_data['죄종'].unique()
```

```python
crime_raw_data.head(1)
```

```python
# NaN 값이 있는 열 삭제
crime_raw_data.dropna(axis=1, inplace=True)
```

```python
# 데이터 클리닝 후 요약 정보 다시 확인
crime_raw_data.info()
```

---

*Studied from 제로베이스 데이터 스쿨*
