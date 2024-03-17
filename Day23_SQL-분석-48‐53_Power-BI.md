17/MAR/2024

---


# 데이터 가져오기 1 - CSV / 데이터 타입

- 그냥 불러오게 된다면, Column 명이 우리가 설정한 값이 아닌 Column1, Column2 이런식으로 불러와진다.
    - 메뉴바 > 데이터 변환
        - 첫 행을 머리글로 사용
        - 처음 불러오게 되면 숫자형태의 컬럼도 그냥 ‘문자열’ 형태로 가져와지는 수가 있다.
        - 이 경우 집계함수가 없기 때문에 ‘숫자열’형태로 바꾸어줘야 한다. (’데이터 변환’ 에 들어가서!)
        - 모든 열을 선택하고 > 변환 > 데이터 형식 검색 > 승격된 헤더 확인…. > 닫기 및 적용

# 데이터 가져오기 2 - MySQL DB

### 이번엔 MySQL 로 가져오기를 하겠어요

- 데이터 가져오기 > 자세히 > MySQL데이터베이스 > 서버 [[localhost](http://localhost/)](http://localhost) > 데이터베이스 HR

# 데이터 변환 1 - 열 추가

### 예시로, Attrition 열을 더 알아보기 쉽게 변환하는 열을 만들어보겠음. (Yes: Retired / No: Working)

**방법1**

- 데이터 변환 >  Attrition 열 선택 > 예제의 열 > 선택항목에서
- 맨 오른쪽 열 에  Yes에 해당하는 행에는 Retired, No에 해당하는 열에는 Working 을 입력하면 알아서 다른 행은 같은 값이 적용된다.
- 확인 > 닫기 및 적용

**방법2**

- 데이터 변환 > 열추가 > 조건열
- 새 열이름을 입력하고, 조건을 설정하면 끝!
- 기타에는 조건에 적용되지 않는 다른 값에 대한 설정이다.


# 데이터 변환 2 - 열 병합 및 분할

### 열 몇가지를 병합하고 싶다면

- 병합하고 싶은 열 선택 > 열 추가 > 열 병합.
- 사용자 지정을 통해 어떻게 병합하고 싶은지 선택한다.

### 이번엔 분할하고 싶어요

- 해당열 오른쪽 클릭 > 열 분할
- 어떻게 분할할지 사용자 지정하고 확인!

# 데이터 변환 3 - 텍스트 데이터 다루기

- 데이터 변환 > 변환 > 서식 >
    - 소문자
    - 대문자
    - 각 단어를 대문자로
    - 공백 제거
    - 정리
    - 접두사 추가
    - 접미사 추가
    
- 데이터 변환 > 변환 > 추출 >
    - 길이
    - 처음 문자
    - 마지막 문자
    - 범위
    - 구분 기호 앞 텍스트
    - 구분 기호 뒤 텍스트
    - 구분 기호 사이 텍스트
    
# 데이터 변환 4 - 숫자 데이터 다루기

- 데이터 변환 > 변환 > 통계
    - 합계
    - 최소값
    - 최대값
    - 중앙값
    - 평균
    - 표준 편차
    - 값 카운트
    - 고유 값 카운트
    
- 데이터 변환 > 변환 > 표준
    - 추가
    - 곱하기
    - 빼기
    - 나누기
    - 정수로 나누기
    - 모듈로
    - 백분율
    
# HeadCount Dashboard 1 - Bar

### 데이터 변환 안들어가고 열 타입 바꾸기

- 왼쪽 메뉴바 > 데이터 보기 > (바꾸고 싶은 열 선택)
- 열 도구 > 데이터 형식 > (바꾸고 싶은 데이터 형식 선택)

### Job Level 별 직원 수 보는 Bar Graph

- 시각적 개체 빌드 > 꺾은선형 및 묶은 세로 막대형 차트
    - x 축: Job Level
    - Y 축: EmployeeNumber 개 > 개수(고유)
        - 직원 1명이 더블 카운트 되면 안되니까 (고유)로 선택합니다.

### 그래프 포멧을 꾸밉시다.

- 시각적 개체 서식 지정 > 시각적 개체

### 그래프 제목을 변경합니다.

- 시각적 개체 서식 지정 > 일반

### 그래프에 마우스 오버 시 나오는 레이블의 제목을 바꾸고 싶습니다.

- 시각적 개체 빌드 > X축Y축 마우스 오버 > 이 시각적 개체의 이름 바꾸기

# HeadCount Dashboard 2 - Bar + Line

### 각 Job Level 에 인원수가 백분률로 얼만큼 차지하는지 추가로 보고 싶습니다.

- 열 y축에 넣었던 ‘EmployeeNumber’ 를 선y축에도 넣어줍니다.
- 다음으로 값 표시 > 총합계의 백분율

# HeadCount Dashboard 3 - Stacked Bar

### 각 Department 별 인원수를 JobLevel 로 나눠서 보고싶습니다.

- 누적 세로 막대형 차트 생성
    - X축: Department
    - Y축: EmployeeNumber (고유)
    - 범례: JobLevel
- 레이블과 총 레이블도 ‘시각적 개체 서식 지정’에서 선택.

# HeadCount Dashboard 4 - 다양한 Bar 그래프

### 나는 캔버스 크기를 바꾸고 싶어요.

- 페이지 클릭 > 서식 페이지 > 캔버스 설정

### 묶은 막대형 차트

- 장점: 각 세부 인원을 확인하기가 수월하다. 작은 인원들도 다 보인다. (Stacked 차트에서는 보이지 않았음.)

### 100% 누적 막대형 차트

- 비중을 더 쉽게 볼수도 있지만 사용 용도에 따라서 사용할 수 있다.

# HeadCount Dashboard 5 - Pie Chart 와 드릴다운

### 파이차트에 범례를 두가지 추가한다면?

- 우측 상단에 ‘드릴다운’이 생성됨: 이것은 PowerBI의 파워풀한 장점 > ‘계층구조에서 한 수준 아래로’를 클릭하면 각 범례를 드릴다운한 차트도 볼 수 있다.
- ‘계층구조에서 다음 수준으로 이동’ > 각각의 범례를 볼 수 있다.
- 각각의 파이 를 클릭하면 각 범례에 해당하는 또다른 범례에 대한 차트를 볼 수 있다.

### PowerBI는 각 파이를 움직이면 모든 차트가 같이 연동되서 조작된다.

# HeadCount Dashboard 9 - 조건부 서식

- 테이블 > 값 > 조건부 서식 > 배경색 or 데이터 막대 or 아이콘

# HeadCount Dashboard 10 - 신규 테이블 및 관계 생성

### 나는 JobLevel을 ‘사원’, ‘대리’, ‘과장’으로 바꾸고 싶어요.

- 메뉴바 > 데이터 입력 > 데이터 입력 > D_JobLevel데이터 생성 :

JobLevel | JobLevel2 | KoreanJobLevel
-- | -- | --
1 | Lv1 | 사원
2 | Lv2 | 대리
3 | Lv3 | 과장
4 | Lv4 | 차장
5 | Lv5 | 부장


<p>좌측바에서 &gt; 모델 보기 &gt; 관계 만들어주기 (HR + D_JobLevel)</p>


# HeadCount Dashboard 11 - 열 순서 설정

### 만약에 바뀐 값 이름의 정렬에 참조를 해주고 싶다면? 😝

- 열 데이터 선택 > 열 도구 > 열 정렬 > 순서 참조하고 싶은 열 선택!

# HeadCount Dashboard 12 - 대시보드 구성하기

앞서 그렸던 그래프들을 모아서 서식 수정하여 한 페이지에 모아준다.

# HeadCount Dashboard 13 - 빈 테이블 생성

### 퇴직률에 대한 계산된 값을 대시보드에 넣고 싶어요.

- 우리는 ‘새 테이블’을 만들어서 이 테이블에 측정값들을 모아서 입력해줄거에요.
    - 메뉴바 > 테이블 도구 > 새 테이블 > ‘Calculation’이라는 이름의 테이블을 만들거에요.
        
        ```sql
        Calculation = {blank()}
        ```


# HeadCount Dashboard 14 - Dax식 Calculate (1) 🌲

[[CALCULATE function (DAX) - DAX | Microsoft Learn](https://learn.microsoft.com/en-us/dax/calculate-function-dax)](https://learn.microsoft.com/en-us/dax/calculate-function-dax)

### Filter Functions : Calculate

```sql
CALCULATE(<expression>[, <filter1> [, <filter2> [, …]]])
```

- Expression에 들어갈 수 있는 것
    - Sum
    - Average
    - Min
    - Max
    - Count
    - Distintcount

### 위에 만들어둔 Calcuation에 들어가서 코드를 편집한다. [Attrition] = “No”

- 테이블 안 > 테이블 도구 > 새 측정값

```sql
Working HC = 
						CALCULATE(DISTINCTCOUNT(HR[EmployeeNumber])
						, HR[Attrition] = "No")
```

### 캔버스에 테이블 생성하고 위에 만든 “Working HC” 열을 가져와 잘 가져왔는지 확인한다.


# HeadCount Dashboard 15 - Dax식 Calculate (2)

### 이번엔 Calcuation 테이블에 Retired HC 새 측정값 열을 추가하겠습니다.

- Caculation 테이블 클릭 > 테이블 도구 > 새 측정값

```sql
Retired HC = 
						CALCULATE(DISTINCTCOUNT(HR[EmployeeNumber])
						, HR[Attrition] = "Yes")
```

### 이번엔 ‘퇴직률’에 대한 새 측정값 열을 생성하겠습니다.

```sql
Retired Rate = 
						CALCULATE(DISTINCTCOUNT(HR[EmployeeNumber])
						, HR[Attrition] = "Yes")
						/
						CALCULATE(DISTINCTCOUNT(HR[EmployeeNumber])
						
```

혹은 (요 아래 수식이 더 간단하고 좋겠죠?)

```sql
Retired Rate = DIVIDE([Retired HC], [Retired HC] + [Working HC]}
```

그리고서 해당 값은 % 로 표시되어야 하기 때문에:

- Retired Rate 열 선택 > 측정도구 > %


# HeadCount Dashboard 16 - Card

### 시각적 개체 빌드 > 카드

- 이곳에 Working HC 와 같은 계산된 ‘측정값 열’을 넣어주면 좋겠죠?
- 주요 지표들을 이렇게 카드로 표시해주면 좋습니다.

# HeadCount Dashboard 17 - New Card

### 신규 카드

한꺼번에 카드 여러개를 적용할 수 있다.

# HeadCount Dashboard 18 - Slicer

### 재직한 인원과 퇴직한 인원을 필터해서 대시보드를 보고싶어요! : 슬라이서를 넣자

- 시각적 개체 빌드 > 슬라이서
- 필드 > Attrition
- 서식에서 ‘드롭다운’스타일로 변경도 가능하다.

### 파이차트는 슬라이서에 상관없이 Attrition Yes, No를 다 보고싶어요: 상호 작용 편집

- 서식 > 상호 작용 편집
- 상호 작용 적용하고 싶지 않은 차트에 대고 > 없음 클릭

# Attrition Dashboard 1 - Line (1)

### TotalWorkingYears별 Retired Rate그래프를 먼저 그리자

- 시각적 개체 빌드 > 꺾은선형차트
    - X축 TotalWorkingYears
        - X축에 범주형, 연속형은 필요에 따라서 선택할 수 있다.
    - Y축 Retired Rate

# Attrition Dashboard 2 - Line (2) 추세선

### 시각적 개체에 추가 분석 추가

- 추세선
- X축 상수 선
- Y축 상수 선
- 최소 선
- 최대 선
- 평균 선
- 참조선
- 백분위수  선
- 오류 막대
- 예측

# Attrition Dashboard 3 - Line (3) 범례와 축소다중항목

### TotalWorkingYears별 Retired Rate그래프를 그리고 추세선을 그려보았더니, 추세선이 평평해서 나는 여기에 범례로 JobLevel을 넣어서 더 분석하고 싶어졌다.

- 시각적 개체 빌드 > 꺾은선형차트
    - X축 TotalWorkingYears
    - Y축 Retired Rate
    - 범례 KoreanJobLevel
- 추세선에 ‘계열결합’을 꺼주면?
    - 각 레벨별 추세선을 볼 수 있어요.

### TotalWorkingYears별 Retired Rate그래프 에서 JobLevel을 범례가 아닌 ‘축소 다중 항목’으로 옮겨본다면?

- 시각적 개체 빌드 > 꺾은선형차트
    - X축 TotalWorkingYears
    - Y축 Retired Rate
    - 축소 다중 항목 KoreanJobLevel

# Attrition Dashboard 5 - Slicer 심화

### 슬라이서에다가 여러개를 넣어 단계를 추가해줄 수 있다.


# Appendix. Filter (vs. Slicer)

### Slicer

대시보드 최종 사용자가 필터링을 하기에 유용한 도구

### Filter

대시보드를 만드는자가 필터링 하기에 유용한 도구

### 특정 그래프를 클릭하고 필터에서 조작을 한다면

해당 그래프에만 필터가 걸리며 다른 테이블에는 적용이 되지 않는다.

---

*Studied from 제로베이스 데이터스쿨*







