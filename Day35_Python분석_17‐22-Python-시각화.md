07/APR/2024

---

# 35. 데이터 시각화 17 - 언어별 연봉 분포 (1)

## 언어별 연봉 분포

```python
merged_df[merged_df['LanguageHaveWorkedWith']=='Python'][COMP_KRW]
```

```python
unique_langs = merged_df['LanguageHaveWorkedWith'].dropna().unique()
```

```python
plt. figure(figsize=standard_figsize)

plt.boxplot([merged_df[merged_df['LanguageHaveWorkedWith']==lang][COMP_KRW] for lang in unique_langs]
            ,vert=False
            ,showfliers=False
            ,showmeans=True
            ,meanline=True
            ,labels=unique_langs)
# showfliers: Outlier값 제외. 
# vert=False: 가로로 누운 박스플롯 생성
# showmeans=Ture 와 meanline=True : 중간값 라인 생성

plt.show()
```

- 상세 정보
    
    이 코드는 Python에서 matplotlib 라이브러리를 사용하여 다양한 프로그래밍 언어별 연봉 데이터를 가로로 누운 박스 플롯으로 시각화하는 방법을 보여줍니다. 박스 플롯은 데이터의 분포를 요약하여 표시하는 데 유용한 시각적 도구입니다. 여기서는 특정 데이터프레임(`merged_df`)에서 각 프로그래밍 언어(`LanguageHaveWorkedWith` 열 참조)별로 연봉(`COMP_KRW` 열 참조)의 분포를 보여주고 있습니다.
    
    설명된 코드의 핵심 부분을 단계별로 살펴보겠습니다:
    
    1. `plt.figure(figsize=standard_figsize)`: 그래프의 크기를 설정합니다. 여기서 `standard_figsize`는 그래프의 크기를 정의하는 튜플이어야 합니다. 예를 들어, `(10, 8)`은 가로 10인치, 세로 8인치 크기의 그래프를 만듭니다.
    2. `plt.boxplot(...)`: 박스 플롯을 생성하는 부분입니다. 여기서 중요한 옵션들이 사용되었습니다:
        - `[merged_df[merged_df['LanguageHaveWorkedWith']==lang][COMP_KRW] for lang in unique_langs]`: 각 프로그래밍 언어별로 연봉 데이터를 리스트의 형태로 준비합니다. `unique_langs`는 분석 대상인 고유 언어 목록을 포함합니다.
        - `vert=False`: 박스 플롯을 가로로 표시합니다.
        - `showfliers=False`: 이상치(아주 높거나 낮은 값)를 그래프에서 제외합니다.
        - `showmeans=True`와 `meanline=True`: 평균값을 나타내는 선을 그래프에 표시합니다.
        - `labels=unique_langs`: 각 박스 플롯에 대한 라벨을 프로그래밍 언어 목록으로 지정합니다.
    3. `plt.show()`: 최종적으로 생성된 그래프를 화면에 표시합니다.
    
    이 코드는 데이터 분석에서 매우 유용하게 사용될 수 있습니다. 프로그래밍 언어별 연봉 분포를 시각화함으로써 어떤 언어가 더 높은 연봉 범위를 보이는지, 연봉 분포의 차이가 어느 정도인지 등을 한눈에 파악할 수 있습니다.
    
    비효율적인 부분이나 개선할 점을 찾기 위해서는 주어진 코드의 컨텍스트를 더 자세히 알아야 하겠지만, 일반적으로 이 코드는 깔끔하고 효율적인 데이터 시각화를 위한 좋은 예시로 보입니다. 만약 `unique_langs`에 많은 언어가 포함되어 있어서 그래프가 지나치게 복잡해진다면, 상위 N개 언어만 시각화하는 것으로 제한하거나, 연봉의 중앙값이나 평균값에 따라 언어를 그룹화하여 간소화할 수 있습니다.

# 36. 데이터 시각화 18 - 언어별 연봉 분포 (2)

### 윗 그래프를 조금 더 이쁘게 만들자

```python
plt. figure(figsize=standard_figsize)

# 박스 플롯 생성 및 box 변수에 할당
box = plt.boxplot([merged_df[merged_df['LanguageHaveWorkedWith'] == lang][COMP_KRW] for lang in unique_langs],
                  vert=False,
                  showfliers=False, # outlier 값을 False로해서 없에주는것이 좋다.
                  showmeans=True,
                  meanline=True,
                  labels=unique_langs,
                  patch_artist=True,  # 박스의 배경색 사용을 위해 필요
                  boxprops={'facecolor': 'teal'})

# 중앙값 선의 색상을 변경
plt.setp(box['medians'], color='white')

plt.setp(box['means'],color='yellow',linewidth=1)

plt.title('언어별 연봉 분포(KRW)',fontsize=15,fontweight='bold')
plt.xlabel('연봉(만원)',fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.ticklabel_format(style='plain',axis='x')

# 그래프 표시
plt.show()

```

# 37. 데이터 시각화 19 - 언어별 연봉 분포 (3)  함수화 작업

```python
# 언어별 연봉 분포 함수

def draw_salary_boxplot (df,target,title,ylabel,showfliers=False,figsize=standard_figsize):
    label_values = df[target].dropna().unique()
    plt.figure(figsize=figsize)
    box = plt.boxplot([df[df[target]==value][COMP_KRW] for value in label_values],
                        vert=False,
                        showfliers=showfliers, # outlier 값을 False로해서 없에주는것이 좋다.
                        showmeans=True,
                        meanline=True,
                        labels=label_values,
                        patch_artist=True,  # 박스의 배경색 사용을 위해 필요
                        boxprops={'facecolor': 'teal'})
                      
    # 중앙값 선의 색상을 변경
    plt.setp(box['medians'], color='white')

    plt.setp(box['means'],color='yellow',linewidth=1)

    plt.title(title,fontsize=15,fontweight='bold')
    plt.xlabel('연봉(만원)',fontweight='bold')
    plt.ylabel(ylabel,fontweight='bold')
    plt.ticklabel_format(style='plain',axis='x')

    # 그래프 표시
    plt.show()                  
```

```python
# 함수를 응용한 그래프 그리기
draw_salary_boxplot(df=merged_df,target='LanguageHaveWorkedWith',title='언어별 연봉 분포(KRW) - 이상치 제외',ylabel='개발언어')
```

# 38. 데이터 시각화 20 - 직군별 연봉 중간값

```python
merged_df.groupby('DevType')[COMP_KRW].median().sort_values(ascending=True).reset_index() #reset_index를 함으로써 하나의 데이터프레임이 된다.
```

```python
# 바로 함수에 넣어서 그래프를 만들어보자.

median_salary_by_devtype = merged_df.groupby('DevType')[COMP_KRW].median().sort_values(ascending=True).reset_index() #reset_index를 함으로써 하나의 데이터프레임이 된다.

draw_median_salary_barh(df=median_salary_by_devtype,target='DevType',title='개발 직군별 연봉 중간값',ylabel='개발 직군')
```

# 39. 데이터 시각화 21 - 직군별 연봉 분포

```python
draw_salary_boxplot(df=merged_df,target='DevType',title='직군별 연봉 분포(KRW)',ylabel='개발 직군',showfliers=False)
```

# Chapter2

# 3. 이론 - Pandas 소개

## Pandas 소개 및 실습

pandas를 pd라는 별칭으로 import

- 값만 뽑아서 list로
- 데이터를 직접 만든다.
- dict자료구조를 데이터 프레임으로 만들수 도 있다.
- 기초 함수도 지원한다.
- 기존에 없던 새로운 컬럼도 추가 가능
- 결측치 처리

# 4. 실습 - Pandas 소개

## Import Pandas

```python
import pandas as pd
```

## Make DataFrame

```python
# 실습에 사용할 데이터를 dict 자료구조로 만들어줍니다.
data = {
    'Name': ['John', 'Alice', 'Bob', 'Emily', 'David'],
    'Math': [85, 78, 92, 88, 79],
    'Science': [90, 82, 95, 79, 88],
    'History': [78, 85, 88, 92, 76]
}
```

```python
df=pd.DataFrame(data)
display(df)
```

```python
df.info()
```

## Try various function

```python
df.columns
```

```python
# 슬라이싱을 활용해서 원하는 컬럼만 남길 수 있습니다.
subjects = df.columns[1:]
subjects
# 1열부터의 열을 가져온다.
```

```python
# loop를 돌면서 각 데이터프레임의 컬럼별 정보를 확인해보려고 한다.

for subject in subjects:
  print(subject)
  print(df[subject]) # 데이터프레임[컬럼] -> 원하는 컬럼만 추출합니다.
  print(f'{subject} 평균: {df[subject].mean()}')
  print()
```

```python
import numpy as np

df['English'] = [99, np.nan, 93, np.nan, 87]
```

```python
df.info()
```

```python
display(df)
```

```python
df.isna() # 결측치를 확인한다.
```

```python
df.isna().sum() # 결측치의 합을 확인한다.
```

```python
df['English'].fillna(0,inplace=True) # inplace=True를 해야 원래 데이터프레임에 반영이됩니다.
display(df)
```

```python
# English 열의 데이터 타입도 변경한다.
df['English'] = df['English'].astype('int64')
df.info()
```

```python
subjects = df.columns[1:]
```

```python
display(df)
```

```python
# describe()를 이용해서 수치형 값들의 기초통계값을 쉽게 알아낼 수 있습니다.
df.describe()
```

```python
# Math 컬럼의 최대값은?
df['Math'].max()
```

```python
# loc는 Math 열의 최대값을 가진 모든 열의 값을 가져와라
df.loc[df['Math'].idxmax()]
```

```python
# axis가 0이면 열을 기준으로 각 과목의 평균을 구합니다.
df[subjects].mean(axis=0)
```

```python
# axis가 1이면 행을 기준으로 각 과목의 평균을 구합니다.
# 각 학생의 평균을 알고싶을때는 이렇게!
df['Average'] = df[subjects].mean(axis=1)
display(df)
```

```python
df.sort_values(by='Average',ascending=False) # ascending=False 는 내림차순
```

```python
# 특정 조건에 만족하는 데이터 뽑기.
df[df['Math'] > 80]
```

```python
# 여러개의 조건에 만족하는 데이터 뽑기.

df[(df['Math'] < 80) & (df['English'] >80)]
```

# 5. 이론 - 데이터셋 살펴보기

## 데이터셋 탐색

### 사용할 테이블

- competition
    - competion_id
- clubs
    - club_id
    - domestic_competiton_id
- players
    - player_id
    - current_club_id
- player_valuations
    - player_id

### 우리가 해볼 것

- 데이터셋의 정보 확인
- 특정 컬럼 값만 호가인
- 결측치 확인
- 결측치 처리

# 6. 실습 - 데이터셋 살펴보기

## Import Data

```python
# ▶ Warnings 제거
import warnings
warnings.filterwarnings('ignore')

# ▶ Google drive mount or 폴더 클릭 후 구글드라이브 연결
from google.colab import drive
drive.mount('/content/drive')
```

```python
import pandas as pd

# 파일 경로 설정
players_path = '/content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/data/chap2/players.csv'
players_valuations_path = '/content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/data/chap2/player_valuations.csv'

# CSV 파일 읽어오기
players = pd.read_csv(players_path)
players_valuations = pd.read_csv(players_valuations_path)

```

## Dataset Information

```python
print(players.info())
```

```python
print(players_valuations.info())
```

```python
display(players.head())
display(players_valuations.head())
```

### 사용하지 않는 열은 지우려고 합니다

```python
print(players.columns)
print(players_valuations.columns)
```

```python
columns = ['player_id', 'first_name', 'last_name', 'name', 'last_season', 'current_club_id', 'player_code', 'country_of_birth', 'city_of_birth', 'country_of_citizenship', 'date_of_birth', 'sub_position', 'position']
players = players[columns]
```

### 결측치를 확인하겠습니다.

```python
print(players.isna().sum(), '\n') # \는 줄바꿈 기능을 한다.
print(players_valuations.isna().sum())
```

```python
players[players['country_of_citizenship'].isna()]
```

```python
players[players['date_of_birth'].isna()].head()
```

```python
#결측치가 많지 않음으로 모두 제거하겠습니다.

players.dropna(inplace=True)
print(players.isna().sum())
```

# 7. 이론 - 기초 통계 살펴보기

- 데이터를 count 해봅시다.
    - 함수를 하나 만들겠습니다.
- describe()의 파괴력!
- pandas에도 설정할 수 있는 option이 있습니다. 그런데 평균값이 이상합니다. 이때에 이상치를 추측해봐야 합니다.
- 몸값 평균치를 넘는 비율이 얼마나 될까?
    - 단 20%!

# 8. 실습 - 기초 통계 살펴보기

## Descriptive Statistics

```python
# 각 열의 유니크한 값을 찾는 함수
def count_value(df, column):
    count = len(df[column].unique())
    print(f'Total {column}: {count}')

# 보통은 데이터 프레임을 만들때 's'를 붙여서 복수형을 만들고, for문을 돌때는 단수형으로 해서 많이들 활용한다.
columns = ['player_id', 'current_club_id', 'country_of_citizenship']

for column in columns:
    count_value(players, column)

```

- 상세 설명
    
    이 코드 조각은 Pandas 데이터프레임에서 지정된 열들의 유니크한 값의 개수를 세는 함수 `count_value`와, 이 함수를 사용하여 여러 열에 대해 유니크한 값의 개수를 출력하는 방법을 보여줍니다. 함수와 반복문 사용 방식이 잘 설명되어 있어서, 각 열에서 유니크한 값의 개수를 효율적으로 파악할 수 있게 합니다. 코드의 주요 부분을 간단히 요약하면 다음과 같습니다:
    
    ### `count_value` 함수
    
    - **입력**: `df` (Pandas 데이터프레임), `column` (열 이름을 나타내는 문자열)
    - **기능**: 입력된 데이터프레임의 지정된 열에서 유니크한 값의 개수를 계산하고, 이를 출력합니다.
    - **출력**: 특정 열의 유니크한 값의 개수를 화면에 출력합니다.
    
    ### `for` 반복문
    
    - `columns` 리스트에 지정된 각 열 이름에 대해 `count_value` 함수를 호출합니다. 이때, 데이터프레임에서 해당 열의 유니크한 값의 개수를 출력합니다.
    
    이 접근 방식의 주요 장점은 다음과 같습니다:
    
    - **재사용 가능성**: `count_value` 함수를 정의함으로써, 어떤 데이터프레임의 어떤 열에 대해서든 유니크한 값의 개수를 쉽게 파악할 수 있습니다. 이는 코드의 재사용성과 유지보수성을 높여줍니다.
    - **확장성**: 새로운 열 이름을 `columns` 리스트에 추가하기만 하면, 추가된 열에 대해서도 유니크한 값의 개수를 쉽게 파악할 수 있습니다.
    - **가독성**: 코드의 구조가 명확하여, 다른 사람이 코드를 읽고 이해하기 쉽습니다. 함수의 목적과 `for` 반복문의 작동 방식이 직관적입니다.
    
    ### 개선 제안
    
    위 코드는 이미 잘 작성되어 있지만, 출력 형식을 더 유연하게 하고자 한다면, `count_value` 함수에서 결과값을 반환하도록 변경할 수 있습니다. 이렇게 하면, 필요에 따라 결과를 다양한 방식으로 활용할 수 있게 됩니다. 예를 들어:
    
    ```python
    def count_value(df, column):
        count = len(df[column].unique())
        return count  # 결과값을 반환
    
    for column in columns:
        unique_count = count_value(players, column)
        print(f'Total {column}: {unique_count}')
    
    ```
    
    이렇게 수정하면, 함수에서 계산된 값을 직접 받아서 다른 연산에 활용하거나, 다른 형태로 저장하는 등 더 다양한 작업을 할 수 있습니다.
    

```python
players_valuations.info()
#  몸값 데이터는 숫자로 되어 있다.
```

```python
players_valuations['market_value_in_eur'].describe()
```

```python
# 숫자 디스플레이 포멧을 좀 고치고 다시 describe해볼게요.
pd.options.display.float_format = '{:.3f}'.format
players_valuations['market_value_in_eur'].describe()
# 평균값이 굉장히 높은데 누가 어느만큼 높은지 볼래요.
# 표준편차 std의 값이 너무 높음으로 데이터의 분포가 굉장히 넓음을 알 수 있었습니다.
```

```python
players_valuations['market_value_in_eur'].mean()
```

```python
len(players_valuations[players_valuations['market_value_in_eur'] > mean_])
```

```python
len(players_valuations)
```

```python
mean_ = players_valuations['market_value_in_eur'].mean()
over_mean = len(players_valuations[players_valuations['market_value_in_eur'] > mean_])
total = len(players_valuations)

# 평균값 이상인 len을 전체 len 과 나누면 그들의 %를 알수 있겠죠
print(f"percentile of player over mean value: {over_mean/total*100:.2f}%")
```

# 9. 이론 - 데이터 프레임 원하는 형태로 가공하기

- 선수 데이터에 몸값을 추가해주자~
    - pd.merge()
- 나이 컬럼도 추가해주겠습니다.
    - apply, lanbda를 활용합니다~
- 연도 별 하나의 몸값 데이터만 남게끔
    - drop_duplicates(), 특히 keep 파라미터! (어떤 데이터를 남기겠냐 설정하는 파라미터)
- 마지막 컬럼 정리

# 10. 실습 - 데이터 프레임 원하는 형태로 가공하기

## Handling DataFrame

```python
# 데이터 프레임 merge 하기
# 기본은 inner join

players_with_val = pd.merge(players, players_valuations, on="player_id")
players_with_val[players_with_val['last_name'] == 'Son'].tail()
```

### lambda

```python
add = lambda x, y: x + y
num_a = 5
num_b = 10

print(add(num_a,num_b))
```

### 다시 돌아와서

```python
players_with_val['dateyear'] = players_with_val['date'].apply(lambda x: int(x[:4]))
```

```python
players_with_val['age'] = players_with_val['dateyear'] - players_with_val['date_of_birth'].apply(lambda x: int(x[:4]))
```

```python
# 중복되는 것은 제거하겠습니다.
players_with_val.drop_duplicates(['player_id', 'dateyear'], keep='last', inplace=True)
players_with_val[players_with_val['last_name'] == 'Son']
```

```python
columns = [
    'player_id', 'current_club_id_y', 'first_name', 'last_name', 'name', 'last_season_x', 'country_of_citizenship', 'city_of_birth', 'position', 'sub_position', 'dateyear', 'age', 'market_value_in_eur']
players_with_val = players_with_val[columns]

# 열 이름이 지저분함으로 재 지정
players_with_val.rename(
    columns={
        "current_club_id_y": "Current_club_id",
        "last_season_x": "last_season"
    },
    inplace=True
)
players_with_val
```

```python
players_with_val['market_value_in_eur'].describe()
```

```python
players_with_val_2022 = players_with_val[(players_with_val['dateyear'] == 2022) & (players_with_val['last_season'] == 2022)]

players_with_val
```

```python
# 2022 년의 몸값 순위를 확인하겠습니다.

players_with_val_2022['market_value_in_eur'].rank(method='min', ascending=False)
```

```python
players_with_val_2022['market_value_rank'] = players_with_val_2022['market_value_in_eur'].rank(method='min', ascending=False)
```

- 상세 설명
    
    이 코드 라인은 `players_with_val_2022`라는 데이터프레임에 새로운 열을 추가하며, 그 열의 이름은 `market_value_rank`입니다. 새로 추가되는 이 열에는 `market_value_in_eur` 열에 저장된 시장 가치(유로 기준)의 순위가 저장됩니다. 여기서 사용되는 `rank` 메서드는 Pandas 라이브러리에 속한 메서드로, 데이터의 순위를 매기는 데 사용됩니다.
    
    `rank` 메서드에 대해 좀 더 자세히 알아보겠습니다:
    
    - `method='min'`: 같은 값을 가진 항목들에 대해 최소 순위를 부여합니다. 예를 들어, 같은 값이 두 번 나타나면 두 항목 모두 같은 순위를 받되, 그 순위는 해당 값들 중에서 가능한 최소의 순위가 됩니다.
    - `ascending=False`: 순위를 매길 때 큰 수부터 작은 수 순으로 순위를 매깁니다. 즉, 시장 가치가 가장 높은 플레이어가 가장 낮은 숫자의 순위(예: 1위)를 받게 됩니다.
    
    따라서, 이 코드는 각 플레이어의 시장 가치를 기준으로 순위를 매기고, 그 순위를 `market_value_rank`라는 새 열에 저장하는 작업을 수행합니다. 이렇게 순위를 매김으로써, 데이터 분석시 시장 가치가 높은 플레이어와 낮은 플레이어를 더 쉽게 식별할 수 있게 됩니다.
    
    예를 들어, `market_value_in_eur` 열에 [100, 150, 100]이라는 값이 있다면, `ascending=False` 옵션을 사용했기 때문에 가장 높은 값인 150에 대한 순위는 1이 됩니다. 나머지 두 값은 같으므로 `method='min'`에 따라 둘 다 최소 순위인 2를 받게 됩니다. 결과적으로 `market_value_rank` 열에는 [2, 1, 2]라는 순위가 저장됩니다.
    

```python
players_with_val_2022.sort_values(by= 'market_value_rank')
```

- 상세 설명
    
    이 코드는 `players_with_val_2022`라는 데이터프레임을 `market_value_rank` 열을 기준으로 정렬하는 작업을 수행합니다. `sort_values` 메서드는 Pandas 데이터프레임에서 특정 열의 값을 기준으로 데이터프레임의 행들을 정렬할 때 사용됩니다.
    
    기본적으로, `sort_values` 메서드는 오름차순으로 정렬을 수행합니다. 여기서는 `by='market_value_rank'` 파라미터를 통해 정렬의 기준을 'market_value_rank' 열로 지정하고 있으므로, 이 열의 값이 작은 순서(즉, 시장 가치 순위가 높은 순서)대로 데이터프레임의 행들이 정렬됩니다.
    
    ### 코드의 구조
    
    ```python
    players_with_val_2022.sort_values(by='market_value_rank')
    
    ```
    
    - `players_with_val_2022`: 정렬하고자 하는 데이터프레임입니다.
    - `sort_values()`: 데이터프레임의 행을 정렬하는 메서드입니다.
    - `by='market_value_rank'`: 정렬의 기준이 되는 열을 지정합니다. 여기서는 'market_value_rank' 열을 기준으로 합니다.
    
    ### 정렬 결과
    
    이 코드를 실행하면, 'market_value_rank' 열의 값이 작은 순서대로(즉, 시장 가치가 높은 플레이어부터 낮은 플레이어 순으로) 데이터프레임이 재배치됩니다. 결과적으로, 시장 가치 순위가 높은 플레이어들이 데이터프레임의 상단에 위치하게 됩니다.
    
    ### 추가적인 정보
    
    이 메서드를 그대로 사용하면 원본 데이터프레임은 변경되지 않습니다. 만약 정렬된 결과를 원본 데이터프레임에 반영하고 싶다면, `inplace=True` 파라미터를 추가해야 합니다. 또한, 내림차순으로 정렬하고 싶은 경우에는 `ascending=False` 파라미터를 사용할 수 있습니다. 하지만 여기서는 시장 가치 순위가 낮은 숫자일수록 높은 것을 의미하므로, 기본 설정인 오름차순 정렬이 적합합니다.
    

```python
# 손흥민 선수의 값을 확인해봅시다.

players_with_val_2022[players_with_val_2022['last_name'] == 'Son']
```

# 11. 이론 - Matplotlib 기초 - 8가지 기본 차트 그려보기

- 손쉽게 막대 차트와 라인 차트 완성!
- 산점도 그래프
- 파이 차트
- 히스토그램, 박스플롯, 바이올린 플롯, 히트맵

# 12. 실습 - Matplotlib 기초 1 - bar, line(plot), scatter, pie

## Import Matplotlib

```python
import matplotlib.pyplot as plt
```

## Make Data

```python
# Data for Bar chart
categories = ['Category 1', 'Category 2', 'Category 3', 'Category 4']
values = [30, 50, 25, 40]

# Data for Line chart
x_values = [1, 2, 3, 4, 5]
y_values = [10, 20, 15, 25, 30]
```

## Try various function

```python
plt.bar(categories, values)
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Bar Chart')
plt.show()
```

```python
plt.plot(x_values,y_values, marker='o', linestyle='-')
plt.xlabel('X Values')
plt.ylabel('Y Values')
plt.title('Line Chart')
plt.grid(True)
plt.show()
```

```python
import numpy as np

# Data for scatter plot
x_scatter = np.random.rand(50)
y_scatter = np.random.rand(50)
colors_scatter = np.random.rand(50)
sizes_scatter = np.random.randint(10, 100, 50)

# Data for pie chart
labels_pie = ['Category A', 'Category B', 'Category C', 'Category D']
sizes_pie = [30, 15, 25, 30]
```

```python
np.random.randint(10,100,5)
```

```python
# Create a scatter plot
plt.scatter(x_scatter, y_scatter, c=colors_scatter, s=sizes_scatter, alpha=0.7)
plt.xlabel('X Values')
plt.ylabel('Y Values')
plt.title('Scatter Plot')
plt.colorbar(label='Color Scale')
plt.show()
```

```python
plt.pie(sizes_pie, labels=labels_pie, autopct='%1.1f%%', startangle = 90)
plt.axis('equal')
plt.title('Pie Chart')

plt.show()
```

# 13. 실습 - Matplotlib 기초 2 -  histogram, boxplot, violin, heatmap

```python
# 1-4까지 랜덤으로 가져오는 for문
 [num for num in range(1,4)]
```

```python
# Data for histogram
data_histogram = np.random.randn(1000)

# Data for box plot
data_boxplot = [np.random.normal(0, std, 100) for std in range(1, 5)]

# Data for violin plot
data_violin = [np.random.normal(0, std, 100) for std in range(1, 5)]

# Data for heatmap
data_heatmap = np.random.rand(5, 5) # 5by5의 난수를 가져오겠다.

```

```python
plt.hist(data_histogram, bins=20, edgecolor='black')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Histogram')
plt.show()
```

```python
plt.boxplot(data_boxplot, labels=['Box 1', 'Box 2', 'Box 3', 'Box 4'])
plt.xlabel('Box Number')
plt.ylabel('Values')
plt.title('Box Plot')
plt.show()
```

```python
plt.violinplot(data_violin, showmedians=True)
plt.xlabel('Box Number')
plt.ylabel('Values')
plt.title('Box Plot')
plt.title('Violin Plot')
plt.xticks(np.arange(1,5), ['Seris1', 'Seris2', 'Seris3', 'Seris4'])
plt.show()
```

```python
plt.imshow(data_heatmap, cmap='coolwarm', interpolation='nearest')
plt.colorbar(label='Color Scale')
plt.title('Heatmap')
plt.show
```

# 14. 이론 - Matplotlib 심화

- 조건에 따라 색깔을 다르게~
- 이번에는 stack 형으로
- 아예 그룹에 따라서 표시하는 것도 가능!
- N개의 그래프를 한 figure에 그리는 것도 가능!
- plt.text함수를 통해 그래프에 텍스트를 삽입하는 것도 가능하다.
- 히트맵에 텍스트 넣기도~

# 15. 실습 - Matplotlib 심화

```python
# 조건에 따른 Bar 색상 지정이 가능하다.
color = ['blue' if value > 30 else 'orange' for value in values]

plt.bar(categories, values, color=color)
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Bar Chart')
plt.show()
```

```python
# Data for 'Stacked' Bar chart
categories_stacked = ['Category 1', 'Category 2', 'Category 3', 'Category 4']
values1_stacked = [15, 30, 25, 10]
values2_stacked = [10, 20, 30, 25]

plt.bar(categories_stacked, values1_stacked, label='Value 1', color='blue')
plt.bar(categories_stacked, values2_stacked, bottom=values1_stacked, label='Value 2', color='orange')
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Stacked Bar Chart')
plt.legend()
plt.show()
```

```python
x_grouped = np.arange(len(categories_stacked))
width = 0.3

plt.bar(x_grouped - width/2, values1_stacked, width=width, label='Value 1', color='blue')
plt.bar(x_grouped + width/2, values2_stacked, width=width, label='Value 2', color='orange')
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Stacked Bar Chart')
plt.xticks(x_grouped, categories_stacked)
plt.legend()
plt.show()
```

```python
plt.figure(figsize=(10,5))

plt.subplot(1, 2, 1) # 1행 2개열의 1번째
plt.bar(categories, values)
plt.xlabel('Categories')
plt.ylabel('Values')
plt.title('Bar Chart')

plt.subplot(1, 2, 2) # 1행 2개열의 2번째
plt.plot(x_values,y_values, marker='o', linestyle='-')
plt.xlabel('X Values')
plt.ylabel('Y Values')
plt.title('Line Chart')
plt.grid(True)

plt.tight_layout()
plt.show()
```

```python
plt.plot(x_values, y_values, marker='o', linestyle='-', color='blue')
plt.xlabel('X Values')
plt.ylabel('Y Values')
plt.title('Customized')
plt.legend(loc='upper left')
plt.title('Customized Line Chart')
plt.grid(True)
plt.xlim(0, 6)
plt.ylim(0, 35)
plt.xticks(np.arange(1, 6, step=1))
plt.yticks(np.arange(0, 36, step=5))
plt.axhline(y=20, color='red', linestyle='--', linewidth=2, label='Threshold')
plt.text(2.5, 22, 'Threshold', color='red', fontsize=12)

plt.show()
         
```

```python
# 히트맵에 글씨 넣기
plt.imshow(data_heatmap, cmap='coolwarm', interpolation='nearest')

for i in range(data_heatmap.shape[0]):
  for j in range(data_heatmap.shape[1]):
    plt.text(j, i, f'{data_heatmap[i, j]:.2f}', ha='center', va='center')

plt.colorbar(label='Color Scale')
plt.title('Heatmap with Annotations')
plt.show()
```

# 16. 이론 - 축구선수 몸 값 추이

- 몸값으로 그룹화 해서 분포를 살펴보니~
- 시간에 따른 몸 값의 변화 변화! 합계!
- 시간에 따른 몸 값의 변화 변화! 평균
- 연도 별 데이터 수
- 2013년 부터 2022년 까지의 데이터만 필터링한 후 subplot에 연도별로 boxplot!

# 17. 실습 - 축구선수 몸 값 추이

## Trend of football player’s value

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(8,6))
plt.boxplot(players_with_val['market_value_in_eur'])
plt.show()
```

```python
plt.figure(figsize=(8,6))

players_with_val.groupby('market_value_in_eur')['player_id'].count().plot()
plt.show()
```

```python
players_with_val.groupby('dateyear')['market_value_in_eur'].sum()
```

```python
sum_per_year = players_with_val.groupby('dateyear')['market_value_in_eur'].sum()
x = sum_per_year.index
y = sum_per_year.values

plt.figure(figsize=(8,6))
plt.plot(x,y)
plt.xticks(rotation=45)
plt.show()
```

```python
sum_per_year = players_with_val.groupby('dateyear')['market_value_in_eur'].max()
x = sum_per_year.index
y = sum_per_year.values

plt.figure(figsize=(8,6))
plt.plot(x,y)
plt.xticks(rotation=45)
plt.show()
# 시간의 흐름에따라 몸값은 우상향하고있는 트랜드를 보이고 있다.
```

```python
sum_per_year = players_with_val.groupby('dateyear')['market_value_in_eur'].mean()
x = sum_per_year.index
y = sum_per_year.values

plt.figure(figsize=(8,6))
plt.plot(x,y)
plt.xticks(rotation=45)
plt.show()
# 평균 트랜드를 보면 2005년에 선수들의 몸값이 크다고 보여진다.
```

```python
y = players_with_val.groupby('dateyear')['player_id'].count()

plt.figure(figsize=(8,6))
plt.bar(x, y)
plt.xticks(rotation=45)
plt.show()
```

```python
colors = ['blue' if count > 10000 else 'green' for count in y]

plt.figure(figsize=(8,6))
plt.bar(x, y, color=colors)
plt.xticks(rotation=45)
plt.show()
```

```
players_with_val[(players_with_val['dateyear'] >= 2013) & (players_with_val['dateyear'] < 2023)]

```

```python
players_with_val = players_with_val[(players_with_val['dateyear'] >= 2013) & (players_with_val['dateyear'] < 2023)]

```

```python
import numpy as np

axes = np.array([['ax1', 'ax2', 'ax3'], ['ax4', 'ax5', 'ax6']])
flat_axes = np.array(['ax1', 'ax2', 'ax3', 'ax4', 'ax5', 'ax6'])

print(axes)
print(flat_axes)
```

```python
years = sorted(players_with_val['dateyear'].unique())

num_plots = len(years)
num_rows = 4
num_cols = (num_plots + 3) // 4

fig, axes = plt.subplots(num_rows, num_cols, figsize=(12,8))

axes = axes.flatten()

for i, year in enumerate(years):
  market_values = players_with_val[players_with_val['dateyear'] == year]['market_value_in_eur'].values

  ax = axes[i]

  ax.boxplot(market_values)

  ax.set_title(year)

for j in range(num_plots, num_rows * num_cols):
  fig.delaxes(axes[j])

plt.tight_layout()

plt.show()
```

# 18. 이론 - 축구선수 몸 값과의 상관관계 - 나이

- 나이에 따른 몸값의 변화!
- 35세 이하의 데이터로만 다시 그래프 그리기
- 가장 몸값이 비싼 구간 Top 5
- 각 나이대 별로 가장 몸값이 비싼 선수는?

# 19. 실습 - 축구선수 몸 값과의 상관관계 - 나이

## **Correlation between Football Player's Value and Variables**

### **With Age**

```python
players_with_val.info()
```

```python
players_with_val.groupby('age')['market_value_in_eur'].mean()
```

```python
age_market_values = players_with_val.groupby('age')['market_value_in_eur'].mean()

plt.figure(figsize=(8,6))
age_market_values.plot(kind='bar')
plt.xlabel('Age')
plt.ylabel('Mean Market Value(EUR)')
plt.title('Mean Market Value by Age')
plt.xticks(rotation=45)
plt.show()
```

```python
display(players_with_val.groupby('age').count())
```

```python
# 나이에 조건을 추가한다.
filtered_data = players_with_val[players_with_val['age'] <= 35]

age_market_values = filtered_data.groupby('age')['market_value_in_eur'].mean()

plt.figure(figsize=(8,6))
age_market_values.plot(kind='bar')
plt.xlabel('Age')
plt.ylabel('Mean Market Value (EUR)')
plt.title('Mean Market Value by Age (Up to 35)')
plt.xticks(rotation=45)
plt.show()
```

```python
sorted_values = age_market_values.sort_values(ascending=False)

top_5_intervals = sorted_values.head(5).index

colors = ['blue' if age in top_5_intervals else 'green' for age in age_market_values.index]

plt.figure(figsize=(8,6))
age_market_values.plot(kind='bar', color=colors)
plt.xlabel('Age')
plt.ylabel('Mean Market Value(EUR)')
plt.title('Mean Market Value by Age')
plt.xticks(rotation=45)
plt.show()

# 어떤 구간에 몸값이 가장 높은지 알 수 있다.
```

```python
top_players = filtered_data.groupby('age').apply(lambda x: x.loc[x['market_value_in_eur'].idxmax()]['name'])

plt.figure(figsize=(8,6))
age_market_values.plot(kind='bar', color=colors)
plt.xlabel('Age')
plt.ylabel('Mean Market Value(EUR)')
plt.title('Mean Market Value by Age')

for i, value in enumerate(age_market_values):
    age = age_market_values.index[i]
    top_player = top_players[age]

    if age in sorted_values.head().index:
      plt.text(i, value, top_player, ha='center', va='bottom', color='black', fontweight='bold')
    else:
      plt.text(i, value, top_player, ha='center', va='bottom', color='black')

plt.xticks(rotation=45)
plt.show()

```

# 20. 이론 - 축구선수 몸 값과의 상관관계 - 포지션

- 어떤 포지션의 선수가 몸값이 비쌀까?
- 연도 별, 포지션별 몸값 추이도 볼까요?
- 연도 별 포지션 별 평균 몸값!
- 서브 포지션 별로는..?
- 글자 넣기 한번 더!

# 21. 실습 - 축구선수 몸 값과의 상관관계 - 포지션

### With Position

```python
position_market_values = players_with_val.groupby('position')['market_value_in_eur'].mean()

plt.figure(figsize=(8,6))
position_market_values.plot(kind='bar')
plt.xlabel('Position')
plt.ylabel('Mean Market Value EUR')
plt.title('Mean Market Value by Position')
plt.xticks(rotation=45)
plt.show()
```

```python
# 포지션별 연도별 몸값 추이
players_with_val.groupby(['position', 'dateyear'])['market_value_in_eur'].mean()
```

```python
position_market_values = players_with_val.groupby(['position', 'dateyear'])['market_value_in_eur'].mean()

position_market_values = position_market_values.reset_index()

plt.figure(figsize=(12, 8))
for position in position_market_values['position'].unique():
    position_data = position_market_values[position_market_values['position'] == position]
    plt.plot(position_data['dateyear'], position_data['market_value_in_eur'], label=position)

plt.xlabel('Year')
plt.ylabel('Mean Market Value (EUR)')
plt.title('Mean Market Value Trends by Position')
plt.legend()
plt.xticks(rotation=45)
plt.show()
```

```python

# subposition 까지 봐봅시다.
positions = players_with_val['position'].unique()

fig, axes = plt.subplots(len(positions), figsize=(10, 20))

for i, position in enumerate(positions):
    ax = axes[i]
    ax.set_title(position)

    position_data = players_with_val[players_with_val['position'] == position]
    sub_positions = position_data['sub_position'].unique()

    for sub_position in sub_positions:
        sub_position_data = position_data[position_data['sub_position'] == sub_position]
        sub_position_value = sub_position_data.groupby('dateyear')['market_value_in_eur'].mean()
        
        ax.plot(sub_position_value.index, sub_position_value.values, label=sub_position)

    ax.legend()

plt.tight_layout()
plt.show()

```

```python
# 이름까지 추가해봅시다

positions = players_with_val['position'].unique()

fig, axes = plt.subplots(len(positions), figsize=(10, 20))

for i, position in enumerate(positions):
    ax = axes[i]
    ax.set_title(position)

    position_data = players_with_val[players_with_val['position'] == position]
    sub_positions = position_data['sub_position'].unique()

    for sub_position in sub_positions:
        sub_position_data = position_data[position_data['sub_position'] == sub_position]
        sub_position_value = sub_position_data.groupby('dateyear')['market_value_in_eur'].mean()
        
        ax.plot(sub_position_value.index, sub_position_value.values, label=sub_position)
        
        top_players = sub_position_data.loc[sub_position_data.groupby('dateyear')['market_value_in_eur'].idxmax(), 'name']

        for year, player in zip(sub_position_value.index, top_players):
            ax.text(year, sub_position_value[year], player, ha='center', va='bottom') 

    ax.legend()

plt.tight_layout()
plt.show()

```

# 22. 이론 - 축구선수 몸 값과의 상관관계 - 출생지

- 국가 별로 얼마나 많은 선수를 배출했을까…?
- geopy 라이브러리 / plotly 라이브러리 / folium 라이브러리 사용하려고 합니다.
- geopy 라이브러리에서 위도 경도 값을 가져옵니다.
- 전국만 확인도 해보고 영국의 도시들만도 비교해보겠습니다.
- 마지막으로 애니메이션 효과까지

# 23. 실습 - 축구선수 몸 값과의 상관관계 - 출생지 (1)

### With Country

```python
country_player_counts = players_with_val.drop_duplicates('player_id')['country_of_citizenship'].value_counts()

country_player_counts.sort_values(ascending=False)

top_10_countries = country_player_counts.head(10)

plt.figure(figsize=(12, 8))
top_10_countries.plot(kind='bar')
plt.xlabel('Country of Citizenshop')
plt.ylabel('Number of Players')
plt.title('Number of players by Country of Citizenshiop (Top 10)')

for i, value in enumerate(top_10_countries):
    country = top_10_countries.index[i]
    plt.text(i, value, str(value), ha='center', va='bottom')

plt.xticks(rotation=45)
plt.show()
```

```python
country_player_counts_2022 = players_with_val_2022.drop_duplicates('player_id')['country_of_citizenship'].value_counts()
country_player_counts_2022.sort_values(ascending=False)

top_10_countries = country_player_counts_2022.head(10)

plt.figure(figsize=(12, 8))
top_10_countries.plot(kind='bar')
plt.xlabel('Country of Citizenship')
plt.ylabel('Number of Players')
plt.title('Number of Players by Country of Citizenship (Top 10) 2022')

for i, value in enumerate(top_10_countries):
    country = top_10_countries.index[i]
    plt.text(i, value, str(value), ha='center', va='bottom')

plt.xticks(rotation=45)
plt.show()
```

```python
# 새로운 라이브러리 설치
!pip install geopy
!pip install plotly
```

```python
from geopy.geocoders import Nominatim
import time
```

```python
locations = []

errors = []

geolocator = Nominatim(user_agent="my-app")

countries = country_player_counts.index

for country in countries:
    try:
        location = geolocator.geocode(country)
    except Exception as e:
        print(f"지오코딩 오류 - 나라: {country}. 오류: {e}")
        errors.append(country)
        continue

    time.sleep(0.3)
    latitude = location.latitude
    longitude = location.longitude

    locations.append((country, latitude, longitude))
    print("나라:", country)
    print("위도:", latitude)
    print("경도:", longitude)

```

```python
locations_df = pd.DataFrame(locations)

locations_df.rename(columns={
  0: 'Country',
  1: 'Latitude',
  2: 'Longitude'
}, inplace=True)

locations_df['player_count'] = locations_df.Country.apply(lambda x: country_player_counts[x])
```

```python
locations_df
# 도시별 나라별데이터 프레임 완성
```

```python
import plotly.express as px

fig = px.density_mapbox(
    locations_df, lat='Latitude', lon='Longitude', z='player_count', radius=15,
    center=dict(lat=0, lon=180), zoom=0,
    mapbox_style="stamen-terrain"
)

fig.update_layout(
    title="Density Map of Players",
)

fig.show()
```

```python

locations_df_2022 = pd.DataFrame(locations)
locations_df_2022.rename(columns={
    0: 'country',
    1: 'Latitude',
    2: 'Longitude'
}, inplace=True)

locations_df_2022['player_count'] = locations_df_2022.country.apply(lambda x: country_player_counts_2022.get(x, 0))
```

```python
locations_df_2022
```

```
import plotly.express as px

fig = px.density_mapbox(
    locations_df_2022, lat='Latitude', lon='Longitude', z='player_count', radius=15,
    center=dict(lat=0, lon=180), zoom=0,
    mapbox_style="stamen-terrain"
)

fig.update_layout(
    title="Density Map of 2022 Players",
)

fig.show()
```

# 24. 실습 - 축구선수 몸 값과의 상관관계 - 출생지 (2)

```python
cities_in_england = players_with_val[players_with_val['country_of_citizenship'] == 'England'].drop_duplicates('player_id')['city_of_birth']
print(f"Number of City in Enlgand: {len(cities_in_england.unique())}")

england_players_count = cities_in_england.value_counts()

top_10_city_in_england = england_players_count.head(10)

plt.figure(figsize=(12, 8))
top_10_city_in_england.plot(kind='bar')
plt.xlabel('City of England')
plt.ylabel('Number of Playesr')
plt.title('Number of Players by City of England')

for i, value in enumerate(top_10_city_in_england):
    city = top_10_city_in_england.index[i]
    plt.text(i, value, str(value), ha='center', va='bottom')

plt.xticks(rotation=45)
plt.show()
```

```python
#지도를 또 그려봅시다 이번에는 상위 50개만.
top_50_city_in_england = england_players_count.head(50)

enlgand_city_locations = []

errors = []

geolocator = Nominatim(user_agent="my-app")

cities = top_50_city_in_england.index

for city in cities:
    try:
        location = geolocator.geocode(city)
    except Exception as e:
        print(f"지오코딩 오류 - 나라: {city}. 오류: {e}")
        errors.append(city)
        continue

    time.sleep(0.3)
    latitude = location.latitude
    longitude = location.longitude

    enlgand_city_locations.append((city, latitude, longitude))

```

```python
england_locations_df = pd.DataFrame(enlgand_city_locations)
england_locations_df.rename(columns={
    0: 'city',
    1: 'Latitude',
    2: 'Longitude'
}, inplace=True)

england_locations_df['player_count'] = england_locations_df.city.apply(lambda x: england_players_count[x])
england_locations_df.head()
```

```python
!pip install folium
```

```python
import folium

england_location = [55.8670, -4.2621]
england_map = folium.Map(location=england_location, zoom_start=5)

for index, row in england_locations_df.iterrows():
    city = row['city']
    latitude = row['Latitude']
    longitude = row['Longitude']
    player_count = row['player_count']

    radius = player_count / 5
    color = 'darkred' if player_count > 100 else 'red' if player_count > 50 else 'lightred'
    folium.CircleMarker(
        location=[latitude, longitude],
        radius=radius,
        color=color,
        fill=True,
        fill_color=color,
        fill_opacity=0.6,
        tooltip=f"<b>{city}</b><br>Player Count: {player_count}"
    ).add_to(england_map)

england_map
```
---

*Studied from 제로베이스 데이터스쿨*