## KRX(한국거래소) 관련 주요 변경사항

2024년 7월, KRX(한국거래소)와 관련하여 두 가지 중요한 변경사항이 있었습니다. 

### 1. KRX 요청 헤더 변경
**변경 내용:**
- KRX에 보내는 모든 요청의 헤더에 'Referer' 필드가 필수 항목으로 지정되었습니다.

**대응 (버전 0.9.91):**
- 모든 KRX 관련 요청에 'Referer' 헤더를 필수적으로 포함하도록 시스템을 업데이트했습니다.

### 2. KRX 데이터 조회 기간 제한
**변경 내용:**
- KRX에서 한 번에 조회 가능한 데이터의 최대 기간이 2년으로 제한되었습니다.

**대응:**
1. 기본 조회 기간 설정: (버전 0.9.91)
   - 사용자가 시작일(start)과 종료일(end)을 지정하지 않은 경우, 자동으로 현재 날짜로부터 과거 2년간의 데이터를 조회하도록 설정했습니다.

2. 장기 데이터 조회 기능 유지 (버전 0.9.91)
   - 사용자의 편의를 위해 기존 인터페이스를 그대로 유지했습니다.
   - 2년 이상의 데이터를 요청받은 경우, 시스템이 자동으로 다음과 같이 처리합니다:
     a. 요청 기간을 2년 단위로 나눕니다.
     b. 각 2년 기간에 대해 개별적으로 데이터를 요청합니다.
     c. 수신된 모든 데이터를 하나로 통합(concat)합니다.
     d. 최종적으로 통합된 데이터를 사용자에게 제공합니다.

## 헤더 referer 추가 FIX
```python
import FinanceDataReader as fdr

fdr.SnapDataReader('KRX/INDEX/LIST') # KRX 전체 지수목록
fdr.SnapDataReader('KRX/INDEX/STOCK/1001')  # KOSPI 지수구성종목
```

## KRX-DELISTING (상장폐지종목)
```python
import FinanceDataReader as fdr

# 상장폐지종목 개별종목 가격 데이터
fdr.DataReader('KRX-DELISTING:068400') # SK렌터카(068400): 상장일~상장폐지(2024-01-31)까지 전체 데이터
fdr.DataReader('KRX-DELISTING:068400', '2023') # 2023년 ~ 최대 데이터

# KRX-DELISTING (상장폐지종목 리스트)
fdr.StockListing('KRX-DELISTING') # 모든 상장폐지된 종목 (1960년 부터), 2년단위로 가져와  합쳐서 반환합니다
fdr.StockListing('KRX-DELISTING', '2000') # 2000년 이후 현재까지 상장폐지 종목
fdr.StockListing('KRX-DELISTING', '2020-01-01', '2023-12-31') # 지정 기간 동안 상장폐지된 종목
fdr.StockListing('KRX-DELISTING', '2023', '2024') # 2023년 상장폐지 종목
```

## 데이터 소스 
KRX, NAVER, YAHOO에 대한 정책 일관성 정리

```python
import FinanceDataReader as fdr

# 지정하지 않은 경우 (NAVER에서 가져오며 2000년 이후 데이터)
fdr.DataReader('000100') # (기간 지정 하지 않은 경우) 
fdr.DataReader('000100', '2023') # 2023년 ~ 현재까지 가격 데이터
fdr.DataReader('000100', '2023', '2024') # 2023년 데이터

# KRX (2000년 이전 데이터 가능, 상세한 추가 필드)
fdr.DataReader('KRX:000100') # (기간 지정 하지 않은 경우) 1995-05-02 ~ 현재, 2년단위로 가져와  합쳐서 반환합니다
fdr.DataReader('KRX:000100', '2020') # 2020년 ~ 현재까지 가격 데이터
fdr.DataReader('KRX:000100', '1900') # 최대 데이터 (1995-05-02 ~ 현재까지)
fdr.DataReader('KRX:000100', '2023-09-23', '2024-12-31') # (기간 지정 O) 2년 단위로 가져와 합쳐서 반환

# NAVER
fdr.DataReader('NAVER:000100') # NAVER지정, 2000년 이후 데이터
fdr.DataReader('NAVER:000100', '2023') # 2023년 ~ 현재까지 가격 데이터
fdr.DataReader('NAVER:000100', '2023', '2024') # 2023년 데이터

# YAHOO
fdr.DataReader('YAHOO:000100.KS') # 2000년 이후 데이터
fdr.DataReader('YAHOO:000100.KS', '2023') # 2023년 ~ 현재까지 가격 데이터
fdr.DataReader('YAHOO:000100.KS', '2023', '2024') # 2023년 데이터
```

## fdr.StockListing('KRX-DESC') #208
fdr.StockListing('KRX-DESC') 상장법인에 대한 정보를 제공하는 원래 목적에 충실하기 위해 
결과에 포함했던 우선주 종목이름과 코드를 제외 #208

