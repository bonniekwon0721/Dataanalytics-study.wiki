11/APR/2024

---

# 25. 실습 - 축구선수 몸 값과의 상관관계 - 출생지 (3)

```
df_for_animation = pd.DataFrame(
    players_with_val[players_with_val['country_of_citizenship'] == 'England']
    .groupby(['dateyear', 'city_of_birth'])['player_id']
    .count()
    )

df_for_animation.reset_index(inplace=True)
df_for_animation.rename(
    columns={
        'city_of_birth': 'city',
        'player_id': 'player_count'
        },
    inplace=True
    )

df_for_animation = pd.merge(
    df_for_animation, england_locations_df[['city', 'Latitude', 'Longitude']], 
    on='city', how='left')

df_for_animation.dropna(inplace=True)
df_for_animation
```



```python
import plotly.express as px

fig = px.scatter_geo(
    df_for_animation, lat="Latitude", lon="Longitude",
    color="player_count", size="player_count", hover_name="city",
    animation_frame="dateyear", projection="natural earth"
)

fig.update_geos(
    projection_scale=3.5,
    scope="europe",
    center=dict(lat=55.8670, lon=-4.2621),
)

fig.update_layout(
    title="England Football Player Count by City Over Years",
    height=600, width=800,
)

fig.show()
```



# 26. 이론 - 축구 클럽 별 선수가치 총합 알아보기

- 클럽데이터 2022년 한정
- 해당 클럽이 어떤 대회에 참여하고 있는지를 확인하기 위해 - 관련 테이블 merge
- 시각화 - Plotly 트리맵!
    - 막대 차트로도 분포 확인
    - 몸값 분포는 boxplot 으로 확인

# 27. 실습 - 축구 클럽 별 선수가치 총합 알아보기

```python
clubs_path = '/content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/data/chap2/clubs.csv'
competitions_path = '/content/drive/MyDrive/Colab_Notebooks/Zerobase/my_ws/data/chap2/competitions.csv'

clubs = pd.read_csv(clubs_path)
competitions = pd.read_csv(competitions_path)

display(clubs.head())
display(competitions.head())
```

```python
clubs.info() # total_maket_value가 전부 결측치이다.
```


```python
clubs_2022 = clubs[clubs['last_season'] == 2022]
```

```python
total_market_values = players_with_val_2022.groupby('Current_club_id')['market_value_in_eur'].sum()

clubs_2022['total_market_value'] = clubs_2022['club_id'].apply(lambda club_id: total_market_values[club_id])
```

```python
columns = ['competition_id', 'name', 'country_name']
competitions = competitions[columns].\
    rename(columns={'competition_id': 'domestic_competition_id'})
```

```
clubs_2022 = pd.merge(clubs_2022, competitions, on='domestic_competition_id')

display(clubs_2022.head())
print(clubs_2022.info())
```


```python
columns = ['club_id', 'club_code', 'name_x', 'total_market_value', 'squad_size', 'average_age', 'foreigners_number', 'foreigners_percentage', 'name_y', 'country_name']

clubs_2022 = clubs_2022[columns]
clubs_2022.rename(columns={
    "name_x": "club_name",
    "name_y": "competition_name"
}, inplace=True)

clubs_2022
```

```
import plotly.express as px

sorted_clubs_2022 = clubs_2022.sort_values('total_market_value', ascending=False)

fig = px.treemap(sorted_clubs_2022, path=['country_name', 'club_name'], values='total_market_value',
                 labels={'club_name': 'Club Name', 'total_market_value': 'Total Market Value'},
                 title='Clubs in 2022 by Total Market Value')

fig.show()
```

```python
fig = px.bar(sorted_clubs_2022, x='club_name', y='total_market_value', color='country_name',
             labels={'club_name': 'Club Name', 'total_market_value': 'Total Market Value'},
             title='Clubs in 2022 by Total Market Value')

fig.show()
```

```python
fig = px.box(clubs_2022, x='competition_name', y='total_market_value', color='competition_name',
             title='Market Value Distribution by Competition(Domestic League)',
             labels={'competition_name': 'Competition', 'total_market_value': 'Total Market Value'})
fig.show()
```

```python
fig = px.box(clubs_2022, x='competition_name', y='average_age', color='competition_name',
             title='Age Distribution by Competition(Domestic League)',
             labels={'competition_name': 'Competition', 'average_age': 'Average Age'})
fig.show()
```

# 28. 이론 - 축구선수 Stats 데이터 및 Selenium 소개

Selenium 을 사용하여 웹페이지 스크랩핑 예정

# 29. 이론 - 축구선수 Stats 데이터 가져오기

필터링한 클럽에서 뛰고 있는 선수만 가져오겠다.

id 값을 기준으로 이름도~

포지션 별 데이터프레임

스크레핑 플로우

- 리그별 url로 가져오기
- Defensive, Offensive, Passing 차례로 클릭
- All players누르기
- page 수 만큼 next 하면서 값 긁어오기

# 30. 실습 - 축구선수 Stats 데이터 가져오기 1

```python
top_5_competition = clubs_2022.groupby('competition_name')['total_market_value'].sum()
top_5_competition = top_5_competition.sort_values(ascending=False).head(5).index
```

```python
top_5_competition
```

```python
club_ids = clubs_2022[clubs_2022['competition_name'].isin(top_5_competition)]['club_id'].unique()
club_ids
```

```python
columns = ['player_id', 'Current_club_id', 'first_name', 'last_name', 'name', 'position', 'sub_position', 'age', 'market_value_in_eur']

players_with_stats = players_with_val_2022[players_with_val_2022['Current_club_id'].isin(club_ids)][columns]

players_with_stats = players_with_stats[players_with_stats['position'] != 'Goalkeeper']
```

```python
players_with_stats
```

```python
players_with_stats['Current_club_name'] = players_with_stats['Current_club_id'].map(clubs_2022.set_index('club_id')['club_name'])
players_with_stats['competition_name'] = players_with_stats['Current_club_id'].map(clubs_2022.set_index('club_id')['competition_name'])
players_with_stats = players_with_stats.sort_values(by='market_value_in_eur', ascending=False)
players_with_stats
```

```python
attack_df = players_with_stats[players_with_stats['position'] == 'Attack'].reset_index(drop=True)
display(attack_df.head())

midfield_df = players_with_stats[players_with_stats['position'] == 'Midfield'].reset_index(drop=True)
display(midfield_df.head())

defender_df = players_with_stats[players_with_stats['position'] == 'Defender'].reset_index(drop=True)
display(defender_df.head())
```

# 35. 실습 - 축구선수 몸 값과 Stats 간의 상관관계 1

```python
attack_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap2/stats_attack_df.csv')
midfield_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap2/stats_midfield_df.csv')
defender_df = pd.read_csv('/Users/bonnie/Documents/my_ws/data/data_chap2/stats_defender_df.csv')

display(attack_df.head())
display(midfield_df.head())
display(defender_df.head())
```

```python
attack_df.info()
```

```python
def convert_apps_to_number(apps_str):
    import re

    matches = re.findall(r'\d+', apps_str)
    total_apps = sum(int(match) for match in matches)
    return total_apps

attack_df['Apps'] = attack_df['Apps'].apply(convert_apps_to_number).astype(float)
midfield_df['Apps'] = midfield_df['Apps'].apply(convert_apps_to_number).astype(float)
defender_df['Apps'] = defender_df['Apps'].apply(convert_apps_to_number).astype(float)
```

```python
attack_stat_columns = attack_df.columns[11:]
midfield_stat_columns = midfield_df.columns[11:]
defender_stat_columns = defender_df.columns[11:]

print(attack_stat_columns)
print(midfield_stat_columns)
print(defender_stat_columns)
```

```python
def convert_dash_to_zero(value):
    return 0 if value == '-' else value

attack_df[attack_stat_columns] = attack_df[attack_stat_columns].applymap(convert_dash_to_zero)
midfield_df[midfield_stat_columns] = midfield_df[midfield_stat_columns].applymap(convert_dash_to_zero)
defender_df[defender_stat_columns] = defender_df[defender_stat_columns].applymap(convert_dash_to_zero)
```

```
attack_df[attack_stat_columns] = attack_df[attack_stat_columns].astype(float)
midfield_df[midfield_stat_columns] = midfield_df[midfield_stat_columns].astype(float)
defender_df[defender_stat_columns] = defender_df[defender_stat_columns].astype(float)
```

```python
columns = ['name', 'position', 'sub_position', 'age', 'market_value_in_eur']

attack_df = attack_df[columns + list(attack_df.columns[11:])] # 리스트와 리스트를 묶어주면 한 리스트에 묶인다.
midfield_df = midfield_df[columns + list(midfield_df.columns[11:])]
defender_df = defender_df[columns + list(defender_df.columns[11:])]
```

---

*Studied by 제로베이스 데이터 스쿨*


