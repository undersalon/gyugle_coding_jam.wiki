## 규글코드잼

### 로컬 개발은 어떻게 하나요?
* npm 사용
```
# open terminal 1
npm run start    # open local dev server localhost:9000
```
```
# open terminal 2
npm run dev   # watch source change and redeploy bundle.js file
```
* yarn 사용
```
# open terminal 1
yarn start    # open local dev server localhost:9000
```
```
# open terminal 2
yarn dev   # watch source change and redeploy bundle.js file
```

### production 번들파일은 어떻게 만드나요?
* 웹팩 빌드 시 개발용(`--mode=development`) / 서비스용(`--mode=production`) 이 나뉘게 되는데요!
* git repo에 서비스할 `doc/bundle.js`를 만들기 위해선,   
   `npm run deploy` 또는 `yarn deploy`를 해주면 됩니댱 :)

