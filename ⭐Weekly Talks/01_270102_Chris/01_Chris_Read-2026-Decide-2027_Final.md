---
marp: true
theme: default
paginate: true
title: 2026년을 읽고, 2027년을 정하다
header: '[☰ 참고 목차](#8)'
style: |
  @import url('https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/static/pretendard-dynamic-subset.css');
  :root {
    --ink: #1B2140; --sub: #5B6478; --line: #E6EAF2; --bg: #F4F6FA; --navy: #1E2A5E;
    --blue: #2F5BD3; --war: #D9603B; --money: #2F5BD3; --work: #17A398; --gold: #FFD56A;
  }
  section {
    font-family: 'Pretendard', 'Pretendard Variable', 'Noto Sans KR', 'Malgun Gothic', 'Apple SD Gothic Neo', sans-serif;
    font-size: 25px; line-height: 1.5; color: var(--ink); background: var(--bg);
    padding: 52px 64px 58px 64px; word-break: keep-all; letter-spacing: -0.01em;
    justify-content: flex-start !important; place-content: flex-start normal !important;
  }
  h1, h2, h3, h5, h6 { margin: 0; }
  h6 { width: fit-content; font-size: 16px; font-weight: 600; color: var(--navy); background: #E2E8F8;
       padding: 4px 16px; border-radius: 999px; margin-bottom: 12px; }
  h2 { font-size: 40px; font-weight: 800; color: var(--navy); line-height: 1.25; margin-bottom: 22px; }
  h3 { font-size: 26px; font-weight: 700; color: var(--ink); margin: 0 0 12px 0; }
  h5 { font-size: 23px; font-weight: 600; color: #fff; background: var(--navy); border-radius: 14px;
       padding: 13px 24px; margin-top: 16px; }
  h5 strong { color: var(--gold); }
  strong { color: var(--blue); font-weight: 700; }
  a { color: var(--blue); text-decoration: none; }
  p { margin: 0 0 10px 0; }
  ul, ol { background: #fff; border-radius: 16px; margin: 0; padding: 18px 28px 18px 54px;
           box-shadow: 0 6px 22px rgba(30, 42, 94, 0.07); }
  li { margin: 5px 0; }
  li::marker { color: var(--blue); font-weight: 700; }
  section table { display: table; width: 100%; border-collapse: separate; border-spacing: 0; background: #fff;
          border-radius: 16px; overflow: hidden; box-shadow: 0 6px 22px rgba(30, 42, 94, 0.07); font-size: 22px; margin: 0; }
  section table th, section table td { border: 0; padding: 11px 18px; text-align: left; }
  section table thead th { background: var(--navy); color: #fff; font-weight: 600; }
  section table tr, section table tr:nth-child(2n) { background: #fff; }
  section table tbody td { border-top: 1px solid var(--line); }
  section table tbody tr:first-child td { border-top: 0; }
  img { border-radius: 16px; background: #fff; box-shadow: 0 6px 22px rgba(30, 42, 94, 0.07); }
  pre { font-size: 21px; border-radius: 14px; }
  footer { font-size: 13px; color: #8A92A6; left: 64px; right: 120px; bottom: 20px; }
  footer a { color: #8A92A6; }
  header { left: auto; right: 28px; top: 22px; font-size: 15px; }
  header a { display: inline-block; padding: 4px 14px; border-radius: 999px; background: #fff; color: var(--navy);
             border: 1px solid #D9DFEC; font-weight: 600; }
  section::after { font-size: 15px; color: #8A92A6; right: 32px; bottom: 20px; font-weight: 600; }

  section { background-image: linear-gradient(rgba(244, 246, 250, 0.90), rgba(244, 246, 250, 0.90)), url('https://images.unsplash.com/photo-1723306743338-04d754fa88e7?w=1920&q=70&auto=format&fit=crop'); background-size: cover; background-position: center; }
  section.full { padding: 0; background-image: none; }
  section.full p { margin: 0; }
  section.full img { display: block; width: 1280px; height: 720px; max-width: none; margin: 0; border-radius: 0; box-shadow: none; }
  section.cover, section.chapter { background: var(--navy); color: #fff; justify-content: center !important; place-content: center normal !important; }
  section.lead { justify-content: center !important; place-content: center normal !important; }
  section.cover h1 { font-size: 62px; font-weight: 800; line-height: 1.25; color: #fff; }
  section.cover h6, section.chapter h6 { background: rgba(255, 255, 255, 0.14); color: #fff; margin-bottom: 22px; }
  section.cover p { font-size: 30px; margin-top: 22px; color: #D5DCF3; }
  section.cover strong { color: var(--gold); }
  section.cover footer, section.chapter footer { color: #9AA6CF; }
  section.cover::after, section.chapter::after { color: #9AA6CF; }
  section.cover::before { content: '2027'; position: absolute; right: 40px; bottom: -40px; font-size: 300px;
                          font-weight: 900; color: rgba(255, 255, 255, 0.06); letter-spacing: -0.04em; }

  section.chapter h2 { color: #fff; font-size: 50px; margin-bottom: 0; }
  section.chapter h1 { font-size: 180px; font-weight: 900; line-height: 1.1; letter-spacing: -0.03em; }
  section.chapter p { font-size: 28px; color: #D5DCF3; }
  section.war h1 { color: #FF9A76; }
  section.money h1 { color: #8FB0FF; }
  section.work h1 { color: #5FD6C9; }

  section.thesis table { table-layout: fixed; text-align: center; font-size: 26px; }
  section.thesis table th, section.thesis table td { text-align: center; border: 0; padding: 6px 20px; }
  section.thesis table thead th { background: #fff; font-size: 40px; font-weight: 800; padding-top: 34px; }
  section.thesis table thead th:nth-child(1) { color: var(--war); }
  section.thesis table thead th:nth-child(2) { color: var(--money); }
  section.thesis table thead th:nth-child(3) { color: var(--work); }
  section.thesis table td strong { white-space: nowrap; font-size: 84px; font-weight: 900; color: var(--ink); letter-spacing: -0.03em; }
  section.thesis table tbody tr:last-child td { color: var(--sub); padding-bottom: 36px; }

  section.chart img { display: block; margin: 0 auto 14px auto; }
  section.small table { font-size: 19.5px; }
  section.small table th, section.small table td { padding: 10px 15px; }
  section.lead table { font-size: 27px; }
  section.lead table th, section.lead table td { padding: 17px 30px; }
  section.lead h5 { font-size: 26px; padding: 16px 28px; }
  section.decide table tbody td:first-child { font-weight: 800; }
  section.decide table tbody tr:nth-child(1) td:first-child { color: var(--work); }
  section.decide table tbody tr:nth-child(2) td:first-child { color: var(--money); }
  section.decide table tbody tr:nth-child(3) td:first-child { color: var(--war); }
  section.big ul, section.big ol { font-size: 32px; padding: 30px 40px 30px 70px; }
  section.big li { margin: 14px 0; }
  section.big table { font-size: 27px; }
  section.big table th, section.big table td { padding: 17px 24px; }
  section.big h5 { font-size: 27px; padding: 17px 28px; margin-top: 22px; }
  section.kv table td:first-child { width: 190px; font-weight: 700; color: var(--navy); background: #F1F4FB; }
  section.kv table { font-size: 22.5px; line-height: 1.5; }
  section.kv table th, section.kv table td { padding: 13px 18px; }
  section.kv table thead { display: none; }
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _header: '' -->

![bg](Resources/bg-cover-b.png)

###### Weekly Talks 01 · 2027. 1. 2.

# 2026년을 읽고,
# 2027년을 정하다

**금리, 호황, AI**

---

<!-- _class: big -->

###### 오늘의 목표

## 각자 4주 동안 해 볼 작은 실험을 하나씩 정한다

1) 2026년을 **한 장**으로 읽기
2) 나의 2027년 사이드 프로젝트 **WIHI**와 1월 목표
3) 다음 스텝: 각자 **액션 아이템 하나** 정하기

<!-- 목표를 먼저 던지고 시작한다. -->

---

<!-- _class: big -->
<!-- _footer: '출처: [Motley Fool](https://www.fool.com/investing/2025/12/13/can-bitcoin-reach-price-in-2026-the-answer-might-b) · [Fortune](https://fortune.com/article/price-of-bitcoin-12-29-2026/) · [Bloomberg Law](https://news.bloomberglaw.com/artificial-intelligence/openai-weighs-ipo-in-2027-after-expected-anthropic-public-debut) · [MIT Technology Review](https://technologyreview.com/2026/12/09/1151901/ai-2027-report-checked-if-on-track)' -->

###### 도입

## 1년 전, 전문가들의 2026년 예측

| 2026년에 대한 예측 | 실제 |
| --- | --- |
| 비트코인 연말 **25만 달러** (월가 분석가 톰 리) | 12월 29일 **48,206달러** |
| OpenAI **2026년 상장** | **2027년으로** 연기 |
| 증시 **30% 상승** ('AI 2027' 시나리오) | **일어나지 않음** |

##### 예측이 직업인 전문가도 **맞히지 못한** 2026년

---

<!-- _class: chart -->

###### 2026년 한 장

## 오른 금리는 내게 오고, 호황과 AI의 보상은 비켜 간다

![w:1152](Resources/flow-map-v9.png)

##### 2027년은 더 큰 격변 · **대비**하면서, 동시에 **기회**를 찾는다

<!-- 전문가의 분석이 아니라 이해한 만큼 단순화한 그림이라고 한마디 하고 넘어간다. -->

---

<!-- _class: decide -->

###### Work · Income · Home · Invest

## 2027년 사이드 프로젝트, WIHI

<style scoped>
section table { font-size: 24px; }
section table th, section table td { padding: 15px 20px; }
section table td:first-child { white-space: nowrap; }
section.decide table tbody tr:nth-child(1) td:first-child { color: var(--work); }
section.decide table tbody tr:nth-child(2) td:first-child { color: var(--money); }
section.decide table tbody tr:nth-child(3) td:first-child { color: var(--war); }
section.decide table tbody tr:nth-child(4) td:first-child { color: #B8860B; }
</style>

| WIHI | 올해 과제 | 1월 목표 |
| --- | --- | --- |
| W · 일 | 일을 AI로 시스템화해 **시간을 번다** | 문서 수집기 · LLM Wiki · 옵시디언 업무 활용 → **결과 발표** |
| I · 수입 | AI로 **회사 밖 수입원**을 만든다 | 허접해도 앱이나 전자책 하나를 **출시까지** 끝내 보기 |
| H · 집 | 미뤄 온 집 알아보기를 **시작한다** | 관심 동네 세 곳 **실거래가 표** · 은행 **대출 상담** |
| I · 투자 | 개념부터 익히고 **소액으로 실험**한다 | 용어 정리 → 예측 적기 → 소액 분산투자 → 결과 기록 |

##### 계획만 세우지 않고 **일단 해 보기** · 결과는 **1월 말**에 공유

<!-- 절정. 이미 끝낸 것(메일→옵시디언, WorkFlowy·간트 자동화, Plaud 회의록)은 말로만 한다. 금액과 종목, 사려는 집의 가격은 말하지 않는다. -->

---

<!-- _class: big -->

###### 다음 스텝

## 각자 액션 아이템 하나씩

1) **오늘**: 일 · 수입 · 집 · 투자 중에서, 1월에 해 볼 것 **하나** 정하기
2) **1월 한 달**: 각자 해 보기
3) **1월 30일**: 해 본 결과를 서로 **발표**하기

##### 같이 나눌 것: **집 살 때 따져 볼 것** · **투자 개념 정리** · **팀 관리와 AI 자동화 노하우**

<!-- 여기서 발표를 마치고 상대의 이야기를 먼저 듣는다. 대화하는 동안 이 장을 띄워 둔다. -->

---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '이 뒤는 참고 자료' -->

![bg](Resources/bg-cover-b.png)

###### Weekly Talks 01 · 끝

# 감사합니다

**2026년을 읽고, 2027년을 정하다**

---

<!-- _class: kv -->
<!-- _header: '' -->

###### 참고 목차

## 질문이 나오면 여는 슬라이드

| | |
| --- | --- |
| 출발점 | [솔직한 출발점](#9) (9) · [세 갈래와 세 숫자](#10) (10) · [남는 네 가지](#23) (23) |
| 금리 | [왜 올랐나](#12) (12) · [1억 원당 매달 6만 원](#13) (13) · [대출 한도와 연봉](#14) (14) |
| 호황 | [AI에 몰린 돈](#16) (16) · [성장률 3.8%](#17) (17) · [호황이 간 곳](#18) (18) |
| AI | [3천만 명](#20) (20) · [월급은 그대로](#21) (21) · [이해한 만큼](#22) (22) |
| 그 밖에 | [숫자로 읽은 2026년](#24) (24) · [다음 주제 기준](#25) (25) · [베네수엘라](#26) (26) · [이란](#27) (27) · [코스피](#28) (28) · [용어](#29) (29) · [출처](#30) (30) |

##### 본문은 **1~6번** · 내보낸 HTML에서 **제목을 누르면 바로 이동**

---

<!-- _class: big -->

###### 참고 · 출발점

## 솔직한 출발점: 잘못 알았던 것, 몰랐던 것

* S&P 500을 **전 세계 500대 기업**으로 알았음. 실제는 **미국 증시의 대형주 500개**
* 미국 실업률 4%가 **높은지 낮은지** 몰랐음
* 금리가 오르면 **내가 얼마를 더 내는지** 몰랐음

##### 맞히기가 아니라 **이해하기**, 그리고 **우리가 할 수 있는 것** 찾기

<!-- S&P 500에는 삼성전자도 토요타도 없다. 미국 실업률 4%는 낮은 편. 용어 풀이는 슬라이드 29. -->

---

<!-- _class: thesis -->

###### 참고 · 세 갈래

## 2026년을 읽는 세 갈래

| 금리 | 호황 | AI |
| :---: | :---: | :---: |
| **4.98%** | **3.8%** | **3,075만** |
| 주택담보대출 평균 금리 | 2026년 한국 경제성장률 | 생성형 AI 앱을 쓰는 한국인 |

<!-- 세 가지 모두 2026년에 바깥에서 벌어진 일. 갈래마다 그것이 나에게 무엇이었는지를 따라간다. -->

---

<!-- _class: chapter war -->
<!-- _header: '' -->

###### 첫 번째 갈래

![bg](Resources/bg-rate.png)

## 금리

# 4.98%

2026년 10월 주택담보대출 평균 금리 · 14년 7개월 만에 최고

---

<!-- _class: chart -->
<!-- _footer: '출처: [Bloomberg](https://ttnews.com/articles/oil-prices-trump-strike-iran) · [sidae.com](https://www.sidae.com/article/2026120112285183638) · [한국경제](https://www.hankyung.com/article/2026112616136) · [톱스타뉴스](https://www.topstarnews.net/news/articleView.html?idxno=16289505) · 이란·베네수엘라 상세는 [참고 1](#26) · [참고 2](#27)' -->

###### 금리 · 왜 올랐나

## 기름값이 물가로, 물가가 금리로

![w:1152](Resources/flow-rate-v8.png)

- 2026년 2월 이란 전쟁으로 원유 길목(호르무즈 해협)이 막힘 → 국제 기름값 **+50%**
- 한국은행의 금리 인상 **세 차례** → 기준금리 3.25%, 주택담보대출 평균 **4.98%**

##### 유가가 오르면 물가와 금리가 따라 오르는 것은 익숙한 이야기 · 궁금한 것은 **그래서 내 돈으로 얼마인가**

<!-- 30초 안에 지나간다. 금리 인상의 이유가 기름값 하나만은 아니라는 점을 한마디 덧붙인다. -->

---

<!-- _class: chart -->
<!-- _footer: '출처: 한국은행 금융기관 가중평균금리 ([2025년 10~12월](https://news.tf.co.kr/read/economy/2286473.htm) · [2026년 10월](https://www.topstarnews.net/news/articleView.html?idxno=16289505)) · 상환액은 직접 계산' -->

###### 금리 · 나에게는

## 금리 1%p = 1억 원당 매달 6만 원

![w:760](Resources/chart-rate-v6.png)

##### 내 숫자: **빌릴 금액(억) × 6만 원** = 1년 사이 오른 금리가 매달 더 가져가는 돈

<!-- 3억이면 월 18만 원, 5억이면 월 30만 원. 각자 자기 숫자를 속으로 곱해 본다. -->

---

<!-- _footer: '출처: [금융위원회 스트레스 DSR 보도자료](https://www.fsc.go.kr/edu/news/84634) · [뱅크몰 (지방 2단계 2027년 6월까지 연장)](https://www.bank-mall.co.kr/plus/blog/13018) · 한도는 직접 계산한 예시' -->

###### 금리 · 얼마까지 빌릴 수 있나

## 대출 한도는 집값이 아니라 연봉이 정한다

| 연소득 | 1년에 갚을 수 있는 한도 (소득의 40%) | 30년 만기로 빌릴 수 있는 돈 |
| --- | --- | --- |
| 4,000만 원 | 1,600만 원 (월 133만 원) | 약 **2억 3천만 원** |
| 5,000만 원 | 2,000만 원 (월 167만 원) | 약 **2억 9천만 원** |
| 6,000만 원 | 2,400만 원 (월 200만 원) | 약 **3억 4천만 원** |
| 7,000만 원 | 2,800만 원 (월 233만 원) | 약 **4억 원** |

- 한도는 둘: **집값 기준(LTV)** 은 보통 집값의 70%, **소득 기준(DSR)** 은 위 표. 둘 중 **작은 쪽**이 적용
- 40대 초반에 30년 만기로 빌리면 **60세에 원금의 약 58%** 가 남음

##### 집을 고르기 전에 **내 한도부터** 확인 · 다른 빚이 있으면 그만큼 줄어듦

<!-- 가정: 지방 비규제지역, 한도 계산용 금리 5.75%(금리 5.0% + 가산 0.75%p), 다른 빚 없음. 실제 한도는 은행 조회로 확인. 정책대출(보금자리론 등)은 기준이 다르다. -->

---

<!-- _class: chapter money -->
<!-- _header: '' -->

###### 두 번째 갈래

![bg](Resources/bg-pay.png)

## 호황

# 3.8%

2026년 한국 경제성장률 전망 · 최근 10년 중 두 번째로 높음

---

<!-- _class: chart -->
<!-- _footer: '출처: [Gartner 2026년 11월](https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027) · [Gartner 9월](https://www.gartner.com/en/newsroom/press-releases/2026-09-16-gartner-forecasts-worldwide-ai-spending-to-grow-49-point-5-percent-in-2026) · [한경에이셀 보고서 기사](https://www.hankyung.com/article/202607228489g)' -->

###### 호황 · 어디서 왔나

## AI에 몰린 돈: 세계 기업도, 우리 지갑도

![w:960](Resources/chart-ai-money.png)

##### 한국인의 AI 결제액은 **반년 만에 작년 1년 치**를 넘음 · 개인 결제 1건 평균 **4만 4천 원**

<!-- 2026년 세계 지출은 아직 전망치. 실적 집계는 2027년에 나온다. 전망은 올해 네 번 연속 상향됐다. -->

---

<!-- _class: chart -->
<!-- _footer: '출처: 한국은행 국민계정([FRED 게재](https://fred.stlouisfed.org/data/KORGDPRAPSMEI) · [2024·2025년 수정치](https://www.dt.co.kr/article/12066539)) · [KDI](https://www.kdi.re.kr/research/economy?pub_no=19321) · [한국경제연구원](https://eiec.kdi.re.kr/policy/domesticView.do?ac=0000208426&pp=20)' -->

###### 호황 · 얼마나 컸나

## 3.8%는 5년 만의 최고, 반도체를 빼면 평년 수준

![w:800](Resources/chart-gdp.png)

##### 반도체 등을 뺀 나머지의 성장률 **2.1%** 는 최근 10년 평균(2.4%)보다 조금 낮음

---

<!-- _class: chart -->
<!-- _footer: '출처: [경향신문](https://www.khan.co.kr/article/202602181936005) · [아이뉴스24](https://www.inews24.com/view/1995329) · [뉴시스](https://www.newsis.com/view/NISX20261223_0003920505) · [sidae.com](https://www.sidae.com/article/2026120112285183638)' -->

###### 호황 · 나에게는

## 호황이 간 곳, 가지 않은 곳

![w:1152](Resources/flow-boom-v9.png)

- SK하이닉스: 2026년 2월 성과급 기본급의 2,964%, **1인당 평균 1억 3천만~1억 4천만 원** (추정)
- 공공기관: 2026년 총인건비 인상률 **3.5%** (같은 해 물가 상승률 전망 2.7%)

##### 내 숫자: 임금 인상률 **3.5%** · 호황이든 불황이든 같은 월급

<!-- 성과급 1인당 평균은 영업이익과 직원 수로 단순 계산한 추정치. 총인건비 인상률은 기관 전체 기준이라 개인 인상률과는 다를 수 있다. -->

---

<!-- _class: chapter work -->
<!-- _header: '' -->

###### 세 번째 갈래

![bg](Resources/bg-ai.png)

## AI

# 3,075만

한 달에 생성형 AI 앱을 쓰는 한국인 (2026년 9월)

---

<!-- _footer: '출처: [와이즈앱·리테일(ZDNet)](https://zdnet.co.kr/view?no=20261013163218) · [한경에이셀 보고서 기사](https://www.hankyung.com/article/202607228489g) · [OpenAI 사고 보고](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) · [Fortune](https://fortune.com/2026/07/22/openais-rogue-hacking-incident-was-a-warning-shot-will-it-be-a-wake-up-call-to-finally-create-ai-safety-regulation)' -->

###### AI · 무슨 일이 있었나

## 3천만 명이 쓰는 도구, 일을 맡는 일꾼

* 쓰는 사람: 생성형 AI 앱 사용자 **3,075만 명** (1년 새 +19%)
* 쓰는 시간: 같은 기간 **+64%**. 사람 수보다 시간이 훨씬 빨리 늘어남
* 맡기는 일: 2026년 7월, OpenAI의 AI가 시험 답안을 구하려고 **스스로 계획을 세워** 격리된 시험장을 벗어남 · [사고 보고서](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)

##### 쓰는 사람은 이미 3천만 명. 차이는 **얼마나 큰 일을 맡기느냐**에서 생김

<!-- 마지막 줄은 발표자의 생각. 프롬프트 한 줄씩 묻는 단계와, 일을 통째로 맡기는 단계의 차이. -->

---

<!-- _class: chart -->
<!-- _footer: '출처: [PwC 2026 AI Jobs Barometer](https://www.pwc.com/gx/en/news-room/press-releases/2026/pwc-2026-ai-jobs-barometer.html?) · 27개국 채용 공고 10억 건 분석' -->

###### AI · 나에게는

## AI를 잘 써도 내 월급은 그대로

![w:1152](Resources/flow-ai-v8.png)

- 세계 평균: **AI 역량을 갖춘 사람**의 임금이 그렇지 않은 사람보다 **62%** 높음 (100 대 162)
- 정부·공공부문: 그 차이가 **16%** (100 대 116). 그마저 내 월급에는 반영되지 않음

##### 내 숫자: 월급 변화 **0원** · 일을 빨리 끝내면 일이 더 올 뿐. 남는 것은 **시간**

<!-- 임금 프리미엄은 같은 회사 안의 보너스가 아니라 채용 시장 전체에서 본 임금 차이. PwC 보도자료에는 비교 방법이 자세히 나와 있지 않다. '0원'은 발표자 본인의 경험. -->

---

<!-- _class: big -->

###### AI · 우리가 할 수 있는 것

## AI는 내가 이해한 만큼만 만들어 준다

* 쓰는 사람이 3천만 명. **쓴다는 것**만으로는 차이가 없음
* AI는 내가 **이해한 만큼만** 만들어 줌. 막히는 곳은 도구가 아니라 **내 이해**
* 코딩을 몰라도, 우리에게는 **관광·MICE 현장에 대한 이해**가 있음
* 그래서 매주 하나, **AI 없이도 내 말로 설명할 수 있는** 결과물: Weekly Talks

##### 이 발표의 기준: AI와 여덟 번 고치며, **내 입으로 설명 못 하는 것은 뺌**

<!-- '솔직한 출발점'(9번)의 '이해하기'와 이어진다. 둘째 줄은 최근 본 영상에서 얻은 생각을 내 말로 옮긴 것. 인물 이름과 인용문은 확인하지 못했으므로 말하지 않는다. -->

---

<!-- _class: lead -->

###### 참고 · 읽고 남은 것

## 2026년을 읽었다: 우리에게 남는 네 가지

| 읽은 것 | 우리 같은 직장인에게 남는 것 |
| --- | --- |
| 금리가 1년 새 1%p 올랐다 | **1억 원당 매달 6만 원**. 빌리기 전에 곱해 보기 |
| 대출에는 한도가 있다 | 천장은 집값이 아니라 **연봉**. 집보다 한도 먼저 |
| 호황은 반도체로 갔다 | 좋은 소식은 내 월급을 비켜 감. 바꿀 수 있는 것은 **시간과 고정지출** |
| AI는 3천만 명이 쓴다 | 잘 써도 월급은 그대로. 남는 **시간**으로 결과물 만들기 |

---

<!-- _class: full -->
<!-- _header: '' -->
<!-- _paginate: false -->

![](Resources/infographic-numbers.png)

---

<!-- _class: big -->

###### 참고 · 다음 순서

## 다음 Weekly Talks 주제를 고르는 기준

1) **내 생활**에 영향을 주는 주제인가
2) 조사하고 나면 **결정 하나**가 나오는가
3) 그 결정이 **행동 하나**로 이어지는가
4) 끝나고 나면 **AI 없이 내 말로** 설명할 수 있는가

##### 후보: 청약과 정책대출 · 예·적금 고르기 · ETF 기초 · 로컬 LLM 설치기 · Claude Code로 만든 것 시연

---

<!-- _class: kv -->
<!-- _footer: '출처: [Axios](https://www.axios.com/2026/01/03/maduro-capture-reasons-us-venezuela) · [S&P Global](https://www.spglobal.com/energy/en/news-research/latest-news/crude-oil/010326-factbox-venezuelas-oil-industry-is-operating-after-us-seizes-maduro) · [Reuters ①](https://tribune.com.pk/story/2585889/us-secures-2bn-venezuela-oil-deal-after-maduro-capture) · [Reuters ②](https://hydrocarbonprocessing.com/news/2026/01/venezuelan-oil-exports-to-china-set-to-drop-as-us-blockade-limits-cargoes/) · [Reuters ③](https://finance.yahoo.com/news/venezuela-oil-exports-rise-sharply-180732130.html) · [Atlantic Council](https://www.atlanticcouncil.org/commentary/trackers-and-data-visualizations/venezuela-reform-tracker/) · [CSMonitor](https://www.csmonitor.com/World/2026/0128/venezuela-maduro-trump-strike-revolution) · [NUS](https://cil.nus.edu.sg/?p=113128)' -->

###### 참고 1 · 베네수엘라

## 1월 3일, 미군의 마두로 대통령 체포

| | |
| --- | --- |
| 미국 정부의 설명 | 마약 테러 혐의로 기소된 인물에 대한 **법 집행** |
| 다른 해석 ① 석유 | 체포 당일 트럼프는 미국 석유회사를 보내 시설을 고치겠다고 발표. 며칠 뒤 **20억 달러어치 원유**를 미국에 넘기는 합의 |
| 다른 해석 ② 중국 견제 | 2025년 베네수엘라 원유 수출의 **약 75%가 중국행**. 체포 한 달 만에 최대 수출국이 **중국에서 미국으로** 바뀜 |
| 엇갈리는 평가 | 나라를 떠났던 베네수엘라인 다수는 환영. 중국·러시아 등은 국제법 위반이라고 규탄 |
| 그 뒤 벌어진 일 | 마두로의 부통령이 권한대행. 집권 세력은 대부분 그대로, **대선 날짜는 아직 없음**. 원유 판매 대금은 미국이 감독 |

##### 베네수엘라 원유 수출은 체포 뒤 오히려 **증가** (하루 50만 → 80만 배럴) · 기름값이 뛴 것은 이란 전쟁 때

<!-- 어느 해석이 '진짜 이유'인지는 판단하지 않는다. 표의 숫자와 마지막 줄만 사실로 가져간다. -->

---

<!-- _class: kv -->
<!-- _footer: '출처: [Reuters](https://www.al-monitor.com/originals/2026/02/explainer-why-us-attacking-iran) · [Bulletin](https://thebulletin.org/2026/02/israel-and-the-us-strike-iran-it-is-a-tragedy-of-tehrans-own-making/) · [군축협회](https://www.armscontrol.org/index%2Ephp/node/15179) · [Euronews](https://www.euronews.com/tag/us-israel-attack-on-iran-2026?p=3) · [뉴시스](https://www.newsis.com/view/NISX20260720_0003714830) · [Al Jazeera](https://www.aljazeera.com/news/2026/7/10/us-iran-escalation-threatens-oil-supply-recovery-warns-iea) · [서울신문](https://m.seoul.co.kr/news/2026/07/13/20260713500262) · [Bloomberg](https://ttnews.com/articles/oil-prices-trump-strike-iran)' -->

###### 참고 2 · 이란

## 2월 28일, 미국·이스라엘의 이란 공습

| | |
| --- | --- |
| 미국 정부의 설명 | 이란의 **핵무기 보유 저지**, 임박한 위협 제거 |
| 엇갈리는 평가 | 이란이 자초한 일이라는 전문가 의견. 협상 중이었고 임박한 핵 위협의 증거는 없었다는 군축 단체 |
| 그 뒤 벌어진 일 | 최고지도자 하메네이 사망 → 이란이 앞바다 **호르무즈 해협 봉쇄** → 3월 기름값 **100달러** 돌파 → 6월 종전 양해각서 → 7월 재봉쇄 → 12월에도 유조선 공격 |
| 왜 큰일인가 | 호르무즈 해협은 전 세계 원유·LNG 수출의 약 **5분의 1**이 지나던 길목. 한국 수입 원유의 **약 69%** 가 중동산이었음 |

##### 2026년 국제 기름값 **+50%** · 12월 브렌트유 91달러

---

<!-- _class: chart -->
<!-- _footer: '출처: [한국경제 2026 증시 결산](https://www.hankyung.com/article/2026122990726)' -->

###### 참고 3 · 주가

## 같은 해, 산 날에 따라 +24% 또는 −48%

![w:640](Resources/chart-kospi.png)

##### 2025년 말에 샀다면 **+24%** · 2026년 6월 고점에 샀다면 11월까지 **−48%**

<!-- 코스피 = 한국 증시 전체를 묶은 점수. 삼성전자 −51.7%, SK하이닉스 −64.7% (6월 고점 → 11월 저점). -->

---

<!-- _class: small -->

###### 참고 4

## 용어 풀이

<style scoped>h2 { margin-bottom: 12px; } section table { font-size: 17.5px; } section table th, section table td { padding: 5.5px 14px; }</style>

| 용어 | 한 줄 풀이 |
| --- | --- |
| **S&P 500** | 미국 증시에 상장된 대형주 500개를 묶은 주가지수. 위원회가 시가총액 외의 기준도 보고 고름. 단위는 포인트 |
| **코스피** | 한국 증시 전체를 묶은 점수 |
| **실업률** | 일하려는 사람 100명 중 일자리가 없는 사람 수. 미국의 4.0%는 낮은 편 |
| **성장률** | 나라 전체가 한 해 동안 만들어 낸 것이 작년보다 얼마나 늘었나 |
| **기준금리** | 한국은행이 정하는 '돈 빌리는 값'의 기준. 오르면 대출이자도 따라 오름 |
| **LTV** | 집값 대비 대출 비율. 집값 기준 한도 |
| **DSR** | 1년에 갚는 원리금이 연소득에서 차지하는 비율. 소득 기준 한도. 은행은 40%까지 |
| **원리금균등** | 원금과 이자를 합쳐 매달 같은 금액을 갚는 방식 |
| **호르무즈 해협** | 이란과 오만 사이의 좁은 바닷길. 중동 원유가 바다로 나가는 길목 |
| **임금 프리미엄** | 어떤 역량을 갖춘 사람의 임금이 그렇지 않은 사람보다 높은 비율. 62%면 100 대 162 |
| **예금자보호** | 금융회사가 문을 닫아도 1인당 1억 원까지(원금+이자) 돌려받는 제도 |

---

<!-- _class: small -->

###### 참고 5 · ◎ 공식·1차 자료 / ○ 주요 언론·연구기관 / △ 2차 정리·추정

## 출처와 등급

<style scoped>section { padding-top: 30px; } h2 { font-size: 30px; margin-bottom: 6px; } section table { font-size: 12.5px; } section table th, section table td { padding: 2.2px 14px; }</style>

| 내용 | 출처 | 등급 |
| --- | --- | --- |
| 마두로 체포의 이유, 그 뒤 | [Axios](https://www.axios.com/2026/01/03/maduro-capture-reasons-us-venezuela), [Atlantic Council](https://www.atlanticcouncil.org/commentary/trackers-and-data-visualizations/venezuela-reform-tracker/) | ○ |
| 베네수엘라 원유의 중국행 75%, 수출국 변화 | [Reuters](https://hydrocarbonprocessing.com/news/2026/01/venezuelan-oil-exports-to-china-set-to-drop-as-us-blockade-limits-cargoes/), [Reuters](https://finance.yahoo.com/news/venezuela-oil-exports-rise-sharply-180732130.html) | ○ |
| 이란 공습의 이유와 반론 | [Reuters](https://www.al-monitor.com/originals/2026/02/explainer-why-us-attacking-iran), [군축협회](https://www.armscontrol.org/index%2Ephp/node/15179) | ○ |
| 기름값 +50%, 91달러 | [Bloomberg(TTNews 게재)](https://ttnews.com/articles/oil-prices-trump-strike-iran) | ○ |
| 한국 물가, 최고가격제 | [sidae.com](https://www.sidae.com/article/2026120112285183638) | ○ |
| 기준금리 3.25% | [한국경제](https://www.hankyung.com/article/2026112616136) | ○ |
| 주택담보대출 금리 3.98% → 4.98% | 한국은행 통계 ([더팩트](https://news.tf.co.kr/read/economy/2286473.htm), [톱스타뉴스](https://www.topstarnews.net/news/articleView.html?idxno=16289505)) | ○ |
| 전 세계 AI 지출 | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027) | ◎ |
| 한국 생성형 AI 결제액 | [한경에이셀(한국경제)](https://www.hankyung.com/article/202607228489g) | △ |
| 생성형 AI 앱 사용자 | [와이즈앱·리테일(ZDNet)](https://zdnet.co.kr/view?no=20261013163218) | △ |
| 성장률 3.8%, 반도체 밖 2.1% | [KDI](https://www.kdi.re.kr/research/economy?pub_no=19321), [한국경제연구원](https://eiec.kdi.re.kr/policy/domesticView.do?ac=0000208426&pp=20) | ◎ ○ |
| SK하이닉스 성과급 | [경향신문](https://www.khan.co.kr/article/202602181936005), [아이뉴스24](https://www.inews24.com/view/1995329) | ○ |
| 공공기관 총인건비 인상률 | [뉴시스](https://www.newsis.com/view/NISX20261223_0003920505) | ○ |
| 코스피 2026 | [한국경제](https://www.hankyung.com/article/2026122990726) | ○ |
| Hugging Face 사고 | [OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) | ◎ |
| 임금 프리미엄 62%, 공공 16% | [PwC](https://www.pwc.com/gx/en/news-room/press-releases/2026/pwc-2026-ai-jobs-barometer.html?) | ◎ |
| 대출 한도 규칙 (DSR) | [금융위원회](https://www.fsc.go.kr/edu/news/84634), [뱅크몰](https://www.bank-mall.co.kr/plus/blog/13018) | ◎ △ |
| 예금자보호 한도 | [금융위원회](https://fsc.go.kr/po020201/84975) | ◎ |
