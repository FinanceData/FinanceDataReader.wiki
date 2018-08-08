## 1. DataReader() 국가 지정 옵션 추가 v0.6.0

```python
import FinanceDataReader as fdr
df = fdr.DataReader(symbol, stat=None, end=None, country=None)
```

심볼이 겹치는 경우가 있다. 예를 들어, 한국거래소의 "두산"과 중국 심천 거래소의 "Yihua Healthcare"의 종목코드는 "000150"로 같다.
이런 경우 다음과 같이 국가코드를 지정할 수 있다. (지정하지 않으면 한국 'KR'이 높은 우선순위를 갖는다)

```python
df = fdr.DataReader('000150', '2018-01-01', '2018-03-30') # default: 'KR' 
df = fdr.DataReader('000150', '2018-01-01', '2018-03-30', country='KR')
df = fdr.DataReader('000150', '2018-01-01', '2018-03-30', country='CN') 
```
Release Note 0.6.0 2018-08-08

end-of-note