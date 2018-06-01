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
### 5. 간단한 봇 코드
```python
import json
import requests
import time

headers = {'Content-Type': 'application/json'}
id='cnabro91@gmail.com'
def get_token(id, password):
	login_url_format = 'http://coin.undersalon.com/login?id={0}&password={1}'
	api_url = login_url_format.format(id, password)
	response = requests.get(api_url, headers=headers)

	if response.status_code == 200:
		return json.loads(response.content.decode('utf-8'))['auth']
	else:
		return None

def buy(token, price, coin):
	buy_url_format = 'http://coin.undersalon.com/buy?auth={0}&coin=BTC&corp=BT&price={1}&unit={2}'
	api_url = buy_url_format.format(token, price, coin)
	response = requests.get(api_url, headers=headers)

	if response.status_code == 200:
		print('buy {0}'.format(price))
		return json.loads(response.content.decode('utf-8'))['status']
	else:
		print(response.content.decode('utf-8'))
		return None

def sell(token, price, coin):
	sell_url_format = 'http://coin.undersalon.com/sell?auth={0}&coin=BTC&corp=BT&price={1}&unit={2}'
	api_url = sell_url_format.format(token, price, coin)
	response = requests.get(api_url, headers=headers)

	if response.status_code == 200:
		print('sell {0}'.format(price))
		return json.loads(response.content.decode('utf-8'))['status']
	else:
		print(response.content.decode('utf-8'))
		return None

def hoga(token):
	hoga_url_format = 'http://coin.undersalon.com/hoga?auth={0}&coin=BTC&corp=BT'
	api_url = hoga_url_format.format(token)
	response = requests.get(api_url, headers=headers)

	if response.status_code == 200:
		last_price = json.loads(response.content.decode('utf-8'))['last_price']
		print('current:{0}'.format(last_price))
		return last_price
	else:
		print(response.content.decode('utf-8'))
		return None

def my(token,id):
	my_url_format = 'http://coin.undersalon.com/my?auth={0}&coin=BTC&corp=BT&id={1}'
	api_url = my_url_format.format(token,id)
	response = requests.get(api_url, headers=headers)

	if response.status_code == 200:
		result = json.loads(response.content.decode('utf-8'))
		print('total_coin : ' + result['total_coin'])
		return result['total_coin']
	else:
		print(response.content.decode('utf-8'))
		return None

last_price = 0;

token = get_token('cnabro91@gmail.com','123456')

print('login success : {0}'.format(token))

while True:
	time.sleep(3)
	last_price = hoga(token)
	current_coin = my(token,id)

	print(current_coin)

	if float(current_coin) <= 0.1:
		buy(token,last_price, 0.1)
	else:
		sell(token,last_price, 0.1)
```

