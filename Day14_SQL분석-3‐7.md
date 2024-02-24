<p>24/FEB/2024</p>
<hr>
<h2>데이터 탐색</h2>
<p>[<code>df.info](&lt;http://df.info/&gt;)()</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>데이터 정보 확인</p>
<p>열었을때 null값이 있으면 그것을 처리해야한다.</p>
<p>Dtype: objet - 문자형</p>
<p>int64 - 정수형</p>
</li>
</ul>
<p><code>df.columns[2]</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>열의 이름을 정확히 찍어줘야 에러가 안나서 선호하는 편</p>
</li>
</ul>
<p><code>df[df.columns[0]].unique()</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>열의 유니크한 값만 가져올 수 있다</p>
</li>
</ul>
<p><code>df[df[&quot;상품군별(1)&quot;]  == &quot;음식서비스&quot;]</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>열의 “음식서비스”에 해당하는 행만 가져온다.</p>
</li>
</ul>
<h2><strong>재구조화 : pd.melt()</strong></h2>
<p><code>len(df)</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>행의 갯수를 알려 줌</p>
</li>
</ul>
<p><code>df.melt()</code></p>
<ul>
<li>상세 설명 모든 열을 세로로 길게 펴줌</li>
</ul>
<p><code>df.melt(&quot;상품군별(1)&quot;)</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>“상품군별(1)”만 남기고 모든 열을 세로로 펴줌</p>
</li>
</ul>
<p><code>df.melt(id_vars = df.columns[:3])</code></p>
<p>혹은 <code>df.melt(id_vars = ['상품군별(1)', '상품군별(2)', '운영형태별(1)'])</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>3개열을 남기고 모든 열을 세로로 펴줌</p>
</li>
</ul>
<p><strong>펴지는 열의 이름을 지정하고싶다.</strong></p>
<pre><code class="language-python">df.melt(id_vars = ['상품군별(1)', '상품군별(2)', '운영형태별(1)']
              , var_name = '날짜'
              , value_name = '거래액')
</code></pre>
<p><strong>이제 result에 해당 구문을 저장하자</strong></p>
<pre><code class="language-python">result = df.melt(id_vars = ['상품군별(1)', '상품군별(2)', '운영형태별(1)']
              , var_name = '날짜'
              , value_name = '거래액')

result.head()
</code></pre>
<h2><strong>재구조화 : pd.pivot_table() , 그리고 데이터 타입 변경!</strong></h2>
<p><strong>pivot 에 해당 구문을 저장하자</strong></p>
<pre><code class="language-python">pivot = result.copy()
pivot.head()
</code></pre>
<p><strong>먼저 pivot의 valuer가 될 거래액의 데이터 타입을 보자</strong></p>
<p><code>set([type(i) for i in pivot[&quot;거래액&quot;]])</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>거래액에 해당하는 열의 값의 유니크한 문자열만 알려줌</p>
</li>
</ul>
<p><code>[i for i in pivot[&quot;거래액&quot;]]</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>거래액 열의 실제 모든 값을 리스트업한다.</p>
</li>
</ul>
<p><code>[i for i in pivot[&quot;거래액&quot;] if type(i) != int]</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>int 데이터 타입을 필터링해서 가져온다.</p>
</li>
</ul>
<p><strong>데이터를 자세히 살펴보니 - 가 있다. 이것을 다시 봐보자</strong></p>
<p><code>df[df[&quot;2017.01&quot;] == '-']</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>앞구간의 기간을 더한것이 아니기 때문에 없는 값은 -로 표시가 되었던 것. 해당 int 타입은 전처리 되어야 한다.</p>
</li>
</ul>
<h2>여기서 잠깐, list_comprehension 에 대해서.</h2>
<p><strong><code>list(range(1, 11))</code></strong></p>
<ul>
<li>
<p>상세 설명</p>
<p>1부터 11까지의 범위를 가져온다.</p>
</li>
</ul>
<p><strong>만약에 list_comprehension을 사용하지 않고 반복문을 사용한다면…</strong></p>
<pre><code class="language-python">test = []

for i in range(1, 11) :
    i = i * 2
    print(i)

    test.append(i)

</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>이렇게 해도 괜찮지만 구문이 상당히 길다.</p>
</li>
</ul>
<p><strong>반복문 대신 list_comprehension 사용 한다면</strong></p>
<pre><code class="language-python">[i * 2 for i in range(1, 11)]

</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>for 문 앞에 조건을 달아줘서 구문을 단축시켜준다.</p>
</li>
</ul>
<p><strong>set()을 사용하기 위한 list_comprehension 예시</strong></p>
<p><code>[i % 2 for i in range(1, 11)]</code></p>
<ul>
<li>
<p>실행 하면…</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/c8fda76d-1e9b-42ab-8305-897fa97b48f8/Untitled.png" alt="Untitled"></p>
</li>
</ul>
<p><code>set(i % 2 for i in range(1, 11))</code></p>
<ul>
<li>
<p>실행 하면…</p>
<p>set을 실행하면 이렇게 값의 유니크한 것만 남긴다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/4d4c5249-e7cd-4c66-990a-8c8bca470b4a/Untitled.png" alt="Untitled"></p>
</li>
</ul>
<h3>List comprehension의 if문</h3>
<p><strong>반복문 사용한 if</strong></p>
<pre><code class="language-python">test = []

for i in range(0,20) :
    if i % 2 == 1:
      test.append(i)

test
</code></pre>
<p><strong>list comprehension을 사용한 if 문</strong></p>
<pre><code class="language-python">[i for i in range(0,20) if i % 2 == 1]
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>if 를 for 문의 뒤에 달아주어 값이 생성될 수 있다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/69585728-bb17-48f2-8114-95c685df0560/16eec680-9ecd-4b49-ba68-22bee3ab1a4e/Untitled.png" alt="Untitled"></p>
</li>
</ul>
<p><strong>30일간의 일 매출을 낼 때 list comprehension 사용 한다면?</strong></p>
<pre><code class="language-python">import random
random.randint(1500, 4500)
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>먼저 random 한 숫자를 꺼내줄 수 있게 셋업하고</p>
</li>
</ul>
<pre><code class="language-python">sales = [random.randint(1500, 4500) for i in range(0, 30)]
print(sales)
</code></pre>
<p><strong>30일간 매출 매출의 평균을 넘어서는 값 &gt; 리스트 를 가져오고 싶다면?</strong></p>
<pre><code class="language-python">avg = sum(sales) / len(sales) # 리스트의 평균
print(avg)
</code></pre>
<pre><code class="language-python">[i for i in sales if i &gt; avg]
</code></pre>
<p><strong>if 문은 else도 가져올 수 있다.</strong></p>
<p><code>['매출 달성' if i &gt; avg else '매출 목표 미달' for i in sales]</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>조건에 맞으면 ‘매출 달성’입력, 안맞으면 ‘매출 목표 미달’ 출력!</p>
</li>
</ul>
<p><strong>이것을 데이터 프래임에 넣어보면</strong></p>
<pre><code class="language-python">df = pd.DataFrame()
df[&quot;일별 판매액&quot;] = sales
df[&quot;매출 목표 달성 여부&quot;] = ['매출 달성' if i &gt; avg else '매출 목표 미달' for i in sales]
df
</code></pre>
<h2>다시 돌아가서. 데이터가 숫자가 아닐 경우!</h2>
<pre><code class="language-python"># 문자열 -&gt; 정수

def strtoint(x) :

    # 데이터 타입이 문자열이면 
    if type(x) == str :

      # 숫자로 변경합니다.
      # - 의 경우 문자이니 숫자로 바꾸고 타입을 변경해야한다.
      # - &gt; 0
      # replace는 문자열에 적용할 수 있는 것. 앞의 값을 뒤의 값으로 바뀐다.

      x = x.replace(&quot;-&quot;, &quot;0&quot;)
      # int() : 여기서 정수로 바꿔주는 것임

      x = int()
    # 데이터 타입이 문자열이 x

    else :
      pass
      
    # 바뀐 x 반환
    return x
</code></pre>
<pre><code class="language-python">result[&quot;거래액&quot;].apply(strtoint)
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>여기서 str 를 int 로 변환</p>
</li>
</ul>
<pre><code class="language-python">result[&quot;거래액&quot;] = result[&quot;거래액&quot;].apply(strtoint)

result.info()
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>여기서 거래액 정보를 실제 데이터에 인풋해주고</p>
<p>Result 정보 확인.</p>
</li>
</ul>
<h3>pivot_table 써보기</h3>
<p><code>result.pivot_table(index = ['상품군별(1)', '상품군별(2)'])</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>이렇게 하면 세로로 길게 피벗이 생성 됨.</p>
</li>
</ul>
<p><strong>피벗에 열을 추가하고 싶다면</strong></p>
<p><code>result.pivot_table(index = ['상품군별(1)', '상품군별(2)', '운영형태별(1)'], columns = '날짜')</code></p>
<p><strong>합을 보고싶으면</strong></p>
<p><code>result.pivot_table(index = ['상품군별(1)'], aggfunc = 'sum')</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>피벗 테이블의 기본값은 평균값이기 때문에 합을 보고 싶으면 sum을 해줘야 한다.</p>
</li>
</ul>
<h1>2번 문제 : 총합, 중간 집계값 존재</h1>
<h1>3번 문제 : 가전, 전자, 통신기기 카테고리 세분화</h1>
<h3>데이터셋에 필요하지 않은 값들을 빼주도록 하겠습니다</h3>
<p><code>result[result[&quot;상품군별(1)&quot;]  == &quot;합계&quot;]</code> : 합계 인 것만 가져오기</p>
<p><code>result[result[&quot;상품군별(1)&quot;]  != &quot;합계&quot;]</code> : 합계 아닌 것만 가져오기</p>
<p>이제 Result에 해당 필터를 넣겠습니다.</p>
<p><code>result = result[result[&quot;상품군별(1)&quot;]  != &quot;합계&quot;]</code></p>
<p><strong>잘 되었나 확인</strong></p>
<p><code>result[&quot;상품군별(1)&quot;].unique()</code></p>
<ul>
</ul>
<p><code>result.drop(&quot;상품군별(2)&quot;, axis = &quot;columns&quot;, inplace = True)</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>결과값을 바로 <code>result =</code> 해서 넣어주거나 아니면 <code>inplace = True</code> 로 하면 데이터가 실재로 적용이 됨.</p>
</li>
</ul>
<h1><strong>4번 문제 : 날짜 컬럼 양식 불일치</strong></h1>
<h2>lambda를 활용해서 구문을 간단하게 해보자.</h2>
<p><strong>먼저 맨 뒤의 2개 열 “ p)”를 삭제할것임</strong></p>
<pre><code class="language-python">def removep(x) :
    # &quot; p)&quot; &gt; &quot;&quot;    # 이렇게 하면 스페이스가 삭제 됨.
    x = x.replace(&quot; p)&quot;, &quot;&quot;)
    return x

result[&quot;날짜&quot;].apply(removep)
</code></pre>
<p><strong>lambda 버전</strong></p>
<pre><code class="language-python">result[&quot;날짜&quot;].apply(lambda x : x.replace(&quot; p)&quot;, &quot;&quot;))
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>lambda 함수에다가 replace할 녀석들을 넣으면 따로 함수를 지정하지 않아도 간단하게 해결이 됨.</p>
<p>이것은 다시 result에다가 넣어주어야 함.</p>
</li>
</ul>
<p><code>result[&quot;날짜&quot;] = result[&quot;날짜&quot;].apply(lambda x : x.replace(&quot; p)&quot;, &quot;&quot;))</code> : result에 넣어주기</p>
<p><code>result.tail()</code> : result의 끝부분을 보기</p>
<p><strong>추가로 날짜를 lambda로 형식을 바꿔보자</strong></p>
<p><code>result[&quot;날짜&quot;] = result[&quot;날짜&quot;].apply(lambda x : x.replace(&quot;.&quot;, &quot;/&quot;))</code></p>
<h3>끝! 저장하기.</h3>
<p><code>result.to_csv(&quot;preprocess.csv&quot;, encoding = 'cp949', index = False)</code></p>
<h1>만약 처리해야할 파일이 너무 많으면 어떡하죠?</h1>
<pre><code class="language-python"># 이게 최선일까요?
route1 = '/Users/bonnie/Documents/Class_SQL_Analystics/Source/1_온라인쇼핑몰 운영형태별 상품군별거래액.csv'
route2 = '/Users/bonnie/Documents/Class_SQL_Analystics/Source/2_온라인쇼핑몰 취급상품범위별 상품군별거래액.csv'
route3 = '/Users/bonnie/Documents/Class_SQL_Analystics/Source/3_온라인쇼핑몰 판매매체별 상품군별거래액.csv'
</code></pre>
<pre><code class="language-python">df1 = pd.read_csv(route1, encoding = 'cp949')
df2 = pd.read_csv(route2, encoding = 'cp949')
df3 = pd.read_csv(route3, encoding = 'cp949')
</code></pre>
<pre><code class="language-python">#df1.columns[:3]
#df2.columns[:3]
#df3.columns[:3]
</code></pre>
<h2><strong>반복문과 라이브러리를 이용하여 반복작업을 줄이자</strong></h2>
<p><code>import os</code> : 해당 라이브러리를 이용합니다.</p>
<pre><code class="language-markdown"># 파일을 차례로 불러와서
# 재구조화 코드
# 저장
</code></pre>
<ul>
<li>
<p>절대경로와 상대경로</p>
<p>파이썬 실행 위치 이후의 경로는 상대경로</p>
</li>
</ul>
<p><code>os.getcwd()</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>파일이 위치해 있는 실행 위치를 가져온다.</p>
</li>
</ul>
<p><code>os.listdir('./data')</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>상대 경로를 입력하면 해당 폴더에 있는 파일들 목록을 가져온다.</p>
</li>
</ul>
<p><code>os.mkdir('./data_result')</code></p>
<ul>
<li>
<p>상세 설명</p>
<p>상대 경로에 해당 폴더를 만든다.</p>
</li>
</ul>
<pre><code class="language-python">#source
src = '/Users/bonnie/Documents/Class_SQL_Analystics/data'

#destination
dst = '/Users/bonnie/Documents/Class_SQL_Analystics/data_result'
</code></pre>
<pre><code class="language-python">file_ls = os.listdir('./data')

os.path.join(src, file_ls[0])
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>소스 파일과 데스티네이션 경로를 합쳐준다.</p>
</li>
</ul>
<pre><code class="language-python">for f in file_ls :
    print(f)
    print(os.path.join(src, f))
    print(os.path.join(dst, f))
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>소스 파일이 어디있고, 데스티네이션은 어디인지 각 소스에 경로를 설명 했다.</p>
</li>
</ul>
<pre><code class="language-python">for f in file_ls :
    print(f)
    df = pd.read_csv(os.path.join(src, f), encoding = 'cp949')
    print(df.columns[:3])
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>여기에서 csv읽는 구문까지 넣어주면</p>
<p>파일을 순차적으로 불러와줄 수 있다.</p>
</li>
</ul>
<pre><code class="language-python">for f in file_ls :
    print(f'{f}를 처리하고 있습니다')
    df = pd.read_csv(os.path.join(src, f), encoding = 'cp949')
    
    result = df.melt(id_vars = df.columns[:3]
              , var_name = '날짜'
              , value_name = '거래액')
    
    def strtoint(x) :
        if type(x) == str :
            x = x.replace(&quot;-&quot;, &quot;0&quot;)
            x = int()
        else :
            pass
        return x

    result[&quot;거래액&quot;] = result[&quot;거래액&quot;].apply(strtoint)
    
    result = result[result[result.columns[0]]  != &quot;합계&quot;]
    result = result[result[result.columns[2]]  != &quot;계&quot;]
    result = result[result[result.columns[1]]  == &quot;소계&quot;]
    result.drop(result.columns[1], axis = &quot;columns&quot;, inplace = True)
    
    result[&quot;날짜&quot;] = result[&quot;날짜&quot;].apply(lambda x : x.replace(&quot; p)&quot;, &quot;&quot;))
    result[&quot;날짜&quot;] = result[&quot;날짜&quot;].apply(lambda x : x.replace(&quot;.&quot;, &quot;/&quot;))
    
    result.to_csv(os.path.join(dst, f), encoding = 'cp949', index = False)
    print(f'{f}완료')
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>앞서 했었던 작업물들을 반복문을 이용하여 싹 돌려주면… 한번에 완성</p>
</li>
</ul>
<h1>Pandas reshape</h1>
<pre><code class="language-python">df = pd.DataFrame(
    {&quot;date&quot; : [&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;],
     &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;사이드&quot;, &quot;음료&quot;, &quot;사이드&quot;],
     &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;치즈볼&quot;, &quot;콜라&quot;, &quot;감자튀김&quot;],
     &quot;count&quot; : [1, 2, 1, 4, 1],
     &quot;price&quot; : [20000, 50000, 6000, 8000, 8000]}
)
</code></pre>
<h2>pd.pivot()</h2>
<h3>date와 category2만 뽑아서 판매수량 표시</h3>
<p><code>df.pivot(index = 'date', columns = 'category2', values = 'count')</code></p>
<ul>
<li>
<p>상세 설명</p>
</li>
</ul>
<h3>category2의 7월 1일 판매가격은?</h3>
<p><code>df.pivot(index = 'category2', columns = 'date', values = 'count')</code></p>
<ul>
<li>
<p>상세 설명</p>
</li>
</ul>
<h2>pd.pivot_table()</h2>
<p><code>df.pivot_table(index = 'date', columns = 'category1', values = 'price')</code></p>
<ul>
<li>
<p>상세 설명</p>
</li>
</ul>
<h2>“pd.pivot()” Vs. “pd.pivot_table()”</h2>
<p>“pd.pivot()은 배열을 해주는 능력만 있고, 집계를 하는 능력이 있다. “pd.pivot_table()”은 집계할 수 있는 능력이 있다. 그래서 중복값이 있을때는 “pd.pivot_table()”을 써야 한다.</p>
<h3>일별 총 판매수량과 평균 판매금액은?</h3>
<pre><code class="language-python"># 일별 총 판매수량과 평균 판매금액은?
df.pivot_table(index = [&quot;date&quot;],
               values = [&quot;count&quot;, &quot;price&quot;],
               aggfunc = {&quot;count&quot;:&quot;sum&quot;, &quot;price&quot;:&quot;mean&quot;}
</code></pre>
<ul>
</ul>
<h2>pd.melt()</h2>
<pre><code class="language-python">df2 = pd.DataFrame(
      {
        &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;메인&quot;, &quot;메인&quot;, &quot;메인&quot;],
        &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;반반&quot;, &quot;마늘치킨&quot;, &quot;후라이드&quot;],
        &quot;2023-07-01&quot; : [10, 26, 11, 5, 10],
        &quot;2023-07-02&quot; : [20, 5, 20, 5, 30],
        &quot;2023-07-03&quot; : [10, 25, 12, 12, 30],
        &quot;2023-07-04&quot; : [5, 15, 5, 25, 5],
        &quot;2023-07-05&quot; : [30, 10, 21, 22, 10]
     }
)
</code></pre>
<ul>
<li>
<p><code>df2.melt(id_vars=[&quot;category1&quot;])</code> : category1 을 기준으로 재구조화</p>
</li>
<li>
<p><code>df2.melt(id_vars=[&quot;category1&quot;, &quot;category2&quot;])</code> : category1, 2 을 기준으로 재구조화 (통계청때 했던 작업과 유사)</p>
</li>
<li>
<p><code>df2.melt(id_vars=[&quot;category1&quot;, &quot;category2&quot;], var_name = 'date', value_name = 'cnt')</code> : 열에 이름 지정이 가능해요.</p>
</li>
</ul>
<pre><code class="language-python">tmp = df2.melt(id_vars=[&quot;category1&quot;, &quot;category2&quot;], var_name = 'date', value_name = 'cnt')
tmp
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p><code>df2.melt()</code> 함수를 사용하는 이 코드는 <code>df2</code>라는 데이터프레임의 구조를 변경하는 데 사용됩니다. Pandas의 <code>melt</code> 함수는 데이터프레임의 wide format을 long format으로 변환하는 데 사용됩니다. 이는 다양한 데이터 분석 작업에서 유용하게 사용될 수 있습니다.</p>
<p>여기서 사용된 파라미터의 의미는 다음과 같습니다:</p>
<ul>
<li><code>id_vars</code>: 변환 과정에서 그대로 유지될 컬럼들의 목록입니다. 이 경우, <code>&quot;category1&quot;</code>과 <code>&quot;category2&quot;</code> 컬럼이 그대로 유지되며, 나머지 컬럼들은 <code>var_name</code>과 <code>value_name</code>에 지정된 새로운 컬럼으로 재구성됩니다.</li>
<li><code>var_name</code>: <code>id_vars</code>에 지정되지 않은 컬럼들의 이름을 저장할 새로운 컬럼의 이름입니다. 여기서는 이 새로운 컬럼의 이름을 <code>'date'</code>로 지정했습니다. 즉, wide format에서 컬럼 이름이었던 값들이 이제 <code>'date'</code>라는 컬럼에 행 값으로 들어갑니다.</li>
<li><code>value_name</code>: wide format에서 각 컬럼에 저장되어 있던 값들을 long format으로 변환할 때, 이 값들을 저장할 새로운 컬럼의 이름입니다. 이 예제에서는 <code>'cnt'</code>로 지정되었습니다. 즉, 원래 데이터의 값들이 이제 <code>'cnt'</code>라는 컬럼에 저장됩니다.</li>
</ul>
<p>변환된 <code>tmp</code> 데이터프레임은 이제 <code>&quot;category1&quot;</code>, <code>&quot;category2&quot;</code>, <code>&quot;date&quot;</code>, <code>&quot;cnt&quot;</code>의 네 컬럼을 가지게 됩니다. 여기서 <code>&quot;date&quot;</code> 컬럼은 원래 데이터프레임의 컬럼 이름들로부터 생성되고, <code>&quot;cnt&quot;</code> 컬럼은 해당 컬럼들의 값들을 포함하게 됩니다.</p>
<p>이러한 변환은 특히 시계열 데이터나 다양한 카테고리별로 측정된 데이터를 분석할 때 유용합니다. 예를 들어, 여러 시점에서 여러 카테고리의 측정값을 기록한 데이터프레임이 있을 때, 이를 <code>melt</code> 함수로 long format으로 변환하면 데이터 분석이나 시각화를 위해 더 쉽게 처리할 수 있습니다.</p>
<p><code>tmp</code> 데이터프레임을 출력하면, 변환된 데이터의 구조를 확인할 수 있습니다. 이는 원본 데이터프레임의 wide format에서 long format으로의 전환을 시각적으로 확인하는 데 도움이 됩니다.</p>
</li>
</ul>
<p><code>tmp.pivot_table(index = [&quot;category1&quot;, &quot;category2&quot;], values = 'cnt', aggfunc = sum)</code></p>
<h2>pd.concat()</h2>
<h3>데이터프레임끼리 결합해주는 역할.</h3>
<pre><code class="language-python">sales_day1 = pd.DataFrame(
    {&quot;date&quot; : [&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;],
     &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;사이드&quot;, &quot;음료&quot;, &quot;사이드&quot;],
     &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;치즈볼&quot;, &quot;콜라&quot;, &quot;감자튀김&quot;],
     &quot;count&quot; : [1, 2, 1, 4, 1],
     &quot;price&quot; : [20000, 50000, 6000, 8000, 8000]}
)

sales_day1.head()
</code></pre>
<pre><code class="language-python">sales_day2 = pd.DataFrame(
    {&quot;date&quot; : [&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;],
     &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;사이드&quot;, &quot;음료&quot;, &quot;사이드&quot;],
     &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;치즈볼&quot;, &quot;콜라&quot;, &quot;감자튀김&quot;],
     &quot;count&quot; : [1, 2, 1, 4, 1],
     &quot;price&quot; : [20000, 50000, 6000, 8000, 8000]}
)

sales_day2.head()
</code></pre>
<pre><code class="language-python">pd.concat([sales_day1, sales_day2])
</code></pre>
<pre><code class="language-python">pd.concat([sales_day1, sales_day2], axis = 1)
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>axis = 1로 하면 가로로 길게 붙여줍니다.</p>
<p>axis=0으로 하면 아래로 길게 붙여줍니다.</p>
</li>
</ul>
<pre><code class="language-python">sales_day3 = pd.DataFrame(
    {&quot;date&quot; : [&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;],
     &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;사이드&quot;, &quot;음료&quot;],
     &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;후라이드&quot;, &quot;감자튀김&quot;],
     &quot;count&quot; : [1, 2, 1, 4 ],
     &quot;price&quot; : [20000, 50000, 6000, 8000]}
)

sales_day3.head()
</code></pre>
<pre><code class="language-python">sales_day3 = pd.DataFrame(
    {&quot;date&quot; : [&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;,&quot;2023-07-01&quot;],
     &quot;category1&quot; : [&quot;메인&quot;, &quot;메인&quot;, &quot;사이드&quot;, &quot;음료&quot;],
     &quot;category2&quot; : [&quot;양념치킨&quot;, &quot;간장치킨&quot;, &quot;후라이드&quot;, &quot;감자튀김&quot;],
     &quot;count&quot; : [1, 2, 1, 4 ],
     &quot;가격&quot; : [20000, 50000, 6000, 8000]}
)

sales_day3.head()
</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>열명이 다르면 콘켓을 했을때 이렇게 열이 추가된다.</p>
</li>
</ul>
<h1>대시보드 설계</h1>
<h3>이 대시보드는 왜 만드는걸까?</h3>
<p>즉, 이 대시보드는 무엇에 대답해야하냐? : Key Queston.</p>
<h3>그럼’시장 동향’파악을 위한 Key Question은?</h3>

우리의 질문 | 가능한 지표
-- | --
“전체 온라인 쇼핑 시장은 성장하고 있는가?” | 월별 전체 온라인쇼핑 거래액 규모
"온라인쇼핑 시장은 어떤 상품군이 주도하고 있는가?” | 상품군별 거래액 비중
“그렇다면 각 상품군은 어떤 형태로 소비되는가?” | 운영형태별, 취급범위별, 판매매체별 거래액


<h3>지표를 표현하기 위한 적합한 형태는?</h3>
<p>시각화 이전에 우리의 질문에 무엇으로 대답할 것인가를 먼저 잘 고민해야한다.</p>
<h3>이제 대시보드에서 나타내봅시다!</h3>
<p>Tableau 와 Looker Studio 로 나타낼 수 있어요.</p>
<hr>
<p><em>Studied from 제로베이스 데이터 스쿨</em></p>
<!-- notionvc: 6e36adca-322d-44cd-a9a0-e3d479d76b73 -->