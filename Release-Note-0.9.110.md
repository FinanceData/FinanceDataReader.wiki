# KRX 인증 기반 변경 대응
한국거래소(KRX)가 인증(로그인)을 해야 데이터를 볼 수 있는 시스템으로 변경되었습니다.

이에, 로그인을 위하 사용자의 id,pwd 를 코드에 사용하여 로그인을 수행하여 데이터를 가져오는 방향을 검토하였으나
이 방법은 다수의 사용자가 인증을 거치도록 FinanceDataReader 사용 코드를 변경해야하고, id/pw 를 추가 제공해야하는 이슈가 있어 다소 불편함을 초래합니다.

이에 대응하기 위해, github를 데이터 캐시로 사용하여 로그인 기능(id,pwd) 없이도 데이터를 가져올 수 있도록 수정하였습니다.

https://github.com/FinanceData/fdr_krx_data_cache

따라서, 이전에 사용하시는 코드 그대로 사용할 수 있으며 거래소의 id,pwd 를 사용 할 필요가 없습니다.

## 사용 가능 업데이트 부분
KRX 인증이 필요해서 조회가 안되었던 호출들 중 다음은 사용가능하게 업데이트 되었습니다.
사용하시는 분들은 코드를 수정할 필요는 없습니다.

```python
# KOSPI Index 코스피 지수 데이터 
df = fdr.DataReader('KS11', '2020') # 2020-01-01 ~ 현재
df = fdr.DataReader('KS11', '2022-01-01', '2022-12-31') # 2022-01-01 ~ 2022-12-31
df = fdr.DataReader('KS200') # KOSPI 200 (KRX)

# KRX 상장회사(발행회사)목록 (가격 중심, 주식 종목) - 시가총액순
stocks = fdr.StockListing('KRX') # KRX 종목(=코스피+코스닥+코넥스)
stocks = fdr.StockListing('KOSPI') # KOSPI 종목
stocks = fdr.StockListing('KOSDAQ') # KOSDAQ 종목
stocks = fdr.StockListing('KONEX') # KONEX종목

## KRX 전종목 목록 (설명 중심, 주식+펀드등 전종목)
stocks = fdr.StockListing('KRX-DESC') # 한국거래소 종목
stocks = fdr.StockListing('KOSPI-DESC') # KOSPI 종목
stocks = fdr.StockListing('KOSDAQ-DESC') # KOSDAQ 종목
stocks = fdr.StockListing('KONEX-DESC') # KONEX 종목

# 상장폐지 종목 
stocks = fdr.StockListing('KRX-DELISTING') # 상장폐지 종목 전체

#  KRX 전체 지수목록
df = fdr.SnapDataReader('KRX/INDEX/LIST') # KRX 전체 지수목록
```

## 향후 지원 검토
현재, KRX 데이터중 지원되지 않는 부분은 다음과 같습니다.

1. 개별지수 구성종목 조회
```python
df = fdr.SnapDataReader('KRX/INDEX/STOCK/1001') # KOSPI 지수구성종목
df = fdr.SnapDataReader('KRX/INDEX/STOCK/1028') # 코스피 200
df = fdr.SnapDataReader('KRX/INDEX/STOCK/5106') # KRX ESG Leaders 150 테마 지수 구성종목
```

2. 한국거래소(KRX) 개별종목 가격 데이터 조회
```python
df = fdr.DataReader('KRX:005930') # KRX개별종목 가격
```

개별종목 가격 데이터는 다음으로 조회가 가능 하므로 지원 우선순위를 낮게 가져가려합니다.
```python
df = fdr.DataReader('005930')
df = fdr.DataReader('NAVER:005930')
```

----
2026 [FinanceData.KR]()

