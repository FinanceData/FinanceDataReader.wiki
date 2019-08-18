# ETF 종목 리스트
국가(country)별 ETF 종목 리스트를 가져오는 기능 추가되었습니다. 지원하는 국가는 다음과 같으며 기본값은 'KR'(한국)입니다.

* 'KR': 한국 (기본값)
* 'US': 미국
* 'CN': 중국
* 'HK': 홍콩
* 'JP': 일본
* 'UK': 영국
* 'FR': 프랑스

```python
df_etf = fdr.EtfListing('KR') # 'KR' 생략가능
```
현재(2019년 8월 기준) 한국에 상장된 ETF 종목은 모두 436종목 전체의 코드와 종목명을 가져옵니다.

# ETF 종목 가격
개별 ETF 종목의 가격도 DataReader() 함수를 사용하여 모두 다음과 같이 가져올 수 있습니다.

```python
# KODEX 200 (069500)
df = fdr.DataReader('069500', '2019-01-01') # 2019년 1월 1일부터 현재까지

# SPDR S&P 500 ETF
df = fdr.DataReader('SPY', '2019-01-01', '2019-06-30') 2019-01-01부터 2019-06-30까지 S&P500 ETF

# 홍콩 7500: CSOP Hang Seng Index Daily (-2x) Inverse
df = fdr.DataReader('7500', '2019-01-01', '2019-06-30', country='HK')
```
