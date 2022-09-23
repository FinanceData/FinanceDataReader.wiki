## 1. investing 403 문제 fixed #130 #152
2022년 9월 15일 부터 발생한 investing 내부 변경에 따른 문제를 위회하여 fix 하였습니다.
(investing.com 자체 내부 api를 사용하는 형식으로 바뀌고, api에 대한 인증을 사용하는 형식으로 변경)


## 2. no table found 에러, JSONDecodeError 에러 fixed #133 
6월 22일 부터 간간이 문제로 이슈가 되었던 investing의 속도 제한(Rate Limiting)문제를 우회하는 방향으로 해결하였습니다.
속도 제한(Rate Limiting)에 대해서는  상세한 내용은 아래를 참고하세요.
* [Configuring Cloudflare Rate Limiting](https://support.cloudflare.com/hc/en-us/articles/115001635128-Configuring-Cloudflare-Rate-Limiting)
* [Cloudflare 속도 제한 구성(한국어)](https://support.cloudflare.com/hc/ko/articles/115001635128-Cloudflare-%EC%86%8D%EB%8F%84-%EC%A0%9C%ED%95%9C-%EA%B5%AC%EC%84%B1) 

## 3. fdr.StockListing("ETF/US")
수정 반영 하였습니다.

## 4. 기타 작은 문제들을 FIX 
#137 

FutureWarning 등을 수정하였습니다.

```python
df['Symbol'] = df['Symbol'].str.replace('.', '', regex=False) # 수정
```
