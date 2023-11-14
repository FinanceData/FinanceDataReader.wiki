## 캔들 차트기반을 bokeh 에서 plotly로 변경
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

다양한 기술적 지표와 사용자 정의 annotation을 추가하고 있습니다.

