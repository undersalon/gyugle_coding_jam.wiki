- 모의투자는 Cointap 에서 제공하는 API들을 우회하여 제공함
- 회원 가입은 [코인탭](http://cointap.co.kr) 에서 진행한다
- 회원가입 후 모의투자를 시작하면 3천만원(가상)이 지급된다

### 1. 랭킹 페이지
- [링크](http://coin.undersalon.com/rank.html)
- 랭킹은 내가 가진 코인들의 현재 원화 기준으로 측정한다


### 2. API 문서
- [링크](http://coin.undersalon.com/swagger-ui.html)
- API 테스트가 가능한 페이지
- 회원가입 후 로그인을 하면 내려주는 token을 가지고 거래를 할 수 있다.
- Coin tap 에서 제공하기 때문에 어느정도 제약이 있을 수 있음

### 3. 예제/모의투자 페이지
- [링크](http://coin.undersalon.com/)
- 수기로 투자 할 수 있음 (로그인)
- 개발자 모드에서 파라미터 확인 가능)

### 4. 백그라운드 구조
```
[언더싸롱 API] --> [CoinTAP서버] --> [빗썸/코인원/코빗]
     |
     |
     V
  [H2집계DB]
```