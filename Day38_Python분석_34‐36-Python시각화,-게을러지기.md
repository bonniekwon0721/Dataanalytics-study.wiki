14/APR/2024

---

# 43. 실습 - groupby 예제 1

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "A" : ['A','B','A','B','A','B','A','B','A','B',],
    "B" : ['one','two','one','three','three','two','one','three', 'two','two'],
    "C" : np.random.randn(10),
    "D" : np.random.randn(10)
})

df
```

```python
df.groupby(['A','B']).mean()
```

```python
df.groupby(['A','B']).agg({'C':np.sum, 'D':np.mean})
```

```python
df.groupby(['A','B']).agg(
    max_C = pd.NamedAgg(column="C", aggfunc="max")
)
```


14/APR/2024

---

# 43. 실습 - groupby 예제 1

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "A" : ['A','B','A','B','A','B','A','B','A','B',],
    "B" : ['one','two','one','three','three','two','one','three', 'two','two'],
    "C" : np.random.randn(10),
    "D" : np.random.randn(10)
})

df
```

```python
df.groupby(['A','B']).mean()
```

```python
df.groupby(['A','B']).agg({'C':np.sum, 'D':np.mean})
```

```python
df.groupby(['A','B']).agg(
    max_C = pd.NamedAgg(column="C", aggfunc="max")
)
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/cfdeef8f-9784-4b35-9dff-760d443d2932/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/2be51c34-14f6-49ba-bbc0-b0cd20963b48/Untitled.png)

```python
df.groupby(['A','B']).agg(
    max_C = pd.NamedAgg(column="C", aggfunc="max"),
    min_D = pd.NamedAgg(column="D", aggfunc="min"),
    mean_C = pd.NamedAgg(column="C", aggfunc="mean")
)
```

```python
df.groupby(['A','B']).filter(lambda x: len(x)>1)
```

```python
df.groupby('A')['D'].transform('mean').reset_index()
```

# 44. 실습 - groupby 예제 2

```python
def normalize(x):
    return (x-x.mean())/x.std()

df.groupby('A')['C'].apply(normalize)
```

```python
df.groupby('A')['C'].rank() # 순위
```

```python
df.groupby('A')['C'].rank() # 순위
```

```python
df.groupby(['A','B']).agg(lambda x: x.max()-x.min())
```

```python
df.groupby("A").describe() # groupby를 통해 통계자료도 살펴볼 수 있다.
```

# 45. 이론 - park_data

## pd.merge()

left, right : 합칠 데이터 프레임

how : 방식

- inner : 양 쪽 다 있는 경우에만 합침
- outer : 양 쪽 중 하나만 있는 경우에 합침 (만약 없는 쪽에 df의 값들은 np.nan)
- left/right: left/right 데이터 기준으로 있는 값만 합침

on : 기준 컬럼

left_on / right_on : on의 컬럼 이름이 다를 때 사용

# 46. 실습 - park_data 1

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
sns.set(rc={'figure.figsize':(11,11)}) #seaborn 사이즈 설정

family = "AppleGothic"
plt.rc('font',family=family) #seaborn 폰트설정
```

```python
park_df = pd.read_csv('data/data_chap3/서울특별시/park_df.csv', index_col=0)
apartment_df_by_dong = pd.read_csv('data/data_chap3/서울특별시/apartment_df_by_dong.csv')
```

```python
park_df.columns
```

```python
park_df.rename(columns={"park_cultural_facitiy" : "park_culltural_facility"}) # 오타수정
```

```python
park_df_with_price = pd.merge(park_df, apartment_df_by_dong, on='dong')
park_df_with_price
```

```python
numeric_data = park_df_with_price.select_dtypes(include=[np.number])

corr_df = numeric_data.corr()
corr_df
```

```python
sns.heatmap(data=corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
plt.show()
```

```python
df_grouped = park_df.groupby('dong').agg(
    oldest_open_year = pd.NamedAgg(column='park_open_year', aggfunc='min'),
    recent_open_year = pd.NamedAgg(column='park_open_year', aggfunc='max'),
    average_park_area = pd.NamedAgg(column='park_area', aggfunc='mean'),
    totla_park_area = pd.NamedAgg(column='park_area', aggfunc='sum'),
    park_count = pd.NamedAgg(column='park_area', aggfunc='count')
)
df_grouped.head(30)
```

# 47. 실습 - park_data 2

```python
df_grouped.reset_index()
```

```python
apartment_df_by_dong
```

```python
pd.merge(apartment_df_by_dong, df_grouped, on='dong')
```

```python
numeric_data = pd.merge(apartment_df_by_dong, df_grouped, on='dong').select_dtypes(include=[np.number])

corr_df = numeric_data.corr()
corr_df
```

```python
sns.heatmap(data=corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
plt.show()
```

# 48. 실습 - park_data 3

```python
park_type_pivot = park_df.pivot_table('city','dong','park_type',aggfunc='count').fillna(0) # 결측치는 0으로 적용해주는 pivot table
park_type_pivot 
```

```python
df_grouped.set_index('dong', inplace=True)
```

```python
park_dong_groupby = pd.concat([park_type_pivot, df_grouped], axis=1)
park_dong_groupby
```

```python
apartment_df_by_dong.set_index('dong', inplace=True)
```

```python
concat_df = pd.concat([apartment_df_by_dong, park_dong_groupby], axis=1)
concat_df
```

```python
numeric_df = concat_df.select_dtypes(include=[np.number])

corr_df = numeric_df.corr()
corr_df

```

```python
sns.heatmap(data=corr_df, annot=True, fmt=".2f", cmap='RdYlBu_r', vmin=-1, vmax=1)
plt.show()
```

```python
pd.options.display.float_format = '{:.2f}'.format # 디스플레이 숫자의 형식을 맞춰줌
```

```python
park_df.groupby('park_type')[['park_area', 'park_open_year']].count()
```

# 49. 이론 - 결측치 처리

## 결측치 처리 방법:

### 결측치를 결측 상태로 그래도 사용하기

DataFrame 기준으로

np.nan,

python 기준으로

None

JSON 기준으로 nul등 결측치

상태 그대로 두고 진행

- 많은 양의 데이터에서 계절성, 추세 등 시계열 분석할 때 사용 가능
- 하지만 많은 알고리즘이 결측치를 처리 못하는 경우가 있음

### dropna() (결측치 제거)

결측치가 있는 row,column 등을 제거 하여 해결

- 결측치가 많은 양의 데이터에 비해 적은 양일 때 사용 가능
- 결측치가 많거나, 연속성에 큰 영향을 미치는 경우 불리함

### 0 으로 채우기

결측치를 0으로 대체

- 실제 의미가 0을 갖고 있을 수 있는 경우 사용 (특정 제품의 판매 데이터)
- 실제 의미를 갖는 것이기 때문에 잘못된 정보 기입시 분석 시 혼란 가중

### -1 로 채우기

결측치를 -1로 대체

- 분류에서 사용 가능 (다른 데이터들이 연속성을 나타내지 않은 군집(클러스터)의 개념일 때)
- 연속성을 나타 낼 때 사용 시, 오류가 나타날 수 있음

### 평균으로 채우기

결측치를 평균으로 대체 

- 평균값으로 대체
- 값의 특성을 잃을 수도 있음

### 머신러닝 사용하기

머신러닝을 사용하여 값 대체

- 머신러닝을 활용하여 값을 대체하면, 전체적인 데이터의 방향성과 비슷하게 해석 가능
- KNN 알고리즘(K최근접 이웃) : 가장 비슷한 데이터 K개를 찾아서 그 데이터들의 평균값을 넣어서 표현
- 머신러닝에서 데이터셋의 크기가 확장될수록 컴퓨팅 리소스의 소모가 지수적으로 증가할 수 있음

# 51. 실습 - day_care_center_data 1

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

sns.set(rc={'figure.figsize':(11,11)})
family=['AppleGothic']
plt.rc('font', family=family)
```

```python
apart_df = pd.read_csv('data/data_chap3/서울특별시/apartment_df_by_dong.csv')
day_care_center_df = pd.read_csv('data/data_chap3/서울특별시/day_care_center_df.csv', index_col=0)
```

```python
park_df = pd.read_csv('data/data_chap3/서울특별시/park_df.csv') # 해당 데이터프레임은 Gu와 Dong 열이 모두 있어서 위의 apart_df와 day_care_center_df 와 사용하기 좋겠다는 생각.
park_df
```

```python
gu_dong_unique = park_df[['gu', 'dong']].drop_duplicates().reset_index(drop=True)
gu_dong_unique
```

```python
apart_df = pd.merge(gu_dong_unique, apart_df, on='dong') #위의 gu_dong_unique 데이터프레임으로부터 apart_df에는 없던 gu 열을 추가할 수 있었습니다.
apart_df
```

```python
apart_df.info()
```

```python
apart_gu = apart_df[['gu','exclusive_use_area','transaction_real_price','real_price_per_m2']] # 내 주피터노트북은 그냥 groupby를 오브젝트 많은데서 하면 에러가 남으로 열을 선택해주겠습니다.
apart_gu
```

```python
mean_data_for_gu = apart_gu.groupby('gu').mean().reset_index()
mean_data_for_gu
```

```python
numeric_df = pd.merge(mean_data_for_gu, day_care_center_df).select_dtypes(include=[np.number])

corr_df = numeric_df.corr()
corr_df
```

```python
sns.heatmap(data=corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
plt.show()
```

# 52. 실습 - day_care_center_data 2

```python
day_care_center_df_groupby = day_gu.groupby('gu').sum().reset_index()
day_care_center_df_groupby
```

```python
# 숫자형 데이터 열만 선택하여 반환 하는 함수

def select_numeric(df):
    return df.select_dtypes(include=[np.number])

```

```python
# 히트맵 그리는 함수

def draw_heatmap_for_corr(corr_df) : 
    sns.heatmap(data=corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
    plt.show()
```

```python
corr_df = select_numeric(pd.merge(mean_data_for_gu, day_care_center_df_groupby)).corr() # 숫자형 데이터 열만 선택하여 반환 하는 함수에다가 상관계수 구하기
corr_df
```

```python
pd.options.display.float_format = '{:.2f}'.format # 디스플레이 숫자의 형식을 맞춰줌
```

```python
draw_heatmap_for_corr(corr_df) # 해당 데이터는 별로 신뢰할 수 없다. 결측치가 많아서.
```

# 53. 실습 - day_care_center_data 3 - 결측치 처리

```python
#결측치를 KNN 머신러닝으로 채우겠습니다.
from sklearn.impute import KNNImputer
model = KNNImputer(n_neighbors=10) # 10개의 데이터를 뽑아서 더 정확한 값을 얹겠습니다.
model

#모델이 생성되었다.
```

```python
numeric_df = select_numeric(day_care_center_df)
numeric_df
```

```python
numeric_columns = ['day_care_baby_num', 'teacher_num', 'nursing_room_num','playground_num', 'CCTV_num']
```

```python
day_care_center_filled_data = model.fit_transform(numeric_df) #연속형 데이터만 사용할 수 있다.
day_care_center_filled_data # array 형태이기 때문에 데이터 프레임 형태로 열도 넣어서 만들어주어야 한다.
```

```python
day_care_center_filled_data = pd.DataFrame(day_care_center_filled_data, columns = numeric_columns) # 데이터 프레임형태로 바꾸고 열도 넣어주기.
day_care_center_filled_data
```

```python
day_care_center_df[numeric_columns] = day_care_center_filled_data # 결측치 채워진 열을 원래의 데이터프레임에 적용
day_care_center_df
```

```python
day_gu = day_care_center_df[['gu','day_care_baby_num', 'teacher_num', 'nursing_room_num', 'playground_num', 'CCTV_num']]
day_gu
```

```python
day_care_center_df_groupby = day_gu.groupby('gu').sum().reset_index()
day_care_center_df_groupby
```

```python
corr_df = select_numeric(pd.merge(mean_data_for_gu, day_care_center_df_groupby)).corr()
corr_df
```

```python
draw_heatmap_for_corr(corr_df) # 결측치를 머신러닝을 이용해 채우니 또 다른 히트맵이 만들어졌다.
```

# 54. 실습 - 게을러 지기 위한 코드 정리 1

## 일전에 ‘서울특별시’를 위해서 사용했던 코드를 ‘부산광역시’를 위해 사용하는 코드로 바꾸는 작업을 하고자 한다.

```python
# 상수를 사용하여 부산특별시 도 확인해 볼 수 있도록 하겠습니다.
CITY = '부산광역시'
```

```python
# 데이터 불러오는 구문을 포멧스트링으로 바꿔준다.
df = pd.read_csv(f'data/data_chap3/{CITY}/apartment_df.csv', index_col=0)
df
```

```python
np.mean(merge_df['lat']), np.mean(merge_df['lng']) # 데이터의 위도와 경도의 평균을 아래 folium 지도에 넣겠습니다.
```

```python
import folium

m = folium.Map(location=[np.mean(merge_df['lat']), np.mean(merge_df['lng'])], zoom_start=11)
m
```

# 55. 실습 - 게을러 지기 위한 코드 정리  2

## VS Code를 이용해서 바꾸고자 하는 이름을 검색하면 순식간에 데이터가 찾아집니다.

### 찾았으면 모든 서울특별시를 f’~~~~{CITY}~~~~’ 로 바꿉니다.

다 바꾸었습니다.

이제 CITY=”부산광역시” 로 바꾸면 모두 다 부산광역시 데이터로 분석할 수 있어요.

---

*Studied from 제로베이스 데이터스쿨*


