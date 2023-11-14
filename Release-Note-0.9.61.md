## 1) 캔들 차트기반을 bokeh 에서 plotly로 변경
```python
import FinanceDataReader as fdr

df = fdr.DataReader('KS11', '2023-01-01', '2023-06-30')
```
위와 같이 코스피지수(KS11) 데이터를 가져왔다면,  
단 한줄의 코드로 df 를 캔들차트로 그릴 수 있습니다.

```python
fdr.chart.plot(df)
```

![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/13969943-d391-4433-a07c-6975c605b767)

다양한 기술적 지표와 사용자 정의 annotation 을 추가하고 있습니다.

사용자 정의 이동평균선 추가
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/01ea42ed-e95e-489f-87e6-ad10ff0ffea5)

사용자 정의 구간 하일라이트 추가 (빨간색 영역)
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/ce55eaa3-9700-4511-a654-7fe4ad84b2be)

상세한 내용은 추가 문서화를 공지합니다.

https://facebook.com/financedata

## 2) SnapDataReader 추가
`fdr.DataReader(symbol, start, end)` 는 특정 데이터를 start 에서 end 까지 시계열 데이터(주로 가격 데이터)를 가져오는 기능을 수행합니다.  
FinanceDataReader 에 SnapDataReader()가 추가 됩니다. SnapData는 시계열 데이터가 아닌 현시점에서 스냅샷으로 제공되는 데이터들을 제공합니다.
첫번째 제공 데이터로 한국거래소의 모든 지수 목록을 제공합니다. 또한 해당 지수를 구성하는 종목 리스트 정보도 제공합니다.
향후, 네이버 파이낸스, 전자공시 데이터 등 다양한 스냅샵 데이터를 제공할 예정입니다.

```python
import FinanceDataReader as fdr 

# KRX 지수목록
df = fdr.SnapDataReader('KRX/INDEX/LIST') 
df
```
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/a4a4722e-055f-41f4-9ec3-019b808a5823)

```python
# 코스피 대형주 종목 리스트
df = fdr.SnapDataReader('KRX/INDEX/STOCK/1002')
df
```
![image](https://github.com/FinanceData/FinanceDataReader/assets/806717/04b31d1d-cd25-4e15-aa03-493a8d0e2a74)


## 3) 데이터소스 표기법 정리


## 4) TDD로 기능관리
다양한 데이터를 다루다 보니 일일이 테스트하기 어렵습니다. TDD로 테스트를 자동화하고 있습니다. 어떤 기능이 추가되고 테스트 되고 있는지 확인하시려면 아래 URL을 참고하세요.

https://github.com/FinanceData/FinanceDataReader/blob/master/tests/test_main.py


