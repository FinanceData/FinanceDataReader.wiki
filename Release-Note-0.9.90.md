
## 1. INVESTING 데이터 소스 추가
```python
# 채권 수익률
df = fdr.DataReader('INVESTING:KR1YT=RR', '2020') # 1년만기 한국 국채 수익률
df = fdr.DataReader('INVESTING:US10YT=X', '2020') # US10YT=X 10년만기 미국 국채 수익률

# 암호화폐 가격
df = fdr.DataReader('INVESTING:BTC/KRW', '2020') # 비트코인 가격 빗썸(KRW)
df = fdr.DataReader('INVESTING:ETH/USD', '2020') # 이더리움 가격 Bitfinex (USD)
```

## 2. 차트 기능 (베타)