2018-12-24 v0.7.0

## 1. Adjust Price for KRX stocks #IMPRIV
investing의 국내 종목 가격의 경우 수정 가격(Adjust) 반영이 늦거나 잘못된 가격을 포함하는 경우가 있음

![](https://i.imgur.com/RvnbXJg.png)

* 국내 종목의 경우, investing에서 네이버 파이낸스 차트 데이터를 수집하는 것으로 전환
* 국내 종목 가격을 모두 수정가격으로 제공, 1992년~현재까지의 일일 가격 데이터 제공
* 가격을 가져오는 속도 향상

## 2. S&P500 종목 심볼의 특수문자 문제 (BUG FIX)
* fdr.StockListing('S&P500')의 종목 심볼중 특수 문자(.)를 포함하여 investing 에서 찾지 못하는 문제 해결
* BRK.B --> BRKB, BF.B --> BFB 
