## body-parser란
node.js의 body parsing 미들웨어

## 설치
### osx (윈도우도 다를거 없음)
현재 프로젝트가 [[npm]]프로젝트로 초기화 되어 있어야한다.  
`$ npm init`  
body-parser를 설치 한다. `--save`옵션을 통해 package.json에 종속성을 추가.  
`$ npm install body-parser --save`  
자세한 내용은 [body-parser 가이드](https://www.npmjs.com/package/body-parser) 참고.

## 실습
### 적용 방법.
1. 아래 두줄 추가.
  ```javascript
var bodyParser = require('body-parser');
app.use(bodyParser.urlencoded( {extended: false} ));
  ```

2. 적용된 파일: [helloPostMethod.js](https://github.com/KijungSong/nodejs-study/blob/master/helloPostMethod.js#L4-L9) 참고.