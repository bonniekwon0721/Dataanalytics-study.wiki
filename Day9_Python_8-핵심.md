18/FEB/2024

---

# 🤴 Let's go through this exercise

# 🎯 Q1~Q20 (Day9에서는 Q14까지 진행 함)

### 데이터 로딩 및 초기 설정

- **Warnings 설정 변경 (Q1)**
    
    ```python
    import warnings
    warnings.filterwarnings('ignore')
    
    ```
    

### 데이터 분석 및 조작

- **인기 동영상 제작 채널 분석**
    - **상위 10개 채널명 출력 (Q1)**
        
        ```python
        df.channelTitle.value_counts().head(10)
        
        ```
        
    - **가장 많은 트렌드 영상을 제작한 채널의 이름 (Q9)**
        
        ```python
        answer = df.loc[df.channelId == df.channelId.value_counts().index[0]].channelTitle.unique()[0]
        
        ```
        
    - **20회 이상 인기동영상 리스트에 포함된 동영상의 숫자 (Q10)**
        
        ```python
        answer = (df[['title','channelId']].value_counts()>=20).sum()
        
        ```
        
- **특정 조건 필터링**
    - **Dislikes 수가 Likes 수보다 많은 동영상 제작 채널 (Q2)**
        
        ```python
        df[df['likes'] < df['dislikes']]['channelTitle'].unique()
        
        ```
        
    - **일요일에 가장 많이 인기있었던 영상의 카테고리 (Q4)**
        
        ```python
        df['trending_date2'] = pd.to_datetime(df['trending_date2'])
        answer = df.loc[df['trending_date2'].dt.day_name() == 'Sunday'].categoryId.value_counts().index[0]
        
        ```
        
- **데이터 변환 및 집계**
    - **채널명 변경 분석 (Q3)**
        
        ```python
        change = df[['channelTitle','channelId']].drop_duplicates().channelId.value_counts()
        target = change[change>1]
        
        ```
        
    - **요일별 인기 영상 카테고리 분석 (Q5)**
        
        ```python
        group = df.groupby([df['trending_date2'].dt.day_name(), 'categoryId'], as_index=False).size()
        answer = group.pivot(index='categoryId',columns='trending_date2')
        
        ```
        
- **비율 및 비교 분석**
    - **Viewcount 대비 댓글수 비율이 가장 높은/낮은 영상 (Q6 & Q7)**
        - **가장 높은 비율 (Q6)**
            
            ```python
            target2 = df.loc[df.view_count!=0]
            t = target2.copy()
            t['ratio'] = (target2['comment_count']/target2['view_count']).dropna()
            result = t.sort_values(by='ratio', ascending=False).iloc[0].title
            
            ```
            
        - **가장 낮은 비율 (Q7)**
            
            ```python
            ratio = (df['comment_count'] / df['view_count']).dropna().sort_values()
            result=df.iloc[ratio[ratio!=0].index[0]].title
            
            ```
            
    - **Like 대비 Dislike의 수가 가장 적은 영상 (Q8)**
        
        ```python
        target = df.loc[(df.likes !=0) & (df.dislikes !=0)]
        num = (target['dislikes'] / target['likes']).sort_values().index[0]
        
        ```
        

### 시계열 데이터 처리

- **데이터 타입 변경 및 고유값 분석 (Q11)**
    
    ```python
    video['ct'] = pd.to_datetime(video['ct'])
    answer = video.videoname.value_counts()
    
    ```
    
- **최신화된 데이터 분석 (Q12)**
    
    ```python
    ans = video.sort_values(['videoname','ct']).drop_duplicates('videoname',keep='last')[['viewcnt','videoname','ct']].reset_index(drop=True)
    
    ```
    
- **특정 기간 데이터 분석 (Q13)**
    
    ```python
    target = channel[channel.ct > pd.to_datetime('2021-10-03')].sort_values(['ct','channelname']).drop_duplicates('channelname')
    answer = target[['channelname','subcnt']].reset_index(drop=0)
    
    ```
    
- **구독자 수 증가량 분석 (Q14)**
    - **version1 (람다 활용)**
        
        ```python
        filtered_data = channel[(channel['ct'] >= pd.to_datetime('2021-10-03 03:00:00')) &
                                (channel['ct'] <= pd.to_datetime('2021-11-01 15:00:00'))]
        subcnt_increase = filtered_data.groupby('channelname')['subcnt'].apply(lambda x: x.max() - x.min()).sort_values(ascending=False).reset_index()
        
        ```
        
    - **version2 (시작과 끝 비교)**
        
        ```python
        end = channel.loc[channel.ct.dt.strftime('%Y-%m-%d %H') =='2021-11-01 15']
        start = channel.loc[channel.ct.dt.strftime('%Y-%m-%d %H') =='2021-10-03 03']
        tt = pd.merge(start_df,end_df)
        tt['del'] = tt['end_sub'] - tt['start_sub']
        result = tt[['channelname','del']]
        
        ```
        

---

*Studied from 제로베이스 데이터베이스 분석 스쿨*