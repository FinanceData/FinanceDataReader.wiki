

## KRX 종목 리스팅에 우선주 종목 코드및 상세 필드 추가
개별 종목에 대한 상세항목이 추가되었고, 상장회사 코드와 함께 우선주와 공모 펀드 종목이 추가되었습니다.

한국거래소(KRX) 종목 리스팅에 기존의 
* 회사명(Name)
* 종목코드(Symbol)
* 업종(Sector)
* 주요제품(Industry)

위 항목외에 다음 상세 항목이 추가되었습니다.

* 상장일(ListingDate)
* 결산월(SettleMonth)
* 대표자명(Representative)
* 홈페이지(HomePage)
* 지역(Region)

### 이전 버전

<img src="https://i.imgur.com/ZuMUuXt.png" >

### 업데이트 버전 (0.9.3)

<img src="https://i.imgur.com/9I5OJ2y.png" >

## 미국 주식의 CLASS에 대한 가격 조회 가능
하나의 상장회사에 여러 클래스가 존재하는 경우(종목 심볼이 여러개) 가격 데이터 수집 불가 문제 FIX

예를 들어, Hersha Hospitality Trust 에 다양한 종목 HT, HT^C, HT^D, HT^E 조회 가능하도록 수정

## 기타 BUG FIX
* #issues/31 BFb (Brown-Forman Corp) 가격 데이터 조회 불가 (종목 심볼에 대소문자가 섞여 있는 경우) → FIX
* #issues/30 조회 일자 범위에 가격이 없는 경우(상장 이전 날짜 범위) IndexError → FIX
