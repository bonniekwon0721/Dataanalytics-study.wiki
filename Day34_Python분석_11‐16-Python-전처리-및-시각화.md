06/APR/2024

---

# 10. 탐색을 위한 데이터 전처리 6 - Country, Currency, CompTotal

## Country

```python
devs_df['Country'].value_counts().head(10)
devs_df['Country'].hasnans
# 결측치도 없어서 넘어가도 될 것 같다.
```

## **Currency & CompTotal**

```python
devs_df['Currency'].hasnans
devs_df['Currency'].value_counts()
# 항목이 알아보기 어려워서 전처리를 하면 좋겠다.
```

```python
devs_df['CompTotal'].hasnans
devs_df['CompTotal'].describe
# 돈의 단위가 지금 뒤섞여 있음으로 하나의 단위로 합치면 좋을 것 같다.
```

```python
# 먼저 Currency 데이터를 정리하겠습니다.
# 값의 앞의 3글자만 따오는 구문. (앞의 세글자만 슬라이스)
# 스트링 str값이면 해당 구문이 잘 먹힐것이다.

devs_df['Currency'] = devs_df['Currency'].str.slice(start=0,stop=3)
devs_df['Currency'].value_counts().head(10)
```

```python
# 열의 값을 한국돈으로 단위를 넣으신 분들을 찾아볼게요

devs_df['Currency'].isin(['KRW']).value_counts()
```

# 11. 탐색을 위한 데이터 전처리 7 - Pickle

## Pickle기능 알아보기

```python
# 연봉데이터가 환종이 제각각이어서 하나의 환종으로 변환할 필요성이있다. - 이때 하나의 정해진 데이터로 환종하면 좋겠다.
# 강사님이 환율정보를 구해다가 pickle파일로 올려놓으신 데이터를 활용할 것이다. 
# 이 pickle 파일은 딕셔너리 형태로 되어있다.
# pickle파일은 보안문제때문에 아무것이나 다운받으면 안된다.capitalize()

import pickle

with open('./data/forex.pkl', 'rb') as file:
    forex = pickle.load(file)
    
display(forex)  # forex는 피클파일의 변수 명.
```

# 12. 탐색을 위한 데이터 전처리 8 - 다양한 나라의 연봉 한화로 환산하기

```python
# 모든 Currency 를 한국돈으로 맞추려고 해요.
# forex 딕셔너리의 데이터를 함 봐봅시다.
forex
```

```python
currencies = list(forex['results'].keys())
```

```python
# currency 데이터가 forex currency 에 존재하는지를 확인해봐야지.

devs_df[devs_df['Currency'].isin(currencies)].describe()

# 47,932 데이터만 Currencies 안에 속한다.
```

```python
# 데이터가 속하는것이 얼마 없음으로 속하는 데이터는 따로 저장을 해놓으려고 한다.
# 그래서 연봉정보를 알아보고싶을 때만 해당 데이터를 활용하는 것으로 하기.

devs_df_comp = devs_df[devs_df['Currency'].isin(currencies)].copy()
devs_df_comp
```

```python
# devs_df_comp  데이터프레임의 경우 currenecy열이 나 CompTotal열에 데이터값이 없는 데이터는 날려버리는 것으로 하려고 합니다.

devs_df_comp = devs_df[devs_df['Currency'].isin(currencies)].copy()
devs_df_comp = devs_df_comp.dropna(subset=['Currency','CompTotal'])
devs_df_comp.info()
#데이터가 47,932정도 남았다.
```

```python
# 위에서 소숫점 2째자리까지 보이는 것으로 해놨기 때문에, 5째 자리까지 보이는 것으로 바꾸겠습니다.
pd.options.display.float_format = '{:,.5f}'.format

devs_df_comp['ExchangerateToKrw'] = devs_df_comp['Currency'].map(forex['results'])
devs_df_comp.head()
```

```python
devs_df_comp['CompTotalKrw'] = devs_df_comp['CompTotal'] / devs_df_comp['ExchangerateToKrw']
devs_df_comp.head(5)

# 환종을 했지만 금액이 커서 보기 쉽지가 않다.
```

```python
devs_df_comp['CompTotalKrw(만원)'] = devs_df_comp['CompTotal'] / devs_df_comp['ExchangerateToKrw'] // 10000
devs_df_comp.head(5)
```

```python
devs_df_comp.describe()
# std와 max를 보면 여전히 너무 큰 숫자의 값이 보입니다.
# 누군가 장난으로 적은 데이터 같습니다.
```

# 13. 탐색을 위한 데이터 전처리 9 - 연봉 데이터 이상값 처리

```python
devs_df_comp['CompTotalKrw(만원)'].sort_values(ascending=False).head(20)

# 이상치를 처리하기 위해 한번 데이터를 보겠습니다.
```

```python
# 기준을 500억으로 잡고 데이터를 일단 보겠습니다.

devs_df_comp[devs_df_comp['CompTotalKrw(만원)'] > 5000000]

```

```python
fakeDataId = devs_df_comp[devs_df_comp['CompTotalKrw(만원)'] > 5000000]['ResponseId']
# 이친구들은 fakeDataId 로 넣겠습니다.
```

```python
# fakeDataId에 없는 값들만 추출해줘~
devs_df_comp = devs_df_comp[~devs_df_comp['ResponseId'].isin(fakeDataId)]
devs_df_comp['CompTotalKrw(만원)'].describe()
# 이럴수가! 공짜로 일하고 있는 사람이 있네요. 이상값인거 같습니다.
```

```python
devs_df_comp['CompTotalKrw(만원)'].sort_values().head(30)
# 0인 데이터가 너무 많습니다.
```

```python
devs_df_comp[devs_df_comp['CompTotalKrw(만원)'] == 0]

# 0인 데이터가 234개나 됩니다.
# devs_df_comp 에는 CompToKrw(만원)이 0인 데이터는 지우려고 해요.
```

```python
# devs_df_comp 에는 CompToKrw(만원)이 0인 데이터는 ZeroCompId에다가 넣을게요.
zeroCompId = devs_df_comp[devs_df_comp['CompTotalKrw(만원)'] == 0]['ResponseId']
```

```python
zeroCompId = devs_df_comp[devs_df_comp['CompTotalKrw(만원)'] == 0]['ResponseId']

# 0인 데이터가 230개나 됩니다.
# devs_df_comp 에는 CompToKrw(만원)이 0인 데이터는 지우려고 해요.
```

```python
# devs_df_comp에서 zeroComId는 삭제하고 보려고 해요.

devs_df_comp = devs_df_comp[~devs_df_comp['ResponseId'].isin(zeroCompId)]
devs_df_comp['CompTotalKrw(만원)'].describe()

# 하지만 아직도 이상값이 존재합니다.
# 어디서부터 어디까지 끊어야 좋일지 생각해보면... 너무 생각해봐야할 것들이 많을 것이라 일단 데이터 분석을 진행하려고 합니다.
```

```python
# devs_df 에서도 zeroCompId는 지워주도록 하겠습니다.
devs_df = devs_df[~devs_df['ResponseId'].isin(zeroCompId)]
devs_df.info()
```

# 14. 탐색을 위한 데이터 전처리 10 - Language

## Language

```python
devs_df['LanguageHaveWorkedWith'].value_counts()

# 다중선택이 되는 값이었군요.
# 우리는 이미 이것을 처리할 수 있는 function이 있습니다.
```

```python
flattened_lang_list = get_flattened_list(devs_df['LanguageHaveWorkedWith'])
flattened_lang_list

# 값들이 쫙 펴졌습니다.
```

```python
# pd.Series로 살펴보도록 하겠습니다.
language_sr = pd.Series(flattened_lang_list)
language_sr.value_counts()
```

```python
# LanguageWantToWorkWith 도 쫙 펴주고 pd.Series로 보겠습니다.
flattened_prf_lang_list = get_flattened_list(devs_df['LanguageWantToWorkWith'])
language_prf_sr = pd.Series(flattened_prf_lang_list)
language_prf_sr.value_counts()
```

```python
language_prf_sr.value_counts(normalize=True)
```

```python
# 나는 데이터 분석가나 데이터 사이언티스트가 선호하는 언어를 보고싶어요.
# ; 로 나누어진 스트링 값이 리스트 형태가 됩니다.

devs_df['LanguageHaveWorkedWith'].str.split(';')
```

```python
devs_lang_df = devs_df.copy()
devs_lang_df['LanguageHaveWorkedWith'] = devs_lang_df['LanguageHaveWorkedWith'].str.split(';')
devs_lang_df.head(5)
```

```python
type(devs_lang_df['LanguageHaveWorkedWith'][0])
# 'LanguageHaveWorkedWith'의 열 타입은 List임으로 다음의 재밌는 일을 할 수 있다.
```

```python
devs_lang_df.explode('LanguageHaveWorkedWith')
# Explode:'LanguageHaveWorkedWith'열의 중복 값이 각 열로 나뉘면서 각 행으로 보인다.
```

```python
devs_lang_df = devs_lang_df.explode('LanguageHaveWorkedWith')
devs_lang_df['LanguageHaveWorkedWith'].value_counts()
```

```python
devs_lang_df.info()
```

# 15. 탐색을 위한 데이터 전처리 10 - Language (2)

```python
devs_lang_df.groupby(['DevType', 'LanguageHaveWorkedWith'])
# 실제로 값을 반환하지 않는다
# 연산을 수행하기 전까지는 아무것도 안보인다.
```

```python
devs_lang_df.groupby(['DevType', 'LanguageHaveWorkedWith']).count()  # 이렇게하면 모든 열이 다 보인다.
```

```python
devs_lang_df.groupby(['DevType', 'LanguageHaveWorkedWith'])['ResponseId'].count() 
# 이렇게 하면 열 하나만 선택되서 시리즈로 카운트된다.
```

```python
devs_lang_df.groupby(['DevType', 'LanguageHaveWorkedWith'])['ResponseId'].count().reset_index(name='Count')
# 데이터프레임별로 보인다.
```

```python
lang_by_devtype = devs_lang_df.groupby(['DevType', 'LanguageHaveWorkedWith'])['ResponseId'].count().reset_index(name='Count')

lang_by_devtype.head()
```

```python
lang_by_devtype.sort_values(by="Count",ascending=False)
# 어떤 직군에서 어떤 언어가 많이 쓰이는지 sort_values로 확인해보자.
```

```python
lang_by_devtype['DevType'].unique()
```

```python
lang_by_devtype[lang_by_devtype['DevType'].str.contains('data',case=False)] # Data 들어간 값만 보고싶어요.
```

```python
lang_by_devtype[lang_by_devtype['DevType'].str.contains('data',case=False) & ~lang_by_devtype['DevType'].str.contains('database',case=False)] # database는 안들어간 값만 보고싶어요.
```

```python
# 보고싶은 직군은 변수에 묶어줘서 관리를 해려고 해요.
DATA_DEVS = ['Data or business analyst','Data scientist or machine learning specialist','Engineer, data']
```

```python
# 변수를 활용하면 위의 구문은 간단해져요.

lang_by_devtype[lang_by_devtype['DevType'].isin(DATA_DEVS)]
```

```python
# lang_by_data_devs 에 담고 sort_values를 해봅시다.

lang_by_data_devs = lang_by_devtype[lang_by_devtype['DevType'].isin(DATA_DEVS)].copy()
lang_by_data_devs.sort_values(by=["DevType","Count"], ascending=False)
```

```python
for dev in DATA_DEVS:
    top5_lang = lang_by_data_devs[lang_by_data_devs['DevType']==dev].sort_values(by="Count", ascending=False)[:5]
    display(top5_lang)
    
# 이렇게 하면 DevType 별 상위 5위를 알려준다.
```

Explode를 LanguageWantToWorkWith 에도 하겠습니다.

```python
devs_prflang_df = devs_df.copy()
devs_prflang_df['LanguageWantToWorkWith'] = devs_prflang_df['LanguageWantToWorkWith'].str.split(';')
devs_prflang_df
```

```python
type(devs_prflang_df['LanguageWantToWorkWith'][0])
```

```python
devs_prflang_df.explode('LanguageWantToWorkWith')
```

```python
devs_prflang_df = devs_prflang_df.explode('LanguageWantToWorkWith')
devs_prflang_df.info()
```

# 16. 탐색을 위한 데이터 전처리 11 - WorkExp, Industry

## WorkExp

```python
devs_df['WorkExp'].value_counts(dropna=False,normalize=True)
# NaN 값이 40%로 엄청 많습니다.
```

```python
devs_df['WorkExp'].describe()
# 분포를 봤을때는 중간값과 평균이 크지 않아서 이상치가 많이 있지는 않는것 같다.
```

```python
# 결측치가 너무 많음으로 이대로 진행을 하려고 합니다.
```

## Industry

```python
devs_df['Industry'].value_counts(dropna=False,normalize=True)
# 결측치가 너무 많습니다.
# 업계가 불분명한 값도 너무 많습니다.
# 이 데이터셋은 큰 인사이트를 가지고 갈 수 있는 열은 아닌것같아서 이대로 두도록 하겠습니다.
```

# 17. 데이터 저장하기 - to_csv

```python
devs_df.to_csv('./data/result/preprocessed_survey_full.csv')

test = pd.read_csv('./data/result/preprocessed_survey_full.csv')
test

# index가 열로 불러와져서 이상하다.
```

```python
devs_df.to_csv('./data/result/preprocessed_survey_full.csv',index=False)
devs_df_comp.to_csv('./data/result/preprocessed_survey_comp.csv',index=False)
devs_lang_df.to_csv('./data/result/preprocessed_lang_exploded.csv',index=False)
devs_prflang_df.to_csv('./data/result/preprocessed_prflang_exploded.csv',index=False)

test = pd.read_csv('./data/result/preprocessed_survey_full.csv')
test

# index가 열에서 제거되었다.
```

### Reload Data

```python
prflang_df = pd.read_csv('./data/result/preprocessed_prflang_exploded.csv')
prflang_df.info()
```

# 18. 데이터 시각화 준비

```python
%pip install koreanize-matplotlib
# plt 시각화한글 깨짐 보완해주는 라이브러리 설치
```

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import koreanize_matplotlib # plt시각화에서 한글이 깨지던 것을 보완해주는 library.

```

# 19. 데이터 시각화 1 - 인기있는 언어 (1)

## 인기있는 언어

### 현재 사용하는 언어

```python
lang_frequency = lang_df['LanguageHaveWorkedWith'].value_counts(ascending=False)
# 'LanguageHaveWorkedWith'열의 Value_counts 된 값을 저장하겠습니다.
```

```python
plt.figure(figsize=(10,10))
standard_figsize = (10,10)
# standard_figsize 에 앞으로 계속 사용할 사이즈를 넣어줬습니다.
```

```python
plt.figure(figsize=standard_figsize)
```

```python
plt.barh(width=lang_frequency.values, y=lang_frequency.index)
plt.show()
```

```python
lang_frequency = lang_df['LanguageHaveWorkedWith'].value_counts(ascending=True)
# 위의 그래프는 보기 불편해서 오름차순으로 하려고 합니다.
```

```python
plt.barh(width=lang_frequency.values, y=lang_frequency.index)
plt.title('언어별 사용자 수',fontsize=15,fontweight='bold')
plt.xlabel('사용자 수',fontweight='bold')
plt.ylabel('개발 언어',fontweight='bold')

plt.xticks(np.arange(0,lang_frequency.values.max()+2000,2000),rotation=45, fontsize=8) # x축 표시 조절
plt.yticks(fontsize=7)
plt.grid(axis='x',linestyle='--',alpha=0.7) # grid 추가
plt.show()

plt.show()
```

# 20. 데이터 시각화 2 - 인기있는 언어 (2)

```python
top10_lang = lang_frequency.nlargest(10).sort_values(ascending=True) # 상위 10개만 nlargest로 뽑아서 내림차순 정렬!

plt.figure(figsize=standard_figsize)
plt.barh(width=top10_lang.values, y=top10_lang.index)

plt.title('개발자들이 가장 많이 사용하는 개발언어 10위', fontsize=15, fontweight='bold')
plt.xlabel('사용자 수',fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.xticks(np.arange(0,top10_lang.values.max()+5000,5000))

plt.show()
```

```python
top10_lang_percentage = (top10_lang / total_respondenets) * 100
top10_lang_percentage
```

```python
# 그래프를 좀 더 만지자

top10_lang = lang_frequency.nlargest(10).sort_values(ascending=True) # 상위 10개만 nlargest로 뽑아서 내림차순 정렬!
total_respondenets = lang_df['ResponseId'].nunique()

plt.figure(figsize=standard_figsize)
lang_bars = plt.barh(width=top10_lang.values, y=top10_lang.index)

# 수치를 데이터마다 표시해주기 (percentage로)
for bar,percentage in zip(lang_bars, top10_lang_percentage):
    plt.text(x=bar.get_width() - top10_lang.values.max()*0.1,y=bar.get_y() + bar.get_height()/2,s=f'{percentage:.2f}%',
             color='white', fontweight='bold' , fontsize=15, va='center', ha='center')

plt.title('개발자들이 가장 많이 사용하는 개발언어 10위 (전체 응답자 비율 %)', fontsize=15, fontweight='bold')
plt.xlabel('사용자 수',fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.xticks(np.arange(0,top10_lang.values.max()+5000,5000))
plt.yticks(rotation=45)

plt.grid(axis='x', linestyle='--', alpha=0.7)
plt.show()
```

# 21. 데이터 시각화 3 - 인기있는 언어 (3)

```python
prflang_frequency = prflang_df['LanguageWantToWorkWith'].value_counts(ascending=True)

plt.figure(figsize=standard_figsize)

plt.barh(width=prflang_frequency.values, y=prflang_frequency.index, color='salmon')
plt.title('언어별 사용을 희망한 응답자 수', fontsize=15, fontweight='bold')
plt.xlabel('응답자 수', fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.xticks(np.arange(0,prflang_frequency.values.max()+2000,2000),rotation=45)
plt.grid(axis='x',linestyle='--',alpha=0.7)
plt.show()
```

```python
top10_prflang = prflang_frequency.nlargest(10).sort_values(ascending=True)
total_prfrespondents = prflang_df['ResponseId'].nunique()
top10_prflang_percentage = (top10_prflang / total_prfrespondents) * 100

plt.figure(figsize=standard_figsize)

prflang_bars = plt.barh(width=top10_prflang.values,y=top10_prflang.index,color='salmon')

plt.title('개발자들이 가장 많이 사용하고 싶어하는 개발언어 10위 (전체 응답자 비율%)',fontsize=15,fontweight='bold')
plt.ylabel('개발언어', fontweight='bold')
plt.xlabel('사용자 수', fontweight='bold')
plt.xticks(np.arange(0,top10_prflang.values.max()+5000,5000))

for bar, percentage in zip (prflang_bars,top10_prflang_percentage):
    plt.text(bar.get_width()-(top10_prflang.values.max() * 0.1),bar.get_y()+bar.get_height()/2,f'{percentage:.2f}%',
             color='white', fontsize=15, fontweight='bold', ha='center',va='center')

plt.grid(axis='x',linestyle='--',alpha=0.7)
plt.show()
```

# 22. 데이터 시각화 4 - 인기있는 언어 (4)

## **언어별 사용자수 Vs 사용 희망자수**

```python
# 한번에 그래프 2개 그리기 : subplot

plt.figure(figsize=(20,10))
plt.subplot(1,2,1)  # row1, column2
plt.subplot(1,2,2) 

plt.show()
```

```python
plt.figure(figsize=(20,10))

# 그래프 1 - 현재 사용하는 언어 (아까 그린거 가져오겠습니다)
plt.subplot(1,2,1)  # row1, column2

lang_bars = plt.barh(width=top10_lang.values, y=top10_lang.index)

for bar,percentage in zip(lang_bars, top10_lang_percentage):
    plt.text(x=bar.get_width() - top10_lang.values.max()*0.1,y=bar.get_y() + bar.get_height()/2,s=f'{percentage:.2f}%',
             color='white', fontweight='bold' , fontsize=15, va='center', ha='center')

plt.title('개발자들이 가장 많이 사용하는 개발언어 10위 (전체 응답자 비율 %)', fontsize=15, fontweight='bold')
plt.xlabel('사용자 수',fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.xticks(np.arange(0,top10_lang.values.max()+5000,5000))
plt.yticks(rotation=45)

plt.grid(axis='x', linestyle='--', alpha=0.7)

# 그래프 2 - 사용을 희망하는 언어
plt.subplot(1,2,2) 

prflang_bars = plt.barh(width=top10_prflang.values,y=top10_prflang.index,color='salmon')

plt.title('개발자들이 가장 많이 사용하고 싶어하는 개발언어 10위 (전체 응답자 비율%)',fontsize=15,fontweight='bold')
plt.ylabel('개발언어', fontweight='bold')
plt.xlabel('사용자 수', fontweight='bold')
plt.xticks(np.arange(0,top10_prflang.values.max()+5000,5000))

for bar, percentage in zip (prflang_bars,top10_prflang_percentage):
    plt.text(bar.get_width()-(top10_prflang.values.max() * 0.1),bar.get_y()+bar.get_height()/2,f'{percentage:.2f}%',
             color='white', fontsize=15, fontweight='bold', ha='center',va='center')

plt.grid(axis='x',linestyle='--',alpha=0.7)

plt.tight_layout
plt.show()
```

### 2개의 그래프를 1:1로 비교하기는 어렵다. 왜냐면 x축이 다르기 때문에.

# 23. 데이터 시각화 5 - 인기있는 언어 (5)

## 시도2

: 두개의 그래프를 한번에 비교하기 위해 축을 맞출거에요.

```python
# 첫번째 그래프
plt.figure(figsize=standard_figsize)

plt.barh(width=lang_frequency.values,
         y=np.arange(len(lang_frequency)), 
         tick_label=lang_frequency.index)

plt.show()
```

```python
plt.figure(figsize=standard_figsize)

# 첫번째 그래프
plt.barh(width=lang_frequency.values,
         y=np.arange(len(lang_frequency)), 
         tick_label=lang_frequency.index,
         alpha=0.6)

# 두번째 그래프
for idx, lang in enumerate(lang_frequency.index):
    prflang_count = prflang_frequency.loc[lang]
    plt.barh(y=idx, width=prflang_count,color='salmon',alpha=0.6)
    
    
plt.title('언어별 사용자 수 vs 사용 희망자 수', fontsize=15, fontweight='bold')
plt.ylabel('개발언어',fontweight='bold')
plt.xlabel('응답자 수', fontweight='bold')
plt.xticks(np.arange(0,max(lang_frequency.values.max(),prflang_frequency.values.max())+2000,2000),rotation=45)

plt.grid(axis='x',linestyle='--',alpha=0.7)
plt.legend(["현재 사용하는 언어","사용을 희망하는 언어"],loc='lower right')
    
plt.show()
```

# 24. 데이터 시각화 6 - 데이터 직군 인기 언어 (1)

## 데이터 직군

```python
DATA_DEVS = ['Data or business analyst', 'Data scientist or machine learning specialist', 'Engineer data']
```

```python
# Top 10 비교

data_lang_df = lang_df[lang_df['DevType'].isin(DATA_DEVS)]
data_prflang_df = prflang_df[prflang_df['DevType'].isin(DATA_DEVS)]

data_lang_frequency = data_lang_df['LanguageHaveWorkedWith'].value_counts(ascending=True)
data_prflang_frequency = data_prflang_df['LanguageWantToWorkWith'].value_counts(ascending=True)

data_top10_lang = data_lang_frequency.nlargest(10).sort_values(ascending=True) # Top 10 뽑은 구문 nlargest
data_top10_prflang = data_prflang_frequency.nlargest(10).sort_values(ascending=True)
```

# 25. 데이터 시각화 7 - 데이터 직군 인기 언어 (2)

```python
# 좀 다른 방법으로 그래프를 그려보겠습니다.

fig,axes = plt.subplots(1,2,figsize=(20,10))

axes[0].barh(width=data_top10_lang.values,y=data_top10_lang.index)
axes[0].set_title('데이터 관련 직군 - 가장 인기 있는 개발 언어 10위 (현재 사용)',fontsize=15,fontweight='bold')
axes[0].set_xlabel('응답자 수', fontweight='bold')
axes[1].set_ylabel('개발언어', fontweight='bold')
axes[0].grid(axis='x',linestyle='--',alpha=0.7)

axes[1].barh(width=data_top10_prflang.values,y=data_top10_prflang.index, color='salmon')
axes[1].set_title('데이터 관련 직군 - 가장 인기 있는 개발 언어 10위 (사용 희망)',fontsize=15,fontweight='bold')
axes[1].set_ylabel('개발언어', fontweight='bold')
axes[1].set_xlabel('응답자 수', fontweight='bold')
axes[1].grid(axis='x',linestyle='--',alpha=0.7)

plt.tight_layout()
plt.show()
```

# 26. 데이터 시각화 8 - 데이터 직군 인기 언어 (3-4)

## 데이터 직군별 상세 비교

```python
plt.figure(figsize=standard_figsize)

x_indices = np.arange(len(data_top10_lang.index))

for idx, dev_type in enumerate (DATA_DEVS) :
    
    # 해당 직군 dev_type 데이터를 필터링 한다 (lang_df)
    filtered_data_lang_df = data_lang_df[data_lang_df['DevType']==dev_type]
    
    # 필터링된 데이터의 언어 사용빈도 계산 (Lang_frequency)
    data_lang_frequency = filtered_data_lang_df['LanguageHaveWorkedWith'].value_counts()
    
    # 상위 10개 언어에 대한 빈도만 선택
    data_lang_frequency_top10 = data_lang_frequency[data_lang_frequency.index.isin(data_top10_lang.index)]
    values = [data_lang_frequency_top10[lang] for lang in data_top10_lang. index]
    
    # 해당 직군의 막대를 그림
    plt.bar(height=values, x=x_indices + idx * bar_width, width=bar_width, label=dev_type)
    
plt.xticks(x_indices+bar_width, data_top10_lang.index,rotation=45)
plt.yticks(np.arange(0,data_lang_frequency.values.max() + 100, 100))

plt.title('데이터 관련 직군별 언어 사용 현황 (Top10 언어)',fontsize=15,fontweight='bold')
plt.xlabel('개발 언어', fontweight='bold')
plt.ylabel('응답자 수', fontweight='bold')
plt.legend()
plt.grid(axis='y', linestyle='--', alpha=0.7)

plt. show()
```

이 그래프는 그리기에 실패했다. 이유를 모르겠다.

# 28. 데이터 시각화 10 - 언어별 주요 직군 (1)

## 언어별 주요 직군

```python
filtered_df = lang_df[(lang_df['DevType'] != 'Developer, full-stack')&(lang_df['DevType'] != 'Developer, back-end')]

grouped_df = filtered_df.groupby(['LanguageHaveWorkedWith','DevType'])['ResponseId'].count().reset_index(name='Count')
grouped_df_sorted = grouped_df.sort_values(['LanguageHaveWorkedWith','Count'],ascending=[True,False])
grouped_df_sorted

```

```python
top3_devtypes_by_lang = grouped_df_sorted.groupby('LanguageHaveWorkedWith').head(3)
top3_devtypes_by_lang_sorted = top3_devtypes_by_lang.sort_values(['LanguageHaveWorkedWith','Count'],ascending=[False,True]).reset_index(drop=True)
top3_devtypes_by_lang_sorted
```

# 29. 데이터 시각화 11 - 언어별 주요 직군 (2)

```python
#y_ticks 와 y_label을 위한 구문
y_positions = []

current_languange = None

for idx,row in top3_devtypes_by_lang_sorted.iterrows():
    if current_languange != row['LanguageHaveWorkedWith']:
        current_languange = row['LanguageHaveWorkedWith']
        y_positions.append((current_languange,idx))
y_labels, y_ticks = zip(*y_positions)
```

```python
plt.figure(figsize=standard_figsize)

plt.barh(y=top3_devtypes_by_lang_sorted.index,width=top3_devtypes_by_lang_sorted['Count'])
plt.yticks(y_ticks,y_labels)
plt.show()
```

# 30. 데이터 시각화 12 - 언어별 주요 직군 (3)

```python
total_count_by_lang = grouped_df.groupby('LanguageHaveWorkedWith')['Count'].sum().reset_index(name='TotalCount')
```

```python
total_count_by_lang = grouped_df.groupby('LanguageHaveWorkedWith')['Count'].sum().reset_index(name='TotalCount')
pd.merge(top3_devtypes_by_lang_sorted,total_count_by_lang,on='LanguageHaveWorkedWith')
```

```
# 위의 데이터프레임을 변수에 담아주기
top3_devtypes_by_lang_with_total = pd.merge(top3_devtypes_by_lang_sorted,total_count_by_lang,on='LanguageHaveWorkedWith')
```

```python
top3_devtypes_by_lang_with_total['Percentage'] = (top3_devtypes_by_lang_with_total['Count']/top3_devtypes_by_lang_with_total['TotalCount']) * 100
top3_devtypes_by_lang_with_total
```

```python
#y_ticks 와 y_label을 위한 구문
y_positions = []

current_languange = None

for idx,row in top3_devtypes_by_lang_sorted.iterrows():
    if current_languange != row['LanguageHaveWorkedWith']:
        current_languange = row['LanguageHaveWorkedWith']
        y_positions.append((current_languange,idx+2)) # 데이터를 미세 조정하기 위해 idx+2를 해줌
y_labels, y_ticks = zip(*y_positions)
```

```python
plt.figure(figsize=standard_figsize)

top3_dev_bars  = plt.barh(y=top3_devtypes_by_lang_sorted.index,width=top3_devtypes_by_lang_sorted['Count'])
plt.yticks(y_ticks,y_labels)

for bar, (devtype,percentage) in zip(top3_dev_bars,top3_devtypes_by_lang_with_total[['DevType','Percentage']].values):
    plt.text(x=bar.get_width(),y=bar.get_y()+bar.get_height()/2,s=f'{devtype} ({percentage:.2f}%)',va='center',ha='left',fontsize=10)
plt.show()
```

# 31. 데이터 시각화 13 - 언어별 주요 직군 (4)

```python
unique_devtypes = top3_devtypes_by_lang['DevType'].unique()
plt.cm.viridis
```

```python
unique_devtypes = top3_devtypes_by_lang['DevType'].unique()
colors = plt.cm.viridis(np.linspace(0,3,len(unique_devtypes)))
colors # 표현들은 RGB 값
```

```python
unique_devtypes = top3_devtypes_by_lang['DevType'].unique()
colors = plt.cm.viridis(np.linspace(0,1,len(unique_devtypes)))
color_map = {devtype: color for devtype,color in zip(unique_devtypes, colors)}
```

```python
plt.figure(figsize=(15,30))

top3_dev_bars  = plt.barh(y=top3_devtypes_by_lang_sorted.index,
                          width=top3_devtypes_by_lang_sorted['Count'],
                          color=[color_map.get(devtype)for devtype in top3_devtypes_by_lang_sorted['DevType']])
plt.yticks(y_ticks,y_labels)

for bar, (devtype,percentage) in zip(top3_dev_bars,top3_devtypes_by_lang_with_total[['DevType','Percentage']].values):
    plt.text(x=bar.get_width(),y=bar.get_y()+bar.get_height()/2,s=f'{devtype} ({percentage:.2f}%)',va='center',ha='left',fontsize=10)
    
plt.legend([plt.Rectangle(xy=(0,0),width=1,height=1,color=color_map[devtype])for devtype in unique_devtypes],unique_devtypes,
           title="DevTypes",
           loc='upper right')

plt.show()
```

# 32. 데이터 시각화 14 - 연봉 분포 - histogram, 로그 변환

```python
comp_sr = comp_df['CompTotalKrw(만원)']
```

```python
plt.figure(figsize=(10,5))

plt.hist(comp_sr)

plt.show()
```

```python
plt.figure(figsize=(10,5))

plt.hist(comp_sr,bins=50,color='teal',edgecolor='black')
plt.ticklabel_format(style='plain',axis='x')

plt.title('개발자 연봉 분포(KRW)',fontsize=15, fontweight='bold')
plt.xlabel('연봉(만원)',fontweight='bold')
plt.ylabel('응답자 수',fontweight='bold')
plt.grid(True)

plt.show()
```

```markdown
연봉데이터 EDA진행할때 가짜 데이터가 많았습니다. 그래서 이번 시각화는 이상치를 제거하지않고 데이터가 어떻게 분포되어있다 정도만 활용해보려고 합니다.
이것을 위해 로그변환을 활용하려고 합니다.
```

### 지수 연산

및을 몇 번 곱하면(=지수)결과가 나오는지 찾는 것

### 로그 연산

지수 연산의 역과정

```python
# 로그변환 
log_comp_sr = np.log1p(comp_sr)

```

- 상세 설명
    
    `np.log1p(comp_sr)` 함수는 NumPy의 로그 함수 중 하나로, `log1p`는 `log(1 + x)`를 계산합니다. 이 함수는 `x`가 매우 작은 값일 때 발생할 수 있는 수치적 불안정성을 방지하기 위해 사용됩니다. 즉, `1 + x`가 `x`에 가까울 때, `log(1 + x)`의 정밀도를 유지하도록 돕습니다.
    
    `comp_sr`에 이 함수를 적용한 경우, `comp_sr`의 각 요소에 대해 `log(1 + x)` 연산을 수행하고 그 결과를 `log_comp_sr`에 저장하게 됩니다. 여기서 `comp_sr`는 어떤 실수 값들을 포함하고 있는 NumPy 배열이거나 pandas의 Series 일 수 있습니다. 이 연산은 데이터 전처리, 특히 금융 데이터나 카운트 데이터를 다룰 때 자주 사용되며, 데이터의 스케일을 조정하고 비선형성을 줄이는 데 도움을 줍니다.
    
    예시:
    
    ```python
    import numpy as np
    import pandas as pd
    
    # 예제 데이터: pandas Series
    comp_sr = pd.Series([0, 0.1, 0.5, 1, 10])
    
    # 각 요소에 대해 log(1 + x) 계산
    log_comp_sr = np.log1p(comp_sr)
    
    print(log_comp_sr)
    
    ```
    
    이 코드는 `comp_sr`의 각 요소에 대해 `log(1 + x)` 연산을 수행하고, 그 결과를 `log_comp_sr`에 저장합니다. 결과는 원래 값에 비해 더 작은 범위를 가지며, 원래 값들 사이의 상대적인 크기는 유지됩니다. 이러한 변환은 데이터가 매우 치우쳐져 있을 때 유용하며, 모델링에 앞서 데이터를 더 정규 분포에 가깝게 만드는 데 도움을 줄 수 있습니다.
    

```python
plt.figure(figsize=(10,5))

plt.hist(log_comp_sr,bins=50,color='teal',edgecolor='black')
plt.ticklabel_format(style='plain',axis='x')

plt.title('개발자 연봉 분포(KRW) - 로그변환',fontsize=15, fontweight='bold')
plt.xlabel('연봉(만원)',fontweight='bold')
plt.ylabel('응답자 수',fontweight='bold')
plt.grid(True)

plt.show()

# 로그변환만 했는데 훨씬 보기 좋은 형태가 되었다.
```

# 33. 데이터 시각화 15 - 언어별 연봉 중간값 (1)

## 언어별 연봉 중간값

lang_df 와 comp_df 를 merge 하겠습니다.

```python
merged_df = pd.merge(lang_df,comp_df[['ResponseId','CompTotalKrw(만원)']],on='ResponseId',how='inner')
merged_df
```

```python
merged_df.info()
```

```python
median_salary_by_lang  = merged_df.groupby('LanguageHaveWorkedWith')[COMP_KRW].median().sort_values(ascending=True).reset_index()
median_salary_by_lang
```

```python
plt.figure(figsize=standard_figsize)

plt.barh(y=median_salary_by_lang['LanguageHaveWorkedWith'],width=median_salary_by_lang[COMP_KRW])

plt.show()
```

```python
plt.figure(figsize=standard_figsize)

plt.barh(y=median_salary_by_lang['LanguageHaveWorkedWith'],width=median_salary_by_lang[COMP_KRW])

plt.xlabel('연봉 중간값 (KRW, 만원)',fontweight='bold')
plt.ylabel('개발 언어',fontweight='bold')
plt.title('개발 언어별 연봉 중간값',fontsize=15,fontweight='bold')
plt.xticks(np.arange(0,median_salary_by_lang[COMP_KRW].values.max()+1000,1000),rotation=45)
plt.grid(axis='x',linestyle='--', alpha=0.7)

plt.show()
```


# 34. 데이터 시각화 16 - 언어별 연봉 중간값 (2) 함수화 작업

### 자주 사용하는 기능을 함수화 하겠다.

```python
# 그래프 그리기를 함수 처리 해봤습니다.

def draw_median_salary_barh (df,target,title,ylabel,figsize=standard_figsize):
    plt.figure(figsize=figsize)
    
    plt.barh(y=df[target],width=df[COMP_KRW])
    
    plt.xlabel('연봉 중간값 (KRW, 만원)',fontweight='bold')
    plt.ylabel(ylabel,fontweight='bold')
    plt.title(title,fontsize=15,fontweight='bold')
    plt.xticks(np.arange(0,df[COMP_KRW].values.max()+1000,1000),rotation=45)
    plt.grid(axis='x',linestyle='--', alpha=0.7)
    
    plt.show()
```

```python
draw_median_salary_barh(df=median_salary_by_lang,target='LanguageHaveWorkedWith',title='개발 언어별 연봉 중간값',ylabel='개발언어')
```

---

*Studied from 제로베이스 데이터 스쿨*

