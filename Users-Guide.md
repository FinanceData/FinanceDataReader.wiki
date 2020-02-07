
# FinanceDataReader 사용자 안내서

<img src="https://i.imgur.com/r0YE5Xs.png"> 

`FinanceDataReader`는 한국, 미국 글로벌 시장의 금융상품 가격 데이터(주식, 지수, 환율, 선물 등)와 종목 리스팅 등 금융 데이터 수집과 분석을 위한 오픈소스 라이브러리 입니다.

#### 2018-2020 [FinanceData.KR](http://financedata.kr) | [facebook.com/financedata](http://facebook.com/financedata)


```python
#  차트 설정
%matplotlib inline
import matplotlib.pyplot as plt

plt.rcParams["font.family"] = 'nanummyeongjo'
plt.rcParams["figure.figsize"] = (14,4)
plt.rcParams['lines.linewidth'] = 2
plt.rcParams["axes.grid"] = True
```

# 개요
금융투자 데이터를 다루는데 가장 기본이 되는 데이터는 거래소별 전체 종목 코드와 가격 데이터입니다. 
`FinanceDataReader`는 금융 데이터에 관심이 많은 개인, 금융투자 종사자 혹은 개인투자자를 위해 만들어진 오픈소스 라이브러리 입니다.
다양한 데이터 소스로 부터 가격 데이터를 손쉽게 가져오기 위한 목적으로 만들어졌으며 백테스트, 가격 분석, 시장 모니터링 등에 사용할 수 있습니다. 

다음과 같은 데이터를 손쉽게 가져올 수 있습니다.

### 종목 코드
* 거래소별 전체 종목 리스트: 'KRX' ('KOSPI', 'KODAQ', 'KONEX'), 'NASDAQ', 'NYSE', 'AMEX' and 'S&P500'
* 한국거래소(KRX) 상장폐지종목 리스트: 'KRX-DELISTING'

### 가격 데이터
* 국내주식 가격 데이터: '005930'(삼성전자), '091990'(셀트리온헬스케어) 등
* 해외주식 가격 데이터: 'AAPL'(애플), 'AMZN'(아마존), 'GOOG'(구글) 등
* 국내 상장폐지 종목 과거 가격 데이터
* 시장별 종목 가격 데이터: 'KRX'(한국거래소), 'NASDAQ'(나스닥), 'NYSE'(뉴욕증권거래소), 
'AMEX'(미국증권거래소), 'SSE'(상해), 'SZSE'(심천), 'HKEX'(홍콩), 'TSE'(도쿄)
* ETF 종목 리스트: 국가별('KR', 'US', 'JP' 등) 
* 각종 지수: 'KS11'(코스피지수), 'KQ11'(코스닥지수), 'DJI'(다우지수), 'IXIC'(나스닥 지수), 'US500'(S&P 5000)
* 환율 데이터: 'USD/KRX' (원달러 환율), 'USD/EUR'(달러당 유로화 환율), 'CNY/KRW': 위엔화 원화 환율
* 암호화폐 가격: 'BTC/USD' (비트코인 달러 가격, Bitfinex), 'BTC/KRW' (비트코인 원화 가격, 빗썸)

# 설치

새로 설치
```bash
pip install finance-datareader
```

업데이트 (이미 설치하신 분이 최신 버전을 설치하시려면)
```bash
pip install -U finance-datareader
```

# 사용


```python
import FinanceDataReader as fdr

fdr.__version__
```




    '0.9.1'



# 거래소별 상장 종목 리스트
종목 데이터 전체를 얻기 위해 사용할 수 있는 거래소 심볼은 다음과 같습니다.

### 한국

심볼 | 거래소
--------|---------
`KRX` | KRX 종목 전체
`KOSPI` | KOSPI 종목   
`KOSDAQ`  | KOSDAQ 종목 
`KONEX`  | KONEX 종목
`KRX-DELISTING` | KRX상장폐지종목

※ KRX는 KOSPI,KOSDAQ,KONEX 모두 포함합니다.

### 미국
심볼 | 거래소 |
--------|---------
`NASDAQ` | 나스닥 종목 
`NYSE`  |뉴욕 증권거래소 종목	 
`AMEX`  | AMEX 종목  
`S&P500` | S&P 500 종목 





```python
import FinanceDataReader as fdr

# 한국거래소 상장종목 전체
krx = fdr.StockListing('KRX')
krx.head()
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
      <td>155660</td>
      <td>DSR</td>
      <td>1차 비철금속 제조업</td>
      <td>합섬섬유로프</td>
    </tr>
    <tr>
      <th>1</th>
      <td>001250</td>
      <td>GS글로벌</td>
      <td>상품 종합 도매업</td>
      <td>수출입업(시멘트,철강금속,전기전자,섬유,기계화학),상품중개,광업,채석업/하수처리 서...</td>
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
      <td>011070</td>
      <td>LG이노텍</td>
      <td>전자부품 제조업</td>
      <td>기타 전자부품 제조업</td>
    </tr>
    <tr>
      <th>4</th>
      <td>010120</td>
      <td>LS산전</td>
      <td>전동기, 발전기 및 전기 변환 · 공급 · 제어 장치 제조업</td>
      <td>고압기기,저압기기,변압기,배전반,PLC,인버터,빌딩설비,공조기,건축배관,자동화기기 ...</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 한국거래소(KRX)의 전체 상장종목 수
len(krx)
```




    2355




```python
import FinanceDataReader as fdr

# S&P 500 종목 전체
sp500 = fdr.StockListing('S&P500')
sp500.head()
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
# S&P500의 종목수: S&P500 종목수는 500개가 아니라 2개의 클래스를 가진 종목들이 있어서 505개 입니다.
len(sp500)
```




    505



# ETF 종목 리스트
국가별 ETF 종목 리스트를 가져옵니다.
지원하는 국가는 다음과 같으며 지정하지 않는 경우 기본값은 'KR'(한국) 입니다.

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
      <td>278540</td>
      <td>KODEX MSCI Korea TR</td>
    </tr>
    <tr>
      <th>4</th>
      <td>102780</td>
      <td>KODEX 삼성그룹</td>
    </tr>
    <tr>
      <th>5</th>
      <td>148020</td>
      <td>KBSTAR 200</td>
    </tr>
    <tr>
      <th>6</th>
      <td>278530</td>
      <td>KODEX 200TR</td>
    </tr>
    <tr>
      <th>7</th>
      <td>310970</td>
      <td>TIGER MSCI Korea TR</td>
    </tr>
    <tr>
      <th>8</th>
      <td>153130</td>
      <td>KODEX 단기채권</td>
    </tr>
    <tr>
      <th>9</th>
      <td>273130</td>
      <td>KODEX 종합채권(AA-이상)액티브</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 현재 한국에 상장된 ETF 종목은 모두 451종목 입니다.
len(df_etf)
```




    451



# 가격 데이터 - 국내주식
국내 주식의 가격 데이터는 모두 단축 코드(6자리)를 사용하여 조회합니다. 가격 데이터는 모두 수정가격(Adjusted Price)입니다.

* 코스피 종목: 068270(셀트리온), 005380(현대차)  등
* 코스닥 종목: 215600(신라젠), 151910(나노스) 등


```python
import FinanceDataReader as fdr

# 신라젠(215600), 2018년
df = fdr.DataReader('215600', '2018-01-01') # 2018-01-01 ~ 현재
df.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2018-01-02</th>
      <td>95900</td>
      <td>104000</td>
      <td>93300</td>
      <td>102500</td>
      <td>6824281</td>
      <td>0.096257</td>
    </tr>
    <tr>
      <th>2018-01-03</th>
      <td>102600</td>
      <td>104900</td>
      <td>99500</td>
      <td>103000</td>
      <td>4760150</td>
      <td>0.004878</td>
    </tr>
    <tr>
      <th>2018-01-04</th>
      <td>102600</td>
      <td>104000</td>
      <td>92200</td>
      <td>92200</td>
      <td>6538665</td>
      <td>-0.104854</td>
    </tr>
    <tr>
      <th>2018-01-05</th>
      <td>85800</td>
      <td>101200</td>
      <td>85700</td>
      <td>100000</td>
      <td>8318372</td>
      <td>0.084599</td>
    </tr>
    <tr>
      <th>2018-01-08</th>
      <td>98000</td>
      <td>98400</td>
      <td>92500</td>
      <td>93800</td>
      <td>6352776</td>
      <td>-0.062000</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.tail()
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2020-02-03</th>
      <td>12600</td>
      <td>13400</td>
      <td>12450</td>
      <td>13150</td>
      <td>2577917</td>
      <td>0.011538</td>
    </tr>
    <tr>
      <th>2020-02-04</th>
      <td>13250</td>
      <td>13750</td>
      <td>13200</td>
      <td>13650</td>
      <td>1739670</td>
      <td>0.038023</td>
    </tr>
    <tr>
      <th>2020-02-05</th>
      <td>13750</td>
      <td>14050</td>
      <td>11600</td>
      <td>12450</td>
      <td>5292116</td>
      <td>-0.087912</td>
    </tr>
    <tr>
      <th>2020-02-06</th>
      <td>12000</td>
      <td>12900</td>
      <td>11650</td>
      <td>12650</td>
      <td>5028799</td>
      <td>0.016064</td>
    </tr>
    <tr>
      <th>2020-02-07</th>
      <td>12700</td>
      <td>14800</td>
      <td>12300</td>
      <td>13050</td>
      <td>12577686</td>
      <td>0.031621</td>
    </tr>
  </tbody>
</table>
</div>




```python
import FinanceDataReader as fdr

# 셀트리온, 2017-01-01 ~ 현재
df = fdr.DataReader('068270', '2017-01-01')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0ba82dd2d0>




![png](https://i.imgur.com/R4IF2MM.png)


# 가격 데이터 - 미국 주식


```python
import FinanceDataReader as fdr

# 애플(AAPL), 2018-01-01 ~ 2018-03-30
df = fdr.DataReader('AAPL', '2018-01-01', '2020-01-30')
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
      <th>2020-01-24</th>
      <td>318.31</td>
      <td>320.25</td>
      <td>323.33</td>
      <td>317.52</td>
      <td>36630000.0</td>
      <td>-0.0029</td>
    </tr>
    <tr>
      <th>2020-01-27</th>
      <td>308.95</td>
      <td>310.06</td>
      <td>311.77</td>
      <td>304.88</td>
      <td>40490000.0</td>
      <td>-0.0294</td>
    </tr>
    <tr>
      <th>2020-01-28</th>
      <td>317.69</td>
      <td>312.60</td>
      <td>318.40</td>
      <td>312.19</td>
      <td>40560000.0</td>
      <td>0.0283</td>
    </tr>
    <tr>
      <th>2020-01-29</th>
      <td>324.34</td>
      <td>324.45</td>
      <td>327.85</td>
      <td>321.38</td>
      <td>54150000.0</td>
      <td>0.0209</td>
    </tr>
    <tr>
      <th>2020-01-30</th>
      <td>323.87</td>
      <td>320.54</td>
      <td>324.09</td>
      <td>318.75</td>
      <td>31690000.0</td>
      <td>-0.0014</td>
    </tr>
  </tbody>
</table>
</div>




```python
import FinanceDataReader as fdr

# 애플(AAPL), 2017-01-01 ~ 현재
df = fdr.DataReader('AAPL', '2017')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9f1777d0>




![png](https://i.imgur.com/BaN3lpz.png)



```python
import FinanceDataReader as fdr

# 아마존(AMZN), 2010-01-01 ~ 현재
df = fdr.DataReader('AMZN', '2010')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0ba83afc10>




![png](https://i.imgur.com/dplguz0.png)



```python
# 기간에 상관없이 데이터를 읽어 옵니다 ('F'포드, 1980-01-01 ~ 2020-12-31, 40년 데이터)
import FinanceDataReader as fdr

df = fdr.DataReader('F', '1980-01-01', '2020-12-31')
len(df)
```




    10060




```python
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e930b10>




![png](https://i.imgur.com/B1PPZkZ.png)


# ETF 종목 가격
개별 ETF 종목의 가격도 DataReader() 함수를 사용하여 다음과 같이 가져올 수 있습니다.


```python
# 069500 KODEX 200
df = fdr.DataReader('069500', '2019-01-01')
df.head(10)
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2019-01-02</th>
      <td>26173</td>
      <td>26212</td>
      <td>25591</td>
      <td>25677</td>
      <td>4795980</td>
      <td>-0.011625</td>
    </tr>
    <tr>
      <th>2019-01-03</th>
      <td>25670</td>
      <td>25700</td>
      <td>25397</td>
      <td>25428</td>
      <td>5649255</td>
      <td>-0.009697</td>
    </tr>
    <tr>
      <th>2019-01-04</th>
      <td>25416</td>
      <td>25655</td>
      <td>25347</td>
      <td>25623</td>
      <td>10281475</td>
      <td>0.007669</td>
    </tr>
    <tr>
      <th>2019-01-07</th>
      <td>25944</td>
      <td>26178</td>
      <td>25929</td>
      <td>25989</td>
      <td>5700324</td>
      <td>0.014284</td>
    </tr>
    <tr>
      <th>2019-01-08</th>
      <td>25998</td>
      <td>26076</td>
      <td>25802</td>
      <td>25819</td>
      <td>4670564</td>
      <td>-0.006541</td>
    </tr>
    <tr>
      <th>2019-01-09</th>
      <td>25924</td>
      <td>26432</td>
      <td>25924</td>
      <td>26351</td>
      <td>5263421</td>
      <td>0.020605</td>
    </tr>
    <tr>
      <th>2019-01-10</th>
      <td>26373</td>
      <td>26496</td>
      <td>26271</td>
      <td>26341</td>
      <td>5924713</td>
      <td>-0.000379</td>
    </tr>
    <tr>
      <th>2019-01-11</th>
      <td>26452</td>
      <td>26579</td>
      <td>26364</td>
      <td>26503</td>
      <td>5054162</td>
      <td>0.006150</td>
    </tr>
    <tr>
      <th>2019-01-14</th>
      <td>26447</td>
      <td>26477</td>
      <td>26246</td>
      <td>26274</td>
      <td>3546372</td>
      <td>-0.008641</td>
    </tr>
    <tr>
      <th>2019-01-15</th>
      <td>26368</td>
      <td>26813</td>
      <td>26354</td>
      <td>26801</td>
      <td>4744723</td>
      <td>0.020058</td>
    </tr>
  </tbody>
</table>
</div>




```python
# SPDR S&P 500 ETF
df = fdr.DataReader('SPY', '2019-01-01', '2019-06-30')
df.head(10)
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
      <th>2019-01-02</th>
      <td>250.18</td>
      <td>245.98</td>
      <td>251.21</td>
      <td>245.95</td>
      <td>126930000.0</td>
      <td>0.0010</td>
    </tr>
    <tr>
      <th>2019-01-03</th>
      <td>244.21</td>
      <td>248.23</td>
      <td>248.57</td>
      <td>243.67</td>
      <td>144140000.0</td>
      <td>-0.0239</td>
    </tr>
    <tr>
      <th>2019-01-04</th>
      <td>252.39</td>
      <td>247.59</td>
      <td>253.11</td>
      <td>247.17</td>
      <td>142630000.0</td>
      <td>0.0335</td>
    </tr>
    <tr>
      <th>2019-01-07</th>
      <td>254.38</td>
      <td>252.69</td>
      <td>255.95</td>
      <td>251.69</td>
      <td>103140000.0</td>
      <td>0.0079</td>
    </tr>
    <tr>
      <th>2019-01-08</th>
      <td>256.77</td>
      <td>256.82</td>
      <td>257.31</td>
      <td>254.00</td>
      <td>102510000.0</td>
      <td>0.0094</td>
    </tr>
    <tr>
      <th>2019-01-09</th>
      <td>257.97</td>
      <td>257.56</td>
      <td>258.91</td>
      <td>256.19</td>
      <td>95010000.0</td>
      <td>0.0047</td>
    </tr>
    <tr>
      <th>2019-01-10</th>
      <td>258.88</td>
      <td>256.26</td>
      <td>259.16</td>
      <td>255.50</td>
      <td>96820000.0</td>
      <td>0.0035</td>
    </tr>
    <tr>
      <th>2019-01-11</th>
      <td>258.98</td>
      <td>257.68</td>
      <td>259.01</td>
      <td>257.03</td>
      <td>73860000.0</td>
      <td>0.0004</td>
    </tr>
    <tr>
      <th>2019-01-14</th>
      <td>257.40</td>
      <td>256.86</td>
      <td>258.30</td>
      <td>256.41</td>
      <td>70910000.0</td>
      <td>-0.0061</td>
    </tr>
    <tr>
      <th>2019-01-15</th>
      <td>260.35</td>
      <td>257.82</td>
      <td>260.70</td>
      <td>257.81</td>
      <td>85210000.0</td>
      <td>0.0115</td>
    </tr>
  </tbody>
</table>
</div>



# 거래소 지정하여 조회하기

FinanceDataReader는 종목코드(symbol)가 숫자로만 구성된 경우 한국거래소(KRX)시장을, 영문으로 되어 있는 경우 미국시장(NYSE, NASDAQ, AMEX)의 종목을 우선 검색합니다.

한국과 미국을 제외한 국가의 종목을 조회할 경우에는 명시적으로 거래소(exchange)를 지정하여 사용하세요. 

한국, 중국, 홍콩, 일본 등은 종목 코드가 숫자로 되어 있습니다. 종목코드가 국가간(거래소)에 겹칠 수 있습니다.
예를 들어, 한국거래소(KRX)의 두산(000150)과 심천거래소(SZSE)에서 Yihua Healthcare(000150)는 종목 코드가 동일합니다.

이런 경우는 다음과 같이 명시적으로 거래소(exchange)를 지정하여 조회 합니다.

```python
# 두산(000150) 한국거래소(KRX)) 
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30') # KRX 두산(000150)
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='KRX') # KRX 두산(000150)

# Yihua Healthcare(000150) 심천거래소(SZSE)
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='SZSE') # SZSE
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='심천') # SZSE
```

exchange 옵션에 지정할 수 있는 거래소는 다음과 같습니다.

```
'KRX'(한국거래소), 'NASDAQ'(나스닥), 'NYSE'(뉴욕증권거래소), 'AMEX'(미국증권거래소), 'SSE'(상해), 'SZSE'(심천), 'HKEX'(홍콩), 'TSE'(도쿄)
```


```python
# 홍콩거래소(HKEX) 7500: CSOP Hang Seng Index Daily (-2x) Inverse
df = fdr.DataReader('7500', '2019-01-01', '2019-06-30', exchange='HKEX')
df.head()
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
      <th>2019-05-29</th>
      <td>7.22</td>
      <td>7.24</td>
      <td>7.25</td>
      <td>7.12</td>
      <td>29560000.0</td>
      <td>0.0112</td>
    </tr>
    <tr>
      <th>2019-05-30</th>
      <td>7.27</td>
      <td>7.22</td>
      <td>7.33</td>
      <td>7.17</td>
      <td>24100000.0</td>
      <td>0.0069</td>
    </tr>
    <tr>
      <th>2019-05-31</th>
      <td>7.40</td>
      <td>7.32</td>
      <td>7.41</td>
      <td>7.25</td>
      <td>27730000.0</td>
      <td>0.0179</td>
    </tr>
    <tr>
      <th>2019-06-03</th>
      <td>7.41</td>
      <td>7.50</td>
      <td>7.50</td>
      <td>7.34</td>
      <td>37710000.0</td>
      <td>0.0014</td>
    </tr>
    <tr>
      <th>2019-06-04</th>
      <td>7.46</td>
      <td>7.37</td>
      <td>7.51</td>
      <td>7.36</td>
      <td>21010000.0</td>
      <td>0.0067</td>
    </tr>
  </tbody>
</table>
</div>



# 지수(index) 조회
지수를 심볼(symbol)을 지정하여 다양한 지수를 조회할 수 있습니다. 반환형식은 개별 종목과 동일합니다.

### 한국 지수
심볼 | 설명
---------- | ---------------
KS11 | KOSPI 지수
KQ11 | KOSDAQ 지수
KS50 | KOSPI 50 지수
KS100 | KOSPI 100 지수
KS200 | KOSPI 200 지수
KRX100 | KRX 100 


### 미국 지수
심볼 | 설명
---------- | ---------------
DJI | 다우존스 지수
IXIC | 나스닥 지수
US500 | S&P 500 지수
VIX | S&P 500 VIX

※ DJI, IXIC, US500 가 미국 3대 지수

### 기타 국가별 주요 지수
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
df = fdr.DataReader('KS11', '2015-01-01')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e7b2e10>




![png](https://i.imgur.com/66xiLrx.png)



```python
# 다우지수, 2015년~현재

df = fdr.DataReader('DJI', '2015')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e78c9d0>




![png](https://i.imgur.com/PmF1qB7.png)



```python
# DAX, 2015년~현재

df = fdr.DataReader('DE30', '2015')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e897650>




![png](https://i.imgur.com/K3H7xUe.png)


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
df = fdr.DataReader('USD/KRW', '1995-01-01', '2020-12-31')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9eb6f1d0>




![png](https://i.imgur.com/BFJYIbw.png)



```python
# 위엔화 환율, 1995년~현재

df = fdr.DataReader('CNY/KRW', '1995')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e825410>




![png](https://i.imgur.com/uY8tAMx.png)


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
      <th>2020-02-03</th>
      <td>1.819</td>
      <td>1.852</td>
      <td>1.880</td>
      <td>1.814</td>
      <td>163790.0</td>
      <td>-0.0220</td>
    </tr>
    <tr>
      <th>2020-02-04</th>
      <td>1.872</td>
      <td>1.823</td>
      <td>1.888</td>
      <td>1.804</td>
      <td>184040.0</td>
      <td>0.0291</td>
    </tr>
    <tr>
      <th>2020-02-05</th>
      <td>1.861</td>
      <td>1.876</td>
      <td>1.884</td>
      <td>1.825</td>
      <td>195460.0</td>
      <td>-0.0059</td>
    </tr>
    <tr>
      <th>2020-02-06</th>
      <td>1.862</td>
      <td>1.865</td>
      <td>1.906</td>
      <td>1.832</td>
      <td>186210.0</td>
      <td>0.0005</td>
    </tr>
    <tr>
      <th>2020-02-07</th>
      <td>1.863</td>
      <td>1.869</td>
      <td>1.877</td>
      <td>1.843</td>
      <td>0.0</td>
      <td>0.0005</td>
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
      <th>2020-02-03</th>
      <td>50.11</td>
      <td>51.01</td>
      <td>51.97</td>
      <td>49.80</td>
      <td>876040.0</td>
      <td>-0.0184</td>
    </tr>
    <tr>
      <th>2020-02-04</th>
      <td>49.61</td>
      <td>49.94</td>
      <td>51.55</td>
      <td>49.31</td>
      <td>859360.0</td>
      <td>-0.0100</td>
    </tr>
    <tr>
      <th>2020-02-05</th>
      <td>50.75</td>
      <td>49.51</td>
      <td>51.88</td>
      <td>49.47</td>
      <td>887950.0</td>
      <td>0.0230</td>
    </tr>
    <tr>
      <th>2020-02-06</th>
      <td>50.95</td>
      <td>51.17</td>
      <td>52.20</td>
      <td>50.24</td>
      <td>750660.0</td>
      <td>0.0039</td>
    </tr>
    <tr>
      <th>2020-02-07</th>
      <td>50.91</td>
      <td>51.44</td>
      <td>51.45</td>
      <td>50.81</td>
      <td>0.0</td>
      <td>-0.0008</td>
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
      <th>2020-02-03</th>
      <td>1.526</td>
      <td>1.514</td>
      <td>1.575</td>
      <td>1.512</td>
      <td>0.0071</td>
    </tr>
    <tr>
      <th>2020-02-04</th>
      <td>1.603</td>
      <td>1.520</td>
      <td>1.618</td>
      <td>1.517</td>
      <td>0.0505</td>
    </tr>
    <tr>
      <th>2020-02-05</th>
      <td>1.649</td>
      <td>1.604</td>
      <td>1.661</td>
      <td>1.575</td>
      <td>0.0287</td>
    </tr>
    <tr>
      <th>2020-02-06</th>
      <td>1.644</td>
      <td>1.649</td>
      <td>1.684</td>
      <td>1.633</td>
      <td>-0.0030</td>
    </tr>
    <tr>
      <th>2020-02-07</th>
      <td>1.613</td>
      <td>1.649</td>
      <td>1.649</td>
      <td>1.609</td>
      <td>-0.0190</td>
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




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0b9e8f8e50>




![png](https://i.imgur.com/av9cfs6.png)



```python
import FinanceDataReader as fdr

# 비트코인 USD 가격
df = fdr.DataReader('BTC/USD', '2016')
df['Close'].plot()
```




    <matplotlib.axes._subplots.AxesSubplot at 0x7f0ba852f9d0>




![png](https://i.imgur.com/bTuXZ4O.png)


# 상장폐지 종목 조회
한국거래소(KRX)의 상장폐지 전체 종목 조회를 제공합니다.

```python
fdr.StockListing('KRX-DELISTING')
```

조회결과 컬럼의 내용은 다음과 같습니다.
* Symbol: 종목코드
* Name: 종목명
* DelistingDate: 상장폐지일
* Reason: 상장폐지 사유



```python
# KRX 상장폐지 종목 전체 리스트
krx_delisting = fdr.StockListing('KRX-DELISTING')
krx_delisting
```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Symbol</th>
      <th>Name</th>
      <th>DelistingDate</th>
      <th>Reason</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>077280</td>
      <td>한컴지엠디</td>
      <td>2020-01-16</td>
      <td>피흡수합병</td>
    </tr>
    <tr>
      <th>1</th>
      <td>265920</td>
      <td>한화수성스팩</td>
      <td>2020-01-15</td>
      <td>상장예비심사 청구서 미제출로 관리종목 지정후 1개월 이내 동사유를 미해소</td>
    </tr>
    <tr>
      <th>2</th>
      <td>265480</td>
      <td>미래에셋대우스팩1호</td>
      <td>2020-01-03</td>
      <td>상장예비심사 청구서 미제출로 관리종목 지정 후 1개월 이내 동 사유 미해소</td>
    </tr>
    <tr>
      <th>3</th>
      <td>210610</td>
      <td>소프트캠프</td>
      <td>2019-12-30</td>
      <td>피흡수합병</td>
    </tr>
    <tr>
      <th>4</th>
      <td>122050</td>
      <td>아이엘사이언스</td>
      <td>2019-12-27</td>
      <td>피흡수합병</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>1534</th>
      <td>034370</td>
      <td>럭키소재</td>
      <td>1991-11-11</td>
      <td>해산 사유 발생</td>
    </tr>
    <tr>
      <th>1535</th>
      <td>028460</td>
      <td>태평양건설</td>
      <td>1991-10-05</td>
      <td>영업활동정지 6월 계속</td>
    </tr>
    <tr>
      <th>1536</th>
      <td>028450</td>
      <td>금성투자금융</td>
      <td>1991-09-02</td>
      <td>해산 사유 발생</td>
    </tr>
    <tr>
      <th>1537</th>
      <td>028440</td>
      <td>삼화</td>
      <td>1991-07-12</td>
      <td>감사의견 의견거절</td>
    </tr>
    <tr>
      <th>1538</th>
      <td>029260</td>
      <td>금성전기</td>
      <td>1991-06-13</td>
      <td>해산 사유 발생</td>
    </tr>
  </tbody>
</table>
<p>1539 rows × 4 columns</p>
</div>



# KRX 상장폐지 종목 가격 데이터
상장폐지된 개별 종목의  가격 데이터를 제공합니다. 
일반 종목의 가격조회와 마찬가지로 fdr.DataReader()를 사용하여 조회하되 exchange 옵션 값을 'KRX-DELISTING'로 지정합니다.

```
df = fdr.DataReader('036360', exchange='KRX-DELISTING')
```

결과로 반환되는 데이터프레임에는 시가,고가,저가,종가,거래량,전일대비 외에도 
기준가, 상장주식수, 액면가, 거래정지 여부, 관리종목 여부 등의 부가정보 컬럼을 더 포함하고 있습니다.

반환 데이터프레임의 컬럼은 다음과 같습니다.
* Open: 시가
* High: 고가
* Low: 저가
* Close: 종가
* Volume: 거래량
* Change: 전일대비 등락
* Amount: 거래대금
* Stocks: 상장주식수
* FaceValue: 액면가
* StandardPrice: 기준가
* StopOrder: 거래정지 여부(Y/N)
* Issues: 관리종목 여부(Y/N)


```python
# KRX delisting stock data 상장폐지 종목 데이터 (상장일~상장폐지일)
df = fdr.DataReader('036360', exchange='KRX-DELISTING')
df
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Close</th>
      <th>Volume</th>
      <th>Change</th>
      <th>Amount</th>
      <th>Stocks</th>
      <th>FaceValue</th>
      <th>StandardPrice</th>
      <th>StopOrder</th>
      <th>Issues</th>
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
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2001-01-18</th>
      <td>3800</td>
      <td>3800</td>
      <td>3800</td>
      <td>3800</td>
      <td>905</td>
      <td>1900</td>
      <td>3439000</td>
      <td>5833338</td>
      <td>500</td>
      <td>1900</td>
      <td>N</td>
      <td>N</td>
    </tr>
    <tr>
      <th>2001-01-19</th>
      <td>4250</td>
      <td>4250</td>
      <td>4250</td>
      <td>4250</td>
      <td>740605</td>
      <td>450</td>
      <td>3147571250</td>
      <td>5833338</td>
      <td>500</td>
      <td>3800</td>
      <td>N</td>
      <td>N</td>
    </tr>
    <tr>
      <th>2001-01-22</th>
      <td>4760</td>
      <td>4760</td>
      <td>4760</td>
      <td>4760</td>
      <td>120128</td>
      <td>510</td>
      <td>571809280</td>
      <td>5833338</td>
      <td>500</td>
      <td>4250</td>
      <td>N</td>
      <td>N</td>
    </tr>
    <tr>
      <th>2001-01-26</th>
      <td>5330</td>
      <td>5330</td>
      <td>5330</td>
      <td>5330</td>
      <td>8868</td>
      <td>570</td>
      <td>47266440</td>
      <td>5833338</td>
      <td>500</td>
      <td>4760</td>
      <td>N</td>
      <td>N</td>
    </tr>
    <tr>
      <th>2001-01-29</th>
      <td>5960</td>
      <td>5960</td>
      <td>5960</td>
      <td>5960</td>
      <td>10422</td>
      <td>630</td>
      <td>62115120</td>
      <td>5833338</td>
      <td>500</td>
      <td>5330</td>
      <td>N</td>
      <td>N</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2009-04-22</th>
      <td>15</td>
      <td>15</td>
      <td>15</td>
      <td>15</td>
      <td>2596815</td>
      <td>5</td>
      <td>39031215</td>
      <td>43852794</td>
      <td>500</td>
      <td>20</td>
      <td>N</td>
      <td>Y</td>
    </tr>
    <tr>
      <th>2009-04-23</th>
      <td>15</td>
      <td>15</td>
      <td>10</td>
      <td>10</td>
      <td>3686592</td>
      <td>5</td>
      <td>39664090</td>
      <td>43852794</td>
      <td>500</td>
      <td>15</td>
      <td>N</td>
      <td>Y</td>
    </tr>
    <tr>
      <th>2009-04-24</th>
      <td>10</td>
      <td>10</td>
      <td>5</td>
      <td>10</td>
      <td>2312778</td>
      <td>0</td>
      <td>22688460</td>
      <td>43852794</td>
      <td>500</td>
      <td>10</td>
      <td>N</td>
      <td>Y</td>
    </tr>
    <tr>
      <th>2009-04-27</th>
      <td>5</td>
      <td>10</td>
      <td>5</td>
      <td>5</td>
      <td>4644295</td>
      <td>5</td>
      <td>28588310</td>
      <td>43852794</td>
      <td>500</td>
      <td>10</td>
      <td>N</td>
      <td>Y</td>
    </tr>
    <tr>
      <th>2009-04-28</th>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>9958363</td>
      <td>0</td>
      <td>49791815</td>
      <td>43852794</td>
      <td>500</td>
      <td>5</td>
      <td>N</td>
      <td>Y</td>
    </tr>
  </tbody>
</table>
<p>2045 rows × 12 columns</p>
</div>



#### 2018-2020 [FinanceData.KR](http://financedata.kr) | [facebook.com/financedata](http://facebook.com/financedata)