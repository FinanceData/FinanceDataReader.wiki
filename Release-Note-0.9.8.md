## KRX 종목 리스팅에 우선주 종목 코드및 상세 필드 추가

## FRED 데이터 추가(data_source)
FRED https://fred.stlouisfed.org/ 시계열 데이터를 가져오는 기능이 추가되었습니다. FRED의 심볼을 지정하고 data_source에 'fred'를 지정하는 것으로 데이터를 가져올 수 있습니다. 한번에 여러 항목 데이터를 가져올 수 도 있습니다.

```
#  M2통화량
m2 = fdr.DataReader('M2', data_source='fred') 

# HSN1F 주택판매지수, NASDAQCOM 나스닥종합지수 
hou_nas = fdr.DataReader(['HSN1F', 'NASDAQCOM'], data_source='fred') 
```

## 거래소별 종목 가격 데이터

## 거래소별 종목 리스트

## 시간이 많이 걸리는 작업에 진행막대 표시
![](https://i.imgur.com/h0C7FdK.png)

## 관리종목 데이터
![](https://i.imgur.com/8p0aCAA.png)

## 기타 BUG FIX
