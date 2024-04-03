# 1. 이론 - Pandas 기초 강의 OT

### Pandas는 시계열 금융 분석 라이브러리를 찾다가 개발하게된 것.

### Pandas: PAnel DAtaS

### 판다스가 인기있는 이유

- 간편한 문법 (낮은 진입장벽)
- 다양한 기능
- 뛰어난 성능 (대용량 데이터 처리 가능)
- 다양한 포맷/데이터베이스와 연동 지원
- 지속적인 개선, 업데이트

# 2. 실습 - Pandas 설치

### 먼저 현재 컴에 깔려있는 라이브러리를 확인해보자.

```powershell
conda list
```
### 판다스 설치하기

```powershell
conda install pandas
```

# 3. 이론 - Series와 DataFrame 기본 개념

### Series 와 DataFrame

- Series는 Index만 구성되어 있다.
- DataFrame은 Column 과 Index 로 구성되어 있다.

### 클래스(Class)의 구성

- 속성 (Attributes)
- 기능 (Method)

=> 클래스를 인스턴스화 하면

=> 해당 클래스의 속성과 기능을 탑재한

객체 (Object) 생성

### Series

```python
import pandas as pd

data = [10, 20, 30, 40, 50]
index = ['a', 'b', 'c', 'd', 'e']
series = pd.Series(data, index=index)
```

### DataFrame

```python
import pandas ad pd

data = {
		'Name' : ['Alice', 'Bob', 'Charlie'],
		'Age' : [25, 30, 22],
		'Gender' : ['Female', 'Male', 'Male']
}
df = pd.DataFrame(data)
```

### 판다스 공식 문서 링크

: https://pandas.pydata.org/docs/reference/index.html

심심할때마다 훑어보기.

# 4. 이론 - Series 와 DataFrame 인덱싱

### 인덱서(Indexer)

- [] (Bracket Indexing)
라벨(인덱스 이름)이나 정수 인덱스를 이용하여 데이터에 접근 또는 슬라이싱 가능
series['label'] series[0]
- .loc[] (Label-based Indexing)
라벨(인덱스 이름)을 사용하여 데이터에 접근하거나 조작하는 인덱서
- .iloc[] (Integer-based Indexing)
정수 인덱스를 사용하여 데이터에 접근하거나 조작하는 인덱서
- .at[] (Fast Label-based Indexing)
. 1oc []과 유사한 라벨 기반 인덱싱을 제공하지만, 스칼라 값을 가져오는데 최적화
- .iat[] (Fast Integer-based Indexing)
    
    .loc [] 과 유사한 정수 기반 인덱싱을 제공하지만, 스칼라 값을 가져오는데 최적화

### 불리언(Boolean)인덱싱

**참(True)** 또는 **거짓 (False)값**을 가지는 조건을 활용하여 데이터를 선택하는 방법

# 5. 이론 - Series의 속성과 기능 1

### **pandas.Series.index**

시리즈의 인덱스(라벨)를 조회

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.index.html

**Series.index**

The index (axis labels) of the Series.
The index of a Series is used to label and identify each element of the underlying data. The index can be thought of as an immutable ordered set (technically a multi-set, as it may contain duplicate labels), and is used to index and align data in pandas.

### **pandas.Series.values**

시리즈의 값들을 Numpy 배열로 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.values.html

***property* Series.values[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L785-L825)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L785-L825)**

Return Series as ndarray or ndarray-like depending on the dtype.

```python
>>> pd.Series([1, 2, 3]).values
array ([1, 2, 31])
```

### **pandas.Series.dtype**

시리즈에 저장된 값들의 데이터 타입을 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.dtype.html

***property* Series.dtype[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L703-L714)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L703-L714)**

Return the dtype object of the underlying data.

```python
>>> s = pd.Series([1, 2, 3])
>>> s.dtype
dtype('int64')
```

### **pandas.Series.shape**

시리즈의 형태를 튜플로 반환-> shape 튜플 형태: (행의 수, 열의 수)

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.shape.html

***property* Series.shape[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L346-L357)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L346-L357)**

Return a tuple of the shape of the underlying data.

```python
>>> s = pd.Series([1, 2, 3])
>>> s.shape
(3,)
```

### **pandas.Series.size**

시리즈에 포함된 항목의 개수를 숫자로 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.size.html

For Series:

```python
>>> s = pd.Series(['Ant', 'Bear', 'Cow'])
>>> s
0     Ant
1    Bear
2     Cow
dtype: object
>>> s.size
3
```

For Index:

```python
>>> idx = pd.Index([1, 2, 3])
>>> idx
Index([1, 2, 3], dtype='int64')
>>> idx.size
3
```

### **pandas.Series.hasnans**

시리즈에 결측치 (NaN 또는 None)의 존재하는지 여부를 불리언 값으로 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.hasnans.html

### **pandas.Series.is_unique**

시리즈내에 중복되는 값이 없는지 여부를 불리언 값으로 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.is_unique.html

***property* Series.is_unique[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L1068-L1087)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L1068-L1087)**

Return boolean if values in the object are unique.

**Returns:**

**bool**

NaN (Not a Number)

- "숫자가 아님" 을 나타냄
- Numpy와 Pandas에서 누락된 데이터나 연산 중 오류로 인해 숫자 값을 얻을 수 없는 경우에 사용

None

- "아무런 값도 없음”을 나타냄
- Python의 내장 객체

### **[pandas.Series.name](http://pandas.series.name/)**

시리즈에 이름을 확인 및 지정

- 공식문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.name.html

***property* [Series.name](http://series.name/)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L730-L778)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L730-L778)**

Return the name of the Series.
The name of a Series becomes its index or column name if it is used to form a DataFrame. It is also used whenever displaying the Series using the interpreter.

**Returns:**

**label (hashable object)**

The name of the Series, also the column name if part of a DataFrame.

```python
>>> S = pd.Series([1, 2, 3], dtype=np.int64, name='Numbers')
>>> S
0    1
1    2
2    3
Name: Numbers, dtype: int64
>>> S.name = "Integers"
>>> S
0    1
1    2
2    3
Name: Integers, dtype: int64
```

# 6. 이론 - Series의 속성과 기능 2

### **pandas.Series.head**

- 공식문서링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.head.html

**Series.head(*n=5*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/generic.py#L5815-L5890)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/generic.py#L5815-L5890)**

Return the first n rows.

This function returns the first n rows for the object based on position. It is useful for quickly testing if your object has the right type of data in it.

For negative values of n, this function returns all rows except the last |n| rows, equivalent to `df[:n]`.

If n is larger than the number of rows, this function returns all rows.

**Parameters:**

**n : int, default 5**

Number of rows to select.

**Returns:**

**same type as caller**

The first n rows of the caller object.

### **pandas.Series.unique**

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.unique.html

**Series.unique()[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L2335-L2398)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L2335-L2398)**

Return unique values of Series object.
Uniques are returned in order of appearance. Hash table-based unique, therefore does NOT sort.

**Returns:**

**ndarray or ExtensionArray**

The unique values returned as a NumPy array. See Notes.

### **pandas.Series.duplicated**

시리즈 내의 각 원소가 중복되었는지를 불리언(Boolean) 형태로 나타내는 시리즈를 반환

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.duplicated.html

**Series.duplicated(*keep='first'*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L2519-L2597)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L2519-L2597)**

Indicate duplicate Series values.
Duplicated values are indicated as `True` values in the resulting Series. Either all duplicates, all except the first or all except the last occurrence of duplicates can be indicated.

**Parameters:**

**keep{‘first’, ‘last’, False}, default ‘first’**

Method to handle dropping duplicates:
• ‘first’ : Mark duplicates as `True` except for the first occurrence.
• ‘last’ : Mark duplicates as `True` except for the last occurrence.
• `False` : Mark all duplicates as `True`.

**Returns:**

**Series[bool]**Series indicating whether each value has occurred in the preceding values.

### **pandas.Series.value_counts**

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html

**Series.value_counts(*normalize=False*, *sort=True*, *ascending=False*, *bins=None*, *dropna=True*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L923-L1017)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/base.py#L923-L1017)**

Return a Series containing counts of unique values.
The resulting object will be in descending order so that the first element is the most frequently-occurring element. Excludes NA values by default.

**Parameters:**

**normalize : bool, default False**

If True then the object returned will contain the relative frequencies of the unique values.

**sortbool : bool, default True**

Sort by frequencies when True. Preserve the order of the data when False.

**ascending : bool, default False**

Sort in ascending order.

**bins : int, optional**

Rather than count values, group them into half-open bins, a convenience for `pd.cut`, only works with numeric data.

**dropna : bool, default True**

Don’t include counts of NaN.

**Returns:**

**Series**

### **pandas.Series.sort_values**

- 공식 문서 링크:

https://pandas.pydata.org/docs/reference/api/pandas.Series.values.html

시리즈의 값을  기준으로 정렬 (기본값: 오름차순)

**Series.sort_values(***, *axis=0*, *ascending=True*, *inplace=False*, *kind='quicksort'*, *na_position='last'*, *ignore_index=False*, *key=None*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L3678-L3877)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L3678-L3877)**

Sort by the values.
Sort a Series in ascending or descending order by some criterion.

**Parameters**

**axis{0 or ‘index’}**

Unused. Parameter needed for compatibility with DataFrame.

**ascendingbool or list of bools, default True**

If True, sort values in ascending order, otherwise descending.

**inplacebool, default False**

If True, perform operation in-place.

**kind{‘quicksort’, ‘mergesort’, ‘heapsort’, ‘stable’}, default ‘quicksort’**

Choice of sorting algorithm. See also **`[numpy.sort()](https://numpy.org/doc/stable/reference/generated/numpy.sort.html#numpy.sort)`** for more information. ‘mergesort’ and ‘stable’ are the only stable algorithms.

**na_position{‘first’ or ‘last’}, default ‘last’**

Argument ‘first’ puts NaNs at the beginning, ‘last’ puts NaNs at the end.

**ignore_indexbool, default False**

If True, the resulting axis will be labeled 0, 1, …, n - 1.

**keycallable, optional**

If not None, apply the key function to the series values before sorting. This is similar to the key argument in the builtin **`sorted()`** function, with the notable difference that this key function should be *vectorized*. It should expect a `Series` and return an array-like.

**Returns**

**Series or None**

Series ordered by values or None if `inplace=True`.

### **pandas.Series.describe**

- 공식 문서 링크: https://pandas.pydata.org/docs/reference/api/pandas.Series.describe.html#pandas-series-describe

**Series.describe(*percentiles=None*, *include=None*, *exclude=None*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/generic.py#L11731-L11978)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/generic.py#L11731-L11978)**

Generate descriptive statistics.
Descriptive statistics include those that summarize the central tendency, dispersion and shape of a dataset’s distribution, excluding `NaN` values.
Analyzes both numeric and object series, as well as `DataFrame` column sets of mixed data types. The output will vary depending on what is provided. Refer to the notes below for more detail.

**Parameters**

**percentileslist-like of numbers, optional**

The percentiles to include in the output. All should fall between 0 and 1. The default is `[.25, .5, .75]`, which returns the 25th, 50th, and 75th percentiles.

**include‘all’, list-like of dtypes or None (default), optional**

A white list of data types to include in the result. Ignored for `Series`. Here are the options:
• ‘all’ : All columns of the input will be included in the output.
• A list-like of dtypes : Limits the results to the provided data types. To limit the result to numeric types submit `numpy.number`. To limit it instead to object columns submit the `numpy.object` data type. Strings can also be used in the style of `select_dtypes` (e.g. `df.describe(include=['O'])`). To select pandas categorical columns, use `'category'`
• None (default) : The result will include all numeric columns.

**excludelist-like of dtypes or None (default), optional,**

A black list of data types to omit from the result. Ignored for `Series`. Here are the options:
• A list-like of dtypes : Excludes the provided data types from the result. To exclude numeric types submit `numpy.number`. To exclude object columns submit the data type `numpy.object`. Strings can also be used in the style of `select_dtypes` (e.g. `df.describe(exclude=['O'])`). To exclude pandas categorical columns, use `'category'`
• None (default) : The result will exclude nothing.

**Returns**

**Series or DataFrame**

Summary statistics of the Series or Dataframe provided.

### **pandas.Series.max : 시리즈의 최대값 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.max.html

### **pandas.Series.min : 시리즈의 최소값 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.min.html

### **pandas.Series.idxmax : 시리즈 최대값의 첫번째 항목의 인덱스 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.idxmax.html

### **pandas.Series.idxmin : 시리즈 최소값의 첫번째 항목의 인덱스 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.idxmin.html

### **pandas.Series.mean : 시리즈의 평균값을 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.mean.html

### **pandas.Series.median : 시리즈의 중앙값을 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.median.html

### **pandas.Series.mode : 시리즈의 최빈값을 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.mode.html

### **pandas.Series.sum : 시리즈내 원소들의 합을 반환**

https://pandas.pydata.org/docs/reference/api/pandas.Series.sum.html

### **pandas.Series.isin**

시리즈의 각 원소가 주어진 리스트에 포함되는지 여부를 불리언 ㄱ밧으로 반환

https://pandas.pydata.org/docs/reference/api/pandas.Series.isin.html

**Series.isin(*values*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L5477-L5553)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L5477-L5553)**

Whether elements in Series are contained in values.
Return a boolean Series showing whether each element in the Series matches an element in the passed sequence of values exactly.

**Parameters:**

**valuesset or list-like**The sequence of values to test. Passing in a single string will raise a `TypeError`. Instead, turn a single string into a list of one element.

**Returns:**

**Series**Series of booleans indicating if each element is in values.

**Raises:**

**TypeError**
• If values is a string

### **pandas.Series.apply**

시리즈의 각 항목에 함수를 적용하여 새로운 값을 생성합니다.

https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html

**Series.apply(*func*, *convert_dtype=_NoDefault.no_default*, *args=()*, ***, *by_row='compat'*, ***kwargs*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L4780-L4915)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/series.py#L4780-L4915)**

Invoke function on values of Series.
Can be ufunc (a NumPy function that applies to the entire Series) or a Python function that only works on single values.

**Parameters:**

**funcfunction**

Python function or NumPy ufunc to apply.

**convert_dtype : bool, default True**

Try to find better dtype for elementwise function results. If False, leave as dtype=object. Note that the dtype is always preserved for some extension array dtypes, such as Categorical.
***Deprecated since version 2.1.0:*** `convert_dtype` has been deprecated. Do `ser.astype(object).apply()` instead if you want `convert_dtype=False`.

**args : tuple**

Positional arguments passed to func after the series value.

**by_row : False or “compat”, default “compat”**

If `"compat"` and func is a callable, func will be passed each element of the Series, like `Series.map`. If func is a list or dict of callables, will first try to translate each func into pandas methods. If that doesn’t work, will try call to apply again with `by_row="compat"` and if that fails, will call apply again with `by_row=False` (backward compatible). If False, the func will be passed the whole Series at once.
`by_row` has no effect when `func` is a string.
***New in version 2.1.0.***

****kwargs**Additional keyword arguments passed to func.

**Returns:**

**Series or DataFrame**

If func returns a Series object the result will be a DataFrame.

```python
>>> def square(x):
...     return x ** 2
>>> s.apply(square)
London      400
New York    441
Helsinki    144
dtype: int64
```

### **pandas.Series.str**

시리즈의 속성에 접근할 수 있는 접근자(accessor) → 문자열 메서드들에 접근할 때 사용

https://pandas.pydata.org/docs/reference/api/pandas.Series.str.html

### **pandas.Series.str.contains**

문자열 포함 여부 확인

**Series.str.contains(*pat*, *case=True*, *flags=0*, *na=None*, *regex=True*)[[[source]](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/strings/accessor.py#L1200-L1336)](https://github.com/pandas-dev/pandas/blob/v2.2.1/pandas/core/strings/accessor.py#L1200-L1336)**

Test if pattern or regex is contained within a string of a Series or Index.
Return boolean Series or Index based on whether a given pattern or regex is contained within a string of a Series or Index.

**Parameters**

**pat : str**

Character sequence or regular expression.

**case : bool, default True**

If True, case sensitive.

**flag : sint, default 0 (no flags)**

Flags to pass through to the re module, e.g. re.IGNORECASE.

**na : scalar, optional**

Fill value for missing values. The default depends on dtype of the array. For object-dtype, `numpy.nan` is used. For `StringDtype`, `pandas.NA` is used.

**regex : bool, default True**

If True, assumes the pat is a regular expression.
If False, treats the pat as a literal string.

**Returns:**

**Series or Index of boolean values**

A Series or Index of boolean values indicating whether the given pattern is contained within the string of each element of the Series or Index.

# 7. 실습 - Random seed로 샘플데이터 만들기

```python
import random

random.randint(0,10)

random.seed(42)
random.randint(0,10)

for _ in range(5):
    print(random.randint(0,10))
```

- 상세 설명
    
    이 코드는 `random` 모듈을 사용하여 난수를 생성하는 간단한 예시입니다. Python의 `random` 모듈은 난수를 생성할 때 사용되며, 여기서는 특히 정수 난수를 생성하는 데 사용됩니다.
    
    1. `import random`: 이 줄은 `random` 모듈을 가져옵니다. 이 모듈은 난수를 생성하는 함수를 포함하고 있습니다.
    2. `random.randint(0,10)`: `randint` 함수는 주어진 두 정수 사이에서 난수 정수를 생성합니다. 여기서는 0과 10 사이의 정수 중에서 하나를 무작위로 선택합니다. 이 코드 라인은 단순히 난수를 생성만 하고 출력하거나 변수에 저장하지는 않습니다.
    3. `random.seed(42)`: `seed` 함수는 난수 생성기의 초기값을 설정합니다. 같은 시드 값으로 난수 생성기를 초기화하면, 시드 값을 설정한 이후에 생성되는 난수의 순서가 항상 동일합니다. `42`라는 값을 시드로 사용함으로써, 이 코드를 실행할 때마다 같은 순서의 난수를 얻을 수 있습니다.
    4. 다시 `random.randint(0,10)`을 호출합니다. 이전에 시드 값을 설정했기 때문에, 이 코드를 처음부터 다시 실행할 때마다 이 줄에서 생성되는 난수는 항상 같을 것입니다.
    5. `for _ in range(5):` 반복문을 사용하여 다음 라인의 코드를 5번 실행합니다. `_`는 관례적으로 사용되는 변수 이름으로, 반복문에서 인덱스를 사용하지 않을 때 쓰입니다.
    6. `print(random.randint(0,10))`: 이 줄은 0과 10 사이의 난수를 생성하고 이를 출력합니다. 위에서 설정한 시드 값 때문에, 이 반복문이 실행될 때마다 동일한 5개의 난수가 순서대로 생성되어 출력됩니다.
    
    이 코드는 난수 생성의 기본적인 사용법을 보여주며, 특히 `random.seed` 함수를 사용하여 생성되는 난수의 일관성을 보장하는 방법을 설명합니다. 데이터 분석에서 난수 생성은 시뮬레이션, 부트스트랩 샘플링, 무작위 실험 배정 등 다양한 상황에서 중요하게 사용됩니다. 코드 자체는 비효율적이라고 볼 부분이 없으며, 기본적인 난수 생성에 관한 좋은 예시입니다.
    

```python
random.seed(42) # 무작위 숫자 시작점.

for _ in range(5):
    print(random.randint(0,10))
```

- 상세 설명
    
    숫자는 아주 랜덤한 것은 아니고 알고리즘에 의해 어느정도 규칙은 있어서 어느 사용자나 42를 입력하면 같은 값이 반환된다.

```python
grade = [l for l in'ABCDF']

for _ in range(5):
    print(random.choice(grade))
```

```python
grade = [l for l in'ABCDF']

data = [random.choice(grade) for _ in range(5)]
data
```

- 상세 설명
    
    요 ‘choice’ 구문으로 입력하면 리스트 안에 값이 담긴다.

```python
grade = [l for l in'ABCDF']

data = random.choices(grade,k=5)
data
```

- 상세 설명
    
    ‘choices’를 활용해도 리스트에 담긴다.

### Faker 설치

```python
%pip install Faker
```

- 상세 설명
    
    Faker가 콘다에서는 불러올 수 없어서 이 방식으로 설치한다.

```python
from faker import Faker

fake = Faker()

names = [fake.name() for _ in range(10)]
print(names)
```

- 상세 설명
    
    이 코드는 `Faker` 라이브러리를 사용하여 가짜 이름을 생성하는 예시입니다. `Faker`는 테스트 데이터를 생성하기 위해 자주 사용되는 Python 라이브러리로, 가짜 이름, 주소, 이메일 등 다양한 종류의 데이터를 생성할 수 있습니다.
    
    1. `from faker import Faker`: 이 줄은 `Faker` 클래스를 `faker` 패키지에서 가져옵니다. 이 클래스를 사용하여 가짜 데이터 생성기 인스턴스를 생성할 수 있습니다.
    2. `fake = Faker()`: `Faker` 클래스의 인스턴스를 생성하고, 이를 `fake` 변수에 할당합니다. 이 인스턴스를 사용하여 가짜 데이터를 생성할 것입니다.
    3. `names = [fake.name() for _ in range(10)]`: 리스트 컴프리헨션을 사용하여 10개의 가짜 이름을 생성하고 이를 `names` 리스트에 저장합니다. `fake.name()` 함수는 호출될 때마다 새로운 가짜 이름을 반환합니다. 여기서 `_`는 반복문에서 인덱스를 사용하지 않을 때 관례적으로 사용되는 변수 이름입니다.
    4. `print(names)`: 생성된 가짜 이름들이 저장된 `names` 리스트를 출력합니다. 이 코드를 실행하면, 10개의 다른 가짜 이름이 리스트 형태로 출력됩니다.
    
    이 코드는 데이터 분석가가 실제 데이터를 사용하기 전에 데이터 처리 로직을 테스트하거나, 민감한 개인정보를 포함하지 않는 샘플 데이터를 필요로 할 때 유용합니다. 예를 들어, 사용자 인터페이스의 프로토타입을 개발하거나 데이터베이스의 기능을 테스트할 때 실제 사용자 이름 대신 가짜 이름을 사용할 수 있습니다.
    
    이 코드는 `Faker` 라이브러리의 기본적인 사용법을 잘 보여주고 있으며, 특별히 비효율적인 부분은 없습니다. 데이터 분석 프로젝트에서는 이와 같은 방법으로 가짜 데이터를 생성하여 다양한 시나리오를 시뮬레이션하거나 테스트하는 데 활용할 수 있습니다.

```python
from faker import Faker

fake = Faker()

names = [fake.name() for _ in range(10)]
first_names = [fake.first_name_female() for _ in range(10)]
jobs = [fake.job() for _ in range(10)]

print(names)
print(first_names)
print(jobs)
```

```python
fake = Faker('ko_KR')   # 로컬라이제이션 가능

names = [fake.name() for _ in range(10)]
first_names = [fake.first_name_female() for _ in range(10)]
jobs = [fake.job() for _ in range(10)]

print(names)
print(first_names)
print(jobs)
```

```python
fake = Faker('ko_KR')   # 로컬라이제이션 가능
Faker.seed(42)

names = [fake.name() for _ in range(10)]
first_names = [fake.first_name_female() for _ in range(10)]
jobs = [fake.job() for _ in range(10)]

print(names)
print(first_names)
print(jobs)
```

- 상세 설명
    
    `Faker.seed(42)` 로 시드를 주면 모든 사람이 같은 값이 생성된다.

# 8. 실습 - Series 만들기

### 먼저 value와 index 생성

```python
values = list(range(5))
index = [letter for letter in 'abcde']

print(values)
print(index)
```

### 위의 index 와 values 를 가지고 Series 생성

```python
series = pd.Series(values, index=index)
series
```

### Values 는 Series 와 같니?

```python
values == series
```

### 파이썬의 딕셔너리 dict 형태로 index와 values를 담아보자.

```python
py_dict = dict(zip(index,values))
py_dict
```

### 딕셔너리 형태의 index와 values를 series 에 담아보자.

```python
series_dict = pd.Series(py_dict)
series_dict
```

### 하지만 이때 py_dict 와 series_dict 의 값은 같지 않다고 한다.

```python
py_dict.values() == series_dict 
```

딕셔너리가 키값에 대응하는 값을 가진 구조라 그렇다.

딕셔너리에는 순서가 없다.

반면에 시리즈는 인덱스 값을 가진 value. 순서가 있는 배열.

그래서 두 데이터를 직접적으로 비교할 수 없다.

### 리스트에 담긴 파이썬 딕셔너리 값은 series_dict와 비교 가능.

```python
list(py_dict.values()) == series_dict
```

# 9. 실습 - Series 인덱싱과 슬라이싱 1

```python
random_seed = 42

# 요 설정을 맞추어야 누구나 동일한 값이 나온다.
```

```python
faker = Faker('ko_KR')
Faker.seed(random_seed)

# 실습할 데이터 만들기

names = [faker.name() for _ in range(10)]
ages = [random.randint(25,50) for _ in range(10)]
index = [chr(ord('A')+i) for i in range (10)]
print(names)
print(ages)
print(index)
```

- 상세 설명
    
    이 코드는 한국어 가짜 이름을 생성하고, 25세에서 50세 사이의 난수 나이를 생성하며, A부터 J까지의 알파벳 문자를 인덱스로 하는 리스트를 만드는 예시입니다. 이 과정은 특히 데이터 분석 실습 또는 가상 데이터셋 생성에 유용하게 사용됩니다.
    
    1. `faker = Faker('ko_KR')`: `Faker` 인스턴스를 생성할 때 `'ko_KR'`을 인자로 전달하여 한국어로 가짜 데이터를 생성하도록 설정합니다. 이로 인해 `faker.name()` 함수는 한국어 이름을 반환하게 됩니다.
    2. `Faker.seed(random_seed)`: 모든 `Faker` 인스턴스에 대해 시드 값을 설정합니다. 이 코드에서 `random_seed`는 미리 정의된 변수여야 합니다(이 예제에서는 `random_seed`의 값이 지정되지 않았으므로, 실제 코드에서는 이 값을 설정해야 합니다). 시드 값을 설정함으로써, 코드를 실행할 때마다 동일한 순서의 가짜 데이터를 생성할 수 있습니다. 이는 결과의 재현 가능성을 보장합니다.
    3. `names = [faker.name() for _ in range(10)]`: 한국어 이름 10개를 생성하여 `names` 리스트에 저장합니다.
    4. `ages = [random.randint(25,50) for _ in range(10)]`: 25세에서 50세 사이의 난수를 10개 생성하여 `ages` 리스트에 저장합니다. 난수 생성을 위해 Python의 기본 `random` 모듈의 `randint` 함수를 사용합니다.
    5. `index = [chr(ord('A')+i) for i in range (10)]`: A부터 시작하여 10개의 알파벳 문자를 생성하여 `index` 리스트에 저장합니다. `ord('A')`는 문자 'A'의 유니코드 값을 반환하고, 여기에 `i`를 더해 다음 문자의 유니코드 값을 계산한 후, `chr` 함수를 사용하여 이 값을 문자로 변환합니다.
    6. 마지막으로, `print(names)`, `print(ages)`, `print(index)`를 통해 생성된 리스트들을 출력합니다. 이는 생성된 가짜 데이터를 확인하기 위함입니다.
    
    이 코드는 데이터 분석 실습에 사용할 가상의 데이터셋을 생성하기 위한 좋은 방법을 제공합니다. 가짜 데이터를 사용함으로써 실제 데이터를 처리하는 로직을 개발하고 테스트할 수 있으며, 이 과정에서 민감한 개인 정보를 다루는 위험을 피할 수 있습니다. 또한, 한국어 환경에 특화된 데이터를 생성하는 데 있어 `Faker('ko_KR')`의 사용은 매우 유용합니다.

```python
ns = pd.Series(names,index=index)
ns
```

### loc, iloc, at, iat 테스트

```python
print('ns[2]:', ns[2])
print("ns['D']:", ns['D'])

print("ns.loc['D]",ns.loc['D'])
print("ns.iloc[2]",ns.iloc[2])

print("ns.at['D']", ns.at['D'])
print("ns.iat[2]:",ns.iat[2])
```

```python
tmp = pd.Series(names[:3],index=[0,2,5])
display(tmp)
print('tmp[0]:',tmp[0]) # 김수민
print('tmp.loc[2]:',tmp.loc[2]) # 서정남 - 라벨 사용
print('tmp.iloc[2]:',tmp.iloc[2]) # 김영자 - 정수기반 
print('tmp[2]:',tmp[2]) # 서정남 - 라벨 사용
```


# 10. 실습 - Series 인덱싱과 슬라이싱 2

```python
display(ns)
new_ns = ns['B':'E']
new_ns
print(ns.iloc[0]) # 위치기반 값 반환
print(new_ns.iloc[0]) # 위치기반 값 반환
```

# 11. 실습 - Series 속성

```python
ns.index
```

```python
ns.values
```

```python
ns.dtype
```

```python
ns.shape # 튜플형태 반환. 10개의 행이 있는 데이터. # 시리즈라서 열 데이터는 없음
```

```python
ns.size
```

```python
ns.hasnans
ns[0] = np.nan
print(ns)
print(ns.hasnans)
```

```python
ns.is_unique # 유니크 값 반환
```

```python
ns.is_unique
ns['I':'J']='강상구' # 값 바꾸기
ns
```

```python
ns.is_unique
```

```python
ns.name = '시리즈 테스트 - 이름'
ns
```

데이터 프레임에 이름 적용 됨.

# 12. 실습 - Series 기능 1

```python
display(ns.head(6))
display(ns.tail(3))
```

```python
ns.unique()
```

```python
ns.duplicated()
```

```python
ns.duplicated(keep='last') # keep 파라미터 - 마지막값을 keep 하고싶어.
```

```python
ns.value_counts
```

```python
ns.value_counts(dropna=False) #nan을 드롭하지 말아줘
```

```python
ns.value_counts(dropna=False,ascending=True)
```

```python
ns.value_counts(dropna=False,sort=False)
```

```python
ns.value_counts(normalize=True,dropna=False,sort=False) # 각각의 값의 비중을 알고싶어. 비율. ratio.
```

```python
ns
```

```python
sorted_ns = ns.sort_values()
sorted_ns
```

```
display(ns)
sorted_ns = ns.sort_values(na_position='first') # na_position='first' 결측치가 첫번째로 오게 된다.
display(sorted_ns)
```

```python
ns.describe()
```

# 13. 실습 - Series 기능 2

```python
ages_sr = pd.Series(ages,index=index)
ages_sr
```

```python
ages_sr.describe()
```

```python
ages_sr.sort_values().values
```

```python
ages_sr.idxmax()
```

```python
ages_sr.isin([27,50,15])
```

```python
def square(x):    # 함수 정의하기
    return x**2   # 제곱

squared = ages_sr.apply(square)
squared
```

```python
ages_sr.apply(lambda x: x+100) # lambda 를 이용하면 함수없이 적용 가능.
```

```python
ages_sr.add(150) # 값이 int 일 경우 105씩 더하기
```

```python
ns
```

```python
ns.add(' 님') # 값이 문자형 혹은 숫자형일때는 add 가능. 값이 문자와 숫자가 동시에 있으면 add 불가능.
```

```python
ns.str.contains('구')
```

# 14. 이론 - DataFrame의 속성과 기능

### index

데이터프레임의 인덱스(행의 라벨)를 조회

DataFrame.index
The index (row labels) of the DataFrame.

### columns

데이터프레임의 컬럼(열의 라벨)을 조회

DataFrame. columns
The column labels of the DataFrame.

### values

데이터프레임의 값들을 2차원 Numpy 배열로 반환
property DataFrame. values

Return a Numpy representation of the DataFrame.
Only the values in the DataFrame will be returned, the axes labels will be removed.

Returns: numpy.ndarray
The values of the DataFrame.

### dtypes

각 열의 데이터 타입을 시리즈로 반환
property DataFrame.dtypes

Return the dtypes in the DataFrame.
This returns a Series with the data type of each column. The result's index is the original DataFrame's columns. Columns with mixed types are stored with the object dtype. See the User Guide for more.

Returns: pandas.Series
The data type of each column.

### shape

데이터프레임의 형태를 튜플로 반환 -> shape 튜플 형태: (행의 수, 열의 수)
property DataFrame. shape

Return a tuple representing the dimensionality of the DataFrame.

### size

데이터프레임에 있는 총 원소의 개수를 숫자로 반환 (=행의 개수 X 열의 개수)
property DataFrame.size

Return an int representing the number of elements in this object.
Return the number of rows if Series. Otherwise return the number of rows times number of columns if DataFrame.

### T

데이터프레임의 전치(transpose)를 반환-> 행과 열을 바꾼 데이터프레임

property DataFrame. T
The transpose of the DataFrame.
Returns: DataFrame
The transposed DataFrame.

### head (n) & tail(n)

데이터프레임의 첫(head) 또는 마지막(tail) n개의 항목을 반환

### describe()

데이터프레임의 기초 통계 정보를 요약하여 시리즈나 데이터프레임을 반환 (평균, 표준편차, 최솟값, 최댓값, 중간값 등)

- > 데이터 타입이 object, number인 시리즈가 있는 경우, 타입이 number 열(column)의 통계만 기본 반환
- > include 파라미터 조정하여 전체 통계도 접근 가능

DataFrame.describe(percentiles=None, include=None, exclude=None)

include : 'all', list-like of dtypes or None (default), optional

### info()

데이터프레임의 요약 정보를 출력 (각 열의 데이터 타입, 누락된 값의 개수 등)

[[DataFrame.info](http://dataframe.info/)](http://dataframe.info/) (verbose=None, buf=None, max_cols=None, memory_usage=None, show_counts=None)

### isna() , isnull()

데이터프레임의 각 요소가 누락된 값(NA 또는 NaN)인지 여부를 나타내는 불리언 데이터프레임을 반환

**DataFrame. isna ()**
Detect missing values.

**DataFrame.isnull()**
DataFrame.isnull is an alias for DataFrame.isna.

Return a boolean same-sized object indicating if the values are NA. NA values, such as None or `numpy NaN`, gets mapped to True values. Everything else gets mapped to False values.
Characters such as empty strings `‘’` or `numpy.inf` are not considered NA values (unless you set `pandas.options.mode.use_inf_as_na = True` ).

**Returns: DataFrame**
Mask of bool values for each element in DataFrame that indicates whether an element is an NA value.

### fillna( )

누락된 값에 대해 다른 값으로 대체

`DataFrame.fillna (value=None, *, method=None, axis=None, inplace=False, Limit=None, downcast=None)`

Fill NA/NaN values using the specified method.

**Parameters:** 

**value:** scalar, dict, Series, or DataFrame
**axis:** (0 or 'index', 1 or 'columns")

### dropna()

누락된 값(NaN)이 있는 행을 삭제

`DataFrame.dropna(*, axis=0, how=_NoDefault.no_default, thresh=_NoDefault.no _default, subset=None, inplace=False, ignore_index=False)`
Remove missing values.*

***Parameters:*** 

***axis*:** (0 or 'index', 1 or 'columns'), default O 

**how:** ('any, 'all'), default 'any' 

**thresh:** int, optional
Require that many non-NA values. Cannot be combined with how. 

**subset :** column label or sequence of labels, optional

Labels along other axis to consider, e.g. if you are dropping rows these would be a list of columns to include.

**inplace :** bool, default False
Whether to modify the DataFrame rather than creating a new one. 

**ignore_index :** bool, default `False`
if `True`, the resulting axis will be labeled 0, 1,..., n - 1.

**Returns: DataFrame or None**

DataFrame with NA entries dropped from it or None if `inplace=True`.

### drop ()

특정 행 또는 열을 삭제
`DataFrame.drop (labels=None, *, axis=0, index=None, columns=None, level=None, inplace=False, errors='raise')`

Drop specified labels from rows or columns.

Remove rows or columns by specifying label names and corresponding axis, or by specifying directly index or column names. When using a multi-index, labels on different levels can be removed by specifying the level. See the user guide for more information about the now unused levels.

**Parameters:** 

**labels : single label or list-like**
Index or column labels to drop. A tuple will be used as a single label and not treated as a list-like.

**axis : (0 or 'index', 1 or 'columns"), default 0**
Whether to drop labels from the index (0 or 'index') or columns (1 or 'columns').

**index : single label or list-like**
Alternative to specifying axis ( labels, axis=0 is equivalent to index=labels ).

**columns : single label or list-like**
Alternative to specifying axis ( labels, axis=1 is equivalent to columns=labels ).

### reset_index()

인덱스를 기본 숫자 인덱스로 재설정

DataFrame.reset_index (level=None, *, drop=False, inplace=False, col_level=0, col_fill='', allow_duplicates=_NoDefault.no_default, names=None)

### sort_values ()

시리즈의 값을 기준으로 정렬 (기본값: 오름차순)

DataFrame.sort_values(by, *, axis=0, ascending=True, inplace=False, kind='quicksort', na_position='last', ignore_index=False, key=None)
Sort by the values along either axis.

```python
>>> df.sort_values(by='col1', ascending=False, na_position='first')
  col1  col2  col3 col4
3  NaN     8     4    D
4    D     7     2    e
5    C     4     3    F
2    B     9     9    c
0    A     2     0    a
1    A     1     1    B
```

# 15. 실습 - DataFrame 만들기

```python
# 실습 데이터 만들기
names_sr = pd.Series(names, index=index, name='이름')
ages_sr = pd.Series(ages, index=index, name='나이')
display(names_sr)
display(ages_sr)
```

```python
# 데이터프레임 생성
df1 = pd.DataFrame(names_sr)
df1
```

```python
df1['나이'] = ages_sr # 나이 콜룸에 'ages_sr' 값을 넣어서 데이터프레임 만들기
df1
```

```python
# 이름 열과 행의 갯수가 맞지 않는 열 '나이'를 추가.
extended_ages = [14,15,*ages]
extended_ages

# df1에 행의 갯수가 맞지 않는 열 '나이2'추가 시도.
df1['나이2'] = extended_ages
df1 

# 행의 갯수가 맞지 않으면 오류가 난다.
```

```python
faker = Faker('ko_KR')
Faker.seed(random_seed)

jobs = [faker.job() for _ in range(10)]
jobs
```

```python
df_dict = {'이름':names_sr, '나이':ages_sr, '직업':jobs}
df_dict
```

```python
df2 = pd.DataFrame(df_dict) # 위의 딕셔너리를 데이터 프레임화 할 수 있을까?
df2
```

```python
df1['직업'] = jobs
df1 == df2
```

# 16. 실습 - DataFrame 인덱싱과 슬라이싱

### loc와 iloc

```python
df2['나이']['A'] # 나이 열에 A 행에 있는 값 반환
```

```python
df2.loc['A'] # A 행에 있는 값 반환
```

```python
df2.iloc[3] # 4번째 있는 값 반환
```

```python
df2.loc['A':'F','나이'] # 라벨 슬라이스 가능
```

```python
df2.iloc[:,2] # 2번째 열에 있는 값들이 반환.
```

```python
df1.iloc[1:4,2] # 1:4번째 행의 2번째 열의 값들을 반환.
```

### 조건에 맞는 값 반환

```python
age_above_40 = df2['나이'] > 40 # 조건 값에 맞는 값 반환
age_above_40
```

```python
df2[df2['나이']>30] # 조건 값에 맞는 값 반환
```

```python
df2[df2['직업']=='철도 및 전동차 기관사'] # 조건 값에 맞는 값 반환
```

### 슬라이스

```python
df2['직업']
```

```python
df2[['직업']]
```

# 17. 실습 - DataFrame 속성

```python
df2.columns
```

```python
df2.values
```

```python
df2.dtypes
```

```python
df2.shape
```

```python
df2.size
```

```python
df2_T = df2.T
df2_T
```

```python
df2_T.shape
```

# 18. 실습 - DataFrame 기능 1

```python
df2.head(8)
df2.tail(11) # 실제 행의 값보다 많아도 있는만큼만 반환해준다.
```

```python
df2.describe(include='all')   # include='all' 파라미터 적용하면 문자열에 대한 값도 반환해준다.
```

```python
df2.loc['I','나이']  = np.NaN # I 인덱스의 나이
```

```python
df2['이름']['B'] = '김재호' # 이렇게 하면 Warning이 뜨면서 너가 예상치 못한 일이 일어날 수 있다고 해준다.
```

```python
df2.loc['J','이름'] = None
```

```python
df2 # Warning 이 뜨긴 하지만 모든 설정이 다 정상적으로 나온다.
```

```python
df2.describe(include='all')
```

```python
df2.info()
```

```python
df2.isna() # NaN 값 반환
```

```python
df2.fillna('홍길동') # 이렇게 하면 나이도 홍길동이 되어버린다.
```

```python
df2.fillna({'이름':'홍길동'}) # 이렇게 딕셔너리 타입으로 하면 제대로 적용된다.
```

```python
fillna_df = df2.fillna({'이름':'홍길동','나이':df2['나이'].mean().astype(int)}) # 나이값은 나이의 평균값을 정수로 반환 (astype(int))
fillna_df
```

# 19. 실습 - DataFrame 기능 2

```python
df2.dropna() #NaN 값이 있었던 행 2개가 사라졌다.
```

```python
df2.dropna(axis=1) #NaN 값이 있었던 열이 사라졌다.
```

```python
df2.dropna(subset='이름') #이름에 결측치 있는 행만 사라졌다.
```

```python
df2.dropna(subset=['이름','나이']) #이름과 나이에 결측치 있는 행만 사라졌다.
```

```python
df2.drop('A') # A 행이 사라졌다.
```

```python
df2.drop(['A','B']) # A,B행이 사라졌다.
```

```python
df2.drop(index=['A','C']) # A 와 C 행이 사라졌다. (또 다른 방법)
```

```python
df2.drop(columns=['나이']) # 나이 열이 사라졌다. (또 다른 방법)
```

```python
iidx_df = df2.reset_index(drop=True) # 기존의 인덱스가 열로 바뀌었고 새 인덱스는 정수형태로 바뀌었다.
iidx_df
```

```python
df2.sort_values(by='나이') #나이 기준으로 오름차순 정렬
```

```python
df2.sort_values(by=['나이','이름']) #나이, 이름 기준으로 오름차순 정렬
```

```python
df2.sort_values(by=['나이','이름'], na_position='first') #나이, 이름 기준으로 오름차순 정렬 # NaN 값이 제일 위에 정렬
```

```python
df2.sort_values(by=['나이','이름'], na_position='first', ignore_index=True) #나이, 이름 기준으로 오름차순 정렬 # NaN 값이 제일 위에 정렬 # 기존의 인덱스를 새 정수값으로 반환
```

---

*Studied from 제로베이스 데이터 스쿨*