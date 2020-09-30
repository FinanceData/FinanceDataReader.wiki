## KRX 종목 리스팅에 우선주 종목 코드및 상세 필드 추가

## FRED 데이터 추가(data_source)
FRED https://fred.stlouisfed.org/ 시계열 데이터를 가져오는 기능이 추가되었습니다. FRED는 다양한 경제지표 데이터를 제공합니다. FRED의 심볼을 지정하고 data_source에 'fred'를 지정하는 것으로 데이터를 가져올 수 있습니다. 

간단한 예로 달러당원화 환율( https://fred.stlouisfed.org/series/DEXKOUS ) 데이터 약 40년 분량의 데이터를 다음과 같은 한줄의 코드로 가져올 수 있습니다.

![](https://i.imgur.com/1OBc9Pa.png)

FRED의 데이터 심볼(FRED안에서 검색하여 손쉽게 얻을 수 있습니다)만 알면 FRED에서 다양한 데이터를 가져올 수 있으며, 한번에 여러 항목 데이터를 가져올 수 도 있습니다.

```python
# M2 통화량
df = fdr.DataReader('M2', data_source='fred')

# NASDAQCOM 나스닥종합지수
df = fdr.DataReader('NASDAQCOM', data_source='fred')

# HSN1F 주택판매지수
df = fdr.DataReader('HSN1F', data_source='fred')

# M2통화량과 나스닥종합지수 
df = fdr.DataReader(['M2', 'NASDAQCOM'], data_source='fred') 
```

## 국가별 주요 거래소의 상장 종목 리스트
국가별 주요 거래소의 상장 종목 리스트를 가져옵니다. 

![](https://i.imgur.com/fHs5BTH.png)

지원되는 거래소는 다음과 같습니다.

1. KRX (전체, 한국)
1. KOSPI (코스피, 한국)
1. KOSDAQ (코스닥, 한국)
1. KONEX (코넥스, 한국)
1. NYSE (뉴욕증권거래소, 미국)
1. NASDAQ (나스닥, 미국)
1. AMEX (미국증권거래소, 미국)
1. SSE (상하이증권거래소, 중국)
1. SZSE (심천증권거래소, 중국)
1. HKEX (홍콩증권거래소, 홍콩)
1. TSE (도쿄증권거래소, 일본)
1. HOSE (호치민증권거래소, 베트남) - 추가예정

## 거래소별 종목 가격 데이터
해당 국가의 거래소별로 해당 거래소에 상장된 종목의 가격 데이터를 가져옵니다.

```python
import FinanceDataReader as fdr

# 공상은행(601398:SSE 상해증권거래소)
fdr.DataReader('601398', '2020-01-01', exchange='SSE')

# 귀주 마오타이(600519:SSE 상해증권거래소)
fdr.DataReader('600519', '2020-01-01', exchange='SSE')

# 우량예 이빈(000858:SZSE 심천증권거래소)
fdr.DataReader('000858', '2020-01-01', exchange='SZSE')

# 메이디그룹(000333:SZSE 심천증권거래소)
fdr.DataReader('000333', '2020-01-01', exchange='SZSE')
```

도쿄증권거래소 3802 종목이 상장되어 있습니다.

![](https://i.imgur.com/kacwfCu.png)

현재 도요다자동차(7203)가 시가총액 1위, 소프트뱅크(9984)가 2위네요.

```python
# 토요타 자동차(7203:TSE) 
fdr.DataReader('7203', '2020-01-01', exchange='TSE')

# 소프트뱅크그룹(7203:TSE) 
fdr.DataReader('7203', '2020-01-01', exchange='TSE')
```

## 관리종목 데이터
![](https://i.imgur.com/8p0aCAA.png)


## 시간이 많이 걸리는 작업에 진행막대 표시
![](https://i.imgur.com/h0C7FdK.png)

