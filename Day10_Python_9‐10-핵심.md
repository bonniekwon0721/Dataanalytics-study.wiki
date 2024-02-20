20/FEB/2024

---

# 🎯 Q1~Q20 (Day10에서는 Q15부터 진행 함)

### **데이터 전처리 및 필터링**

- **데이터의 시간 정보 처리 및 변환**:
- **특정 조건에 따른 데이터 필터링**:

### **데이터 집계 및 변환**

- **각 에피소드의 시작 날짜 추출**:
- **조회수 기반 정렬 및 싫어요/좋아요 비율 계산**:

### **특정 시간 범위 내 데이터 분석**

- **특정 시간대의 조회수 증가량 계산**:

### **중복 데이터 처리**

- **중복 데이터 식별**:

# 🎯 Q21~Q40

이 코드들은 데이터 처리 및 분석 작업에 사용되며, 주요 기능별로 묶어 요약하겠습니다.

### 데이터 집계 및 정렬

- **국가별 골 득점수 상위 5개 국가**:
- **골득점을 한 선수가 가장 많은 나라 상위 5개**:

### 데이터 필터링 및 변환

- **년도 표기가 4자리 숫자로 안된 케이스 식별**:
- **대여일자별 데이터 수 및 최대값 출력**:

### 요일별, 시간대별 데이터 분석

- **요일별 이용 횟수 집계**:
- **요일별 가장 많이 이용한 대여소 식별**:

### 연령대별 분석

- **나이대별 대여구분 코드 비율 계산**:
- **나이대별 이동거리 평균 계산**:

### 특정 조건에 맞는 데이터 추출 및 분석

- **이동거리 평균 이상의 데이터 추출 및 표준편차 계산**:
- **성별에 따른 이동거리 평균 계산**:

# 🎯 Q41~Q60

### 데이터 필터링 및 평균 계산

- **Q41**: 특정 랭킹의 국가들의 행복 점수 평균 계산

```python
result = df[df.행복랭킹 == 10]['점수'].mean()

```

- `df[df.행복랭킹 == 10]`: 행복랭킹이 10인 국가들을 필터링합니다.
- `['점수'].mean()`: 필터링된 국가들의 행복 점수 평균을 계산합니다.
- **Q42**: 각 연도별 행복랭킹 50위 이내 국가들의 행복 점수 평균 계산

```python
result = df[df.행복랭킹 <= 50][['년도', '점수']].groupby('년도').mean()

```

- `df[df.행복랭킹 <= 50]`: 행복랭킹이 50위 이내인 국가들을 필터링합니다.
- `groupby('년도').mean()`: 연도별로 그룹화한 후, 각 그룹의 행복 점수 평균을 계산합니다.

### 상관 계수 계산

- **Q43**: 2018년 데이터의 '행복 점수'와 '부패에 대한 인식' 간 상관계수 계산

```python
result = df[df.년도 == 2018][['점수', '부패에 대한인식']].corr().iloc[0, 1]

```

- `df[df.년도 == 2018]`: 2018년 데이터를 필터링합니다.
- `[['점수', '부패에 대한인식']].corr()`: 필터링된 데이터에서 두 변수 간의 상관계수를 계산합니다.

### 데이터 변화 감지

- **Q44**: 랭킹 변화가 없는 나라의 수 계산

```python
result = len(df[['행복랭킹', '나라명']]) - len(df[['행복랭킹', '나라명']].drop_duplicates())

```

- `drop_duplicates()`: 중복된 나라명과 행복랭킹 조합을 제거합니다.
- **Q49**: 한 해는 50위 이내였다가 다음 해 50위 밖으로 밀려난 나라의 수 계산

```python
result = set(df[(df.년도 == 2018) & (df.행복랭킹 <= 50)].나라명) - set(df[(df.년도 == 2019) & (df.행복랭킹 <= 50)].나라명)

```

- `set()`: 집합 연산을 사용해 두 연도 간의 차이를 계산합니다.
- **Q50**: 년도별 행복점수가 가장 많이 증가한 나라 계산

```python
df2 = df[df.나라명.isin(target)].reset_index(drop=True)
df2.loc[df2['년도'] == 2018, '점수'] *= -1
result = df2.groupby('나라명').sum()['점수'].sort_values().iloc[-1]

```

- `isin(target)`: 특정 조건을 만족하는 나라만 필터링합니다.
- `groupby('나라명').sum()['점수']`: 나라별로 점수의 변화량을 계산합니다.

### 날짜 및 시간 데이터 처리

- **Q51**: 월별 데이터 수 계산

```python
df['DateTime'] = pd.to_datetime(df['DateTime'])
result = df['DateTime'].dt.month.value_counts().sort_index()

```

- `pd.to_datetime()`: 문자열을 날짜/시간 객체로 변환합니다.
- `dt.month`: 날짜/시간 객체에서 월 정보를 추출합니다.

### 조건부 데이터 처리

- **Q54**: 에너지 소비량에 따른 습도의 평균 계산

```python
result = df[df['Zone 1 Power Consumption'] > df['Zone 2 Power Consumption']].Humidity.mean()

```

- 조건(`Zone 1 Power Consumption` > `Zone 2 Power Consumption`)에 따라 데이터를 필터링하고, 해당 데이터의 `Humidity` 평균을 계산합니다.

### 상관 관계 분석 및 피벗 테이블

- **Q55**: 변수 간 상관 관계 분석

```python
result = df.iloc[:, -3:].corr()

```

- `iloc[:, -3:]`: 데이터프레임의 마지막 세 열을 선택합니다.
- `corr()`: 선택된 열들 간의 상관 계수를 계산합니다.

### 정렬 및 선택

- **Q59 & Q60**: 특정 조건에 따른 데이터 정렬 후 선택

```python
result = df[df.Temperature >= df.Temperature.mean()].sort_values('Temperature').Humidity.values[3]

```

- `sort_values('Temperature')`: 온도를 기준으로 데이터를 정렬합니다.
- `Humidity.values[3]`: 정렬된 데이터에서 4번째 `Humidity` 값을 선택합니다.

이러한 코드 분석 및 요약을 통해 각 질문에 대한 코드의 기능과 목적을 보다 구체적으로 이해할 수 있습니다.

# 🎯 Q61~Q80

### 전설의 포켓몬과 일반 포켓몬 비교

- **전설의 포켓몬과 일반 포켓몬의 HP 평균 비교(Q61)**:

```python
target = df.groupby('Legendary')['HP'].mean()
result = target[True] - target[False]

```

`groupby('Legendary')`를 통해 포켓몬을 전설 여부에 따라 그룹화하고, 각 그룹의 `HP` 평균을 계산하여 비교합니다.

### 주속성(Type 1)별 분석

- **주속성 별 평균 HP 계산(Q68)**:

```python
average_hp_by_type = df.groupby('Type 1')['HP'].mean().sort_values(ascending=False)

```

`groupby('Type 1')`을 사용하여 포켓몬을 주속성(`Type 1`)별로 그룹화하고, 각 그룹의 `HP` 평균을 계산한 후 내림차순으로 정렬합니다.

### 세대별 공격력 비교

- **세대별 공격력 상위 3개 데이터의 평균(Q66)**:

```python
result = df.sort_values(['Generation', 'Attack']).groupby('Generation').head(3).Attack.mean()

```

데이터를 세대(`Generation`)와 공격력(`Attack`) 기준으로 정렬한 후, 각 세대별로 상위 3개 데이터의 `Attack` 평균을 계산합니다.

### 조건부 필터링

- **부속성(Type 2) 유무에 따른 포켓몬 수 계산(Q70)**:

```python
count_no_secondary_type = df['Type 2'].isna().sum()

```

`Type 2` 열에서 결측값의 수를 계산하여 부속성이 없는 포켓몬의 수를 파악합니다.

### 상관계수 및 통계 계산

- **변수 간 상관 관계 분석(Q65)**:

```python
correlation = df[['HP', 'Attack', 'Defense', 'Sp. Atk', 'Sp. Def', 'Speed']].corr()

```

선택된 스탯들 간의 상관계수를 계산하여 변수 간의 관계를 탐색합니다.

### 데이터 변환 및 새로운 특성 생성

- **BMI 계산 및 새 컬럼 추가(Q77)**:

```python
df['bmi'] = df['체중 : kg'] / (df['신장 : cm']/100) ** 2
average_bmi_male = df[df['측정회원성별'] == 'M']['bmi'].mean()

```

몸무게와 키를 이용해 BMI를 계산하고, 이를 새로운 컬럼 `bmi`로 추가한 뒤, 남성의 평균 BMI를 계산합니다.

### 정렬 및 순위 선정

- **Temperature 기준 정렬 후 4번째 행의 Humidity 값 조회(Q59)**:

```python
fourth_humidity = df[df['Temperature'] >= df['Temperature'].mean()].sort_values('Temperature')['Humidity'].iloc[3]

```

`Temperature`의 평균 이상인 데이터를 `Temperature` 기준으로 정렬하고, 정렬된 데이터의 네 번째 `Humidity` 값을 조회합니다.

이렇게 각 코드는 특정 데이터 처리 작업을 수행하며, 판다스 라이브러리의 다양한 기능(`groupby`, `sort_values`, `isna`, `mean`, `corr` 등)을 활용하여 데이터 분석을 진행합니다.

# **🎯 Q81~Q100**

### 데이터 처리 및 분석 요약

1. **기온 및 강수량 비교**
1. **고객 이탈 분석**
1. **통계 분석**
1. **상관관계 및 중요도 분석**
1. **건강 데이터 분석**
1. **연령대별 분석**

# **🎯 Q101~Q114**

### 데이터 분석 및 처리

- **평균 계산 및 비교**
- **가장 많이 등장하는 값 탐색**

### 그룹화 및 집계

- **그룹별 평균 계산**

### 특정 조건 매칭 및 변환

- **날짜 및 문자열 처리**

### 조건부 로직 적용

- **평균 이상/이하 분류 및 비교**

---

*Studied from 제로베이스 데이터 스쿨*