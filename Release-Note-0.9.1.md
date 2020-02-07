다음과 같은 내용이 업데이트 되었습니다.

# 0. 요약
```python
import FinanceDataReader as fdr

# 1. KRX 상장폐지 종목 전체 리스트
krx_delisting = fdr.StockListing('KRX-DELISTING')

# 2. KRX 상장폐지 종목 가격 데이터
df = fdr.DataReader('036360', exchange='KRX-DELISTING')

# 3. 거래소 지정하여 가격 데이터 조회
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='SZSE') # 심천거래소(SZSE)
df = fdr.DataReader('7500', '2019-01-01', '2019-06-30', exchange='HKEX') # 홍콩거래소(HKEX)

# 4. 기간에 제한없이 데이터를 읽어옵니다
df = fdr.DataReader('F', '1980-01-01', '2020-12-31') # 포드(F) 40년 데이터
```


# 1. KRX 상장폐지 종목 조회
한국거래소(KRX)의 상장폐지 전체 종목 조회를 제공합니다.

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

현재(2020-02-07) 한국거래소의 상장폐지된 전체 종목은 1,539개 종목입니다.

# 2. KRX 상장폐지 종목 가격 데이터
상장폐지된 개별 종목의  가격 데이터를 제공합니다. 일반 종목의 가격조회와 마찬가지로 fdr.DataReader()를 사용하여 조회하되 exchange 옵션 값을 'KRX-DELISTING'로 지정합니다.

```
df = fdr.DataReader('036360', exchange='KRX-DELISTING')
```

결과로 반환되는 데이터프레임에는 시가,고가,저가,종가,거래량,전일대비 외에도 
기준가, 상장주식수, 액면가, 거래정지 여부, 관리종목 여부 등의 부가정보 컬럼을 더 포함하고 있습니다. (컬럼에 대한 상세한 내용은 [사용자 안내서](https://github.com/FinanceData/FinanceDataReader/wiki/Users-Guide)를 참고하세요)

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

# 3. 거래소 지정하여 가격 데이터 조회할 수 있습니다
거래소 지정하여 가격 데이터를 조회하도록 수정되었습니다. 다양한 거래소의 종목을 조회할 수 있으며, 심볼(종목코드)가 중복되는 것을 걱정하지 않고 해당 국가의 거래소를 지정하여 조회할 수 있습니다. 

```python
# Yihua Healthcare(000150) 심천거래소(SZSE)
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='SZSE') # SZSE
df = fdr.DataReader('000150', '2018-01-01', '2019-10-30', exchange='심천') # SZSE

# 홍콩거래소(HKEX) 7500: CSOP Hang Seng Index Daily (-2x) Inverse
df = fdr.DataReader('7500', '2019-01-01', '2019-06-30', exchange='HKEX')
```

exchange 옵션에 지정할 수 있는 거래소는 다음과 같습니다.

    'KRX'(한국거래소), 'NASDAQ'(나스닥), 'NYSE'(뉴욕증권거래소), 'AMEX'(미국증권거래소), 
    'SSE'(상해), 'SZSE'(심천), 'HKEX'(홍콩), 'TSE'(도쿄)

# 4. 기간에 제약없이 데이터를 읽어 옵니다 
조회기간의 제한이 없습니다. 예를 들어, 포드('F') 종목을 1980-01-01 ~ 2020-12-31 까지 40년 데이터간의 데이터를 한번에 불러 올 수 있습니다.

```python
import FinanceDataReader as fdr

df = fdr.DataReader('F', '1980-01-01', '2020-12-31')
len(df)
```

10060

1980-01-01 ~ 2020-12-31 까지 10,060 영업일(40년)간의 데이터를 한번에 불러 옵니다.

더 상세한 내용은 [사용자 안내서](https://github.com/FinanceData/FinanceDataReader/wiki/Users-Guide) 문서를 참고하시기 바랍니다.

