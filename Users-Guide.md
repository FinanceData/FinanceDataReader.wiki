
# FinanceDataReader Users Guide

<img src="https://i.imgur.com/r0YE5Xs.png"> 

한국 주식 가격, 미국주식 가격, 지수, 환율, 암호화폐 가격, 종목 리스팅 등 금융 데이터 수집 라이브러리

<!-- TEASER_END -->
### 2018,2019 FinanceData.KR

# 개요

금융 데이터를 다루는데 가장 기본이 되는 데이터는 거래소별 전체 종목 코드와 가격 데이터 이다.

[pandas-datareader](https://pandas-datareader.readthedocs.io) 는 잘 구성된 시계열 데이터 수집 라이브러리로 사용이 간편하고 다양한 시계열 데이터를 수집할 수 있다는 장점이 있다.  (현재 버전 : pandas_datareader 0.6.0) 하지만, 거래소별(KRX, NASDAQ, NYSE 등) 전체 종목 코드(ticker symbol)를 가져오는 기능이 없으며, 야후 파이낸스가 더 이상지원되지 않고(deprecated), 구글 파이낸스는 UNSTABLE_WARNING + RemoteDataError 를 낸다. 

FinanceDataReader는 [pandas-datareader](https://pandas-datareader.readthedocs.io) 를 대체하기 보다 보완하기 위한 목적으로 만들어졌다. 주요한 기능은 다음과 같다.

### 종목 코드
* 거래소별 전체 종목코드: KRX (KOSPI, KODAQ, KONEX), NASDAQ, NYSE, AMEX, S&P 500

### 가격 데이터
* 해외주식 가격 데이터: AAPL(애플), AMZN(아마존), GOOG(구글) 등
* 국내주식 가격 데이터: 005930(삼성전자), 091990(셀트리온헬스케어) 등
* 각종 지수: KS11(코스피지수), KQ11(코스닥지수), DJI(다우지수), IXIC(나스닥 지수), US500(S&P 5000)
* 환율 데이터: USD/KRX (원달러 환율), USD/EUR(달러당 유로화 환율), CNY/KRW: 위엔화 원화 환율
* 암호화폐 가격: BTC/USD (비트코인 달러 가격, Bitfinex), BTC/KRW (비트코인 원화 가격, 빗썸)


# 설치

```bash
pip install -U finance_datareader
```

# 사용


```python
import FinanceDataReader as fdr
```

# 거래소별 상장 종목 리스트
종목 데이터 전체를 얻기 위해 사용할 수 있는 거래소 심볼은 다음과 같다

### 한국

심볼 | 거래소
--------|---------
KRX | KRX 종목 전체
KOSPI | KOSPI 종목   
KOSDAQ  | KOSDAQ 종목 
KONEX  | KONEX 종목


### 미국
심볼 | 거래소 |
--------|---------
NASDAQ | 나스닥 종목 
NYSE  |뉴욕 증권거래소 종목	 
AMEX  | AMEX 종목  
SP500 | S&P 500 종목 


※ KRX는 KOSPI,KOSDAQ,KONEX 모두 포함


```python
import FinanceDataReader as fdr

# 한국거래소 상장종목 전체
df_krx = fdr.StockListing('KRX')
df_krx.head()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Symbol</th>
      <th>Name</th>
      <th>Sector</th>
      <th>Industry</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>001040</td>
      <td>CJ</td>
      <td>기타 금융업</td>
      <td>지주회사</td>
    </tr>
    <tr>
      <th>1</th>
      <td>011150</td>
      <td>CJ씨푸드</td>
      <td>기타 식품 제조업</td>
      <td>수산물(어묵,맛살)가공품 도매,원양수산업,수출입</td>
    </tr>
    <tr>
      <th>2</th>
      <td>082740</td>
      <td>HSD엔진</td>
      <td>일반 목적용 기계 제조업</td>
      <td>대형선박용엔진,내연발전엔진</td>
    </tr>
    <tr>
      <th>3</th>
      <td>001390</td>
      <td>KG케미칼</td>
      <td>기초 화학물질 제조업</td>
      <td>콘크리트혼화제, 비료, 친환경농자재, 수처리제</td>
    </tr>
    <tr>
      <th>4</th>
      <td>010060</td>
      <td>OCI</td>
      <td>기초 화학물질 제조업</td>
      <td>타르제품,카본블랙,무수프탈산,농약원제,석탄화학제품,정밀화학제품,플라스틱창호재 제조,판매</td>
    </tr>
  </tbody>
</table>
</div>




```python
len(df_krx)
```
```
2258
```



```python
import FinanceDataReader as fdr

# S&P 500 종목 전체
df_spx = fdr.StockListing('S&P500')
df_spx.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Symbol</th>
      <th>Name</th>
      <th>Sector</th>
      <th>Industry</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>MMM</td>
      <td>3M Company</td>
      <td>Industrials</td>
      <td>Industrial Conglomerates</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ABT</td>
      <td>Abbott Laboratories</td>
      <td>Health Care</td>
      <td>Health Care Equipment</td>
    </tr>
    <tr>
      <th>2</th>
      <td>ABBV</td>
      <td>AbbVie Inc.</td>
      <td>Health Care</td>
      <td>Pharmaceuticals</td>
    </tr>
    <tr>
      <th>3</th>
      <td>ABMD</td>
      <td>ABIOMED Inc</td>
      <td>Health Care</td>
      <td>Health Care Equipment</td>
    </tr>
    <tr>
      <th>4</th>
      <td>ACN</td>
      <td>Accenture plc</td>
      <td>Information Technology</td>
      <td>IT Consulting &amp; Other Services</td>
    </tr>
  </tbody>
</table>
</div>


```python
len(df_spx)
```
```
505
```

# ETF 종목 리스트
국가(country)별 ETF 종목 리스트를 가져온다.
지원하는 국가는 다음과 같으며 기본값은 'KR'(한국)이다.

* 'KR': 한국 (기본값)
* 'US': 미국
* 'CN': 중국
* 'HK': 홍콩
* 'JP': 일본
* 'UK': 영국
* 'FR': 프랑스

```python
df_etf = fdr.EtfListing('KR')
df_etf.head(10)
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Symbol</th>
      <th>Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>069500</td>
      <td>KODEX 200</td>
    </tr>
    <tr>
      <th>1</th>
      <td>102110</td>
      <td>TIGER 200</td>
    </tr>
    <tr>
      <th>2</th>
      <td>122630</td>
      <td>KODEX 레버리지</td>
    </tr>
    <tr>
      <th>3</th>
      <td>153130</td>
      <td>KODEX 단기채권</td>
    </tr>
    <tr>
      <th>4</th>
      <td>148020</td>
      <td>KBSTAR 200</td>
    </tr>
    <tr>
      <th>5</th>
      <td>233740</td>
      <td>KODEX 코스닥150 레버리지</td>
    </tr>
    <tr>
      <th>6</th>
      <td>273130</td>
      <td>KODEX 종합채권(AA-이상)액티브</td>
    </tr>
    <tr>
      <th>7</th>
      <td>102780</td>
      <td>KODEX 삼성그룹</td>
    </tr>
    <tr>
      <th>8</th>
      <td>278530</td>
      <td>KODEX 200TR</td>
    </tr>
    <tr>
      <th>9</th>
      <td>214980</td>
      <td>KODEX 단기채권PLUS</td>
    </tr>
  </tbody>
</table>
</div>

현재 한국에 상장된 ETF 종목은 모두 436종목 이다. 

```python
len(df_etf)
```
```
436
```


# 가격 데이터 - 국내주식
단축 코드(6자리)를 사용.

* 코스피 종목: 068270(셀트리온), 005380(현대차)  등
* 코스닥 종목: 215600(신라젠), 151910(나노스) 등


```python
import FinanceDataReader as fdr

# 신라젠, 2018년
df = fdr.DataReader('215600', '2018-01-01')
df.head(10)
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Date</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Change</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-01-02</th>
      <td>2018-01-02</td>
      <td>95900</td>
      <td>104000</td>
      <td>93300</td>
      <td>102500</td>
      <td>6824281</td>
      <td>0.096257</td>
    </tr>
    <tr>
      <th>2018-01-03</th>
      <td>2018-01-03</td>
      <td>102600</td>
      <td>104900</td>
      <td>99500</td>
      <td>103000</td>
      <td>4760150</td>
      <td>0.004878</td>
    </tr>
    <tr>
      <th>2018-01-04</th>
      <td>2018-01-04</td>
      <td>102600</td>
      <td>104000</td>
      <td>92200</td>
      <td>92200</td>
      <td>6538665</td>
      <td>-0.104854</td>
    </tr>
    <tr>
      <th>2018-01-05</th>
      <td>2018-01-05</td>
      <td>85800</td>
      <td>101200</td>
      <td>85700</td>
      <td>100000</td>
      <td>8318372</td>
      <td>0.084599</td>
    </tr>
    <tr>
      <th>2018-01-08</th>
      <td>2018-01-08</td>
      <td>98000</td>
      <td>98400</td>
      <td>92500</td>
      <td>93800</td>
      <td>6352776</td>
      <td>-0.062000</td>
    </tr>
    <tr>
      <th>2018-01-09</th>
      <td>2018-01-09</td>
      <td>96500</td>
      <td>119200</td>
      <td>93800</td>
      <td>109000</td>
      <td>12734902</td>
      <td>0.162047</td>
    </tr>
    <tr>
      <th>2018-01-10</th>
      <td>2018-01-10</td>
      <td>105000</td>
      <td>107300</td>
      <td>97800</td>
      <td>98000</td>
      <td>6588397</td>
      <td>-0.100917</td>
    </tr>
    <tr>
      <th>2018-01-11</th>
      <td>2018-01-11</td>
      <td>97600</td>
      <td>100600</td>
      <td>95200</td>
      <td>96700</td>
      <td>4115386</td>
      <td>-0.013265</td>
    </tr>
    <tr>
      <th>2018-01-12</th>
      <td>2018-01-12</td>
      <td>99800</td>
      <td>103300</td>
      <td>97100</td>
      <td>98100</td>
      <td>6806596</td>
      <td>0.014478</td>
    </tr>
    <tr>
      <th>2018-01-15</th>
      <td>2018-01-15</td>
      <td>101400</td>
      <td>107500</td>
      <td>99000</td>
      <td>103900</td>
      <td>7308122</td>
      <td>0.059123</td>
    </tr>
  </tbody>
</table>
</div>


```python
import FinanceDataReader as fdr

# 셀트리온, 2017년~현재
df = fdr.DataReader('068270', '2017-01-01')
df['Close'].plot()
```
![png](https://i.imgur.com/rVkKnn7.png)

# 가격 데이터 - 미국 주식
티커를 사용. 예를 들어, 'AAPL'(애플), 'AMZN'(아마존), 'GOOG'(구글)


```python
import FinanceDataReader as fdr

# 애플(AAPL), 2018-01-01 ~ 2018-03-30
df = fdr.DataReader('AAPL', '2018-01-01', '2018-03-30')
df.tail()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Close</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Volume</th>
      <th>Change</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-03-23</th>
      <td>164.94</td>
      <td>168.39</td>
      <td>169.92</td>
      <td>164.94</td>
      <td>41030000.0</td>
      <td>-0.0232</td>
    </tr>
    <tr>
      <th>2018-03-26</th>
      <td>172.77</td>
      <td>168.07</td>
      <td>173.10</td>
      <td>166.44</td>
      <td>37540000.0</td>
      <td>0.0475</td>
    </tr>
    <tr>
      <th>2018-03-27</th>
      <td>168.34</td>
      <td>173.68</td>
      <td>175.15</td>
      <td>166.92</td>
      <td>40920000.0</td>
      <td>-0.0256</td>
    </tr>
    <tr>
      <th>2018-03-28</th>
      <td>166.48</td>
      <td>167.25</td>
      <td>170.02</td>
      <td>165.19</td>
      <td>41670000.0</td>
      <td>-0.0110</td>
    </tr>
    <tr>
      <th>2018-03-29</th>
      <td>167.78</td>
      <td>167.81</td>
      <td>171.75</td>
      <td>166.90</td>
      <td>38400000.0</td>
      <td>0.0078</td>
    </tr>
  </tbody>
</table>
</div>


```python
import FinanceDataReader as fdr

# 애플(AAPL), 2017년
df = fdr.DataReader('AAPL', '2017')
df['Close'].plot()
```

![png](https://i.imgur.com/GD4fGlr.png)


```python
import FinanceDataReader as fdr

# 아마존(AMZN), 2010~현재
df = fdr.DataReader('AMZN', '2010')
df['Close'].plot()
```

![png](https://i.imgur.com/P52H3DT.png)


# 한국 지수
심볼 | 설명
---------- | ---------------
KS11 | KOSPI 지수
KQ11 | KOSDAQ 지수
KS50 | KOSPI 50 지수
KS100 | KOSPI 100 지수
KS200 | KOSPI 200 지수
KRX100 | KRX 100 


# 미국 지수
심볼 | 설명
---------- | ---------------
DJI | 다우존스 지수
IXIC | 나스닥 지수
US500 | S&P 500 지수
VIX | S&P 500 VIX

※ DJI, IXIC, US500 가 미국 3대 지수

# 국가별 주요 지수
심볼 | 설명
---------- | ---------------
JP225 | 닛케이 225 선물
STOXX50 | 유렵 STOXX 50
HSI | 항셍 (홍콩)
CSI300 | CSI 300 (중국)
SSEC |  상해 종합
UK100 | 영국 FTSE
DE30 | 독일 DAX 30
FCHI | 프랑스 CAC 40


```python
import FinanceDataReader as fdr

# KS11 (KOSPI 지수), 2015년~현재
df = fdr.DataReader('KS11', '2015')
df['Close'].plot()
```

![png](https://i.imgur.com/Up3WW6Z.png)


```python
# 다우지수, 2015년~현재

df = fdr.DataReader('DJI', '2015')
df['Close'].plot()
```
![png](https://i.imgur.com/ow6Zuut.png)



```python
# DAX, 2015년~현재

df = fdr.DataReader('DE30', '2015')
df['Close'].plot()
```

![png](https://i.imgur.com/ZaaZP9a.png)


# 환율

심볼 | 설명
---------- | ---------------
USD/KRW | 달러당 원화 환율
USD/EUR | 달러당 유로화 환율
USD/JPY | 달러당 엔화 환율
CNY/KRW | 위엔화 원화 환율
EUR/USD	| 유로화 달러 환율
USD/JPY | 달러 엔화 환율
JPY/KRW	| 엔화 원화 환율
AUD/USD	| 오스트레일리아 달러 환율
EUR/JPY	| 유로화 엔화 환율
USD/RUB	| 달러 루블화        


```python
import FinanceDataReader as fdr

# 원달러 환율, 1995년~현재
df = fdr.DataReader('USD/KRW', '1995')
df['Close'].plot()
```
![png](https://i.imgur.com/FoLpAZ1.png)



```python
# 위엔화 환율, 1995년~현재

df = fdr.DataReader('CNY/KRW', '1995')
df['Close'].plot()
```

![png](https://i.imgur.com/eomGlY8.png)


# 상품선물

심볼 | 설명
---------- | ---------------
NG | 천연가스 선물 (NYMEX)
GC | 금 선물 (COMEX)
SI | 은 선물 (COMEX)
HG | 구리 선물 (COMEX)
CL  | WTI유 선물 (NYMEX)


```python
import FinanceDataReader as fdr

# 천연가스 선물 (NYMEX)
df = fdr.DataReader('NG', '2018')
df.tail()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Close</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Volume</th>
      <th>Change</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-12-19</th>
      <td>3.726</td>
      <td>3.839</td>
      <td>3.893</td>
      <td>3.563</td>
      <td>136940.0</td>
      <td>-0.0292</td>
    </tr>
    <tr>
      <th>2018-12-20</th>
      <td>3.583</td>
      <td>3.732</td>
      <td>3.938</td>
      <td>3.572</td>
      <td>151310.0</td>
      <td>-0.0384</td>
    </tr>
    <tr>
      <th>2018-12-21</th>
      <td>3.816</td>
      <td>3.681</td>
      <td>3.829</td>
      <td>3.595</td>
      <td>99260.0</td>
      <td>0.0650</td>
    </tr>
    <tr>
      <th>2018-12-23</th>
      <td>3.735</td>
      <td>3.686</td>
      <td>3.736</td>
      <td>3.677</td>
      <td>0.0</td>
      <td>-0.0212</td>
    </tr>
    <tr>
      <th>2018-12-24</th>
      <td>3.424</td>
      <td>3.734</td>
      <td>3.760</td>
      <td>3.412</td>
      <td>0.0</td>
      <td>-0.0833</td>
    </tr>
  </tbody>
</table>
</div>


```python
import FinanceDataReader as fdr

# WTI유 선물 (NYMEX)
df = fdr.DataReader('CL', '2018')
df.tail()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Close</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Volume</th>
      <th>Change</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-12-19</th>
      <td>47.20</td>
      <td>45.93</td>
      <td>48.00</td>
      <td>45.93</td>
      <td>37160.0</td>
      <td>0.0208</td>
    </tr>
    <tr>
      <th>2018-12-20</th>
      <td>45.88</td>
      <td>47.39</td>
      <td>47.51</td>
      <td>45.67</td>
      <td>794130.0</td>
      <td>-0.0280</td>
    </tr>
    <tr>
      <th>2018-12-21</th>
      <td>45.59</td>
      <td>46.25</td>
      <td>46.77</td>
      <td>45.13</td>
      <td>694000.0</td>
      <td>-0.0063</td>
    </tr>
    <tr>
      <th>2018-12-23</th>
      <td>45.59</td>
      <td>45.45</td>
      <td>45.73</td>
      <td>45.45</td>
      <td>0.0</td>
      <td>0.0000</td>
    </tr>
    <tr>
      <th>2018-12-24</th>
      <td>42.70</td>
      <td>45.60</td>
      <td>46.22</td>
      <td>42.41</td>
      <td>0.0</td>
      <td>-0.0634</td>
    </tr>
  </tbody>
</table>
</div>



# 채권
### 한국
* 'KR\[년도\]YT=RR' 형식으로 조합 (가능 년도=1,2,3,4,5,10,20,30,50)

심볼 | 설명
---------- | ---------------
KR1YT=RR | 1년만기 한국 국채 수익률
KR3YT=RR | 1년만기 한국 국채 수익률
KR5YT=RR | 5년만기 한국 국채 수익률
KR10YT=RR | 10년만기 한국 국채 수익률

### 미국
* 'US\[개월\]MT=RR' 형식으로 조합 (가능 개월=1,3,6)
* 'US\[년도\]YT=RR' 형식으로 조합 (가능 년도=1,2,3,4,5,7,10,30)

심볼 | 설명
---------- | ---------------
US1MT=X | 1개월 미국 국채 수익률
US6MT=X | 6개월 미국 국채 수익률
US1YT=X | 1년만기 미국 국채 수익률
US5YT=X | 5년만기 미국 국채 수익률
US10YT=X | 10년만기 미국 국채 수익률
US30YT=X | 30년만기 미국 국채 수익률




```python
import FinanceDataReader as fdr

# 10년만기 미국채 수익률
df = fdr.DataReader('US10YT=X', '2018')
df.tail()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Close</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Change</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-12-19</th>
      <td>2.762</td>
      <td>2.819</td>
      <td>2.861</td>
      <td>2.750</td>
      <td>-0.0216</td>
    </tr>
    <tr>
      <th>2018-12-20</th>
      <td>2.808</td>
      <td>2.767</td>
      <td>2.814</td>
      <td>2.748</td>
      <td>0.0167</td>
    </tr>
    <tr>
      <th>2018-12-21</th>
      <td>2.788</td>
      <td>2.801</td>
      <td>2.810</td>
      <td>2.781</td>
      <td>-0.0071</td>
    </tr>
    <tr>
      <th>2018-12-23</th>
      <td>2.788</td>
      <td>2.788</td>
      <td>2.788</td>
      <td>2.788</td>
      <td>0.0000</td>
    </tr>
    <tr>
      <th>2018-12-24</th>
      <td>2.737</td>
      <td>2.799</td>
      <td>2.801</td>
      <td>2.737</td>
      <td>-0.0186</td>
    </tr>
  </tbody>
</table>
</div>



#  암호화폐 가격 (KRW)
암호 화폐 원화 가격 (빗썸)

심볼 | 설명
---------- | ---------------
BTC/KRW | 비트코인 원화 가격
ETH/KRW | 이더리움 원화 가격
XRP/KRW | 리플 원화 가격
BCH/KRW | 비트코인 캐시 원화 가격
EOS/KRW | 이오스 원화 가격
LTC/KRW |  라이트 코인 원화 가격
XLM/KRW | 스텔라 원화 가격

#  암호화폐 가격 (UDS)
암호 화폐 달러화 가격 (Bitfinex)

심볼 | 설명
---------- | ---------------
BTC/USD | 비트코인 달러 가격
ETH/USD | 이더리움 달러 가격
XRP/USD | 리플 달러 가격
BCH/USD | 비트코인 캐시 달러 가격
EOS/USD | 이오스 달러 가격
LTC/USD |  라이트 코인 달러 가격
XLM/USD | 스텔라 달러 가격 


```python
import FinanceDataReader as fdr

# 비트코인 원화 가격 (빗썸), 2016년~현재
df = fdr.DataReader('BTC/KRW', '2016')
df['Close'].plot()
```


![png](https://i.imgur.com/aXrGCG2.png)



```python
import FinanceDataReader as fdr

# 비트코인 USD 가격
df = fdr.DataReader('BTC/USD', '2016')
df['Close'].plot()
```

![png](https://i.imgur.com/fLcg4Nn.png)

