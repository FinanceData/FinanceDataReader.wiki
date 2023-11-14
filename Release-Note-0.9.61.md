## 캔들 차트기반을 bokeh 에서 plotly로 변경

```python
import FinanceDataReader as fdr

df = fdr.DataReader('KS11', '2023-01-01', '2023-06-30')
fdr.chart.plot(df)
```

