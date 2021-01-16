## 1. 한국거래소 홈페이지 개편(2021-01-18)에 대응

한국거래소 홈페이지 개편이 내일(공식변경일 2021-01-18) 예정 입니다.

<img src="https://i.imgur.com/OLLxp1m.png" >

이 변화가 주말에 적용되어 다음 3가지 경우가 크롤링이 안되는 부분을 수정하고 적용하였습니다.

```python
# 1) KRX stock symbol list
fdr.StockListing('KRX') # 코스피, 코스닥, 코넥스 전체

# 2) KRX stock delisting symbol list 상장폐지 종목 전체 리스트
fdr.StockListing('KRX-DELISTING')

# 3) KRX delisting stock data 상장폐지된 종목 가격 데이터 (상장일~상장폐지일)
fdr.DataReader('036360', exchange='KRX-DELISTING')
```

변경에 대응하여 크롤링 방식이 변경되었습니다. 
사용법과 입출력에는 변화가 없으나 결과에 데이터(컬럼)이 더 추가 되어 더 상세한 정보를 가져옵니다.


