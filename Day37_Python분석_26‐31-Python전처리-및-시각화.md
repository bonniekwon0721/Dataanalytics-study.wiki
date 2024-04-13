13/APR/2024

---

# Chapter3

# 1. 아파트 실거래가 분석 프로젝트 소개

- 절대경로와 상대경로를 활용한 데이터 불러오기
- 상관계수 이해
- 다양한 비주얼 탐색
- 함수화와 상수 지정으로 같은 코드로 여러가지 데이터 확인

# 2. 실습 - 데이터 다운로드 및 소개

- Dacon에서 데이터 다운로드 : https://dacon.io/competitions/official/21265/data

# 3. 실습 - Colab 설정 방법
```python
from google.colab import drive
drive.mount('/content/drive')
```

```python
cd /content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/data/chap3
```

```python
ls data
```
# 4. 이론 - 데이터 읽기

## CSV 읽기

CSV

- comma-separated values
import pandas as pd
pd.read_csv를 활용
filepath_or_buffer : 경로
- 파일경로 -
URL도 가능

filepath_or_buffer : 경로 _ 파일경로

- URL도 가능

sep, delimiter : 구분자

- 보통은 csv(comma-separated values)라는 이름처럼 comma를 구분자로 사용하 지만, 경우에 따라서 다른 기호를 쓸 때도 있음. \
- ex) |, \t, "" 이런경우 p(pipe)sv, t(tab)sv, s(space)sv 등으로 불리지만 보통 csv
로 처리함
- "|"(파이프)는 "\" (백슬래쉬)와 ₩(원 기호)에 Shift키를 조합하여 입력가능

header : 인덱스로 사용할 컬럼의 순서

- 지정 안해주면, 자체적으로 0부터 인덱스를 만듬

index_col : 컬럼으로 사용할 인덱스

## 절대 경로 확인하는 법

- 프롬프트 명령어 (아나콘다 및 mac, linux) : pwd 명령어
- 프롬프트 명령어 (윈도우 cmd) : cd
- python 함수 : os.getcwd() (import os 이후 사용 가능)


## 상대경로

상대경로 표기법 :

- /가 아닌, 디렉토리 및 파일 이름으로 시작한다.
- C:, D: 등 드라이브 path는 절대경로
- (현재경로), ..(상위경로)를 의미

ex)

datal~~~.csv, ./data/~~~.csv (data 디렉토리(폴더) 내의 ~~~.csv 파일)

~~.csv, ./~~~.csv (같은 디렉토리 내의 ~~.csV 파일)

../data/~~~.csv (상위 디렉토리 내에 있는 data 디렉토리의 ~~~.csv 파일)

# 5. 실습 - 데이터 읽기

```python
import pandas as pd
```

```python
apartment_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/train.csv')
```

```python
park_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/park.csv')
```

```python
day_care_center_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/day_care_center.csv')
```

<h1>6-7. 이론 - 데이터 정보 확인</h1>
<ul>
<li><a href="http://DataFrame.info">DataFrame.info</a>
<ul>
<li>object : 기본적인 연속형, 범주형 데이터가 아닌 데이터들을 표현 (대부분
strings문자열&gt;인 경우가 많다)</li>
<li>int : 정수형 데이터</li>
<li>float: 실수형 데이터</li>
<li>datetime : 날짜형 데이터</li>
<li>category: 범주형 데이터</li>
</ul>
</li>
<li>특정 컬럼 unique 확인
<ul>
<li>unique 확인은 중요!  unique의 개수에 따라서 데이터 분석 방향이 달라질 수 있음.</li>
<li>unique가 행의 개수랑 별로 차이 안나면 분석이 어렵겠지만, 행의 개수와 많이 다르다면, 카테고리로 바꿔서 사용 가능.</li>
<li>pandas의 seeries내장함수 사용
<ul>
<li>Series.unique</li>
</ul>
</li>
<li>numpy의 unique 함수 활용
<ul>
<li>np.unique(Series)</li>
<li>return_count 등의 parameter를 사용할 때 유용</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>잠깐!!</h3>
<p>pandas.DataFrame의 형태를 변환시키는 함수에서 사용가능한 파라미터
(sort_values, sort_index, rename, set_index, reset_index, drop, dropna, fillna,
replace, update, pop)</p>
<pre><code class="language-python">apartment_df = apartment_df.sort_index()
apartment_df.sort _index(inplace = True)
</code></pre>
<p>두 함수는 똑같이 작동한다 inplace를 입력하면 return으로 아무 값도 주지 않고 해당 DataFrame의 값이 바뀜.</p>
<p>(위의 코드는 Sort된 DataFrame을 새로 만들어서 새로 할당하는 것이라, 효율성 측면에서 아래의 코드보다 떨어진다. 데이터의 크기가 크다면 inplace를 적극 활용)</p>
<h3>1. pandas sort</h3>
<p>a. sort_value : 특정 컬럼(또는 컬럼들)을 기준으로 정렬</p>
<ul>
<li>첫번째 파라미터 : column or columns (string으로 column 지정가능, list로 여러 column 지정 가능
(앞에 있는 순서를 우선 정렬, 동일 값일 시 뒤에 있는 값으로 정렬)</li>
<li>ascending : 오름차순 (default는 True로 되어있다, 내림차순으로 볼때는 파라미터에 추가해서 False로 수정해야함)
<ol>
<li>column이 여러개 일 때 list로도 지정가능, (list로 안하고 string으로도 가능합니다.)</li>
</ol>
</li>
</ul>
<p>b. sort _index</p>
<ul>
<li>ascending : 오름차순 (default는 True로 되어있다, 내림차순으로 볼때는 파라미터에 추가해서 False로 수정해야함)</li>
</ul>
<h3>2. numpy</h3>

a. np.sort(array) |  
-- | --
  | - unique된 값 등을 sort할 때 사용하기 좋다.
  | - order 파라미터를 이용하면 구조화된 데이터에 대해서 사용하기 좋다
  | - dict 등(DataFrame에서는 안됨)
  | - ascending, descending 등 정렬 방법이 없음
  | - [::1]과 같이 인덱싱을 활용


<h3>3. pivot table</h3>
<p>DataFrame.pivot_table, pd.pivot_table(DataFrame)으로 사용 가능</p>
<p>parameters</p>
<ul>
<li>data : 해당 DataFrame</li>
<li>values : 계산할 컬럼 (None 및 미입력 시, 모든 컬럼에 대하여 계산)
<ul>
<li>계산 불가한 컬럼이 있을 시 경고가 있을 수 있음. (string을 sum, mean하는 등의 연산)</li>
<li>list로도 입력 가능</li>
</ul>
</li>
<li>index : 인덱스에 들어갈 값
<ul>
<li>해당 인덱스로 묶어서 연산</li>
<li>list로 입력시 멀티 인덱스</li>
</ul>
</li>
<li>aggfunc: 연산 방법
<ul>
<li>list나 dict로도 가능</li>
</ul>
</li>
<li>column은 인덱스와 aggfunc로 멀티컬럼</li>
</ul>
<h1>8. 실습 - 데이터 정보 확인 1</h1>
<pre><code class="language-python">apartment_df.info()
</code></pre>
<pre><code class="language-python">import numpy as np
</code></pre>
<pre><code class="language-python">apartment_df['city']
</code></pre>
<!-- notionvc: bf3bed15-0607-4525-b3ad-7ac2fd14ce00 --># 6-7. 이론 - 데이터 정보 확인

- [DataFrame.info](http://dataframe.info/)
    - object : 기본적인 연속형, 범주형 데이터가 아닌 데이터들을 표현 (대부분
    strings문자열>인 경우가 많다)
    - int : 정수형 데이터
    - float: 실수형 데이터
    - datetime : 날짜형 데이터
    - category: 범주형 데이터
- 특정 컬럼 unique 확인
    - unique 확인은 중요!  unique의 개수에 따라서 데이터 분석 방향이 달라질 수 있음.
    - unique가 행의 개수랑 별로 차이 안나면 분석이 어렵겠지만, 행의 개수와 많이 다르다면, 카테고리로 바꿔서 사용 가능.
    - pandas의 seeries내장함수 사용
        - Series.unique
    - numpy의 unique 함수 활용
        - np.unique(Series)
        - return_count 등의 parameter를 사용할 때 유용

### 잠깐!!

pandas.DataFrame의 형태를 변환시키는 함수에서 사용가능한 파라미터
(sort_values, sort_index, rename, set_index, reset_index, drop, dropna, fillna,
replace, update, pop)

```python
apartment_df = apartment_df.sort_index()
apartment_df.sort _index(inplace = True)
```

두 함수는 똑같이 작동한다 inplace를 입력하면 return으로 아무 값도 주지 않고 해당 DataFrame의 값이 바뀜.

(위의 코드는 Sort된 DataFrame을 새로 만들어서 새로 할당하는 것이라, 효율성 측면에서 아래의 코드보다 떨어진다. 데이터의 크기가 크다면 inplace를 적극 활용)

### 1. pandas sort

a. sort_value : 특정 컬럼(또는 컬럼들)을 기준으로 정렬

- 첫번째 파라미터 : column or columns (string으로 column 지정가능, list로 여러 column 지정 가능
(앞에 있는 순서를 우선 정렬, 동일 값일 시 뒤에 있는 값으로 정렬)
- ascending : 오름차순 (default는 True로 되어있다, 내림차순으로 볼때는 파라미터에 추가해서 False로 수정해야함)
    1. column이 여러개 일 때 list로도 지정가능, (list로 안하고 string으로도 가능합니다.)

b. sort _index

- ascending : 오름차순 (default는 True로 되어있다, 내림차순으로 볼때는 파라미터에 추가해서 False로 수정해야함)

### 2. numpy

| a. np.sort(array) |  |
| --- | --- |
|  | - unique된 값 등을 sort할 때 사용하기 좋다. |
|  | - order 파라미터를 이용하면 구조화된 데이터에 대해서 사용하기 좋다 |
|  | - dict 등(DataFrame에서는 안됨) |
|  | - ascending, descending 등 정렬 방법이 없음 |
|  | - [::1]과 같이 인덱싱을 활용 |

### 3. pivot table

DataFrame.pivot_table, pd.pivot_table(DataFrame)으로 사용 가능

parameters

- data : 해당 DataFrame
- values : 계산할 컬럼 (None 및 미입력 시, 모든 컬럼에 대하여 계산)
    - 계산 불가한 컬럼이 있을 시 경고가 있을 수 있음. (string을 sum, mean하는 등의 연산)
    - list로도 입력 가능
- index : 인덱스에 들어갈 값
    - 해당 인덱스로 묶어서 연산
    - list로 입력시 멀티 인덱스
- aggfunc: 연산 방법
    - list나 dict로도 가능
- column은 인덱스와 aggfunc로 멀티컬럼

# 8. 실습 - 데이터 정보 확인 1

```python
apartment_df.info()
```

```python
import numpy as np
```

```python
apartment_df['city']
```

```python
np.unique(apartment_df['city']) #np의 unique값 확인
```

```python
apartment_df.columns
```

```python
np.unique(apartment_df['transaction_year_month'])
```

```python
np.unique(apartment_df['year_of_completion'])
```

```python
apartment_df[apartment_df['year_of_completion'] == 1961]
```

```python
park_df.info()
```

```python
np.unique(park_df['city'])
```

```python
park_df[park_df['park_exercise_facility'].notna()] # ['park_exercise_facility']의 결측치를 싹 빼고 보여준다
```

```python
park_df[~park_df['park_exercise_facility'].isna()] # 이것도 ['park_exercise_facility']의 결측치를 싹 빼고 보여준다
```

```python
park_df[park_df['park_exercise_facility'] == '게이트볼장']
```

```python
park_df[park_df['park_exercise_facility'].astype(str).str.contains('게이트볼')] # ['park_exercise_facility']을 Str로 바꿔주고, '게이트볼' 이 포함된 값을 찾는다.
```


```python
park_df['park_exercise_facility'].astype(str)[0]
```

- 상세 설명
    
    이 코드는 pandas 라이브러리를 사용하여 `park_df` 데이터프레임의 `park_exercise_facility` 열의 데이터 타입을 문자열로 변환하고, 그 중 첫 번째 값을 선택하는 과정을 보여줍니다. 자세히 설명하자면:
    
    1. `park_df['park_exercise_facility']`: `park_df`라는 데이터프레임에서 `park_exercise_facility`라는 열을 선택합니다.
    2. `.astype(str)`: 선택된 열의 모든 데이터를 문자열(`str`) 타입으로 변환합니다. 이는 숫자나 다른 타입이 문자열로 처리되어야 할 때 유용합니다.
    3. `[0]`: 문자열로 타입 변환된 열에서 첫 번째 요소(인덱스 0)를 선택합니다.
    
    이 코드는 데이터를 검토하거나 특정 조작을 하기 전에 데이터 타입을 명확히 하려고 할 때 사용됩니다. 다만, 만약 `park_exercise_facility` 열 전체를 문자열로 변환할 필요가 없고 단지 첫 번째 요소의 타입만 확인하고 싶다면, 다음과 같이 코드를 조금 더 효율적으로 작성할 수 있습니다:
    
    ```python
    str(park_df['park_exercise_facility'][0])
    
    ```
    
    이렇게 수정하면, 전체 열의 데이터 타입을 변환하는 대신에 필요한 첫 번째 요소만 문자열로 변환합니다. 이는 특히 큰 데이터셋을 다룰 때 메모리 사용과 처리 시간을 줄이는 데 도움이 됩니다.
    

```python
park_df['park_exercise_facility'][0]
```


# 9. 실습 - 데이터 정보 확인 2

```python
park_df.sort_values('park_area', ascending=False).head(50) # sort_value를 이용하여 park_area 열을 기준으로 sorting하고 ascending=False 한다.
```

```python
park_df.drop_duplicates(['park_name','dong']) # 'park_name','dong'이 모두 같은 중복값을 없앤다.
```

```python
park_df.sort_values(['park_area', 'park_open_year'], ascending=[True, False]).head(50) 
```

```python
park_df.pivot_table(index=['city','gu','dong'], values='park_area', aggfunc=['sum', 'count']) # pivot table
```

```python
park_df.pivot_table(index=['city','gu','dong'], values='park_area', aggfunc=['sum', 'count']).sort_values([('count', 'park_area'),('sum', 'park_area')], ascending=False) # pivot table
```

```python
park_df.pivot_table(index=['city','gu','dong'], values='park_area', aggfunc=['sum', 'count']).sort_values([('count', 'park_area'),('sum', 'park_area')], ascending=False) # pivot table
```

# 10. 실습 - 데이터 정보 확인 3

```python
day_care_center_df.info()
```

```python
type(np.nan)
```

```python
type(1.0)
```

```python
type(-1)
```

```python
np.unique(day_care_center_df['city'])
```

```python
day_care_center_df.sort_values('day_care_baby_num', ascending=False).head(50)
```

```python
day_care_center_df.sort_values(['day_care_baby_num', 'teacher_num'], ascending=[False, True]).head(50)
```

```python
day_care_center_df.pivot_table(index=['city', 'gu'], values=['day_care_baby_num', 'teacher_num'], aggfunc=['sum', 'count', 'mean', 'median']).sort_values(('sum','day_care_baby_num'))
```

# 11. 이론 - 데이터 나누기

### to_csv

1. path_or_buf : 저장할 경로
2. sep : 구분자, default는 ","이다.
3. index : index를 첫 컬럼으로 저장할지 말지 결정

### function

1. 함수 사용 이유
a. 코드의 재사용을 위해 사용
2. 사용 방법
a. def를 통하여 만들 수 있음
3. 변수(parameter) 전달
a. (a)와 같이 변수를 전달하여 사용가능
1b. (a="1")과 같이 변수를 미리 지정 가능
i. 변수가 들어오면 들어온 값으로 입력, 안들어오면 지정된 값으로 입력
C. (**kwargs)와 같이 키워드 아규먼트 사용 가능
i. 맨 마지막에만 들어올 수 있으며, 모든 kwargs는 list or dict의 형태로 들어온다
4. 내부에서 만들어진 변수는 내부에서만 사용됨 (지역변수)
a. 그래서 함수를 사용해서 만들면 변수 관리에 유리함
5. lambda 같은 형태로 입력가능

### 참고사항 parameter, argument

파라미터와 아규먼트는 혼용되어 사용하지만, 약간의 다른 뜻이 있다.

함수를 만들 때 사용하는 인자는 파라미터

```python
def add(a, b):
return a+b
```

함수를 사용할 때 사용하는 인자는 아규먼트

```python
add(1,3)
```

# 12. 실습 - 데이터 나누기 1

## 함수 사용 안하고 데이터 저장하기

```python
seoul_apartment_df = apartment_df[apartment_df['city'] == '서울특별시']
```

```python
seoul_apartment_df.to_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/seoul/seoul_apartment_df.csv')
```

## 함수 사용하고 데이터 저장하기

### 함수1

```python
def split_by_city(df, file_name):
    cities=['서울특별시', '부산광역시']
    for city in cities:
        df[df['city'] == city].to_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/' + city + '/' + file_name + '.csv') # 함수 만들기
```

```python
split_by_city(apartment_df, "apartment_df")
```

### 함수 업데이트1

```python
# 함수업데이트하기

def split_by_city(df, file_name):
    cities=np.unique(df['city'])
    for city in cities:
        df[df['city'] == city].to_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/' + city + '/' + file_name + '.csv') 
```

```python
split_by_city(park_df, "park_df")
```

### 함수 업데이트 2

```python
import os
os.listdir('/Users/bonnie/Documents/my_ws/data/data_chap3/')
```

```python
# 함수업데이트하기2

def split_by_city(df, file_name):
    cities=np.unique(df['city'])
    for city in cities:
        if city not in os.listdir('/Users/bonnie/Documents/my_ws/data/data_chap3/'):
            os.mkdir('/Users/bonnie/Documents/my_ws/data/data_chap3/' + city) # 만약에 경로안에 해당 city 가 없으면 city 폴더를 하나 만들어라.
        df[df['city'] == city].to_csv('/Users/bonnie/Documents/my_ws/data/data_chap3/' + city + '/' + file_name + '.csv') 
```

```python
split_by_city(apartment_df, "apartment_df")
```

# 13. 실습 - 데이터 나누기 2 - 포맷스트링

```python
file_name = "read_data"
```

```python
f"This file is {file_name}"
```

```python
# 함수업데이트하기3 - 포멧 스트링

def split_by_city(df, file_name):
    cities=np.unique(df['city'])
    for city in cities:
        if city not in os.listdir('/Users/bonnie/Documents/my_ws/data/data_chap3/'):
            os.mkdir(f'/Users/bonnie/Documents/my_ws/data/data_chap3/{city}') # 만약에 경로안에 해당 city 가 없으면 city 폴더를 하나 만들어라.
        df[df['city'] == city].to_csv(f'/Users/bonnie/Documents/my_ws/data/data_chap3/{city}/{file_name}.csv') 
```

```python
split_by_city(apartment_df, "apartment_df")
```

```python
CITY = '서울특별시'
```

```python
pd.read_csv(f'/Users/bonnie/Documents/my_ws/data/data_chap3/{CITY}/apartment_df.csv')
```

# 14. 이론 - 상관계수와 상관관계

## 상관계수란?
분자는 x, y 각각의 값이 평균에 비해서 어느정도인지를 곱해줍니다.
즉 특정 X의 값이 평균 X의 값보다 클 때 Y도 함께 커진다면 +, 작아진다면 -의 값을 갖는 것을 의미합니다.

분모는 X, Y의 평균이 커져도 정규화 하는 과정을 합니다. (그렇기때문에 어떤 통계던 -1~ 1 의 값을 가짐

# 15-16. 실습 - 상관계수와 상관관계

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

```python
family = "AppleGothic" # Mac 서식 지정

plt.rc('font', family=family)
```

```python
sample = 100
```

```python
x = np.random.rand(sample)
y = x + np.random.rand(sample)+0.5
```

```python
df=pd.DataFrame([x,y]).T
df
```

```python
plt.scatter(x,y)
plt.scatter(np.mean(x), np.mean(y), c='red')
plt.plot([np.mean(x), np.mean(x)], [min(y), max(y)], marker='o', color='red') # 가운데 선그리기
plt.plot([min(x), max(x)], [np.mean(y), np.mean(y)], marker='o', color='red')
plt.grid(True, linestyle='--', alpha=0.5)
plt.show()
```

```python
df.corr() # 1에 가까운 수치들이면 상관이 높다고 할 수 있다.
```


```python
# 그래프 그리는것을 함수로 만들었음.
def draw_graph(x,y):
    plt.scatter(x,y)
    plt.scatter(np.mean(x), np.mean(y), c='red')
    plt.plot([np.mean(x), np.mean(x)], [min(y), max(y)], marker='o', color='red') # 가운데 선그리기
    plt.plot([min(x), max(x)], [np.mean(y), np.mean(y)], marker='o', color='red')
    plt.grid(True, linestyle='--', alpha=0.5)
    plt.show()
```

```python
draw_graph(x,y)
```

```python
x = np.random.rand(sample)
y = np.random.rand(sample)
```

```python
df = pd.DataFrame([x,y]).T
df
```

```python
draw_graph(x,y)
```

```python
df.corr() # 0에 가까운 수치들이면 상관이 없다고 할 수 있다.
```

```python
x = np.random.rand(sample)
y = -x + np.random.rand(sample) * 0.5
```

```python
df = pd.DataFrame([x,y]).T
df
```

```python
draw_graph(x,y) # 음의 상관관계 그래프다.
```

```python
df.corr() # -1에 가까우면 음의 상관관계이다.
```

### 상관 계수는 무조건 신뢰할 수 있는가? NO

# 17. 이론 - heatmap으로 데이터 상관계수 시각화하기

### seaborn.heatmap

- data : Heatmap을 그릴 데이터
- vmin : 최소값
- vmax : 최댓값
- cmap : 그림을 그릴 색조합
    - https://matplotlib.org/stable/tutorials/colors/colormaps.html
- annot : 데이터 표기 (bool)
- fmt : 표기 데이터의 형식

# 18. 실습 - heatmap으로 데이터 상관계수 시각화하기

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
family = "AppleGothic"

plt.rc('font', family=family)
```

```python
df = pd.read_csv('data/data_chap3/서울특별시/apartment_df.csv', index_col=0)
df
```

```python
df.info()
```

```python
# 'exclusive_use_area' 열을 정수형(int64)으로 변환
df['exclusive_use_area'] = df['exclusive_use_area'].astype('int64')
```

```python
corr_df = df.select_dtypes(include='int64').corr()
corr_df
```

```python
sns.heatmap(corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
```

```python
sns.clustermap(corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
```

# 19. 실습 - heatmap 간단 예제 1 - install plotly

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
```

```python
family = "AppleGothic"

plt.rc('font', family=family)
```

```python
sns.set(rc={"figure.figsize" : (10,10)}) # seaborn 사이즈 설정
```

```python
### 여러 컬럼의 상관계수
### 정오답
### 시계열
#### 미국 주식 데이터
```

```python
df = px.data.stocks()
df
```

```python
df['date'] = pd.to_numeric(pd.to_datetime(df['date']))

```

```python
corr_df = df.corr()
corr_df
```

```python
sns.heatmap(corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
```

```python
df = sns.load_dataset("titanic")
df
```

```python
df['sex'] = [True if sex=='male' else False for sex in df['sex'].values]
df['alive'] = [True if alive=='yes' else False for alive in df['alive'].values]
df['who'] = [True if who=='man' else False for who in df['who'].values]
df['class'] = [3 if cls == 'Third' else 2 if cls=='Second' else 1 for cls in df['class']]
df
```

```python
df.info()
```

```python
corr_df = df.select_dtypes(include=['int64','float64']).corr()
corr_df
```

```python
sns.heatmap(corr_df, annot=True, cmap="RdYlBu_r", vmin=-1, vmax=1)
```

# 20. 실습 - heatmap 간단 예제 2

```python
### 정오답 데이터 (혼동행렬 = confusion matrix)
#### 내가 예측했던 값과 예측하지 않았던 값이 얼마나 맞느냐.
```

```python
from sklearn.metrics import confusion_matrix
```

```python
sample = 100
true_labels = [0] * 80 + [1] * 20
predicted_labels = np.random.randint(2, size=sample)
```

```python
conf_mtx = confusion_matrix(true_labels, predicted_labels)
conf_mtx
```

```python
sns.heatmap(conf_mtx, annot=True, cmap='RdYlBu')
```

# 21. 실습 - heatmap 간단 예제 3

## 시계열 데이터

시계열 데이터는 시간 순서에 따른 데이터 포인트의 연속으로 구성된 데이터입니다.
각 데이터 포인트는 특정 시간 또는 시간 간격에 연결되어 있습니다.
예시) 주식/코인 데이터, 기상 데이터, 웹사이트 트래픽 데이터 등

```python
df = sns.load_dataset('flights')
df 
```

```python
pivot_table = df.pivot(index='month', columns='year', values='passengers')
pivot_table
```

```python
sns.heatmap(pivot_table, cmap='RdYlBu_r')
```

# 22. 이론 -  boxplot으로 데이터 아웃라이어 찾기

## seaborn.boxplot

data : 사용할 데이터 

x, y : x, y축

hue : 종류

### sym : 심볼

- docs에 특별히 나와있지 않음
- 앞에 색 (r,b 등)
- 뒤에 모양 (s: 네모, o : 동그라미, +: +모양)

# 23. 실습 -  boxplot으로 데이터 아웃라이어 찾기

(영상오류)

# 24. 실습 - boxplot 간단 예제

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
family = "AppleGothic"

plt.rc('font', family=family)
```

```python
df = sns.load_dataset('penguins')
df
```

```python
numeric_columns = df.columns[2:6]
numeric_columns
```

```python
sns.boxplot(data=df.dropna(), y=numeric_columns[2], x='sex', hue='island')
```

```python
df[df['island'] == 'Torgersen'].sort_values(numeric_columns[2], ascending=False)
```

```python
df = sns.load_dataset('iris')
df
```

```python
numeric_columns = df.columns[0:5]
numeric_columns
```

```python
sns.boxplot(data=df.dropna(), y=numeric_columns[0], x='species')
```

```python
df[df['species'] == 'virginica'].sort_values(numeric_columns[0])
```


# 25. 이론 - scatterplot으로 지역별 집 값 평균 시각화하기

## DataFrame.groupby()

groupby : 특정 컬럼(또는 로우)의 그룹별 통계량을 볼 때 사용

by : 어떤 행을 기준으로 group by를 할건지

- String으로 하나의 컬럼에서 그루핑 할 수 있지만, 리스트로 여러개를 기준으로
그루핑 만들 수 있음

axis : 0 or 'index', 1 or 'columns' default 0

- 보통은 한 컬럼 내에 분류로 그룹을 만들기 때문에 0에서 바꾸는 경우가 별로 없음

## Series.apply()

Series의 여러 행에 동시에 함수를 적용할 수 있음
(루프문으로 하나하나 돌면서 가져오는 것보다 빠르게 사용가능)

func : 적용할 함수 (함수를 호출 없이 기입해넣는다.) 첫번째 파라미터에 해당 값이 들어감)

args : 두번째 파라미터부터 들어갈 값을 써놓음

**kwargs : func에 순서가 아니라, 특정 parameter의 이름으로 기입할 때 사용가능

** 함수호출 : func() 와 같이 함수를 작동시키는 행위, function에 ()를 달지 않고 그냥 쓰면 작동하지 않는다.

## seaborn.scatterplot

data : 적용할 데이터 X, y : X, y축 값
hue : 색상 나눌 값
size : 사이즈 정할 값
sizes : 사이즈의 범주
legend : 범례 확인 표 유무

## plotly.express.scatter

data_frame : 적용할 데이터프레임
X, y : X, y축 값
color : 색상 나눌 값
size : 사이즈 정할 값

# 26. 실습 - scatterplot으로 지역별 집 값 평균 시각화하기 1

```python
location = pd.read_csv('data/data_chap3/동별좌표(구).csv')
location
```

```python
dong_data = location[location['동'] == '한남동']
dong_data
```

```python
dong_data.iloc[0]
```

```python
def search_location(dong):
    try : 
        dong_data = location[location['동'] == dong].iloc[0]
        return (dong_data['loc'], dong_data['lat'])
    except : 
        print(dong)
        return (np.nan, np.nan)
```

```python
np.unique(df['dong'])
```
```python
len(np.unique(df['dong']))
```

```python
price_for_dong = df.groupby('dong')['transaction_real_price'].mean()
price_for_dong = price_for_dong.reset_index()

price_for_dong
```

```python
count_for_dong = df.groupby('dong')['transaction_real_price'].count()
count_for_dong = count_for_dong.reset_index()

count_for_dong
```

```python
merge_df = pd.merge(price_for_dong, count_for_dong, on='dong')
merge_df.columns = ['dong', 'mean_price', 'count']
merge_df
```

```python
merge_df[['loc', 'lat']] = merge_df['dong'].apply(search_location).apply(pd.Series)
```

```python
merge_df
```

# 27. 실습 - scatterplot으로 지역별 집 값 평균 시각화하기 2

```python
sns.scatterplot(data=merge_df, x='lat', y='loc', hue='dong', size='mean_price', sizes=(10, 200), legend=False)
```

```python
import plotly.express as px
fig = px.scatter(merge_df, x='lat', y='loc', color='dong', size='mean_price')
fig.show()
```

```python
fig = px.scatter(merge_df, x='lat', y='loc', color='dong', size='count')
fig.show()
```

# 28. 실습 - scatterplot 간단 예제 1

```python
import pandas as pd
import numpy as snp
import matplotlib.pyplot as plt
import seaborn as sns
```

## 군집데이터

## 팽귄데이터

```python
df = sns.load_dataset('penguins')
df
```

```python
numerical_columns = df.columns[2:6]
numerical_columns
```

```python
sns.scatterplot(data=df, x=numerical_columns[0], y=numerical_columns[1], hue='island', size=numerical_columns[3], sizes=(10, 200))
plt.show()
```
```python
import plotly.express as px
fig = px.scatter(df.dropna(), x=numerical_columns[0], y=numerical_columns[1], color='species', size=numerical_columns[3])
fig.show()
```
## 아이리스데이터

```python
df = sns.load_dataset('iris')
df
```

```python
numerical_columns = df.columns[:4]
numerical_columns
```

```python
sns.scatterplot(data=df, x=numerical_columns[0], y=numerical_columns[1], hue='species', size=numerical_columns[3], sizes=(10, 200))
plt.show()
```

```python
px.scatter(df, x=numerical_columns[0], y=numerical_columns[1], color='species', size=numerical_columns[3])

```

# 29.30 실습 - scatterplot 간단 예제 2-3

## 시계열 데이터

### 비행기 탑승자 데이터

```python
df = sns.load_dataset('flights')
df
```
```python
def monthToNum(shortMonth):
    shortMonth = shortMonth.lower()
    return {
            'jan': 1,
            'feb': 2,
            'mar': 3,
            'apr': 4,
            'may': 5,
            'jun': 6,
            'jul': 7,
            'aug': 8,
            'sep': 9, 
            'oct': 10,
            'nov': 11,
            'dec': 12
    }[shortMonth]
```

```python
df['month'] = df['month'].apply(monthToNum)
```

```python
df
```

```python
df.info()
```

```python
df['month'] = df['month'].astype('int64')
```

```python
sns.scatterplot(data=df, x='year', y='month', hue='passengers', size='passengers', sizes=(10, 200), legend=False, palette='RdYlBu_r')
```

```python
fig = px.scatter(df, x='year', y='month', color='passengers', size='passengers')
fig.show()
```

---

*Studied by 제로베이스 데이터스쿨*











