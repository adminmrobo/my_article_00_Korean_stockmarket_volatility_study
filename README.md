**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **원문 논문:** [우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 안상선, 동국대학교 박사학위논문, 2012

# 우리나라 주식시장의 변동성 분해 분석
### 산업별·기간별 변동성 분해 분석과 수익률 효과 분석

**우리나라 주식시장의 변동성 분해 — 연구실 해설** · 글 · 안상선 ((주)M-Robo 대표)

![표지](img/cover.jpg)

2012년 박사학위논문을 연구실 네 캐릭터와 함께 다시 읽는 인터랙티브 해설 시리즈입니다. 챕터 3개, 해설 20쪽으로 이론 → 연구 설계 → 실증 결과와 결론을 차례로 다룹니다.

👉 **[표지 열기 (index.html)](index.html)**

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 세 가지 연구 질문

1. 섹터별 변동성은 어떻게 생겼고, 오래 남는 몫(지속적 변동성)과 금방 사라지는 몫(일시적 변동성)으로 어떻게 나뉘나 — GARCH-M(1,1), 상태공간모형·칼만 필터, Chow 검정
2. 전체시장의 변동성에 어느 산업이 얼마나 기여했나 — 기여도 회귀
3. 시장의 기대(VKOSPI·달러선물·KOSPI200선물)가 다음 날 섹터 수익률을 움직였나 — 수익률 효과 모형 1~3, 회귀표 108개

## 챕터 1 · 변동성 이론

[![챕터 1](ch1/img/thumb.jpg)](ch1/index.html)

*논문 1장 서론 일부와 2장 이론적 배경(pp.1-38)* · [목차](ch1/index.html)

주가 수익률은 맞히기 어렵지만, 출렁임(변동성)은 뭉쳐서 오고 어느 정도 예측된다. 챕터 1은 논문이 실증에 쓰는 도구를 차례로 쌓는다. 시계열의 얼굴과 효율적 시장가설에서 출발해 위험 측정(VaR·이동평균), 변동성 군집과 ARCH 효과 검정, ARCH·GARCH 계열, 비대칭 모형과 지속·일시 변동성 분해, 마지막으로 시장의 예상을 담은 변동성 지수까지 간다.

| 쪽 | 제목 | 질문 |
|---|---|---|
| [1-1](ch1/1-1_time-series.html) | 시계열 데이터의 얼굴 | 주가 그래프를 그대로 분석하면 안 되는 이유는 무엇일까? |
| [1-2](ch1/1-2_efficient-market.html) | 효율적 시장가설 | 과거 주가로 내일의 방향을 맞혀 꾸준히 돈을 벌 수 있을까? |
| [1-3](ch1/1-3_risk-measures.html) | 위험 측정 | 내일 잃을 수 있는 돈을 숫자 하나로 말할 수 있을까? |
| [1-4](ch1/1-4_clustering-tests.html) | 변동성 군집과 검정 | 출렁임이 정말 몰려오는지, 숫자로 어떻게 확인할까? |
| [1-5](ch1/1-5_arch-garch.html) | ARCH와 GARCH | 몇 개의 숫자만으로 출렁임의 기억을 식으로 쓸 수 있을까? |
| [1-6](ch1/1-6_asymmetry-decomposition.html) | 비대칭과 분해 | 같은 크기의 충격인데 왜 나쁜 뉴스가 더 오래 흔들까, 그리고 그 흔들림은 어디까지가 진짜일까? |
| [1-7](ch1/1-7_volatility-index.html) | 변동성 지수 | 과거 자료가 아니라 시장의 '예상'으로 출렁임을 잴 수 있을까? |

## 챕터 2 · 연구 설계와 데이터

[![챕터 2](ch2/img/thumb.jpg)](ch2/index.html)

*논문 1장 서론, 3장 선행연구, 4장 연구 모형(pp.1-6, 39-100)* · [목차](ch2/index.html)

챕터 2는 논문이 무엇을, 어떻게, 언제 보았는지를 정리한다. 선행연구의 지도에서 빈칸(섹터지수 변동성 분해)을 찾고, KOSPI200 섹터지수 8개와 세 가지 연구 질문을 세운다. 질문마다 식(GARCH-M, 상태공간 분해, 기여도 회귀, 수익률 효과 모형)을 정하고, 1,245일을 네 기간으로 나눈 근거를 Chow 검정으로 확인한다. 마지막 두 쪽은 원문 표 4.4~4.27의 실제 숫자, 기초통계량·Ljung-Box Q·상관 행렬을 직접 펼치고 검산한다.

| 쪽 | 제목 | 질문 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.html) | 선행연구 지도 | 앞선 연구들은 무엇을 밝혔고, 무엇이 비어 있었나? |
| [2-2](ch2/2-2_sector-questions.html) | 섹터지수와 연구 질문 | 왜 시장 전체가 아니라 섹터지수를 보았고, 무엇을 물었나? |
| [2-3](ch2/2-3_research-model.html) | 연구 모형 | 세 질문에 답하려면 어떤 식을 어떤 순서로 세워야 하나? |
| [2-4](ch2/2-4_periods-chow.html) | 표본 4기간과 Chow | 금융위기 전후를 한 표본으로 섞어도 될까? |
| [2-5](ch2/2-5_descriptive-stats.html) | 기초통계량 | 업종과 기간마다 수익률의 모양은 어떻게 다르고, 원문 숫자는 서로 맞을까? |
| [2-6](ch2/2-6_independence-correlation.html) | 독립성 검정과 상관 구조 | 오늘 수익률은 어제를 닮고, 업종들은 서로를 닮는가? |

## 챕터 3 · 실증 결과와 결론

[![챕터 3](ch3/img/thumb.jpg)](ch3/index.html)

*논문 5장 실증 분석, 6장 결론, 영문 초록, 부록(pp.101-249)* · [목차](ch3/index.html)

챕터 3은 논문의 실증 결과를 원문 표 그대로 펼친다. GARCH-M으로 잰 변동성과 위험 프리미엄(표 5.1), 지속·일시 변동성으로의 분해(표 5.2, 그림 5.1~5.3), 분해 검증과 Chow 검정, 섹터별 기여도(표 5.3), 그리고 VKOSPI·달러선물·KOSPI200선물의 수익률 효과(표 5.4, 회귀 108개)를 차례로 본다. 각 페이지는 원문 표 열람기와 본문·결론 문장 대조를 함께 싣고, 마지막 3-7에서 결론 지도와 정오표, 원자료로 다시 낼 순서를 정리한다.

| 쪽 | 제목 | 질문 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.html) | GARCH-M과 위험 프리미엄 | 변동성이 커진 날, 시장은 그만큼 더 높은 수익률로 보상했을까? |
| [3-2](ch3/3-2_volatility-decomposition.html) | 관측·지속·일시 변동성 | 변동성 가운데 오래 남는 몫과 금방 사라지는 몫은 어떻게 생겼을까? |
| [3-3](ch3/3-3_decomposition-check.html) | 기간별 분해 검증 | 지속적 변동성이 일시적 변동성보다 관측변동성에 더 큰 영향을 주었을까? |
| [3-4](ch3/3-4_sector-contribution.html) | 섹터 기여도 | 시장 변동성에 가장 크게 기여한 산업은 어디였을까? |
| [3-5](ch3/3-5_vkospi-return-effect.html) | VKOSPI 수익률 효과 | 어제 VKOSPI가 오르면 오늘 섹터 수익률이 달라질까? |
| [3-6](ch3/3-6_usdf-k200f.html) | 달러선물·KOSPI200선물 | 달러선물은 수출 업종과 수입 업종을 갈라 보았을까? |
| [3-7](ch3/3-7_conclusion.html) | 결론·시사점·한계 | 이 논문의 결론 가운데 무엇이 단단하고, 무엇을 다시 봐야 할까? |

## 캐릭터

| 캐릭터 | 역할 |
|---|---|
| 박사 | 설명과 정리 |
| 하루(조수) | 계산과 해석 |
| 초파리 연구원 | 의심과 검증 |
| 주판봇 | 빠른 결론, 자주 틀림 (말버릇은 투자 조언이 아님) |

## 쪽의 구성

각 쪽은 **왜 → ① ~ ④ 단계(비유 → 원문 서술 → 직접 움직여 보는 그림 → 풀이) → 대결(초파리 vs 주판봇) → 정리 → 마무리** 순서로 진행합니다. 쪽마다 퀴즈, 출처 번호, 지식 그래프(JSON-LD·Turtle·BibTeX 내려받기)가 들어 있습니다.

## 자료와 표시

- **원문 표의 숫자**는 논문 PDF의 표를 그대로 옮긴 값입니다(챕터 3은 3인 분담 전사 후 대조).
- 논문 부록에는 일별 원자료가 실려 있지 않습니다(자료 목록만 기재). 그래서
  - 챕터 1의 그림과 실험은 논문이 추정한 모수로 만든 **설명용 모의 시장**이고,
  - 챕터 3의 경로 그림은 원문 그림 5.1~5.5를 300dpi로 렌더해 픽셀로 읽은 **그림 근사 계열**(약 400점, 2.5거래일 간격)입니다.
- 화면에는 `원문 표` · `그림 근사` · `설명용 모형` 표시를 붙여 구분했습니다.
- KRX 일별 원자료(2007~2011)를 확보하면 3-1부터 실제 자료로 다시 낼 예정입니다.

## 원문 점검 요약

원문 표와 본문·결론 문장을 맞춰 본 결과(원자료 재추정이 아닌 원문 안의 일관성 점검)는 [3-7 결론·시사점·한계](ch3/3-7_conclusion.html)에 모았습니다.

- **결론 문장 정정 4건** — 달러선물의 자유소비재 양(+) 효과, 철강·소재 효과 없음, K200F의 정보통신, 건설·기계 α₂ 유의 기간
- **해석 보완** — 단위를 맞추면 관측 기여도는 정보통신·자유소비재·철강소재 순, '지속 > 일시'는 반대
- **재추정 필요** — 복사로 보이는 표 블록(5.1.1·5.1.3·5.1.6), 중복 표(5.4.24 = 5.4.20)
- **표기 정정** — 원문 표 인쇄 점검 메모 129건(자릿수·별표·밀린 줄 등)

## 폴더 구조

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 보기

**바로 보기** — 저장소를 내려받아 `index.html`을 브라우저로 열면 됩니다. 페이지마다 그림·스타일·스크립트가 한 파일에 들어 있어 따로 설치할 것이 없습니다(글꼴만 Google Fonts에서 불러옴).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 인용

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 라이선스

(미정)

---
글 · 안상선 ((주)M-Robo 대표) · 해설 제작에 AI 보조 도구를 사용했습니다.

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.

---

<a id="en"></a>

> 📄 **Original thesis:** [Volatility decomposition of the Korean stock market: sector- and period-level decomposition and return-effect analysis](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk University doctoral dissertation, 2012

# Volatility decomposition of the Korean stock market
### Sector- and period-level volatility decomposition and return-effect analysis

**Volatility decomposition of the Korean stock market — research-lab commentary** · Written by Ahn Sangsun (CEO, M-Robo Inc.)

![Cover](img/cover.jpg)

An interactive commentary series rereading the 2012 doctoral dissertation with the four characters from the research lab. Three chapters, 20 commentary pages, covering theory → research design → empirical results and conclusion, in that order.

👉 **[Open the cover (index.html)](index.en.html)**

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address stays on it.
- Append `?lang=en` (or similar) to the address to open in that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Three research questions

1. What does sector volatility look like, and how much of it lasts (persistent volatility) and how much fades quickly (transitory volatility)? GARCH-M(1,1), state-space model and Kalman filter, Chow test
2. Which industries contributed how much to total market volatility? Contribution regression
3. Did the market's expectations (VKOSPI, dollar futures, KOSPI200 futures) move next-day sector returns? Return-effect models 1–3, 108 regression tables

## Chapter 1 · Volatility theory

[![Chapter 1](ch1/img/thumb.jpg)](ch1/index.en.html)

*Part of thesis Chapter 1 (introduction) and Chapter 2 (theoretical background), pp.1–38* · [Contents](ch1/index.en.html)

Stock returns are hard to predict, but volatility (the swings) clusters and is somewhat forecastable. Chapter 1 builds up the tools the paper uses for its empirics, step by step: the face of time series and the efficient market hypothesis; risk measures (VaR, moving averages); volatility clustering and tests for ARCH effects; the ARCH and GARCH families; asymmetric models and the decomposition into persistent and transitory volatility; and finally the volatility index that captures the market's expectations.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [1-1](ch1/1-1_time-series.en.html) | The face of time-series data | Why can't we analyze a stock chart as it is? |
| [1-2](ch1/1-2_efficient-market.en.html) | Efficient market hypothesis | Can you predict tomorrow's direction from past prices and earn steady profits? |
| [1-3](ch1/1-3_risk-measures.en.html) | Variance adds up. | Can we state in a single number how much money we could lose tomorrow? |
| [1-4](ch1/1-4_clustering-tests.en.html) | Volatility clustering and tests | Does the turbulence really come in waves? How do we check with numbers? |
| [1-5](ch1/1-5_arch-garch.en.html) | ARCH and GARCH | Can a few numbers capture the memory of turbulence in an equation? |
| [1-6](ch1/1-6_asymmetry-decomposition.en.html) | Asymmetry and decomposition | Why does bad news shake longer at the same size, and how much of that shaking is real? |
| [1-7](ch1/1-7_volatility-index.en.html) | Volatility index | Can we measure volatility by the market's expectations rather than past data? |

## Chapter 2 · Research design and data

[![Chapter 2](ch2/img/thumb.jpg)](ch2/index.en.html)

*Paper Chapter 1 (introduction), Chapter 3 (literature review), Chapter 4 (research model) (pp.1-6, 39-100)* · [Contents](ch2/index.en.html)

Chapter 2 summarizes what the paper examined, how, and when. It finds the gap in the prior-research map (decomposing sector index volatility), sets up eight KOSPI200 sector indices and three research questions, and chooses a model for each question (GARCH-M, state-space decomposition, contribution regression, return-effect model). The Chow test confirms the basis for splitting 1,245 days into four periods. The last two pages open up the actual numbers of paper Tables 4.4–4.27, the descriptive statistics, Ljung-Box Q, and correlation matrices, and check them directly.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [2-1](ch2/2-1_literature-map.en.html) | Map of prior research | What did earlier studies show, and what was left unexplored? |
| [2-2](ch2/2-2_sector-questions.en.html) | Sector indices and research questions | Why look at sector indices instead of the whole market, and what did the paper ask? |
| [2-3](ch2/2-3_research-model.en.html) | Research model | Which equations, in what order, answer the three questions? |
| [2-4](ch2/2-4_periods-chow.en.html) | Four sample periods and the Chow test | Is it acceptable to mix the periods before and after the financial crisis into one sample? |
| [2-5](ch2/2-5_descriptive-stats.en.html) | Basic statistics | How do return patterns differ across sectors and periods, and do the original figures agree with one another? |
| [2-6](ch2/2-6_independence-correlation.en.html) | Independence tests and correlation structure | Does today's return resemble yesterday's, and do the sectors resemble each other? |

## Chapter 3 · Empirical results and conclusions

[![Chapter 3](ch3/img/thumb.jpg)](ch3/index.en.html)

*Paper Chapter 5 (empirical analysis), Chapter 6 (conclusion), English abstract, appendix (pp.101-249)* · [Contents](ch3/index.en.html)

Chapter 3 lays out the thesis's empirical results with the original tables intact: volatility measured with GARCH-M and the risk premium (Table 5.1), the split into persistent and transitory volatility (Table 5.2, Figures 5.1–5.3), validation of the decomposition and the Chow test, sector contributions (Table 5.3), and the return effects of VKOSPI, the dollar futures, and KOSPI200 futures (Table 5.4, 108 regressions). Each page pairs a viewer for the original tables with a line-by-line check of the body and conclusion text. Section 3-7 closes with a map of the conclusions, the errata, and the order in which the analysis would be re-run on the raw data.

| % of the weight, so the cut EWMA and RiskMetrics nearly overlap. | Title | Question |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.en.html) | GARCH-M and the risk premium | On days when volatility rose, did the market pay a correspondingly higher return? |
| [3-2](ch3/3-2_volatility-decomposition.en.html) | Observed, persistent, and transitory volatility | How did the part of volatility that lingers, and the part that quickly fades, come about? |
| [3-3](ch3/3-3_decomposition-check.en.html) | Verifying the decomposition by period | Did persistent volatility affect observed volatility more than transitory volatility did? |
| [3-4](ch3/3-4_sector-contribution.en.html) | Sector contributions | Which industry contributed most to market volatility? |
| [3-5](ch3/3-5_vkospi-return-effect.en.html) | VKOSPI return effect | If VKOSPI rises yesterday, does today's sector return change? |
| [3-6](ch3/3-6_usdf-k200f.en.html) | Dollar futures and KOSPI200 futures | Did dollar futures split export and import sectors? |
| [3-7](ch3/3-7_conclusion.en.html) | Conclusions, implications, and limitations | Which conclusions of this paper are solid, and which should be looked at again? |

## Characters

| Characters | Role |
|---|---|
| Doctor | Explanation and summary |
| Haru (assistant) | Calculation and interpretation |
| Fruit Fly Researcher | Skepticism and verification |
| AbaBot | Quick conclusions, often wrong (catchphrase is not investment advice) |

## Structure of each page

Each page proceeds in the order **Why → ① to ④ steps (analogy → the paper's description → a diagram you can move directly → worked solution) → Showdown (Fruit Fly vs. AbaBot) → Summary → Closing**. Each page includes a quiz, source numbers, and a knowledge graph (download as JSON-LD, Turtle, or BibTeX).

## Data and notation

- **Numbers in the original tables** are transcribed directly from the tables in the paper's PDF (Chapter 3 was transcribed by three people and cross-checked).
- The paper's appendix does not include the daily raw data (it only lists the data sources). Therefore,
  - the figures and experiments in Chapter 1 are a **illustrative simulated market** generated from the parameters the paper estimated,
  - and the path figures in Chapter 3 are **approximate figure series** (about 400 points, spaced 2.5 trading days apart) obtained by rendering the original Figures 5.1–5.5 at 300 dpi and reading the pixels.
- On screen, we mark them as `Original table`, `Approximate figure`, or `Illustrative model` to distinguish them.
- Once we obtain the KRX daily raw data (2007–2011), we plan to re-derive the results from the actual data starting with 3-1.

## Summary of checks on the original

The results of comparing the original tables with the text and conclusions (a consistency check within the paper, not a re-estimation from raw data) are collected in [3-7 Conclusions, implications, and limitations](ch3/3-7_conclusion.en.html).

- **Four corrections to conclusion statements**: the positive effect of the dollar futures on the discretionary consumer goods sector; no effect for steel and materials; the information technology sector in K200F; and the periods in which α₂ is significant for construction and machinery.
- **Interpretive refinements**: once units are aligned, observed contributions rank information technology, discretionary consumer goods, then steel and materials; the 'persistent > transitory' ordering is reversed.
- **Re-estimation needed**: table blocks that appear to be copy-pasted (5.1.1, 5.1.3, 5.1.6) and a duplicate table (5.4.24 = 5.4.20).
- **Notation corrections**: 129 notes from the print check of the original tables (digit errors, asterisks, misaligned rows, and similar).

## Folder structure

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## How to view

**Quick viewing**: download the repository and open `index.html` in a browser. Each page contains its figures, styles, and scripts in a single file, so nothing needs to be installed (only the fonts are loaded from Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Citation

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## License

(TBD)

---
Written by Ahn Sangsun (CEO, M-Robo Inc.). An AI assistant tool was used in producing the commentary.

---

<a id="zh"></a>

> 📄 **原文论文：** [韩国股市波动分解分析：分行业·分期间波动分解与收益率效应分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — 安相善，东国大学博士学位论文，2012

# 韩国股市波动分解分析
### 分行业·分期间波动分解与收益率效应分析

**韩国股市波动分解 — 研究室解说** · 撰文 · 安相善（M-Robo 公司 CEO）

![封面](img/cover.jpg)

与研究室四个角色一起重读2012年博士学位论文的互动解说系列。共3章、解说20页，按理论 → 研究设计 → 实证结果与结论的顺序展开。

👉 **[打开封面 (index.html)](index.zh.html)**

## 语言

本系列提供韩语原文及6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框或右下角的🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版。若通过译文地址访问，则原样打开。
- 在网址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三个研究问题

1. 板块波动是如何形成的，长期留存的部分（持续性波动）与很快消失的部分（临时性波动）如何划分 — GARCH-M(1,1)、状态空间模型·卡尔曼滤波、Chow检验
2. 整体市场的波动有哪些行业贡献、贡献多大 — 贡献度回归
3. 市场的预期（VKOSPI·美元期货·KOSPI200期货）是否推动了次日板块收益 — 收益率效应模型1~3，回归表108个

## 第1章 · 波动理论

[![第1章](ch1/img/thumb.jpg)](ch1/index.zh.html)

*论文第1章绪论部分与第2章理论背景（pp.1-38）* · [目录](ch1/index.zh.html)

股票收益率难以预测，但波动（波动率）会聚集，且在一定程度上可以预测。第1章依次搭建论文实证所用的工具：从时间序列的面貌和有效市场假说出发，经过风险度量（VaR·移动平均）、波动率聚集与ARCH效应检验、ARCH·GARCH系列、非对称模型与持续·暂时波动率分解，最后到包含市场预期的波动率指数。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [1-1](ch1/1-1_time-series.zh.html) | 时间序列数据的面貌 | 能不能直接分析股价走势图？为什么不行？ |
| [1-2](ch1/1-2_efficient-market.zh.html) | 有效市场假说 | 能否凭借过去的股价预测明天的方向，并持续赚钱？ |
| [1-3](ch1/1-3_risk-measures.zh.html) | 风险测量 | 能用一个数字说出明天可能损失多少钱吗？ |
| [1-4](ch1/1-4_clustering-tests.zh.html) | 波动聚集与检验 | 波动真的会聚集吗？该如何用数字来确认？ |
| [1-5](ch1/1-5_arch-garch.zh.html) | ARCH 与 GARCH | 能否只用几个数字，把波动的记忆写成公式？ |
| [1-6](ch1/1-6_asymmetry-decomposition.zh.html) | 非对称与分解 | 同样大小的冲击，为什么坏消息让市场震荡更久？而这种震荡中哪些部分才是真的？ |
| [1-7](ch1/1-7_volatility-index.zh.html) | 波动率指数 | 能否不靠历史数据，而用市场的“预期”来衡量波动？ |

## 第2章 · 研究设计与数据

[![第2章](ch2/img/thumb.jpg)](ch2/index.zh.html)

*论文第1章绪论、第3章文献综述、第4章研究模型（pp.1-6, 39-100）* · [目录](ch2/index.zh.html)

第2章整理论文做了什么、如何做、在何时观察。在先行研究的地图中找出空白（行业指数波动率分解），设定8个KOSPI200行业指数与三个研究问题。每个问题确定公式（GARCH-M、状态空间分解、贡献度回归、收益率效应模型），并用Chow检验确认将1,245天分为四期的依据。最后两页展开原文表4.4~4.27的实际数字，直接核算基础统计量、Ljung-Box Q与相关矩阵。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.zh.html) | 先行研究地图 | 先前的研究揭示了什么，又留下了什么空白？ |
| [2-2](ch2/2-2_sector-questions.zh.html) | 行业指数与研究问题 | 为什么看行业指数而不是整个市场，又在问什么？ |
| [2-3](ch2/2-3_research-model.zh.html) | 研究模型 | 要回答三个问题，应该按什么顺序列出哪些公式？ |
| [2-4](ch2/2-4_periods-chow.zh.html) | 四个样本时段与 Chow 检验 | 能否把金融危机前后合并成一个样本？ |
| [2-5](ch2/2-5_descriptive-stats.zh.html) | 基础统计量 | 各行业与各时段的收益率形态有何不同，原文的数字是否彼此一致？ |
| [2-6](ch2/2-6_independence-correlation.zh.html) | 独立性检验与相关结构 | 今天的收益率是否像昨天？各行业之间是否彼此相似？ |

## 第3章 · 实证结果与结论

[![第3章](ch3/img/thumb.jpg)](ch3/index.zh.html)

*论文第5章实证分析、第6章结论、英文摘要、附录（pp.101-249）* · [目录](ch3/index.zh.html)

第3章把论文的实证结果按原文表格逐一展开。依次查看：GARCH-M 估计的波动率与风险溢价（表 5.1）；分解为持续性与暂时性波动（表 5.2，图 5.1~5.3）；分解检验与 Chow 检验；行业贡献度（表 5.3）；以及 VKOSPI、美元期货和 KOSPI200 期货的收益率效应（表 5.4，共 108 个回归）。每页都附有原文表格的阅览与正文、结论文字的对照，最后在 3-7 整理结论地图、勘误表以及用原始数据重新估计的顺序。

| 页，论文  | 标题 | 问题 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.zh.html) | GARCH-M 与风险溢价 | 波动加剧的那些日子里，市场是否也以相应更高的收益作为补偿？ |
| [3-2](ch3/3-2_volatility-decomposition.zh.html) | 观测·持续·暂时波动性 | 波动性中留存较久的部分与很快消失的部分是怎样形成的? |
| [3-3](ch3/3-3_decomposition-check.zh.html) | 分期分解检验 | 持续波动率对观测波动率的影响是否大于瞬时波动率？ |
| [3-4](ch3/3-4_sector-contribution.zh.html) | 行业贡献度 | 哪个行业对市场波动的贡献最大？ |
| [3-5](ch3/3-5_vkospi-return-effect.zh.html) | VKOSPI 的收益率效应 | 昨天 VKOSPI 上涨，今天各行业的收益率会不同吗？ |
| [3-6](ch3/3-6_usdf-k200f.zh.html) | 美元期货与 KOSPI200 期货 | 美元期货是否区分了出口行业与进口行业？ |
| [3-7](ch3/3-7_conclusion.zh.html) | 结论、启示与局限 | 这篇论文的结论中，哪些站得住脚，哪些需要重新审视？ |

## 角色

| 角色 | 职责 |
|---|---|
| 博士 | 讲解与整理 |
| Haru（助手） | 计算与解读 |
| 果蝇研究员 | 质疑与验证 |
| 算盘宝 | 快速结论，常常出错（口头禅不构成投资建议） |

## 每页的构成

每页按 **为什么 → ① ~ ④ 步骤（比喻 → 原文叙述 → 亲手操作的图示 → 解题）→ 对决（果蝇 vs 算盘宝）→ 整理 → 结语** 的顺序展开。每页都包含测验、来源编号以及知识图谱（可下载 JSON-LD、Turtle、BibTeX）。

## 资料与标记

- **原文表格中的数字**是从论文 PDF 表格中原样照录的数值（第3章经三人分工转录后再逐一核对）。
- 论文附录中没有收录逐日原始数据（只列出了数据清单），因此
  - 第1章的图示与实验，是用论文估计的参数生成的**示意用模拟市场**，
  - 第3章的路径图，是将原文图 5.1~5.5 以 300dpi 渲染后逐像素读取的**图形近似序列**（约 400 个点，间隔约 2.5 个交易日）。
- 页面上以 `原文表格`、`图形近似`、`示意模型` 标记加以区分。
- 获得 KRX 逐日原始数据（2007~2011）后，将在 3-1 起以实际数据重新输出。

## 原文检查摘要

将原文表格与正文、结论文字对照的结果（不是用原始数据重新估计，而是原文内部的一致性检查）汇总于 [3-7 结论·启示与局限](ch3/3-7_conclusion.zh.html)。

- **结论文字更正 4 处**：美元期货对可选消费品的正向效应、钢铁·材料无显著效应、K200F 的信息通信、建筑·机械 α₂ 显著的时段。
- **解释补充**：统一单位后，观测贡献度依次为信息通信、可选消费品、钢铁材料；“持续 > 暂时”的结论则相反。
- **需要重新估计**：看似复制粘贴的表格块（5.1.1、5.1.3、5.1.6），以及重复的表（5.4.24 = 5.4.20）。
- **表述更正**：原文表格排版检查备忘共 129 条（位数、星号、错位的行等）。

## 文件夹结构

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 查看方法

**直接查看**：下载仓库后用浏览器打开 `index.html` 即可。每页的图形、样式和脚本都包含在同一文件中，无需另行安装（仅字体从 Google Fonts 加载）。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## 许可证

（待定）

---
撰文：安相善（M-Robo 公司 CEO）· 讲解制作过程中使用了 AI 辅助工具。

---

<a id="ja"></a>

> 📄 **原典論文:** [韓国株式市場のボラティリティ分解分析: 産業別・期間別ボラティリティ分解分析と収益率効果分析](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun、東国大学校 博士学位論文、2012

# 韓国株式市場のボラティリティ分解分析
### 産業別・期間別ボラティリティ分解分析と収益率効果分析

**韓国株式市場のボラティリティ分解 — 研究室解説** · 文 · Ahn Sangsun ((株)M-Robo 代表)

![表紙](img/cover.jpg)

2012年の博士学位論文を研究室の四人のキャラクターとともに読み直すインタラクティブ解説シリーズです。章3つ、解説20ページで、理論 → 研究設計 → 実証結果と結論の順に扱います。

👉 **[表紙を開く (index.html)](index.ja.html)**

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## 三つの研究の問い

1. セクター別のボラティリティはどう生まれ、長く残る分 (持続的ボラティリティ) と早く消える分 (一時的ボラティリティ) にどう分かれるか — GARCH-M(1,1)、状態空間モデル・カルマンフィルター、Chow検定
2. 全体市場のボラティリティにどの産業がどれだけ寄与したか — 寄与度回帰
3. 市場の期待 (VKOSPI・ドル先物・KOSPI200先物) が翌日のセクター収益率を動かしたか — 収益率効果モデル1~3、回帰表108本

## 第1章 · ボラティリティ理論

[![第1章](ch1/img/thumb.jpg)](ch1/index.ja.html)

*論文第1章の序論の一部と第2章の理論的背景 (pp.1-38)* · [目次](ch1/index.ja.html)

株価の収益率は当てにくいが、ゆらぎ（ボラティリティ）はまとまって訪れ、ある程度予測できる。章1では論文が実証に使う道具を順に積み上げる。時系列の顔と効率的市場仮説から始め、リスク測定（VaR・移動平均）、ボラティリティのクラスタリングとARCH効果の検定、ARCH・GARCH系、非対称モデル、持続と一時のボラティリティ分解、最後に市場の予想を含むボラティリティ指数まで進む。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [1-1](ch1/1-1_time-series.ja.html) | 時系列データの顔 | 株価のグラフをそのまま分析してはいけないのはなぜか？ |
| [1-2](ch1/1-2_efficient-market.ja.html) | 効率的市場仮説 | 過去の株価で明日の方向を当て、継続的にお金を稼げるだろうか? |
| [1-3](ch1/1-3_risk-measures.ja.html) | リスク測定 | 明日失いうる金額を、1つの数字で言えるだろうか？ |
| [1-4](ch1/1-4_clustering-tests.ja.html) | ボラティリティ・クラスタリングと検定 | 揺れが本当にまとまって押し寄せるのか、数字でどう確かめるか？ |
| [1-5](ch1/1-5_arch-garch.ja.html) | ARCH と GARCH | いくつかの数字だけで、揺れの記憶を式に書けるでしょうか？ |
| [1-6](ch1/1-6_asymmetry-decomposition.ja.html) | 非対称性と分解 | 同じ大きさのショックなのに、なぜ悪いニュースの方が長く揺らすのか、そしてその揺らぎはどこまで本物なのか？ |
| [1-7](ch1/1-7_volatility-index.ja.html) | 変動性指数 | 過去のデータではなく、市場の「予想」で揺れを測れるだろうか？ |

## 第2章 · 研究設計とデータ

[![第2章](ch2/img/thumb.jpg)](ch2/index.ja.html)

*論文1章の序論、3章の先行研究、4章の研究モデル(pp.1-6, 39-100)* · [目次](ch2/index.ja.html)

第2章は、論文が何を、どのように、いつ見たのかを整理します。先行研究の地図で空白(セクター指数の変動性分解)を探し、KOSPI200セクター指数8つと三つの研究課題を立てます。課題ごとにモデル(GARCH-M、状態空間分解、寄与度回帰、収益率効果モデル)を決め、1,245日を四期間に分けた根拠をChow検定で確かめます。最後の二ページでは、原文の表4.4~4.27の実際の数字、基礎統計量・Ljung-Box Q・相関行列を直接開いて検算します。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ja.html) | 先行研究の地図 | 先行研究は何を明らかにし、何が空白だったのか？ |
| [2-2](ch2/2-2_sector-questions.ja.html) | セクター指数と研究課題 | なぜ市場全体ではなくセクター指数を見たのか、何を問うたのか？ |
| [2-3](ch2/2-3_research-model.ja.html) | 研究モデル | 3つの問いに答えるには、どの式をどの順番で立てるべきか？ |
| [2-4](ch2/2-4_periods-chow.ja.html) | 標本4期間とChow | 金融危機の前後を一つの標本に混ぜてもいいのか？ |
| [2-5](ch2/2-5_descriptive-stats.ja.html) | 基礎統計量 | 業種と期間ごとに収益率の形はどう違い、原文の数字は互いに合うだろうか？ |
| [2-6](ch2/2-6_independence-correlation.ja.html) | 独立性検定と相関構造 | 今日の収益率は昨日に似ていて、業種同士も互いに似ているのか？ |

## 第3章 · 実証結果と結論

[![第3章](ch3/img/thumb.jpg)](ch3/index.ja.html)

*論文5章の実証分析、6章の結論、英文要旨、付録(pp.101-249)* · [目次](ch3/index.ja.html)

第3章は論文の実証結果を原表のまま広げる。GARCH-Mで測ったボラティリティと危険プレミアム (表5.1)、持続・一時ボラティリティへの分解 (表5.2、図5.1~5.3)、分解の検証とChow検定、セクター別寄与度 (表5.3)、そしてVKOSPI・ドル先物・KOSPI200先物の収益率効果 (表5.4、回帰108本) を順に見る。各ページは原表の閲覧器と本文・結論文の照合を併せて載せ、最後の3-7で結論マップと正誤表、原データで再計算する順序を整理する。

| ページ、論文  | タイトル | 質問 |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ja.html) | GARCH-Mと危険プレミアム | 変動性が大きくなった日、市場はそれだけ高い収益率で報いたのか? |
| [3-2](ch3/3-2_volatility-decomposition.ja.html) | 観測・持続・一時変動性 | 変動性のうち長く残る分と、すぐ消える分はどうできているのか？ |
| [3-3](ch3/3-3_decomposition-check.ja.html) | 期間別の分解検証 | 持続的ボラティリティは一時的ボラティリティより観測ボラティリティに大きく効いたのだろうか? |
| [3-4](ch3/3-4_sector-contribution.ja.html) | セクター寄与度 | 市場のボラティリティに最も大きく寄与した産業はどこだったのか? |
| [3-5](ch3/3-5_vkospi-return-effect.ja.html) | VKOSPIの収益率効果 | 昨日VKOSPIが上がったら、今日のセクター収益率は変わるだろうか? |
| [3-6](ch3/3-6_usdf-k200f.ja.html) | ドル先物・KOSPI200先物 | ドル先物は輸出業種と輸入業種を分けて見たか？ |
| [3-7](ch3/3-7_conclusion.ja.html) | 結論・示唆・限界 | この論文の結論のうち何が堅く、何を見直すべきか? |

## キャラクター

| キャラクター | 役割 |
|---|---|
| 博士 | 説明と整理 |
| ハル（助手） | 計算と解釈 |
| ショウジョウバエ研究員 | 疑いと検証 |
| アバボット | 早い結論、よく外れる(口ぐせは投資助言ではない) |

## ページの構成

各ページは **なぜ → ①〜④の段階(たとえ → 原文の叙述 → 自分で動かして見る図 → 解説) → 対決(ショウジョウバエ vs アバボット) → まとめ → むすび** の順で進みます。ページごとにクイズ、出典番号、知識グラフ(JSON-LD・Turtle・BibTeXのダウンロード)が入っています。

## 資料と表示

- **原文表の数字**は論文PDFの表をそのまま写した値です(第3章は3人の分担書き起こしの後、照合しています)。
- 論文の付録には日次の原データは掲載されていません(資料一覧のみ記載)。そのため、
  - 第1章の図と実験は、論文が推定したパラメータで作った**解説用のシミュレーション市場**であり、
  - 第3章の経路図は、原文の図5.1〜5.5を300dpiで描画してピクセルから読み取った**図の近似系列**(約400点、2.5営業日間隔)です。
- 画面には `原文表` · `図の近似` · `解説用モデル` の表示を付けて区別しています。
- KRXの日次原データ(2007〜2011)を確保できたら、3-1から実データで再推定する予定です。

## 原文の点検の要約

原文の表と本文・結論の文章を突き合わせた結果(原データの再推定ではなく、原文内の整合性の点検)は、[3-7 結論・示唆・限界](ch3/3-7_conclusion.ja.html)にまとめています。

- **結論文の訂正4件** — ドル先物の生活消費財(+)効果、鉄鋼・素材の効果なし、K200Fの情報通信、建設・機械のα₂が有意な期間
- **解釈の補足** — 単位をそろえると観測寄与度は情報通信・生活消費財・鉄鋼素材の順、「持続 > 一時」は逆
- **再推定が必要** — コピーに見える表ブロック(5.1.1・5.1.3・5.1.6)、重複する表(5.4.24 = 5.4.20)
- **表記の訂正** — 原文表の印刷点検メモ129件(桁・星印・ずれた行など)

## フォルダ構成

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## 見方

**すぐ見る** — リポジトリをダウンロードし、`index.html`をブラウザで開けば完了です。ページごとに図・スタイル・スクリプトが1ファイルに入っており、別途インストールするものはありません(フォントのみGoogle Fontsから読み込み)。

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 引用

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## ライセンス

(未定)

---
執筆 · アン・サンソン ((株)M-Robo 代表) · 解説の制作にはAI補助ツールを使用しました。

---

<a id="uz"></a>

> 📄 **Asl dissertatsiya:** [Bozor o'zgaruvchanligi parchalanishi tahlili: sektor va davrlar bo'yicha parchalanish tahlili va daromadlilik ta'siri tahlili](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, Dongguk universiteti doktorlik dissertatsiyasi, 2012

# Bozor o'zgaruvchanligi parchalanishi tahlili
### Sektor va davrlar bo'yicha o'zgaruvchanlik parchalanishi va daromadlilik ta'siri tahlili

**Bozor o'zgaruvchanligi parchalanishi — tadqiqot xonasi sharhi** · Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari)

![Muqova](img/cover.jpg)

2012-yildagi doktorlik dissertatsiyasini tadqiqot xonasining to'rt qahramoni bilan qayta o'qiydigan interaktiv sharh seriyasi. 3 bob, 20 sahifa: nazariyadan tadqiqot loyihasiga, empirik natija va xulosaga qadar.

👉 **[Muqovani ochish (index.html)](index.uz.html)**

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili bilan kirilsa, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til variantlari fayli `nom.til_kodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Uch tadqiqot savoli

1. Sektor o'zgaruvchanligi qanday shakllangan va uning uzoq qismi (doimiy o'zgaruvchanlik) va tez yo'qoladigan qismi (vaqtinchalik o'zgaruvchanlik) qanday ajraladi — GARCH-M(1,1), holat fazosi modeli va Kalman filtri, Chow sinovi
2. Umumiy bozor o'zgaruvchanligiga qaysi sanoat qanchalik hissa qo'shgan — hissa regressiyasi
3. Bozor kutishlari (VKOSPI, dollar kelajagi, KOSPI200 kelajagi) ertangi sektor daromadliligini harakatga keltiradimi — daromadlilik ta'siri modellari 1–3, 108 ta regressiya jadvali

## 1-bob · O'zgaruvchanlik nazariyasi

[![1-bob](ch1/img/thumb.jpg)](ch1/index.uz.html)

*Dissertatsiyaning 1-bob kirish qismi va 2-bob nazariy asos (pp.1–38)* · [Mundarija](ch1/index.uz.html)

Aksiya daromadligini bashorat qilish qiyin, lekin tebranish (volatillik) guruhlanib keladi va qisman bashorat qilinadi. 1-bob maqola empirik tahlilda ishlatadigan vositalarni ketma-ket yigʻadi: vaqt qatori koʻrinishi va samarali bozor gipotezasidan boshlanib, xavf oʻlchovi (VaR · harakatlanuvchi oʻrtacha), volatillik guruhlanishi va ARCH effekti testi, ARCH·GARCH oilasi, nosimmetrik modellar va doimiy/vaqtinchalik volatillik ajratish, nihoyat bozor kutishini aks ettiruvchi volatillik indekslarigacha boradi.

| bet | Sarlavha | savol |
|---|---|---|
| [1-1](ch1/1-1_time-series.uz.html) | Vaqt qatorining yuzi | Narx grafigini to'g'ridan-to'g'ri tahlil qilish nega yaramaydi? |
| [1-2](ch1/1-2_efficient-market.uz.html) | Samarali bozor gipotezasi | Oʻtgan narxlar bilan ertangi yoʻnalishni topib, doimiy pul ishlash mumkinmi? |
| [1-3](ch1/1-3_risk-measures.uz.html) | Xavfni o‘lchash | Ertaga yo‘qotishi mumkin bo‘lgan pulni bitta raqam bilan aytish mumkinmi? |
| [1-4](ch1/1-4_clustering-tests.uz.html) | Volatillik klasterlari va sinovlar | Tebranish haqiqatan to'planib keladimi, buni raqamlar bilan qanday tekshiramiz? |
| [1-5](ch1/1-5_arch-garch.uz.html) | ARCH va GARCH | Bir necha raqam bilan tebranish xotirasini formula sifatida yozish mumkinmi? |
| [1-6](ch1/1-6_asymmetry-decomposition.uz.html) | Assimetriya va dekompozitsiya | Bir xil kattalikdagi zarba bo‘lsa ham nega yomon yangilik uzoqroq tebratadi va bu tebranishning qanchasi haqiqiy? |
| [1-7](ch1/1-7_volatility-index.uz.html) | Volatillik indeksi | Tarixiy ma'lumot emas, bozorning "kutilmasi" bilan tebranishni o'lchash mumkinmi? |

## 2-bob · Tadqiqot dizayni va ma'lumotlar

[![2-bob](ch2/img/thumb.jpg)](ch2/index.uz.html)

*Maqolaning 1-bob kirish qismi, 3-bob adabiyot sharhi, 4-bob tadqiqot modeli (b. 1-6, 39-100)* · [Mundarija](ch2/index.uz.html)

2-bob maqola nimani, qanday va qachon ko‘rib chiqqanini tartibga soladi. Adabiyot xaritasidagi bo‘sh joyni (sektor indeksi volatilnosini ajratish) topadi, KOSPI200 sektor indekslari 8 ta va uchta tadqiqot savolini belgilaydi. Har savol uchun formula (GARCH-M, holat fazosi ajratish, hissa regressiyasi, daromad ta’siri modeli) tanlanadi va 1 245 kunni to‘rt davrga bo‘lish asosi Chow testi bilan tekshiriladi. Oxirgi ikki varaq asl 4.4–4.27-jadvallar raqamlarini, asosiy statistikani, Ljung-Box Q va korrelyatsiya matritsasini ochib tekshiradi.

| bet | Sarlavha | savol |
|---|---|---|
| [2-1](ch2/2-1_literature-map.uz.html) | Adabiyot xaritasi | Oldingi tadqiqotlar nimani aniqladi va nima boʻsh qoldi? |
| [2-2](ch2/2-2_sector-questions.uz.html) | Sektor indekslari va tadqiqot savollari | Nega butun bozor emas, sektor indekslari olindi va nimani so‘radik? |
| [2-3](ch2/2-3_research-model.uz.html) | Tadqiqot modeli | Uchta savolga javob berish uchun qaysi formulalarni qaysi tartibda yozish kerak? |
| [2-4](ch2/2-4_periods-chow.uz.html) | To'rt davrli namuna va Chow | Moliyaviy inqirozdan oldin va keyingi davrni bitta namuna qilib aralashtirish mumkinmi? |
| [2-5](ch2/2-5_descriptive-stats.uz.html) | Asosiy statistika | Sektor va davrlar bo'yicha daromadlik shakli qanday farqlanadi va asl raqamlar bir-biriga mos keladimi? |
| [2-6](ch2/2-6_independence-correlation.uz.html) | Mustaqillik testi va korrelyatsiya tuzilmasi | Bugungi daromadlik kechagiga o‘xshaydi va tarmoqlar bir-biriga o‘xshaydimi? |

## 3-bob · Empirik natijalar va xulosa

[![3-bob](ch3/img/thumb.jpg)](ch3/index.uz.html)

*Maqolaning 5-bob empirik tahlil, 6-bob xulosa, ingliz tilidagi annotatsiya, ilovalar (b. 101-249)* · [Mundarija](ch3/index.uz.html)

3-bob maqolaning empirik natijalarini asl jadvallar bilan ochadi. GARCH-M bilan o'lchangan volatillik va xavf mukofoti (jadval 5.1), doimiy va vaqtinchalik volatillikka ajratish (jadval 5.2, rasmlar 5.1–5.3), ajratishni tekshirish va Chow sinovi, sektor bo'yicha hissa (jadval 5.3) va VKOSPI, dollar fyuchersi hamda KOSPI200 fyuchersining daromadlikka ta'siri (jadval 5.4, 108 regressiya) ketma-ket ko'riladi. Har bir sahifa asl jadval ko'rinishi va matn–xulosa solishtirishni o'z ichiga oladi, 3-7 da esa xulosa xaritasi, xatolar ro'yxati va xom ma'lumotlardan qayta hisoblash tartibi berilgan.

| bet | Sarlavha | savol |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.uz.html) | GARCH-M va risk mukofoti | Tebranish kuchaygan kunda bozor shuncha katta daromad bilan mukofotladimi? |
| [3-2](ch3/3-2_volatility-decomposition.uz.html) | Kuzatilgan · doimiy · vaqtinchalik o‘zgaruvchanlik | O‘zgaruvchanlikning uzoq qoladigan va tez yo‘qoladigan ulushlari qanday hosil bo‘ladi? |
| [3-3](ch3/3-3_decomposition-check.uz.html) | Davrlar bo‘yicha parchalanish tekshiruvi | Doimiy volatillik vaqtinchalik volatillikdan ko‘ra kuzatilgan volatillikka ko‘proq ta’sir qildimi? |
| [3-4](ch3/3-4_sector-contribution.uz.html) | Sektor hissasi | Bozor tebranishiga eng katta hissa qoʻshgan sanoat qaysi edi? |
| [3-5](ch3/3-5_vkospi-return-effect.uz.html) | VKOSPI daromadlik ta'siri | Kecha VKOSPI oshsa, bugungi sektor daromadligi o'zgaradimi? |
| [3-6](ch3/3-6_usdf-k200f.uz.html) | Dollar kelajagi · KOSPI200 kelajagi | Dollar kelajagi eksport va import tarmoqlarini ajratib ko‘rganmi? |
| [3-7](ch3/3-7_conclusion.uz.html) | Xulosa, tavsiyalar, cheklovlar | Muallifning xulosalaridan qaysi biri mustahkam, qaysisini qayta ko‘rish kerak? |

## Qahramon

| Qahramon | Vazifa |
|---|---|
| Doktor | Tushuntirish va xulosa |
| Haru (yordamchi) | Hisob-kitob va sharh |
| Meva pashshasi tadqiqotchisi | Shubha va tekshiruv |
| Abobot | Tez xulosa, tez-tez xato (odatiy iboralar investitsiya maslahati emas) |

## Sahifalarning tuzilishi

Har bir sahifa **nima uchun → ① ~ ④ bosqichlar (o'xshatish → asl matn tasviri → qo'lda sinab ko'rish → yechim) → bellashuv (meva pashshasi va AbaBot) → xulosa → yakun** tartibida boradi. Har bir sahifada test, manba raqamlari va bilimlar grafigi (JSON-LD, Turtle, BibTeX yuklab olish) bor.

## Ma'lumotlar va belgilar

- **Asl jadval raqamlari** maqolaning PDF jadvallaridan to'g'ridan-to'g'ri ko'chirilgan (3-bob uch kishi tomonidan ko'chirilib, solishtirilgan).
- Maqola ilovasida kunlik xom ma'lumot berilmagan (faqat ro'yxat). Shuning uchun
  - 1-bob rasmlari va tajribalari maqola baholagan parametrlar asosida yaratilgan **tushuntirish uchun simulyatsiya qilingan bozor**,
  - 3-bob yo'l rasmlari asl rasm 5.1–5.5 ni 300 dpi da chizib, piksellardan o'qilgan **taxminiy seriya** (taxminan 400 nuqta, 2,5 savdo kuni oralig'ida).
- Ekranda `asl jadval`, `rasm taxminiy` va `tushuntirish modeli` belgilari bilan farqlangan.
- KRX kunlik xom ma'lumotlari (2007–2011) qo'lga kiritilgach, 3-1 dan boshlab haqiqiy ma'lumotlar bilan qayta hisoblash rejalashtirilgan.

## Asl matn tekshiruvi xulosasi

Asl jadvallar va matn–xulosa solishtirilgan natijalar (xom ma'lumotni qayta hisoblash emas, balki asl matn ichidagi izchillikni tekshirish) [3-7 xulosa, ahamiyat va cheklovlar](ch3/3-7_conclusion.uz.html) sahifasida to'plangan.

- **Xulosa gaplari bo'yicha 4 ta tuzatish** — dollar fyuchersining yengil sanoat tovarlari bo'yicha musbat (+) ta'siri, metall va xomashyo bo'yicha ta'sir yo'qligi, K200F bo'yicha axborot-texnologiya, qurilish va mashinasozlik uchun α₂ ahamiyatli davr
- **Sharhni to'ldirish** — birliklar moslashtirilsa, kuzatilgan hissa bo'yicha axborot-texnologiya, yengil sanoat tovarlari, metall-xomashyo tartibida; 'doimiy > vaqtinchalik' esa teskari
- **Qayta hisoblash kerak** — nusxa ko'chirilgan ko'rinadigan jadval bloklari (5.1.1, 5.1.3, 5.1.6), takroriy jadval (5.4.24 = 5.4.20)
- **Belgilarni tuzatish** — asl jadval chop etilishi bo'yicha 129 ta tekshiruv yozuvi (raqam xonalari, yulduzchalar, siljigan qatorlar va hokazo)

## Papka tuzilishi

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Ko'rish

**Darhol ko'rish** — omborni yuklab oling va `index.html` faylini brauzerda oching. Har bir sahifaning rasmi, uslubi va skripti bitta faylda, shuning uchun alohida o'rnatish kerak emas (faqat shriftlar Google Fonts'dan yuklanadi).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Iqtibos

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Litsenziya

(belgilanmagan)

---
Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari). Sharh tayyorlashda AI yordamchi vositalar ishlatilgan.

---

<a id="ru"></a>

> 📄 **Оригинальная диссертация:** [Анализ разложения волатильности фондового рынка Кореи: разложение волатильности по отраслям и периодам и анализ эффектов доходности](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ан Сансун, докторская диссертация Университета Тонгук, 2012

# Анализ разложения волатильности фондового рынка Кореи
### Разложение волатильности по отраслям и периодам и анализ эффектов доходности

**Разложение волатильности фондового рынка Кореи — исследовательская лаборатория** · Автор: Ан Сансун (генеральный директор M-Robo)

![Обложка](img/cover.jpg)

Интерактивная серия разбора докторской диссертации 2012 года вместе с четырьмя персонажами лаборатории. 3 главы, 20 страниц: от теории через дизайн исследования к результатам и заключению.

👉 **[Открыть обложку (index.html)](index.ru.html)**

## Язык

Эта серия доступна на корейском оригинале и на шести языках перевода.

- Выбор: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на его версию. Если вы открыли адрес перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Три исследовательских вопроса

1. Как устроена волатильность по секторам и какая её часть остаётся надолго (постоянная волатильность), а какая быстро гаснет (временная волатильность)? — GARCH-M(1,1), модель состояний и фильтр Калмана, тест Чоу
2. Какие отрасли и насколько внесли вклад в волатильность всего рынка? — регрессия вклада
3. Двигали ли ожидания рынка (VKOSPI, фьючерс на доллар, фьючерс KOSPI200) доходность секторов на следующий день? — модели эффекта доходности 1–3, 108 регрессионных таблиц

## Глава 1 · теория волатильности

[![Глава 1](ch1/img/thumb.jpg)](ch1/index.ru.html)

*Часть введения и теоретический фон главы 2 диссертации (с. 1–38)* · [Оглавление](ch1/index.ru.html)

Предсказать направление доходности трудно, но колебания (волатильность) приходят кластерами и в какой-то мере предсказуемы. Глава 1 последовательно собирает инструменты, которые статья использует в эмпирике: от облика временных рядов и гипотезы эффективного рынка — через меры риска (VaR, скользящие средние), проверку кластеризации волатильности и ARCH-эффекта, семейство ARCH/GARCH, асимметричные модели и разложение на устойчивую и временную волатильность — до индекса волатильности, который отражает ожидания рынка.

| стр. | Заголовок | вопрос |
|---|---|---|
| [1-1](ch1/1-1_time-series.ru.html) | Лицо временного ряда | Почему нельзя просто анализировать график цены? |
| [1-2](ch1/1-2_efficient-market.ru.html) | Гипотеза эффективного рынка | Можно ли, опираясь на прошлые цены, стабильно угадывать завтрашнее направление и зарабатывать? |
| [1-3](ch1/1-3_risk-measures.ru.html) | Измерение риска | Можно ли одним числом сказать, сколько денег можно потерять завтра? |
| [1-4](ch1/1-4_clustering-tests.ru.html) | Кластеризация волатильности и тесты | Действительно ли колебания собираются в группы? Как проверить это цифрами? |
| [1-5](ch1/1-5_arch-garch.ru.html) | ARCH и GARCH | Можно ли записать память о колебаниях несколькими числами? |
| [1-6](ch1/1-6_asymmetry-decomposition.ru.html) | Асимметрия и декомпозиция | Почему одинаковый по величине шок сильнее колеблет рынок после плохой новости, и какая часть этих колебаний настоящая? |
| [1-7](ch1/1-7_volatility-index.ru.html) | Индекс волатильности | Можно ли измерить колебания не по прошлым данным, а по «ожиданиям» рынка? |

## Глава 2 · Дизайн исследования и данные

[![Глава 2](ch2/img/thumb.jpg)](ch2/index.ru.html)

*Введение (гл. 1), обзор литературы (гл. 3) и модель (гл. 4) статьи (стр. 1-6, 39-100)* · [Оглавление](ch2/index.ru.html)

Глава 2 описывает, что, как и когда исследовала статья. На карте предыдущих исследований ищется пробел (декомпозиция волатильности секторальных индексов), задаются восемь секторальных индексов KOSPI200 и три исследовательских вопроса. Для каждого вопроса выбирается модель (GARCH-M, декомпозиция в пространстве состояний, регрессия вкладов, модель эффекта доходности), а разбиение 1 245 дней на четыре периода проверяется тестом Чоу. Последние две страницы разворачивают реальные числа таблиц 4.4–4.27 оригинала, базовую статистику, Ljung-Box Q и матрицу корреляций и пересчитывают их.

| стр. | Заголовок | вопрос |
|---|---|---|
| [2-1](ch2/2-1_literature-map.ru.html) | Карта предыдущих исследований | Что показали прежние работы и чего в них не хватало? |
| [2-2](ch2/2-2_sector-questions.ru.html) | Секторные индексы и исследовательские вопросы | Почему смотрели на секторные индексы, а не на рынок в целом, и о чём спрашивали? |
| [2-3](ch2/2-3_research-model.ru.html) | Модели исследования | Какие уравнения и в каком порядке нужны, чтобы ответить на три вопроса? |
| [2-4](ch2/2-4_periods-chow.ru.html) | Четыре периода и тест Чоу | Можно ли объединять периоды до и после финансового кризиса в одну выборку? |
| [2-5](ch2/2-5_descriptive-stats.ru.html) | Базовая статистика | Чем отличаются формы доходности по отраслям и периодам и согласуются ли цифры статьи между собой? |
| [2-6](ch2/2-6_independence-correlation.ru.html) | Проверка независимости и корреляционная структура | Похожа ли сегодняшняя доходность на вчерашнюю и похожи ли отрасли друг на друга? |

## Глава 3 · Эмпирические результаты и выводы

[![Глава 3](ch3/img/thumb.jpg)](ch3/index.ru.html)

*Эмпирический анализ (гл. 5), выводы (гл. 6), англоязычная аннотация и приложения статьи (стр. 101-249)* · [Оглавление](ch3/index.ru.html)

Глава 3 раскрывает эмпирические результаты статьи непосредственно по таблицам оригинала. Сначала GARCH-M: волатильность и премия за риск (таблица 5.1), затем разложение на устойчивую и временную волатильность (таблица 5.2, рисунки 5.1–5.3), проверка разложения и тест Чоу, вклады секторов (таблица 5.3) и, наконец, эффект доходности VKOSPI, долларовых фьючерсов и фьючерсов KOSPI200 (таблица 5.4, 108 регрессий). Каждая страница содержит просмотр таблиц оригинала и сверку с текстом и выводами; на 3-7 собраны карта выводов, список опечаток и порядок пересчёта на исходных данных.

| стр. | Заголовок | вопрос |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.ru.html) | GARCH-M и премия за риск | В дни, когда волатильность росла, рынок вознаграждал ли соответственно более высокой доходностью? |
| [3-2](ch3/3-2_volatility-decomposition.ru.html) | Наблюдаемая, постоянная и временная волатильность | Какие доли волатильности держатся долго, а какие быстро исчезают? |
| [3-3](ch3/3-3_decomposition-check.ru.html) | Проверка разложения по периодам | Постоянная волатильность влияет на наблюдаемую сильнее, чем временная? |
| [3-4](ch3/3-4_sector-contribution.ru.html) | Вклад секторов | Какие отрасли больше всего вносили вклад в рыночную волатильность? |
| [3-5](ch3/3-5_vkospi-return-effect.ru.html) | Эффект доходности VKOSPI | Если вчера VKOSPI вырос, меняется ли сегодняшняя доходность секторов? |
| [3-6](ch3/3-6_usdf-k200f.ru.html) | Фьючерсы доллара и KOSPI200 | Разделяет ли фьючерс доллара экспортные и импортные отрасли? |
| [3-7](ch3/3-7_conclusion.ru.html) | Выводы · значение · ограничения | Какие выводы статьи прочны, а какие стоит перепроверить? |

## Персонаж

| Персонаж | Роль |
|---|---|
| Доктор | Объяснения и резюме |
| Хару (ассистент) | Расчёты и интерпретация |
| Исследователь-дрозофила | Сомнения и проверка |
| АбаБот | Быстрые выводы, часто ошибается (присказки не являются инвестиционным советом) |

## Структура страниц

Каждая страница идёт в порядке **почему → шаги ①–④ (аналогия → описание из статьи → интерактивная схема → разбор) → поединок (дрозофила против АбаБота) → итоги → завершение**. На каждой странице есть квиз, номера источников и граф знаний (загрузка JSON-LD, Turtle, BibTeX).

## Данные и обозначения

- **Цифры в таблицах оригинала** перенесены из PDF статьи без изменений (глава 3 переписана тремя участниками с последующей сверкой).
- В приложениях статьи нет дневных исходных данных (приведён только перечень данных). Поэтому
  - рисунки и эксперименты главы 1 построены на **поясняющем модельном рынке** с параметрами, оценёнными в статье,
  - траектории главы 3 — это **приближённые ряды**, снятые с рисунков 5.1–5.5 оригинала (около 400 точек, шаг 2,5 торговых дня) по пикселям 300-dpi изображения.
- На экране различия отмечены метками `таблица оригинала`, `приближение по рисунку` и `поясняющая модель`.
- Когда будут получены дневные данные KRX (2007–2011), с 3-1 пересчёт будет вестись на реальных данных.

## Итоги проверки оригинала

Итоги сверки таблиц оригинала с текстом и выводами (проверка внутренней согласованности, а не переоценка по исходным данным) собраны в [3-7 Выводы, значение и ограничения](ch3/3-7_conclusion.ru.html).

- **Исправления 4 выводов** — положительный эффект долларовых фьючерсов для потребительских товаров длительного пользования, отсутствие эффекта у металлов и материалов, сектор ИКТ у K200F, периоды значимого α₂ в строительстве и машиностроении
- **Уточнения интерпретации** — при единицах измерения одинаковых наблюдаемые вклады: ИКТ, потребительские товары длительного пользования, металлы и материалы; «устойчивая > временной» — наоборот
- **Требуется пересчёт** — таблицы, похожие на копии (5.1.1, 5.1.3, 5.1.6), и дублирующаяся таблица (5.4.24 = 5.4.20)
- **Исправления обозначений** — 129 заметок о печатных ошибках таблиц оригинала (разряды, звёздочки, сдвинутые строки и т. п.)

## Структура папок

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Просмотр

**Быстрый просмотр** — скачайте репозиторий и откройте `index.html` в браузере. Рисунки, стили и скрипты каждой страницы находятся в одном файле, устанавливать ничего не нужно (шрифты загружаются из Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Цитирование

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Лицензия

(не определено)

---
Автор: Ahn Sangsun (генеральный директор M-Robo). При подготовке пояснений использовались инструменты ИИ.

---

<a id="vi"></a>

> 📄 **Luận án nguyên văn:** [Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc: phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất](https://dcol.dongguk.edu/srch/srchDetail/000000054279) — Ahn Sangsun, luận án tiến sĩ Đại học Dongguk, 2012

# Phân tích phân rã biến động thị trường chứng khoán Hàn Quốc
### Phân tích phân rã biến động theo ngành·kỳ và phân tích hiệu ứng lợi suất

**Phân rã biến động thị trường chứng khoán Hàn Quốc — Giải thích phòng nghiên cứu** · Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo)

![Bìa](img/cover.jpg)

Đây là loạt giải thích tương tác, đọc lại luận án tiến sĩ năm 2012 cùng bốn nhân vật phòng nghiên cứu. Gồm 3 chương, 20 trang, lần lượt từ lý thuyết → thiết kế nghiên cứu → kết quả thực nghiệm và kết luận.

👉 **[Mở trang bìa (index.html)](index.vi.html)**

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/my_article_00_Korean_stockmarket_volatility_study/index.vi.html) |
<!-- /i18n:langtable -->

## Ba câu hỏi nghiên cứu

1. Biến động theo ngành hình thành thế nào, và tách thành phần kéo dài (biến động bền vững) với phần tan nhanh (biến động tạm thời) ra sao — GARCH-M(1,1), mô hình không gian trạng thái·bộ lọc Kalman, kiểm định Chow
2. Ngành nào đóng góp bao nhiêu vào biến động toàn thị trường — hồi quy đóng góp
3. Kỳ vọng thị trường (VKOSPI·hợp đồng tương lai USD·KOSPI200) có làm dịch chuyển lợi suất ngành ngày hôm sau không — mô hình hiệu ứng lợi suất 1~3, 108 bảng hồi quy

## Chương 1 · Lý thuyết biến động

[![Chương 1](ch1/img/thumb.jpg)](ch1/index.vi.html)

*Một phần giới thiệu chương 1 và cơ sở lý thuyết chương 2 của luận án (tr.1-38)* · [Mục lục](ch1/index.vi.html)

Lợi nhuận cổ phiếu khó đoán, nhưng biến động (sự dao động) thường đến thành cụm và có thể dự đoán phần nào. Chương 1 xếp chồng các công cụ mà luận văn dùng trong phân tích thực nghiệm theo thứ tự. Bắt đầu từ hình dạng của chuỗi thời gian và giả thuyết thị trường hiệu quả, qua đo lường rủi ro (VaR·trung bình trượt), kiểm định cụm biến động và hiệu ứng ARCH, các mô hình họ ARCH·GARCH, mô hình bất đối xứng và phân rã biến động bền vững·tạm thời, cuối cùng đến chỉ số biến động phản ánh kỳ vọng của thị trường.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [1-1](ch1/1-1_time-series.vi.html) | Khuôn mặt của dữ liệu chuỗi thời gian | Vì sao không thể phân tích thẳng đồ thị giá? |
| [1-2](ch1/1-2_efficient-market.vi.html) | Giả thuyết thị trường hiệu quả | Dự đoán hướng giá ngày mai bằng giá quá khứ để kiếm tiền đều đặn có được không? |
| [1-3](ch1/1-3_risk-measures.vi.html) | Đo lường rủi ro | Có thể nói số tiền có thể mất ngày mai bằng một con số duy nhất không? |
| [1-4](ch1/1-4_clustering-tests.vi.html) | Cụm biến động và kiểm định | Những đợt dao động có thật sự dồn lại không, và kiểm tra bằng số liệu thế nào? |
| [1-5](ch1/1-5_arch-garch.vi.html) | ARCH và GARCH | Chỉ với vài con số, có thể viết ký ức của biến động bằng công thức không? |
| [1-6](ch1/1-6_asymmetry-decomposition.vi.html) | Bất đối xứng và phân rã | Cùng độ lớn cú sốc nhưng vì sao tin xấu làm dao động lâu hơn, và phần dao động đó thật ra đến đâu là thật? |
| [1-7](ch1/1-7_volatility-index.vi.html) | Chỉ số biến động | Có thể đo biến động bằng 'kỳ vọng' của thị trường thay vì dữ liệu quá khứ không? |

## Chương 2 · Thiết kế nghiên cứu và dữ liệu

[![Chương 2](ch2/img/thumb.jpg)](ch2/index.vi.html)

*Luận văn chương 1 mở đầu, chương 3 tổng quan nghiên cứu trước, chương 4 mô hình nghiên cứu (tr.1-6, 39-100)* · [Mục lục](ch2/index.vi.html)

Chương 2 tóm lược luận văn đã xem gì, bằng cách nào, và trong khoảng thời gian nào. Từ bản đồ các nghiên cứu trước, tìm khoảng trống (phân rã biến động chỉ số ngành), thiết lập 8 chỉ số ngành KOSPI200 và ba câu hỏi nghiên cứu. Với mỗi câu hỏi chọn công thức (GARCH-M, phân rã không gian trạng thái, hồi quy đóng góp, mô hình hiệu ứng lợi suất), và kiểm tra bằng kiểm định Chow cơ sở chia 1.245 ngày thành bốn giai đoạn. Hai trang cuối mở ra các con số thực trong bảng 4.4~4.27 của luận văn gốc, thống kê mô tả, Ljung-Box Q và ma trận tương quan, rồi kiểm tra lại.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [2-1](ch2/2-1_literature-map.vi.html) | Bản đồ nghiên cứu trước | Các nghiên cứu trước đã làm sáng tỏ gì, và còn trống điều gì? |
| [2-2](ch2/2-2_sector-questions.vi.html) | Chỉ số ngành và câu hỏi nghiên cứu | Vì sao xem chỉ số ngành thay vì toàn thị trường, và đã hỏi điều gì? |
| [2-3](ch2/2-3_research-model.vi.html) | Mô hình nghiên cứu | Để trả lời ba câu hỏi, phải dựng những công thức nào theo thứ tự nào? |
| [2-4](ch2/2-4_periods-chow.vi.html) | Mẫu bốn giai đoạn và Chow | Có thể gộp trước và sau khủng hoảng tài chính thành một mẫu không? |
| [2-5](ch2/2-5_descriptive-stats.vi.html) | Thống kê cơ bản | Hình dạng lợi suất khác nhau thế nào giữa các ngành và giai đoạn, và các con số trong bản gốc có khớp nhau không? |
| [2-6](ch2/2-6_independence-correlation.vi.html) | Kiểm định độc lập và cấu trúc tương quan | Lợi suất hôm nay có giống hôm qua không, và các ngành có giống nhau không? |

## Chương 3 · Kết quả thực chứng và kết luận

[![Chương 3](ch3/img/thumb.jpg)](ch3/index.vi.html)

*Luận văn chương 5 phân tích thực chứng, chương 6 kết luận, tóm tắt tiếng Anh, phụ lục (tr.101-249)* · [Mục lục](ch3/index.vi.html)

Chương 3 trình bày lần lượt kết quả thực nghiệm của luận án nguyên văn: biến động đo bằng GARCH-M và phần bù rủi ro (bảng 5.1), phân rã thành biến động bền vững và tạm thời (bảng 5.2, hình 5.1~5.3), kiểm định phân rã và Chow, đóng góp theo ngành (bảng 5.3), và hiệu ứng lợi suất của VKOSPI·hợp đồng tương lai USD·KOSPI200 (bảng 5.4, 108 hồi quy). Mỗi trang đi kèm trình xem bảng nguyên văn và đối chiếu câu văn; ở 3-7, bản đồ kết luận, bảng đính chính và thứ tự phân tích lại bằng dữ liệu gốc được tổng hợp.

| trang | Tiêu đề | Hỏi |
|---|---|---|
| [3-1](ch3/3-1_garch-m-risk-premium.vi.html) | GARCH-M và phần bù rủi ro | Ngày biến động tăng, thị trường có đền bù bằng lợi suất cao hơn tương ứng không? |
| [3-2](ch3/3-2_volatility-decomposition.vi.html) | Biến động quan sát·bền·tạm | Phần biến động nào tồn tại lâu và phần nào mất ngay được hình thành ra sao? |
| [3-3](ch3/3-3_decomposition-check.vi.html) | Kiểm định phân rã theo giai đoạn | Biến động bền vững có ảnh hưởng lớn hơn biến động tạm thời tới biến động quan sát không? |
| [3-4](ch3/3-4_sector-contribution.vi.html) | Đóng góp ngành | Ngành nào đóng góp lớn nhất vào biến động thị trường? |
| [3-5](ch3/3-5_vkospi-return-effect.vi.html) | Hiệu ứng lợi suất VKOSPI | VKOSPI hôm qua tăng thì lợi suất ngành hôm nay có khác đi không? |
| [3-6](ch3/3-6_usdf-k200f.vi.html) | Hợp đồng tương lai USD·KOSPI200 | Hợp đồng tương lai USD có tách ngành xuất khẩu và ngành nhập khẩu không? |
| [3-7](ch3/3-7_conclusion.vi.html) | Kết luận·hàm ý·hạn chế | Trong các kết luận của bài báo, điều gì vững chắc và điều gì cần xem lại? |

## Nhân vật

| Nhân vật | Vai trò |
|---|---|
| Tiến sĩ | Giải thích và tổng hợp |
| Haru (trợ lý) | Tính toán và diễn giải |
| Nhà nghiên cứu Ruồi giấm | Hoài nghi và kiểm chứng |
| AbaBot | Kết luận nhanh, hay sai (câu cửa miệng không phải lời khuyên đầu tư) |

## Cấu trúc mỗi trang

Mỗi trang đi theo trình tự **Vì sao → ① ~ ④ bước (ví von → mô tả nguyên văn → hình minh họa tự thao tác → lời giải) → Đối đầu (Ruồi giấm vs AbaBot) → Tổng kết → Kết thúc**. Mỗi trang có câu đố, số nguồn và đồ thị tri thức (tải JSON-LD·Turtle·BibTeX).

## Dữ liệu và ký hiệu

- **Số trong bảng gốc** là giá trị chép nguyên từ bảng trong PDF luận văn (chương 3 được chia cho 3 người gõ lại rồi đối chiếu).
- Phụ lục luận văn không có dữ liệu gốc theo ngày (chỉ liệt kê danh mục dữ liệu). Vì vậy
  - Hình và thí nghiệm ở chương 1 là **thị trường mô phỏng để giải thích**, dựng từ tham số luận văn đã ước lượng,
  - còn hình đường đi ở chương 3 là **chuỗi gần đúng theo hình** (khoảng 400 điểm, cách 2,5 ngày giao dịch) đọc từ hình 5.1~5.5 gốc được render 300dpi.
- Trên màn hình gắn nhãn `Bảng gốc` · `Hình gần đúng` · `Mô hình minh họa` để phân biệt.
- Khi có dữ liệu KRX theo ngày (2007~2011), mục 3-1 trở đi sẽ được tái ước lượng trên dữ liệu thật.

## Tóm tắt kiểm tra luận văn gốc

Kết quả đối chiếu bảng gốc với câu văn trong phần thân·kết luận (kiểm tra tính nhất quán trong luận văn, không phải tái ước lượng từ dữ liệu gốc) được tổng hợp tại [3-7 Kết luận·hàm ý·hạn chế](ch3/3-7_conclusion.vi.html).

- **Đính chính 4 câu kết luận** — tác động dương của hợp đồng USD lên hàng tiêu dùng tùy ý, không có tác động của sắt·vật liệu, công nghệ thông tin trong K200F, giai đoạn α₂ có ý nghĩa của xây dựng·máy móc
- **Bổ sung diễn giải** — khi thống nhất đơn vị, đóng góp quan sát theo thứ tự công nghệ thông tin·hàng tiêu dùng tùy ý·sắt thép vật liệu, còn 'bền vững > tạm thời' thì ngược lại
- **Cần ước lượng lại** — các khối bảng có vẻ bị sao chép (5.1.1·5.1.3·5.1.6), bảng trùng lặp (5.4.24 = 5.4.20)
- **Đính chính ký hiệu** — 129 ghi chú kiểm tra in ấn bảng gốc (chữ số, dấu sao, hàng bị lệch, v.v.)

## Cấu trúc thư mục

```
index.html          시리즈 표지
img/cover.jpg       표지 그림
ch1/  ch2/  ch3/    챕터별 폴더
  index.html        챕터 목차
  N-M_*.html        해설 쪽 (단일 파일)
  img/thumb.jpg     챕터 그림
  KG_00_registry.json  시리즈 공통 용어 레지스트리
  IMG_chN.md        이미지 제작 명세
```

## Cách xem

**Xem ngay** — tải kho lưu trữ về và mở `index.html` bằng trình duyệt. Mỗi trang gói sẵn hình, kiểu dáng và script trong một tệp nên không cần cài đặt gì thêm (chỉ phông chữ được tải từ Google Fonts).

**GitHub Pages** — 저장소 Settings → Pages → Branch `main` / `(root)`로 두면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## Trích dẫn

```
안상선 (2026). 우리나라 주식시장의 변동성 분해 — 연구실 해설. (주)M-Robo.
원전: 안상선 (2012). 우리나라 주식시장의 변동성 분해 분석 : 산업별·기간별 변동성 분해 분석과 수익률 효과 분석. 동국대학교 박사학위논문. https://dcol.dongguk.edu/srch/srchDetail/000000054279
```

## Giấy phép

(Chưa xác định)

---
Biên soạn: Ahn Sangsun (Giám đốc điều hành M-Robo) · Có sử dụng công cụ hỗ trợ AI để làm giải thích.
