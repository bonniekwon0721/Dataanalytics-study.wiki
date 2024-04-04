04/APR/2024

---

# Chapter1

# 1. 개발언어 사용자 분석을 통한 업계 트렌드 파악

### 개발 언어 트렌드가 왜 중요할까?

- 최신 라이브러리로 효율적 작업 가능
- 간편한 문법으로 빠르게 데이터를 처리할 수 있다.

### Stack Overflow

전세계 개발자들이 사용하는 커뮤니티

>> 우리는 이곳의 데이터를 활용하여 분석을 진행해보려고 합니다.

# 2. 데이터셋 살펴보기

개발자들의 서베이에 대한 데이터 셋

# 3. 이론 - EDA (탐색적 데이터 분석)

### Confirmatory Data Analysis

확증 데이터 분석
: 가설을 세우고 데이터를 사용하여 통계적으로 검증하는 것

### Exploratory Data Analysis

탐색적 데이터 분석
: 데이터에서 새로운 것을 발견해내는 것

1. 데이터 탐색 : 데이터셋의 크기, 구성, 변수 유형등을 파악. > 데이터의 전반적 구조를 이해, 사용할 분석 기법 결정
2. 데이터 전처리 : 데이터 정규화, 타입 변환 등
3. 결측치와 이상치 처리
4. 시각화
5. 상관 관계 분석
6. 통계적 가설 검정

데이터를 알기위해 하는 모든 행동들이 EDA!

조금 지루할 수 있지만 데이터를 분석하는 과정이기 때문에 EDA를 꼼꼼하게 해보자.

# 4. 데이터 불러오기 - read_csv, cols

### Imports

```python
import pandas as pd
import numpy as np
```

### Data

```python
file_path = './data/survey_results_public.csv'
raw_data = pd.read_csv(file_path)
raw_data
```
```python
raw_data.info()
```

# 5. 탐색을 위한 데이터 전처리 1 - drop, info, describe

### EDA

```python
# raw_data라는 데이터프레임에서 다음의 columns를 'filtered_raw'라는 데이터 프레임에 담는 구문 
columns = ["ResponseId", "MainBranch", "Age", "Employment", "RemoteWork", "EdLevel", "YearsCodePro", "DevType", "Country", "Currency", "CompTotal", "LanguageHaveWorkedWith", "WorkExp", "Industry"]

# 수정된 columns 리스트를 사용하여 필요한 열만 선택합니다.
filtered_raw = raw_data[columns]

filtered_raw
```

```python
df = filtered_raw.copy()
df
```

첫번째 열은 진짜 데이터가 아닌거같아서 지우겠음

```python
df = df.drop(index=0).reset_index(drop=True)
df.head()
```

```python
df.info()
# 컬럼을 하나하나 살펴보면서 그 컬럼의 결측치를 어떻게 다룰지 확인하겠음.
```

❤️ ROUND를 사용하지 않고도 소수점을 애초에 간추리는 구문

```python
# 숫자를 볼때 소수점이 너무 길면 보기 힘드니, 간추리겠음.
pd.set_option('display.float_format','{:,.2f}'.format) 
```

```python
df.describe()
```

최대값이 이상해서 평균과 표준편차 다 이상하다. 나중에 처리하자.

```python
df.describe(include=object) # 문자형 데이터도 살펴보자.
```

```python
df.describe(include=object).T # 문자형 데이터도 살펴보자.
# 이렇게 보면 좀 더 편하다.
```

# 6. 탐색을 위한 데이터 전처리 2 - MainBranch, Age

## 우리의 목적은 현직 개발자분들이 어떤 언어를 사용하는지와 어떤 언어를 사용하는 분들이 돈을 좀 많이 버시는지에 관한 이야기다.

## MainBranch

```python
df['MainBranch'].value_counts()
```

```python
# 값 이름이 너무 기니, 변수에 담아서 응용하도록 하겠습니다.
PRO_DEV = 'I am a developer by profession'
SEMI_DEV = 'I am not primarily a developer, but I write code sometimes as part of my work/studies'
EX_DEV = 'I used to be a developer by profession, but no longer am'

# targetBranch 정의
targetBranch = [PRO_DEV,SEMI_DEV,EX_DEV]
```

```python
# targetBranch 안에 들어간 MainBranch 들만 보기
devs_df = df[df['MainBranch'].isin(targetBranch)]
devs_df
```

```python
devs_df['MainBranch'].value_counts()
devs_df.info() 
```

## Age

```python
df['Age'].value_counts()
# 이 데이터를 더 만지지는 않아도 될 것 같다.
```

```python
# 아까 개발자들로 구성된 데이터만 뽑은 devs_df와 얼마나 차이가 나나 보자.
display(df['Age'].value_counts(normalize=True))   # normalize=True 는 각 값의 구성 비율을 보여준다.
display(devs_df['Age'].value_counts(normalize=True))
```

더 만질 필요 없을 것 같다. 구성 비율이 거의 비슷하다.

# 7. 탐색을 위한 데이터 전처리 3 - Employment (1)

## Employment

```python
devs_df['Employment'].value_counts()
# 중복값을 선택할 수 있었어서 값이 아까 이상하게 나왔었다.
```

```python
# Employment 열에 NaN 값이 있는지 확인
devs_df['Employment'].hasnans
```

```python
devs_df['Employment'].describe()
# 전체데이터 대비 NaN 값이 40~~ 개 밖에 되지 않음으로 해당 값을 삭제해준다.
```

```python
# 하나의 열에 중복으로 선택된 답에 대한 값을 나눠줍시다.
devs_df['Employment'].dropna().str.split(';')
```

```python
# 나눈 값을 split_employment_lists에 담고
split_employment_lists = devs_df['Employment'].dropna().str.split(';')

# 중복값들을 펴주겠습니다.
flatten_employment_list = [val for sublist in split_employment_lists for val in sublist]
flatten_employment_list
```

```python
# 쫙 펴준 value들의 Unique 한 값을 봅시다.
unique_values = set(flatten_employment_list)
unique_values
```

```python
# 한번이라도 더 사용할 구문들은 function 으로 만들어두자.

def get_flattened_list(nested_series):
    split_lists = nested_series.dropna().str.split(';')
    return [val for sublist in split_lists for val in sublist]

def get_unique_values(nested_seeries):
    flattened_list = get_flattened_list(nested_series)
    unique_values = set(flattened_list)
    return list(unique_values)
```

# 8. 탐색을 위한 데이터 전처리 4 - Employment (2)

### **요것은 위에 만든 함수를 응용한 구문입니다.**

```python

flattened_employment_list = get_flattened_list(devs_df['Employment'])

unique_values = get_unique_values(devs_df['Employment'])
unique_values
```

```python
pd.Series(flattened_employment_list).value_counts()
# 실무자의 데이터를 보고싶기때문에 제외해야할 데이터가 좀 있을 것 같다.
```

```python
devs_df = devs_df.dropna(subset='Employment')
devs_df
# na를 지워줄건데, 'Employment'열에서만 지울거야
```

```python
# 현직 개발자들만 보기.

"Employed, full-time"
"Independent contractor, freelancer, or self-employed"
"Employed, part-time"
```

```python
# True or False 형태를 반환해주는 Boolean 형태의 Series가 나올것이다

employment_condition1 = devs_df['Employment'].str.contains("Employed, full-time")
employment_condition2 = devs_df['Employment'].str.contains("Independent contractor, freelancer, or self-employed")
employment_condition3 = devs_df['Employment'].str.contains("Employed, part-time")
```

```python
# employment_condition의 3개 중 하나라도 들어가면 원하는 데이터라고 보겠다.
devs_df[employment_condition1|employment_condition2|employment_condition3]
```

```python
devs_df[employment_condition1|employment_condition2|employment_condition3].info()
```

데이터가 몇천개 날라갔지만 여전히 원하는 데이터들만 있기때문에 연연하지 않는다.

```python
devs_df = devs_df[employment_condition1|employment_condition2|employment_condition3]
devs_df.info()
```

# 9. 탐색을 위한 데이터 전처리 5

## RemoteWork

```python
# NaN 값까지 합쳐서 RemoteWork 열을 보겠습니다.

devs_df['RemoteWork'].value_counts(dropna=False)
```

```python
# 각 카운츠의 비율을 보겠습니다.

devs_df['RemoteWork'].value_counts(normalize=True, dropna=False)
```

```python
# RemoteWork열의 na를 드롭하겠습니다.

devs_df = devs_df.dropna(subset='RemoteWork')
devs_df.info()
```

## EdLevel

```python
devs_df['EdLevel'].value_counts(dropna=False)
# 요 값은 na 값이 없네요.
```

## YearsCodePro

```python
devs_df['YearsCodePro'].value_counts(dropna=False)
# 값을 죽 살펴보니, 숫자도 있고 문자도 있고 심상치가 않습니다.
```

```python
devs_df['YearsCodePro'].unique()
# 문자형도 있고 정수형도 있는 열입니다.
# 요 열을 문자형으로 두는것보단 수치형으로 변환하는것이 좋겠습니다.
```

```python
# 'Less than 1 year'는 '0.5'로, 'More than 50 years'는 '51'의 스트링 값으로 일단 변환하고 유니크한 값을 보겠습니다.

devs_df['YearsCodePro'].replace({'Less than 1 year':'0.5','More than 50 years':'51'}).unique()
```

```python
# 변환된 값을 원본데이터에 심어주고, 데이터형을 숫자형으로 변환하겠습니다.

devs_df['YearsCodePro'] = devs_df['YearsCodePro'].replace({'Less than 1 year':'0.5','More than 50 years':'51'})
devs_df['YearsCodePro'] = pd.to_numeric(devs_df['YearsCodePro']).astype('float')
```

```python
devs_df['YearsCodePro'].unique()
```

결측치는 아직 처리하지 않겠습니다. 아직열이 얼마나 유용할지 확신이 서지 않기 때문에.

## DevType

```python
devs_df['DevType'].value_counts()
# 데이터가 잘 준비된 것 같다.
```

```python
# NaN 값이 있나요?

devs_df['DevType'].hasnans
```

```
devs_df['DevType'].isna().value_counts()

# 이 열의 NaN 값은 처리를 해주도록 하겠습니다.
```

```python
# 결측치를 처리하고 데이터 인포를 보겠다.

devs_df.dropna(subset='DevType', inplace=True)
devs_df.info()
```

---

*Studied from 제로베이스 데이터 스쿨*

