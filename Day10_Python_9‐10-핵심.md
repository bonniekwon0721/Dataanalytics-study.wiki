# 🎯 Q1~Q20 (Day10에서는 Q15부터 진행 함)

### **데이터 전처리 및 필터링**

- **데이터의 시간 정보 처리 및 변환**:
    - **`ep_one['ct'] = pd.to_datetime(ep_one['ct'])`** 및 **`video['ct'] = pd.to_datetime(video['ct'])`** 코드는 'ct' 열의 데이터를 datetime 객체로 변환합니다. 이는 시간 관련 연산을 가능하게 하며, 데이터 필터링 및 정렬에 필수적입니다.
- **특정 조건에 따른 데이터 필터링**:
    - **`ep_one[ (ep_one.ct.diff(1) >=datetime.timedelta(minutes=20)) | (ep_one.ct.diff(1) <=datetime.timedelta(minutes=5)) ]`** 코드는 'ep_one' 데이터프레임에서 수집 간격이 5분 이하 또는 20분 이상인 데이터를 필터링합니다. 이는 데이터의 수집 주기가 일정하지 않은 구간을 식별하기 위해 사용됩니다.

### **데이터 집계 및 변환**

- **각 에피소드의 시작 날짜 추출**:
    - **`start_date = video.sort_values(['ct', 'videoname']).drop_duplicates('videoname')[['ct','videoname']]`** 코드는 각 비디오 에피소드의 첫 출현을 기반으로 시작 날짜를 결정합니다. 이는 에피소드별 첫 데이터 포인트를 사용하여 시작 날짜를 추출하기 위한 과정입니다.
- **조회수 기반 정렬 및 싫어요/좋아요 비율 계산**:
    - **`answer = video.loc[video['time'] == 21].sort_values(by=['videoname', 'ct']).drop_duplicates('videoname')`** 및 **`target['ratio'] =target['dislikecnt'] / target['likecnt']`** 코드는 특정 조건(예: 시간)에 맞는 데이터를 정렬하고, 비디오마다 싫어요와 좋아요의 비율을 계산합니다. 이는 데이터를 분석하여 인사이트를 도출하는 데 사용됩니다.

### **특정 시간 범위 내 데이터 분석**

- **특정 시간대의 조회수 증가량 계산**:
    - **`target = video.loc[(pd.to_datetime(video["ct"]) >= start) & (pd.to_datetime(video["ct"]) <= end)]`** 및 **`answer = target[['videoname','viewcnt']].groupby("videoname").agg(check)`** 코드는 주어진 시간 범위 내에서 각 에피소드별 조회수의 증가량을 계산합니다. 이는 특정 기간 동안의 조회수 변화를 분석하기 위해 사용됩니다.

### **중복 데이터 처리**

- **중복 데이터 식별**:
    - **`answer = video[video.index.isin(set(video.index) - set(video.drop_duplicates().index))]`** 코드는 데이터프레임 내에서 중복된 데이터를 식별합니다. 이는 데이터의 정확성을 보장하기 위해 중복을 제거하거나 중복 데이터를 분석하는 데 사용됩니다.

# 🎯 Q21~Q40

### 데이터 집계 및 정렬

- **국가별 골 득점수 상위 5개 국가**:
    - `result = df.groupby('Country', as_index=False)['Goals'].sum().sort_values(by=['Goals'],ascending=False).head()` 코드는 각 국가별로 골 득점수의 합을 계산하고, 상위 5개 국가를 내림차순으로 정렬하여 출력합니다.
- **골득점을 한 선수가 가장 많은 나라 상위 5개**:
    - `result = df.groupby('Country').size().sort_values(ascending=False).head(5)` 코드는 각 국가별 골을 득점한 선수의 수를 계산하여, 상위 5개 국가를 내림차순으로 정렬하여 출력합니다.

### 데이터 필터링 및 변환

- **년도 표기가 4자리 숫자로 안된 케이스 식별**:
    - `df['yearLst'] = df.Years.str.split('-')`와 같은 코드를 사용하여 년도 형식이 잘못된 데이터를 식별합니다.
- **대여일자별 데이터 수 및 최대값 출력**:
    - `result = df['대여일자'].value_counts().sort_index().to_frame()` 코드는 대여일자별 데이터 수를 계산하고, 가장 많은 데이터가 있는 날짜를 출력합니다.

### 요일별, 시간대별 데이터 분석

- **요일별 이용 횟수 집계**:
    - `df['day_name'] = df['대여일자'].dt.day_name()` 코드는 날짜를 요일로 변환하고, 요일별 이용 횟수를 집계합니다.
- **요일별 가장 많이 이용한 대여소 식별**:
    - `result = df.groupby(['day_name','대여소번호']).size().to_frame('size')` 코드를 사용하여 요일별로 가장 많이 이용한 대여소를 식별합니다.

### 연령대별 분석

- **나이대별 대여구분 코드 비율 계산**:
    - `daily = df[df.대여구분코드.isin(['일일권','일일권(비회원)'])]` 코드는 나이대별로 일일권 사용 비율을 계산합니다.
- **나이대별 이동거리 평균 계산**:
    - `result = df[['연령대코드','이동거리']].groupby(['연령대코드']).mean()` 코드는 나이대별 이동거리의 평균을 계산합니다.

### 특정 조건에 맞는 데이터 추출 및 분석

- **이동거리 평균 이상의 데이터 추출 및 표준편차 계산**:
    - `result =df[df.이동거리 >= df.이동거리.mean()].이동거리.std()` 코드는 이동거리가 평균 이상인 데이터를 추출하고, 이동거리의 표준편차를 계산합니다.
- **성별에 따른 이동거리 평균 계산**:
    - `df['sex'] = df['성별'].map(lambda x: '남' if x in ['M', 'm'] else '여')` 코드는 남성과 여성의 이동거리 평균을 계산합니다.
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
    - 여름철 이화동과 수영동 기온 비교(Q81), 최대 강수량 시간대 비교(Q82).
        
        ```python
        # Q81
        summer = df.loc[df.time.dt.month.isin([6,7,8])]
        answer = len(summer.loc[summer['이화동기온'] > summer['수영동기온']])
        # Q82
        answer1 = df.loc[df['이화동강수']==df['이화동강수'].max()].time.values
        answer2 = df.loc[df['수영동강수']==df['수영동강수'].max()].time.values
        
        ```
        
2. **고객 이탈 분석**
    - 남성 이탈이 가장 많은 국가 및 이탈 인원(Q83), 카드 소유 및 활성 멤버의 평균 나이(Q84).
        
        ```python
        # Q83
        answer = df.loc[df.Gender=='Male'].groupby(['Geography'])['Exited'].sum().sort_values(ascending=False).head(1)
        # Q84
        answer = df.loc[(df.HasCrCard==1) & (df.IsActiveMember==1)].Age.mean()
        
        ```
        
3. **통계 분석**
    - 연간 보험료의 상위 및 하위 10% 값 차이(Q88), 성별 및 차량 연령에 따른 평균 연간 보험료(Q89).
        
        ```python
        # Q88
        answer = df[(df['Vehicle_Age']=='> 2 Years') & (df['Annual_Premium'] >= df['Annual_Premium'].median())]['Vintage'].mean()
        # Q89
        meandf = df.groupby(['Gender','Vehicle_Age'],as_index = False)['Annual_Premium'].mean()
        
        ```
        
4. **상관관계 및 중요도 분석**
    - 랜덤 포레스트를 통한 변수 중요도(Q96), 품질 등급별 상관관계 분석(Q91).
        
        ```python
        # Q96
        ml = RandomForestRegressor()
        ml.fit(x,y)
        result=pd.DataFrame({'importance':ml.feature_importances_}, x.columns).sort_values('importance',ascending=False)
        # Q91
        cordf = df.loc[df['price_range']==3].corr().unstack().sort_values(ascending=False)
        
        ```
        
5. **건강 데이터 분석**
    - 비만도 분석 및 남녀 비율(Q87), 혈압차 분석(Q86).
        
        ```python
        # Q87
        df['비만']=df['허리둘레']/df['신장(5Cm단위)']
        data = df.loc[df['비만']>=0.58].성별코드.value_counts()
        # Q86
        df['혈압차'] =df['수축기혈압'] -df['이완기혈압']
        
        ```
        
6. **연령대별 분석**
    - 연령대별 Na_to_K값의 평균(Q98), 연령대 코드별 혈압차의 분산 분석(Q86).

# **🎯 Q101~Q114**

### 데이터 분석 및 처리

- **평균 계산 및 비교**
    - **Q101:** `df.loc[df.model.isin(df.model.value_counts().index[:3])].groupby('model')['price'].mean()`
        - 상위 3개 모델의 `price` 평균을 계산합니다.
    - **Q104:** `round(df[df.Tm =='TOR'].Age.mean(),4)`
        - TOR 팀의 평균 나이를 소수점 네 번째 자리까지 반올림합니다.
    - **Q107 & Q108:** `df.groupby('Pos')['PTS'].mean()`
        - 각 포지션별로 경기당 평균 득점수의 평균을 구합니다.
    - **Q110:** `df[(df.Tm =='MIA') & (df.Pos.isin(['C','PF']))].MP.mean()`
        - MIA 팀에서 C 또는 PF 포지션을 가진 선수의 MP 평균을 구합니다.
    - **Q111:** `df[df.G >= df.G.mean()*1.5]['3P'].mean()`
        - G의 평균값의 1.5배 이상인 데이터들의 3P 평균을 구합니다.
- **가장 많이 등장하는 값 탐색**
    - **Q105:** `df[df.Age==df.Age.min()].Pos.value_counts().index[0]`
        - 최소 나이를 가진 선수들 중 가장 많이 등장하는 포지션을 찾습니다.
    - **Q106:** `df['Player'].str.split().str[0].str.lower().value_counts().index[0]`
        - 선수 이름에서 가장 많이 등장하는 첫 번째 이름을 탐색합니다.

### 그룹화 및 집계

- **그룹별 평균 계산**
    - **Q109:** `df.sort_values(['Tm','G']).groupby('Tm').tail(1).G.mean()`
        - 각 팀별로 가장 높은 G 값을 가진 선수들의 평균 G 값을 구합니다.
    - **Q114:** `df.groupby('Pos')['MP'].mean()`
        - 각 포지션별로 MP의 평균을 계산합니다.

### 특정 조건 매칭 및 변환

- **날짜 및 문자열 처리**
    - **Q103:** `df.groupby(df['Date'].dt.strftime('%Y-%m')).mean()`
        - 날짜를 연도와 월로 포맷하여 그룹화한 후 평균을 계산합니다.

### 조건부 로직 적용

- **평균 이상/이하 분류 및 비교**
    - **Q112:** `df[df.Age >= df.Age.mean()].G.mean() - df[df.Age < df.Age.mean()].G.mean()`
        - 나이가 평균 이상인 그룹과 평균 미만인 그룹 간의 G 값 평균 차이를 계산합니다.


---

*Studied from 제로베이스 데이터 스쿨*