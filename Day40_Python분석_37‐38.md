<p>19/APR/2024</p>
<hr>
<h1>1. 프로젝트 개요 및 데이터 출처</h1>
<h2>프로젝트 배경</h2>
<ul>
<li>제주시 5성급 호텔 - 그랜드 하얏트 제주 객실부 매니저 A씨</li>
<li>리뷰 점수 하락에 대한 고민
<ul>
<li>실제로 리뷰 점수에 영향을 미치는 다양한 요인을 정확히 파악하기 위해서는 데이터 기반의 분석 필요</li>
</ul>
</li>
</ul>
<h2>분석의 목표</h2>
<p>월별 리뷰 추이 파악</p>
<ul>
<li>&quot;월별로 전체 리뷰 수와 부정적 리뷰 수에 눈에 띄는 패턴이 있는가?&quot;</li>
</ul>
<p>세부 평점의 월별 분포</p>
<ul>
<li>&quot;세부 평점(예: 청결도, 응대, 위치 등)에서 월별로 분포에 특이사항이 있는가?&quot;</li>
</ul>
<p>성수기의 부정 리뷰 분석</p>
<ul>
<li>&quot;성수기에는 전체 리뷰 대비 부정적 리뷰가 더 많이 등장하는가?&quot;</li>
</ul>
<ul>
<li>부정 리뷰 키워드 분석</li>
</ul>
<ul>
<li>리뷰 텍스트에서 자주 등장하는 단어나 문구를 분석</li>
</ul>
<h2>필요 데이터 정의</h2>
<h3>필수</h3>
<ol>
<li>평점</li>
</ol>
<p>고객이 호텔에 부여한 평점</p>
<p>+카테고리별 세부 평점 (예: 서비스, 위치 등)</p>
<ol>
<li>리뷰 날짜
리뷰가 작성된 시점</li>
<li>투숙 기간
고객이 호텔에 머무른 기간</li>
<li>고객 아이디 또는 닉네임 리뷰 작성자의 식별 정보 (익명화 가능)</li>
<li>리뷰 텍스트
고객이 작성한 호텔에 대한 리뷰 내용</li>
</ol>
<h3>옵션</h3>
<ol>
<li>고객 국적 또는 지역</li>
</ol>
<p>리뷰 작성자의 국적 또는 지역</p>
<ol>
<li>객실 유형
고객이 투숙한 객실의 유형 (예: 스탠다드, 스위트 등)</li>
<li>투숙 목적
비즈니스, 여행, 기타 등 투숙 목적</li>
<li>재방문 여부
고객이 이전에 방문한 적이 있는지</li>
</ol>
<h2>데이터 출처 및 제한사항</h2>
<h3>Medallia 라는 플랫폼을 현업에서는 실재로 사용한다.</h3>
<h3>우리는 Tripadvisor 를 사용하여 데이터를 분석한다.</h3>
<h2>프로젝트 단계</h2>
<ol>
<li>데이터 수집
<ol>
<li>웹페이지의 구조 소개</li>
<li>Request, BeautifulSoup 라이브러리 소개</li>
</ol>
</li>
<li>데이터 전처리 및 EDA
<ol>
<li>Pandas 라이브러리 사용</li>
</ol>
</li>
<li>데이터 시각화 분석
<ol>
<li>Seaborn 라이브러리 소개</li>
</ol>
</li>
</ol>
<h1>2-3. 이론 - 목표 데이터 정의</h1>

0. 리뷰 고유번호 - 식별용 | 7. 여행 유형
-- | --
1. 리뷰 작성자 id - 식별용 | 8. 가격 평점 : 5점 만점
2. 리뷰 제목 | 9. 장소 평점 : 5점 만점
3. 종합 평점 : 5점 만점 | 10. 침대의 퀄리티 평점 : 5점 만점
4. 리뷰 게시 날짜 : 년+월+일 | 11. 객실 평점 : 5점 만점
5. 리뷰 내용 | 12. 청결도 평점 : 5점 만점
6. 숙박 날짜 : 년+월 | 13. 서비스 평점 : 5점 만점


<h1>4. 이론 - 웹페이지의 구성</h1>
<h2>웹페이지의 구성</h2>
<h3>웹페이지 = 컨테이너 하우스</h3>
<p>컨테이너 하우스(구조)가 있다 ≠ 도로명 주소지가 있다.</p>
<h2>HTML</h2>
<p>구조를 담당한다</p>

## CSS

주로 디자인을 담당한다

## JavaScript

각각에 구성물에 기능을 부여한다.

# 5. 이론 - HTML 기초 1

## HTML 이란?

### HyperText Markup Language

문서(웹페이지)의 구조를 나타내는 *마크업 언어*

## HTML의 배경

- 창시자: 팀 버너스-리 (Tim Berners-Lee)
    - 영국의 컴퓨터 과학자, 웹의 아버지
    - URL, HTTP, HTML 최초 설계와 구현
- 기원
    - 1990년대 초에 개발
    - 월드 와이드 웹 (WWW)의 일부
- 발전
    - 여러 버전과 표준화 단계를 거쳐 옴
    - 최신 버전: HTML5

## HTML을 구성하는 요소

HTML은 시작태그와 종료태그 안애 내용을 넣어서 완성한다.

시작 태그 안에 속성 값을 넣고 종료태그를 넣은 뒤 안에 내용을 넣기도 한다.

종료태그가 없는 속성 태그가 있기도 한데, 매우 한정적이다.

# 6. 이론 - HTML 기초 2

## HTML의 요소의 종류

- 문서 구조 (Document Structure)- html, head, body
    - => 전체 문서의 구조를 잡는 데 사용되는 요소
- 텍스트 및 제목 (Text & Headings)- h1, h2, p, span
    - =>텍스트와 제목에 관련된 요소
- 텍스트 서식 (Text Formatting)- b.i, strong, em
    - => 텍스트의 스타일링과 서식을 담당하는 요소
- 레이아웃 및 섹셔닝 (Layout & Sectioning)- div, main, section, header, footer
    - => 웹 페이지의 레이아웃과 큰 구조를 잡는 요소
- 목록 및 링크 (Lists & Links) -u, ol, Ii, a
    - => 목록을 만들거나 다른 문서/사이트로의 링크를 생성하는 요소
- 인터랙티브 요소 (Interactive Elements) - button, input, label
    - => 사용자와 상호작용을 할 수 있는 요소

# 7. 실습 - HTML로 이력서 만들어보기 1

- 페이지 제목
- 헤더
    - 이름
    - 한줄소개
- 메인
    - 연락처
        - 휴대폰, 이메일, 주소, SNS&Web (Linkedin, GitHub, Instagram)
    - 기술 (Skil) : bullet point 로 나열
        - 사용 언어, 스킬 및 툴 나열
    - 학력: bullet point 로 나열
        - 학사, 석사
    - 프로젝트: numbering하여 나열
        - 프로젝트 A, B, C

# 8. 실습 - HTML로 이력서 만들어보기 2

실습하기 전 VS Code 에서 Live Preview 확장프로그램 설치 추천

```html
<!DOCTYPE html> <!--문서유형선언-->
<html>
    <head>
        <meta charset="UTF-8"/>
        <!--character set-->
        <title>권보니 이력서</title>
    </head>
    <body>
        <header>
            <h1>권다영</h1>
            <p>데이터를 통해서 비지니스 문제를 해결하고 가치를 창출하는 경험이 풍부한 데이터 분석가입니다.</p>
        </header>
        <main></main>
    </body>
</html>
```


# 9. 실습 - HTML로 이력서 만들어보기 3

```html
<!DOCTYPE html> <!--문서유형선언-->
<html>
    <head>
        <meta charset="UTF-8"/>
        <!--character set-->
        <title>권보니 이력서</title>
    </head>
    <body>
        <header>
            <h1>권다영</h1>
            <p>데이터를 통해서 비지니스 문제를 해결하고 가치를 창출하는 경험이 풍부한 데이터 분석가입니다.</p>
        </header>
        <main>
            <section>
                <h2>Contact</h2>
                <p><b>Mobile:</b> 010-1234-5678</p>
                <p><b>E-MAIL:</b> bonnie@example.com</p>
                <p><b>Address:</b> 서울시 송파구 보니로</p>
                <p><b>Social & Websites:</b>
                </p>
                <div>
                    <a href="https://www.linkedin.com/">LinkedIn</a>
                    <a href="https://github.com/">GitHub</a>
                    <a href="https://www.instagram.com/">Instagram</a>
                </div>
            </section>
            <section></section>
            <section></section>
            <section></section>
        </main>
    </body>
</html>
```

하나의 <section> </section>이 끝나면 창을 화살표를 눌러 줄여줄 수 있다.

---

*Studied from 제로베이스 데이터스쿨*





