
## 미국 ETF 종목 리스팅 추가
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/91ec7462-5788-49a8-a769-2af8b21abd6f)


## 해외주식 종목에 Adj Close 추가
해외주식 종목의 경우 Adj Close와 Close를 별도로 그대로 결과로 출력 ( #196 #197 #198 )

## KRX-DESC의 중복 데이터 FIX
종목 수가 일치 하지 않았던 이슈 FIX

```python
fdr.StockListing('KRX') # 상장종목 전체 리스팅 (가격정보)
fdr.StockListing('KRX-DESC') # 상장종목 부가적인 정보
```

![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/0e52a7bb-03ca-4598-9ed3-4a78eb47d584)
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/4ec648aa-4847-453c-99af-9f336952040d)
