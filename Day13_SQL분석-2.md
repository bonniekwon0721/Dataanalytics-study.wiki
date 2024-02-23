23/FEB/2024

---

## 데이터셋

### 통계청에서 매월 발표하는 공식 온라인 쇼핑 동향

[[2023년 7월 온라인쇼핑 동향 | 전체 | 보도자료 | 새소식 : 통계청 (kostat.go.kr)](https://kostat.go.kr/board.es?mid=a10301010000&bid=241&act=view&list_no=426862)](https://kostat.go.kr/board.es?mid=a10301010000&bid=241&act=view&list_no=426862)

### 얻을 수 있는 데이터

온라인 쇼핑 거래액

- 판매매체: 모바일쇼핑 + 인터넷쇼핑
- 취급범위: 종합몰 + 전문몰
- 운영형태: 온라인매장+온오프라인종합

### 제공받은 데이터는 지금 쓸 수 없다 : 판다스로 재구조화 할것임.

이유

- 이미 집계가 완료된 형태 : 우리가 원하는 방향으로 데이터를 만들 수가 없다.
- 총합, 중간 집계값 존재 : 총합, 중간 집계값은 없에야 한다.
- 가전, 전자, 통신기기 카테고리 세분화 : 다른 카테고리랑 맞춰줘야 한다.
- 날짜 컬럼 양식 불일치

**[전처리] Python Pandas를 이용한 데이터프레임 재구조화**

### 1번 문제 : 집계가 완료된 형태 > 재구조화를 위한 메서드를 적용.

```python
- pd.melt()
- pd.pivot_table()
```

- 상세 설명
    
    `melt` 구문은 집계된 데이터를 다시 세로로 늘려주는 것.
    

```python
## https://drive.google.com/file/d/1ZC7r0Fdv5UwiGA6_jp4hcloj_eLevm63/view?usp=sharing

file_id = '1ZC7r0Fdv5UwiGA6_jp4hcloj_eLevm63'
download_URL = f'https://drive.google.com/uc?export=download&id={file_id}'

df = pd.read_csv(download_URL, encoding = 'cp949')
Ans = df.head(5)
Ans

```

- 상세 설명
    
    만약 cp949가 안먹으면 ‘`utf-8`’ / ‘`utf-8-sig`’ 으로 적용해주기.
    

---

*Studied by 제로베이스 데이터 스쿨*