29/MAR/2024

---

# 4. pyspark로 데이터 읽어오기

```sql
# 아까 생성한 spark session 객체인 spark를 이용해 데이터프레임 객체 생성하기
df = spark.read.csv(
    path="Iowa_Liquor_Sales.csv", header=True, inferSchema=True
    )
```

- csv 포맷 말고도 JSON, Parquet, Avro, ORC, JDBC 등 다양한 파일 형식 읽기를 지원함
- header: 열 이름이 데이터 내에 포함되어 있으면 True
- inferschema: 스키마 자동 설졍 (=True)

```sql
import pandas as pd

temp = pd.read_csv("Iowa_Liquor_Sales.csv")
```

- 대용량 파일을 불러올 경우 pandas는 지원하지 않는다.

---

### **여기서 잠깐 (1): pyspark가 지원하는 다양한 파일 형식**

1. csv
- 단순한 값 목록
- 각 항목은 쉼표 또는 다른 구분 문자로 나타냄
- 첫 번째 헤더 필드 행은 선택

```sql
-- 예시
Film,Genre,RottenTomatoesRatings,AudienceRatings,Budget(million),Yearofrelease
(500) Days of Summer,Comedy,87,81,8,2009
"10,000 B.C.",Adventure,9,44,105,2008
12 Rounds,Action,30,52,20,2009
127 Hours,Adventure,93,84,18,2010
17 Again,Comedy,55,70,20,2009
2012,Action,39,63,200,2009
27 Dresses,Comedy,40,71,30,2008
30 Days of Night,Horror,50,57,32,2007
30 Minutes or Less,Comedy,43,48,28,2011
```

1. json
- 사람이 읽을 수 있는 텍스트를 사용하여 데이터를 저장하고 전송
- 데이터 공유를 위한 개방형 표준 파일 형식

```sql
{"데이터이름": 값}
{
    "name": "Shara",
    "age": 45,
    "weight": 53.4
}
```

1. JDBC
- 자바에서 데이터베이스에 접속할 수 있도록 하는 자바 API
- 즉, DB의 데이터를 불러와 데이터프레임으로 처리

```sql
df = spark.read.jdbc(
    "jdbc:mysql://localhost:3306/db_name",
    "table",
    properties={
      "user": "root",
      "password": "root",
      "driver":"com.mysql.cj.jdbc.Driver"
      }
    )
```

### **빅데이터를 위한 파일 포맷**

Avro, Parquet, ORC

- 기계가 읽을수 있는 바이너리 포맷
- 여러개의 디스크로 나뉘어질수 있으며 이 특징으로 인해 확장성과 동시처리가 가능

1. Avro
- row (행) 기반으로 저장
- 따라서, 모든 필드에 접근해야 할때 유용 (큰 분량을 쓰는데 유리)
- 가장 compatible한 플랫폼: Kafka, Druid

addCode

addText

1. **Parquet**
- **Column (열) 기반 저장**
- 따라서, 특정 필드 (열)에 자주 접근해야할 때 유용 (큰 분량을 읽어서 분석해야하는 환경에 최적화)
- 가장 compatible한 플랫폼: Impala, Spark
1. ORC
- Column (열) 기반 저장
- 따라서, 특정 필드 (열)에 자주 접근해야할 때 유용 (큰 분량을 읽어서 분석해야하는 환경에 최적화)
- 가장 compatible한 플랫폼: Hive, Presto

### **여기서 잠깐 (2): 스키마가 무엇인가요?**

- 데이터 베이스에서 데이터가 구성되는 방식과 서로 다른 엔티티(entities)간의 관계를 설명
- 간단히 말해서 데이터 구조를 설명하는 것

(예시) 이름, 타입, primary 키 여부를 설정

```sql
CREATE TABLE movies (
    id INTEGER PRIMARY KEY,
    title TEXT,
    director TEXT,
    year INTEGER,
    length_minutes INTEGER
);
```

---

```sql
# 데이터프레임을 노출
# 기본적으로 20개의 row가 노출됨
df.show()
```

```sql
df.show(5)
```

```sql
df.columns
```

```sql
df.printSchema()
```

# 4-2. yspark에서 데이터 저장하기

### spark에 최적화되어있는 parquet 파일로 저장해봅시다 !

```sql
# ctrl + m + b : 아래셀 추가
# ctrl + m + a : 윗셀 추가
```

```sql
# parquet file column 명으로 들어갈 수 없는 문자열 제거해주기
# 딕셔너리 형태로 만들기
def replace_word(col_name): # 열명을 바꿀거니까  col_name
  replace_words = {
      " ": "",
      "(": "",
      ")": ""
  }
  # for 문 활용 함수 생성
  for k in replace_words:
    col_name = col_name.replace(k, replace_words[k])
  return col_name

for col in df.columns:
  df = df.withColumnRenamed(col, replace_word(col))
```

- 상세 설명
    
    이 코드는 파이썬과 PySpark을 사용하여 데이터프레임의 열 이름에 있는 일부 문자열을 제거하고, 그 결과를 새로운 열 이름으로 적용하는 과정을 설명합니다. PySpark은 큰 데이터를 처리하기 위한 아파치 스파크의 파이썬 API입니다. 이 코드는 특히 Parquet 파일과 같은 파일 포맷에서 열 이름으로 사용할 수 없는 특정 문자들을 제거하는 데 유용합니다.
    
    ### 코드 설명
    
    1. `replace_word`라는 함수를 정의합니다. 이 함수는 한 개의 인자, `col_name` (열 이름)을 받습니다.
    2. `replace_words`라는 딕셔너리에 열 이름에서 제거하고자 하는 문자를 키(key)로, 대체할 문자열(이 경우 빈 문자열)을 값(value)으로 설정합니다. 여기서는 공백(`" "`), 괄호(`"("`, `")"`)를 제거하려고 합니다.
    3. `for` 루프를 사용하여 `replace_words` 딕셔너리의 모든 키를 반복하고, 해당 키가 `col_name`에 존재하는 경우, 해당 키를 딕셔너리의 값으로 대체합니다. 이는 `str.replace()` 메소드를 사용하여 수행됩니다.
    4. 변경된 `col_name`을 반환합니다.
    
    이어서, 데이터프레임 `df`의 모든 열 이름을 순회하는 루프를 실행합니다. 각 열 이름에 대해, `withColumnRenamed` 메소드를 사용하여 기존 열 이름을 `replace_word` 함수를 통해 변경된 열 이름으로 업데이트합니다.
    
    ### 개선 제안
    
    위 코드는 목적에 맞게 잘 작성되었으나, PySpark의 `withColumnRenamed`를 반복적으로 호출하는 것은 성능 저하를 일으킬 수 있습니다. PySpark는 변환 작업을 즉시 수행하지 않고, 액션(예: `.show()`, `.collect()`)이 호출될 때까지 작업을 미룹니다. 그러나, `withColumnRenamed`를 매 열마다 호출하면, 이러한 변환들이 누적되어 실행 계획을 복잡하게 만들 수 있습니다.
    
    개선된 접근 방식은 모든 열 이름을 한 번에 변경하는 것입니다. 아래는 이를 위한 간단한 코드 예시입니다.
    
    ```python
    from pyspark.sql.functions import col
    
    # 열 이름을 한 번에 모두 변경하기 위한 딕셔너리 생성
    rename_exprs = {col: replace_word(col) for col in df.columns}
    
    # `selectExpr`를 사용하여 모든 열 이름을 한 번에 변경
    df = df.selectExpr(*(f"`{col}` as `{rename}`" for col, rename in rename_exprs.items()))
    
    ```
    
    이 방식은 모든 열 이름 변경을 단일 작업으로 처리하여 성능을 향상시키고 코드의 가독성을 높일 수 있습니다.
    

```sql
df.columns # 컬럼명 list 반환
```

### 파일을 parquet 형식으로 저장하기

```sql
df.write.format("parquet").save(
    path = "data_parquet",
    header=True)
```

- 본인 구글 드라이브에 저 data_parquet file을 저장해주시면 되구요
- zip으로 압축을해서 올려주세요
- 코랩에서 zip압출 풀기 후 사용하도록 하겠습니다.

### 저장된 parquet형식 파일 내 컴으로 다운로드 하기

```sql
# 파일 다운로드 받아두기: 저장한 데이터는 앞으로 계속 쓸 수 있도록 zip 파일로 변환해 구글 드라이브에 업로드해주세요!
# 폴더 명은 data_parquet
# 다운 받아진 모든 파일을 data_parquet 폴더에 넣어주세요.
from google.colab import files
download_list = os.listdir("./data_parquet")
for file_name in download_list:
  if file_name[-3:] != 'crc':
    files.download("./data_parquet/" + file_name)
```

# 4-3. pyspark dataframe (csv vs parquet)

### 먼저 구글 드라이브 계정으로 로그인하고 데이터 압축을 풀자.

```sql
from google.colab import drive
drive.mount('/content/gdrive') # 셀을 실행시키면 뜨는 창에 연결할 구글 드라이브 계정으로 로그인
```

```sql
!unzip /content/gdrive/MyDrive/Colab_Notebooks/Zerobase/Class_SQL_Analystics/Chap7/data/data_parquet.zip # 압축풀기 -> 본인이 저장한 구글 드라이브 경로에 맞게 수정
```

```sql
import zipfile
import os

zip_path = '/content/gdrive/MyDrive/Colab_Notebooks/Zerobase/Class_SQL_Analystics/Chap7/data/data_parquet.zip'
extract_to_path = '/content/gdrive/MyDrive/Colab_Notebooks/Zerobase/Class_SQL_Analystics/Chap7/data/'

# 압축 해제 함수
def extract_zip(zip_path, extract_to_path):
    with zipfile.ZipFile(zip_path, 'r') as zip_ref:
        zip_ref.extractall(extract_to_path)

# 압축 해제 실행
extract_zip(zip_path, extract_to_path)

```

### **csv와 parquet 파일 최적화 비교해보기**

```sql
import time
```

```sql
-- csv 부르기
%%time
df = spark.read.csv("Iowa_Liquor_Sales.csv", header=True, inferSchema=True)
```

```sql
-- parquet 부르기
%%time
df_parquet = spark.read.parquet("data_parquet", header=True)
```

### transformation 에는 시간 차이가 어느정도 나는가?

```sql
from pyspark.sql import functions as F
```

```sql
-- csv
%%time
df1 = df.filter(F.col("City") == "MAXWELL")  # MAXWELL 이라는 도시만 가져오는 구문
```

```sql
-- parquet
%%time
df_parquet1 = df.filter(F.col("City") == "MAXWELL")  # MAXWELL 이라는 도시만 가져오는 구문
```

### Action 이 일어나는 경우는?

```sql
-- csv
%%time
df.count()
```

```sql
-- parquet
%%time
parquet_df.count()
```

- count의 경우, 실제 숫자를 보여주는 action 연산
- spark는 Lazy 처리방식
- transformation만 한다면 어떨까?


# 5. pyspark의 sql vs dataframe api

- 사용자가 SQL이나 DataFrame으로 로직을 작성
    - 스파크가 실제 코드를 실행하기 전에 그 로직을 기본 실행 계획으로 컴파일
- 스파크 SQL을 사용을 위해 DataFrame을 테이블이나 뷰로 등록 필요

```sql
# dataframe -> 뷰 등록
df_parquet.createOrReplaceTempView("sql_df")
```

**쿼리 작성법 1: pyspark sql**

```sql
query = '''
  select *
  from sql_df
  where city = 'MAXWELL'
'''
```

```sql
sql1 = spark.sql(query)
```

```sql
sql1.explain()
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/95528bb3-e788-4201-9e33-429b466d3566/Untitled.png)

**쿼리 작성법2: DataFrame API**

```sql
parquet1 = df_parquet.filter(F.col("city")=="MAXWELL")
```

```sql
parquet1.explain()
```

- 쿼리 작성법 1(PySpark SQL)과 쿼리 작성법 2(DataFrame API) 는 작성법만 다를 뿐이지 결국 같은 값을 가져온다.

두가지 방법은 성능차이가 있나?: 성능차이가 거의 없고 비슷하다.

```sql
%%time
sql1.count()
```

```sql
%%time
parquet1.count()
```

### **5-1. spark SQL에서 직접 쿼리를 수행하는 것과 DataFrame api를 사용하는 것 중, 어느 것이 성능 상 더 효율적일까?**

**두 방식의 장단점**

- Spark SQL
    - 장: 문자열 형태의 쿼리로 읽기 쉬움
    - 쿼리에 대한 유지보수가 어려움 (문자열 형태의 query)
- DataFrame API
    - 장: code의 모듈화 (효율성이 높음)
    - 단: 로직이 복잡할 경우 이해하기 어려울 수도 있음

---

**개인적으로는 DataFrame API를 선호하는 편**

- Why?
    - spark를 다루는 경우는 보통 대용량 데이터 처리를 위해서
    - 대용량 데이터의 경우 low level의 데이터가 많음
        - 예. 로그 데이터
    - 따라서, 지속적으로 로그 형태가 변하거나 비즈니스 로직이 변화함에 따라 코드 역시 변화
        - 위에서 이야기했던 sql 쿼리의 유지보수가 힘들다는 단점이 크리티컬
        - Dataframe api를 활용해 모듈화 및 버전 관리를 하는 경우가 많음
    - 본인의 경우 sql 쿼리는 보통 단건 분석을 진행을 할 때 사용
        - 예. 이번 분기 매출을 뽑아서 알려주세요~

---

*Studied from 제로베이스 데이터스쿨*