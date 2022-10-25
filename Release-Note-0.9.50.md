```python
import matplotlib.pyplot as plt

plt.rcParams["axes.grid"] = True
plt.rcParams["figure.figsize"] = (16,9)
```


```python
import FinanceDataReader as fdr

fdr.__version__
```
'0.9.50'



## 1) investing.com 수집 부분을 yahoo finance 로 전환
TLTR: investing.com 에서 데이터 수집이 불가하여 investing.com 부분을 yahoo finance로 대체하였습니다.

2022년 9월 15일 즈음 부터 investing.com 이 API 중심으로 개편되면서 점진적으로 수집이 불가하게 되었습니다.
간단히 investing.com이 사용하는 Cloudflare 서비스에서 매우 엄격하게 수집을 금지하는 정책(특히, 403 오류 등) 적용하고 있습니다.

지난 1.5개월간 대략 다음과 같은 내용을 진행하였습니다.
1. cloudscaper 적용 (변현홍 님께서 수고해주셨습니다), 수집 가능하나 무료 버전에서 불가(무료 버전 Captcha 지원 안됨)
1. investing.com 의 차트 데이터로 대체 개발 (배포이후 몇 일 만에 막힘)
1. https://tvc4.investing.com/ 의 데이터로 대체 개발 (1주만에 이부분도 막힘, 배포전)
1. JS기반으로 방식 변경(Selenium, CasperJS, Cypress, PhantomJS
등) 검토 - 셀레니움(headless mode) 적용 해보았으나 완전하지 못함 (셀레니움 드라이버 추가 설치도 사용자에게 부담)

약 1.5개월 동안 다양한 시험을 해보았으나 결국 investing.com 수집 부분을 yahoo finance로 대체하였습니다.

현재 지원되는 내용들을 모두 대체하였으나,   
investing.com에서 수집하던 미국 ETF 리스팅(ETF/US)은 대체 불가하여 지원을 잠정 중단 합니다.

## 2) 여러종목 한번에 종가(Close)를 취합
종목을 여러개 비교하는 경우가 많은데 다수의 종목을 지정하는 경우 종가(Close)를 하나의 데이터프레임으로 반환하는 기능을 추가하였습니다.
하나의 거래소에 대해 콤마(,)로 구분하여 여러 종목을 한번에 지정 할 수 있습니다. (현재는 동일 거래소에 대해서만 동작합니다. 향후 업데이트를 통해 다수의 거래소를 지원하도록 업데이트 예정 입니다)


```python
# 삼성전자(005930), SK하이닉스(000660), 기아(000270), 카카오(035720), KB금융(105560)

df = fdr.DataReader('005930,000660,000270,035720,105560', '2020')
df
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>005930</th>
      <th>000660</th>
      <th>000270</th>
      <th>035720</th>
      <th>105560</th>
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
      <th>2020-01-02</th>
      <td>55200</td>
      <td>94700</td>
      <td>42500</td>
      <td>30609</td>
      <td>46550</td>
    </tr>
    <tr>
      <th>2020-01-03</th>
      <td>55500</td>
      <td>94500</td>
      <td>42000</td>
      <td>30609</td>
      <td>47150</td>
    </tr>
    <tr>
      <th>2020-01-06</th>
      <td>55500</td>
      <td>94300</td>
      <td>41900</td>
      <td>31010</td>
      <td>46600</td>
    </tr>
    <tr>
      <th>2020-01-07</th>
      <td>55800</td>
      <td>94000</td>
      <td>42050</td>
      <td>32114</td>
      <td>47000</td>
    </tr>
    <tr>
      <th>2020-01-08</th>
      <td>56800</td>
      <td>97400</td>
      <td>41300</td>
      <td>32014</td>
      <td>46150</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2022-10-19</th>
      <td>55800</td>
      <td>92900</td>
      <td>69000</td>
      <td>49800</td>
      <td>47900</td>
    </tr>
    <tr>
      <th>2022-10-20</th>
      <td>55500</td>
      <td>90200</td>
      <td>68400</td>
      <td>47750</td>
      <td>46500</td>
    </tr>
    <tr>
      <th>2022-10-21</th>
      <td>55900</td>
      <td>90500</td>
      <td>67900</td>
      <td>48850</td>
      <td>46000</td>
    </tr>
    <tr>
      <th>2022-10-24</th>
      <td>57500</td>
      <td>91800</td>
      <td>65300</td>
      <td>48450</td>
      <td>45150</td>
    </tr>
    <tr>
      <th>2022-10-25</th>
      <td>57700</td>
      <td>93500</td>
      <td>66300</td>
      <td>48800</td>
      <td>45750</td>
    </tr>
  </tbody>
</table>
<p>695 rows × 5 columns</p>
</div>




```python
df = fdr.DataReader('AAPL,TSLA,AMZN', '2020') 
df
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>AAPL</th>
      <th>TSLA</th>
      <th>AMZN</th>
    </tr>
    <tr>
      <th>Date</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2020-01-02</th>
      <td>75.087502</td>
      <td>28.684000</td>
      <td>94.900497</td>
    </tr>
    <tr>
      <th>2020-01-03</th>
      <td>74.357498</td>
      <td>29.534000</td>
      <td>93.748497</td>
    </tr>
    <tr>
      <th>2020-01-06</th>
      <td>74.949997</td>
      <td>30.102667</td>
      <td>95.143997</td>
    </tr>
    <tr>
      <th>2020-01-07</th>
      <td>74.597504</td>
      <td>31.270666</td>
      <td>95.343002</td>
    </tr>
    <tr>
      <th>2020-01-08</th>
      <td>75.797501</td>
      <td>32.809334</td>
      <td>94.598503</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2022-10-18</th>
      <td>143.750000</td>
      <td>220.190002</td>
      <td>116.360001</td>
    </tr>
    <tr>
      <th>2022-10-19</th>
      <td>143.860001</td>
      <td>222.039993</td>
      <td>115.070000</td>
    </tr>
    <tr>
      <th>2022-10-20</th>
      <td>143.389999</td>
      <td>207.279999</td>
      <td>115.250000</td>
    </tr>
    <tr>
      <th>2022-10-21</th>
      <td>147.270004</td>
      <td>214.440002</td>
      <td>119.320000</td>
    </tr>
    <tr>
      <th>2022-10-24</th>
      <td>149.449997</td>
      <td>211.250000</td>
      <td>119.820000</td>
    </tr>
  </tbody>
</table>
<p>709 rows × 3 columns</p>
</div>




```python
fdr.DataReader('AAPL,TSLA,AMZN,GOOGL', '2020').plot()
```
    
![output_6_1](https://user-images.githubusercontent.com/806717/197789080-76bcfa92-4e0b-47e6-9a91-f0853b472f73.png)


```python
fdr.DataReader('005930,000660,000270,035720,105560', '2020').plot()

plt.legend(['Samsung', 'Hynix', 'KIA', 'Kakao', 'KB'])
```

![output_7_1](https://user-images.githubusercontent.com/806717/197789227-40009978-e42a-4427-8fa8-c5e853b6443f.png)
    


## 3) 지수 지원 정리
국내, 미국, 글로벌 지수 지원을 아래와 같이 정리하였습니다

```python
# KRX Indices 국내 지수 데이터
df = fdr.DataReader('KS11') # KOSPI 지수 (KRX)
df = fdr.DataReader('KQ11') # KOSDAQ 지수 (KRX)
df = fdr.DataReader('KS200') # KOSPI 200 (KRX)

# US market Indices 미국 시장 지수 데이터
df = fdr.DataReader('DJI') # 다우존스 지수 (DJI - Dow Jones Industrial Average)
df = fdr.DataReader('IXIC') # 나스닥 종합지수 (IXIC - NASDAQ Composite)
df = fdr.DataReader('US500') # S&P 500 지수 (NYSE)
df = fdr.DataReader('RUT') # 러셀2000 지수 (RUT - US Small Cap 2000)
df = fdr.DataReader('VIX') # VIX지수 (VIX - CBOE Volatility Index)

# Global Indices 글로벌 지수 데이터
df = fdr.DataReader('SSEC') # 상해 종합지수 Shanghai (SSEC -Shanghai Composite)
df = fdr.DataReader('HSI') # 항셍지수 (HSI - Hang Seng)
df = fdr.DataReader('N225') # 일본 닛케이지수 (N225 - Nikkei 225)
df = fdr.DataReader('FTSE') # 영국 FTSE100 (FTSE 100 - Financial Times Stock Exchange)
df = fdr.DataReader('FCHI') # 프랑스 FCHI 지수 (CAC 40 - CAC quarante)
df = fdr.DataReader('GDAXI') # 독일 닥스지수  (DAX30 - germany-30)
```

## 4) FRED 데이터 수집 개선
FRED 데이터의 여러 항목을 한번에 가져올 수 있도록 했으며, 보다 간편한 표기법을 지원합니다.

```python
# 1달러당원화 환율, M2통화량(미국), 나스닥종합지수 3가지를 한번에 가져옵니다.
df = fdr.DataReader('FRED:DEXKOUS,M2,NASDAQCOM')
df
```


```python
# 1달러당원화 환율, M2통화량(미국), 나스닥종합지수 3가지를 한번에 가져옵니다.
df = fdr.DataReader('FRED:DEXKOUS,M2,NASDAQCOM')
df
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>DEXKOUS</th>
      <th>NASDAQCOM</th>
      <th>M2</th>
    </tr>
    <tr>
      <th>DATE</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1980-01-02</th>
      <td>NaN</td>
      <td>148.17</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1980-01-03</th>
      <td>NaN</td>
      <td>145.97</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1980-01-04</th>
      <td>NaN</td>
      <td>148.02</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1980-01-07</th>
      <td>NaN</td>
      <td>148.62</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1980-01-08</th>
      <td>NaN</td>
      <td>150.68</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2022-10-18</th>
      <td>1422.19</td>
      <td>10772.40</td>
      <td>19404.4</td>
    </tr>
    <tr>
      <th>2022-10-19</th>
      <td>1426.07</td>
      <td>10680.51</td>
      <td>19404.4</td>
    </tr>
    <tr>
      <th>2022-10-20</th>
      <td>1431.63</td>
      <td>10614.84</td>
      <td>19404.4</td>
    </tr>
    <tr>
      <th>2022-10-21</th>
      <td>1440.31</td>
      <td>10859.72</td>
      <td>19404.4</td>
    </tr>
    <tr>
      <th>2022-10-24</th>
      <td>1440.31</td>
      <td>10952.61</td>
      <td>19404.4</td>
    </tr>
  </tbody>
</table>
<p>11169 rows × 3 columns</p>
</div>




```python
df.plot()
```
![output_11_1](https://user-images.githubusercontent.com/806717/197789394-640ab7c0-be0d-43d5-bd26-cb2efd17ecde.png)
    

## 5) KRX 종목 리스팅 개선
현재 KRX는 KOSPI에 상장된 모든 종목을 가져오는데 너무 많은 항목(7,632 종목)을 가져와 오히려 다소 불편합니다.

fdr.StockListing() 의 심볼을 
거래 가격 데이터 중심(KRX, KOSPI, KOSDAQ, KONEX) 데이터와 설명중심의 데이터 심볼(KRX-DESC, KOSPI-DESC, KOSDAQ-DESC, KONEX-DESC)과 구분하였습니다. 또한, 거래 가격 데이터 중심 데이터를 시가총액 순으로 나열 됩니다.

```python
stocks = fdr.StockListing('KRX') # 거래소 주식 종목 (2,663 종목)
stocks = fdr.StockListing('KRX-DESC') # 편드를 포함하여 모든 종목 (7,632 종목) 
```


```python
fdr.StockListing('KRX').head(10) # (시총상위 10, 전체 2,663 종목)
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Code</th>
      <th>ISU_CD</th>
      <th>Name</th>
      <th>Market</th>
      <th>Dept</th>
      <th>Close</th>
      <th>ChangeCode</th>
      <th>Changes</th>
      <th>ChagesRatio</th>
      <th>Open</th>
      <th>High</th>
      <th>Low</th>
      <th>Volume</th>
      <th>Amount</th>
      <th>Marcap</th>
      <th>Stocks</th>
      <th>MarketId</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>005930</td>
      <td>KR7005930003</td>
      <td>삼성전자</td>
      <td>KOSPI</td>
      <td></td>
      <td>57700</td>
      <td>1</td>
      <td>200</td>
      <td>0.35</td>
      <td>57000</td>
      <td>58600</td>
      <td>57000</td>
      <td>17405678</td>
      <td>1009512119302</td>
      <td>344456453135000</td>
      <td>5969782550</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>1</th>
      <td>373220</td>
      <td>KR7373220003</td>
      <td>LG에너지솔루션</td>
      <td>KOSPI</td>
      <td></td>
      <td>511000</td>
      <td>1</td>
      <td>2000</td>
      <td>0.39</td>
      <td>510000</td>
      <td>526000</td>
      <td>509000</td>
      <td>473847</td>
      <td>245733032000</td>
      <td>119574000000000</td>
      <td>234000000</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>2</th>
      <td>000660</td>
      <td>KR7000660001</td>
      <td>SK하이닉스</td>
      <td>KOSPI</td>
      <td></td>
      <td>93500</td>
      <td>1</td>
      <td>1700</td>
      <td>1.85</td>
      <td>91900</td>
      <td>94800</td>
      <td>91000</td>
      <td>2656194</td>
      <td>248751488800</td>
      <td>68068221127500</td>
      <td>728002365</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>3</th>
      <td>207940</td>
      <td>KR7207940008</td>
      <td>삼성바이오로직스</td>
      <td>KOSPI</td>
      <td></td>
      <td>884000</td>
      <td>1</td>
      <td>11000</td>
      <td>1.26</td>
      <td>878000</td>
      <td>895000</td>
      <td>868000</td>
      <td>118113</td>
      <td>104458931000</td>
      <td>62917816000000</td>
      <td>71174000</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>4</th>
      <td>006400</td>
      <td>KR7006400006</td>
      <td>삼성SDI</td>
      <td>KOSPI</td>
      <td></td>
      <td>655000</td>
      <td>1</td>
      <td>5000</td>
      <td>0.77</td>
      <td>653000</td>
      <td>668000</td>
      <td>651000</td>
      <td>277578</td>
      <td>182468088000</td>
      <td>45040767150000</td>
      <td>68764530</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>5</th>
      <td>005935</td>
      <td>KR7005931001</td>
      <td>삼성전자우</td>
      <td>KOSPI</td>
      <td></td>
      <td>53100</td>
      <td>1</td>
      <td>600</td>
      <td>1.14</td>
      <td>52400</td>
      <td>53100</td>
      <td>52000</td>
      <td>1410982</td>
      <td>74605989180</td>
      <td>43695283770000</td>
      <td>822886700</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>6</th>
      <td>051910</td>
      <td>KR7051910008</td>
      <td>LG화학</td>
      <td>KOSPI</td>
      <td></td>
      <td>552000</td>
      <td>2</td>
      <td>-23000</td>
      <td>-4.00</td>
      <td>576000</td>
      <td>576000</td>
      <td>550000</td>
      <td>394043</td>
      <td>219667521000</td>
      <td>38966973336000</td>
      <td>70592343</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>7</th>
      <td>005380</td>
      <td>KR7005380001</td>
      <td>현대차</td>
      <td>KOSPI</td>
      <td></td>
      <td>162500</td>
      <td>1</td>
      <td>1000</td>
      <td>0.62</td>
      <td>162500</td>
      <td>163000</td>
      <td>160000</td>
      <td>967860</td>
      <td>156034393500</td>
      <td>34721080387500</td>
      <td>213668187</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>8</th>
      <td>035420</td>
      <td>KR7035420009</td>
      <td>NAVER</td>
      <td>KOSPI</td>
      <td></td>
      <td>165500</td>
      <td>1</td>
      <td>1500</td>
      <td>0.91</td>
      <td>164500</td>
      <td>167000</td>
      <td>164000</td>
      <td>547041</td>
      <td>90584669000</td>
      <td>27150123567500</td>
      <td>164049085</td>
      <td>STK</td>
    </tr>
    <tr>
      <th>9</th>
      <td>000270</td>
      <td>KR7000270009</td>
      <td>기아</td>
      <td>KOSPI</td>
      <td></td>
      <td>66300</td>
      <td>1</td>
      <td>1000</td>
      <td>1.53</td>
      <td>65600</td>
      <td>66300</td>
      <td>64600</td>
      <td>2080083</td>
      <td>136692147400</td>
      <td>26875589906100</td>
      <td>405363347</td>
      <td>STK</td>
    </tr>
  </tbody>
</table>
</div>




```python
df = fdr.StockListing('KRX-DESC')

df[df.Sector=='화학섬유 제조업'].sample(5)
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Code</th>
      <th>Name</th>
      <th>Market</th>
      <th>Sector</th>
      <th>Industry</th>
      <th>ListingDate</th>
      <th>SettleMonth</th>
      <th>Representative</th>
      <th>HomePage</th>
      <th>Region</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5389</th>
      <td>120110</td>
      <td>코오롱인더</td>
      <td>KOSPI</td>
      <td>화학섬유 제조업</td>
      <td>산업자재, 화학, 필름</td>
      <td>2010-02-01</td>
      <td>12월</td>
      <td>장희구, 유석진</td>
      <td>http://www.kolonindustries.com/</td>
      <td>서울특별시</td>
    </tr>
    <tr>
      <th>5524</th>
      <td>104480</td>
      <td>티케이케미칼</td>
      <td>KOSDAQ</td>
      <td>화학섬유 제조업</td>
      <td>수지, 폴리에스터, 스판덱스</td>
      <td>2011-04-26</td>
      <td>12월</td>
      <td>이태우</td>
      <td>http://www.tkchemi.co.kr</td>
      <td>대구광역시</td>
    </tr>
    <tr>
      <th>5467</th>
      <td>003240</td>
      <td>태광산업</td>
      <td>KOSPI</td>
      <td>화학섬유 제조업</td>
      <td>석유화학제품(PTA,AN),화섬사,직물 등</td>
      <td>1975-12-27</td>
      <td>12월</td>
      <td>조진환, 정철현 (각자 대표이사)</td>
      <td>http://www.taekwang.co.kr</td>
      <td>서울특별시</td>
    </tr>
    <tr>
      <th>2166</th>
      <td>294140</td>
      <td>레몬</td>
      <td>KOSDAQ</td>
      <td>화학섬유 제조업</td>
      <td>EMI Shield Can, 나노멤브레인 등</td>
      <td>2020-02-28</td>
      <td>12월</td>
      <td>김광진</td>
      <td>http://www.lemonano.co.kr</td>
      <td>경상북도</td>
    </tr>
    <tr>
      <th>7593</th>
      <td>298050</td>
      <td>효성첨단소재</td>
      <td>KOSPI</td>
      <td>화학섬유 제조업</td>
      <td>PET타이어코드</td>
      <td>2018-07-13</td>
      <td>12월</td>
      <td>이건종</td>
      <td>http://www.hyosungadvancedmaterials.com</td>
      <td>서울특별시</td>
    </tr>
  </tbody>
</table>
</div>



빠른 리뷰를 위해서 quick-start 를 검토해 보시기 바랍니다.

https://github.com/financedata-org/FinanceDataReader/tree/master#quick-start
    

