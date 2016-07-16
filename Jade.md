## Jade란
템플릿 엔진. View부분(html)을 좀 더 손쉽게 작성하기 위해 사용함.  
[[Express]]와 함께쓰면 시너지가 좋다.  
[공식사이트](http://jade-lang.com/): 접속해서 제이드 문법을 웹에서 바로 연습 할 수있다.  

## 설치
### osx (윈도우도 다를거 없음)
현재 프로젝트가 [[npm]]프로젝트로 초기화 되어 있어야한다.  
`$ npm init`  
Express를 설치 한다. `--save`옵션을 통해 package.json에 종속성을 추가.  
`$ npm install jade --save`  
자세한 내용은 [Jade 공식사이트 설치 방법](http://jade-lang.com/api/) 참고.

## 실습
### helloJadeTempletEngine
1. [helloJadeTempletEngine.js](https://github.com/KijungSong/nodejs-study/blob/master/helloJadeTempletEngine.js) 파일 생성.
  ```javascript
const serverinfo = require('./serverinfo');
var express = require('express');
var app = express();

// view engine으로 jade를 사용한다는것을 알림
app.set('view engine', 'jade');
// view의 위치(폴더)를 설정해준다. 디폴트 값이 ./views 이다.
app.set('views', './views');

app.listen(serverinfo.port, function(){
    console.log('Connected!!!');
})

// Hello Jade
app.get('/', function(req, res){
  // 'hello.jade' 파일을 웹페이지로 랜더링해서 클라이언트로 전송하는 메서드.
  // 이때 hello.jade 파일은 위에서 설정한 views에 위치하여야한다.
  res.render('hello');
})

// Jade에서 server-side에서 동적으로 생성한 값을 넘기는 방법
// res.render의 두번째 객체에 Key:Value 형태로 설정을하면,
// Jade에서 'tag= key' 형태로 사용 가능.
app.get('/curtime', function(req, res){
  // 'curtime.jade' 파일을 웹페이지로 랜더링해서 클라이언트로 전송하는 메서드.
  // 이때 curtime.jade 파일은 위에서 설정한 views에 위치하여야한다.
  res.render('curtime',{time:Date()});
})

  ```
2. views/[hello.jade](https://github.com/KijungSong/nodejs-study/blob/master/views/hello.jade), views/[curtime.jade](https://github.com/KijungSong/nodejs-study/blob/master/views/curtime.jade) 파일 생성.  

3. `$ node helloJadeTempletEngine.js` 서버 실행 후 아래 url로 접속해서 결과 확인.  
  * http://localhost/
  * http://localhost/curtime