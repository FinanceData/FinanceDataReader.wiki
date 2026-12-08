## FinanceDataReader v0.9.208 Release Note

2026-12-08 하루 동안 0.9.203부터 0.9.208까지 여섯 번 배포했습니다. 이 문서는 그동안 바뀐 내용을 한 번에 정리한 것입니다.

이번 작업의 방향은 FinanceDataReader의 기본 설계와 같습니다. **회원가입, 인증, API 키 설정 없이 설치만 하면 바로 데이터를 가져올 수 있어야 한다**는 것입니다. 데이터 소스가 로그인을 요구하거나 페이지 구조를 바꾼 곳은 공개 캐시나 인증이 필요 없는 다른 엔드포인트로 옮겼습니다.

업데이트:

```bash
pip install -U finance-datareader
```

---

## 새로 추가된 데이터

### 1) 국내 금시세 (원/g) — #321

KRX 금시장 금 시세입니다. 2014-03-24부터 받을 수 있습니다. (#247)

```python
df = fdr.DataReader('KRX:04020000')            # 국내 금 원/g
df = fdr.DataReader('NAVER:M04020000', '2024') # 같은 데이터
```

### 2) 국내 휘발유·경유 평균가 (원/L) — #322

전국 평균 휘발유, 경유 가격입니다. 2008-04-15부터 받을 수 있습니다.

```python
df = fdr.DataReader('NAVER:OIL_GSL')         # 휘발유
df = fdr.DataReader('NAVER:OIL_LO')          # 경유
df = fdr.DataReader('NAVER:OIL_GSL,OIL_LO')  # 종가를 열로 합쳐서
```

금시세와 유가는 종가와 등락률만 제공합니다. 시가, 고가, 저가는 `NaN`입니다.

### 3) 국채 수익률 — #311

`KR10YT=RR` 같은 국채 수익률 심볼이 `HTTP Error 404`로 실패하던 문제를 고쳤습니다. 이제 네이버에서 받으며, 최근 약 3년치입니다. (#201)

```python
df = fdr.DataReader('KR10YT=RR')                    # 한국 국고채 10년
df = fdr.DataReader('KR1YT=RR,KR3YT=RR,KR10YT=RR')  # 여러 만기를 한번에
df = fdr.DataReader('US10YT=RR')                    # 미국 국채 10년
```

---

## KRX 데이터

KRX 데이터는 [fdr_krx_data_cache](https://github.com/FinanceData/fdr_krx_data_cache)를 통해서만 가져오도록 정리했습니다(#323). 이제 data.krx.co.kr에 직접 요청하는 경로가 없습니다.

### 다시 동작하는 것

```python
df = fdr.SnapDataReader('KRX/INDEX/STOCK/1001')  # 코스피 지수 구성종목
df = fdr.DataReader('KRX-INDEX:1001', '2023')    # 코스피 (2001: 코스닥, 1028: 코스피 200)
df = fdr.DataReader('KRX:KOSPI', '2020')         # KRX:KS11, KRX:KQ11, KRX:KS200 등도 같은 캐시
df = fdr.DataReader('^KS200')                    # 야후에 과거 데이터가 없어 KRX 코스피 200 캐시로 (#314)
```

### 캐시에 없어 안내 오류를 내는 것

아래 조회는 전에는 `JSONDecodeError`로 실패했습니다. 이제는 대신 쓸 방법을 알려주는 `ValueError`를 냅니다.

| 조회 | 대신 쓸 방법 |
|---|---|
| `KRX:005930`, `KRX-DETAIL:005930` 개별종목 가격 | `005930`(네이버, 최근 3,000 거래일) 또는 `YAHOO:005930.KS`(2000년~) |
| `KRX-DELISTING:036360` 상장폐지 종목 가격 | 목록은 `fdr.StockListing('KRX-DELISTING')`으로 조회 가능 |
| 코스피·코스닥·코스피 200 외의 `KRX-INDEX:` 지수, 코스피 외의 지수 구성종목 | 오류 메시지에 캐시에 있는 코드가 나옵니다 |

캐시에 없는 지수 코드(예: `KRX-INDEX:1101`)는 전에는 빈 DataFrame을 돌려줬지만 이제는 `ValueError`를 냅니다.

### 종목 리스팅

* 등락률 컬럼 이름의 오타 `ChagesRatio`를 `ChangesRatio`로 바로잡았습니다. (#283, #273)
* 예전 이름 `df['ChagesRatio']`도 그대로 읽힙니다. 다만 `FutureWarning`이 나오니 새 이름으로 바꿔 주세요. (#298)
* 캐시 CSV에서 읽을 때 생기던 `Unnamed: 0` 컬럼을 없앴습니다. (#316)
* 2월 29일에 시작하는 기간을 조회하면 실패하던 문제를 고쳤습니다. (#290, #299)

---

## 네이버 증권 리뉴얼 대응

네이버가 2026-09-10에 예전 `finance.naver.com` 페이지를 닫으면서(#285) 여러 기능이 실패했습니다. 새 사이트가 쓰는 JSON API로 옮겼습니다. 결과 컬럼은 가능한 한 예전과 같게 맞췄습니다.

| 기능 | PR |
|---|---|
| `fdr.SnapDataReader('NAVER/INVESTORS/005930')` 투자자별 매매동향 | #300 |
| `fdr.SnapDataReader('NAVER/FINSTATE/005930')` 재무제표 등 wisereport 데이터 (#294) | #302 |
| `naver.snap.stock_price_minute()` 분봉 | #303 |
| `naver.snap.sector_stock_list()` 업종별 종목 | #304 |
| `naver.snap.stock_price_day()` 일봉 날짜 필터 | #305 |
| `naver.snap.factors()` 종목 지표 | #306 |
| `naver.snap.marcap()` 시가총액 순위 | #307 |
| `naver.snap.up()` 상승률 순위 | #308 |

---

## 야후 파이낸스

* 종료일이 결과에서 빠지던 문제를 고쳤습니다. `fdr.DataReader('AAPL', '2026-11-24', '2026-12-04')`에 12-04가 들어갑니다. (#296, #280)
* 같은 날짜가 두 줄로 나오던 일봉을 하루 한 줄로 정리했습니다. 마지막 시세가 비어 있으면 값이 있는 시세를 남깁니다. (#291, #301, #272)
* `CNY/KRW` 환율이 하루치만 나오던 문제를 고쳤습니다. 야후의 `CNYKRW=X`에 과거 데이터가 없어 `KRWCNY=X`의 역수로 계산합니다. (#310, #167)

---

## 한국은행 ECOS

API 키 없이 쓸 수 있습니다.

```python
df = fdr.DataReader('ECOS:722Y001/0101000', '2020')  # '통계표코드/항목코드', 한국은행 기준금리 (#320)
keystat = fdr.SnapDataReader('ECOS/KEYSTAT/LIST')     # 100대 통계지표 목록과 키
df = fdr.DataReader('ECOS-KEYSTAT:K051')              # 100대 통계지표
```

* `ECOS:` 심볼을 제대로 된 통계 조회 요청으로 보내도록 고쳤습니다. 데이터 주기(일·월·분기 등)는 ECOS에서 자동으로 찾습니다. (#320)
* 100대 통계지표 목록을 ECOS에서 실시간으로 읽습니다. ECOS가 지표를 바꿔도(예: K268 폐지, K270 추가) 따라갑니다. 폐지된 키는 안내 오류를 냅니다. (#312, #235)

---

## 기타

* pandas 3.x에서 경고가 나던 `inplace=True` 호출 22곳을 모두 바꿨습니다. (#318)
* NAVER 스냅샷 예제를 실제로 동작하는 경로로 고쳤습니다. (#297)
* README를 한국어(`README.md`)와 영어(`README.en.md`)로 나눴습니다. 모든 예제를 실제 데이터로 실행해 확인했습니다. (#324)

---

## 알려진 제한

* 국내 종목 가격의 기본 소스(네이버)는 최근 3,000 거래일까지만 제공합니다. 더 오래된 데이터는 `YAHOO:005930.KS`(코스닥은 `.KQ`)를 쓰세요.
* KRX 개별종목 가격, 상장폐지 종목 가격, 코스피 외의 지수 구성종목은 아직 캐시에 없습니다.

---

## 기여해 주신 분

[@mameikagou](https://github.com/mameikagou) (#283), [@qorud02](https://github.com/qorud02) (#290, #291, #297, #301), [@deylley](https://github.com/deylley) (#296)

감사합니다.
