- 모의투자는 Cointap 에서 제공하는 API들을 우회하여 제공함
- 회원 가입은 [코인탭](http://cointap.co.kr) 에서 진행한다
- 회원가입 후 모의투자를 시작하면 3천만원(가상)이 지급된다

### 1. 랭킹 페이지
- [링크](http://coin.undersalon.com/rank.html)
- 랭킹은 내가 가진 코인들의 현재 원화 기준으로 측정한다


### 2. API 문서
- [링크](http://coin.undersalon.com/swagger-ui.html)


### 3. 예제/모의투자 페이지
- [링크](http://coin.undersalon.com/)


### 4. 백그라운드 구조
```
[언더싸롱 API] --> [CoinTAP서버] --> [빗썸/코인원/코빗]
     |
     |
     V
  [H2집계DB]
```