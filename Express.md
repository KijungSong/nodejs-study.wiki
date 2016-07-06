## Express란
Node.js를 위한 웹 프레임워크  
[공식사이트](http://expressjs.com/)

## 설치
### osx (윈도우도 다를거 없음)
현재 프로젝트가 [[npm]]프로젝트로 초기화 되어 있어야한다.  
`$ npm init`  
Express를 설치 한다. `--save`옵션을 통해 package.jong에 종속성을 추가.  
`$ npm install express --save`  
자세한 내용은 [Express 공식사이트 설치 방법](http://expressjs.com/ko/starter/installing.html) 참고.

## 실습
### HelloExpress
1. HelloExpress.js 파일 생성.
  ```javascript
const serverinfo = require('./serverinfo');  // 서버정보(ip,port)정보를 가진 .js파일
var express = require('express');            // express 라이브러리를 import한다.
var app = express();                         // express를 생성하여 app 변수에 저장.

app.listen(serverinfo.port, function(){      // serverinfo.port에 설정한 포트값으로 listen 한다. 
    console.log('Connected!!!');             // listening이 성공하면  두번째 인자인 콜백 메서드를 호출한다.
})

app.get('/', function(req, res){             // get 라우팅을 설정하고 해당 1번째 인자로 전달단 path에 접속시
    res.send("hello express!!");               // 두번째 인자 콜백 메서드를 호출하여 결과값을 보내준다.
})
  ```
2. `$ㅜnode webserver.js` 서버 실행.  
3. tip: [Express 라우팅이란](http://expressjs.com/ko/guide/routing.html)