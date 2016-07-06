# Node.js
server side javascript  
[node.js 홈페이지](https://nodejs.org/en/)
## 설치하기
### osx
1. [다운로드](https://nodejs.org/en/download/)
2. 적당한 위치에 압축을 풀고 환경변수에 값 설정  
 `$vi ~/.bash_profile`  
환경 변수 추가  
_export NODEJS_HOME=/Users/username/Library/node-v4.4.6-darwin-x64_  
_export PATH=$PATH:$NODEJS_HOME/bin_  
 `$source ~/.bash_profile`  
3. `$ node --version` 설치확인

## 실습
### Hello World  
1. hello.js 파일 생성.  
`console.log('Hello server side javascript');`  
2. `$node hello.js`
3. 터미널에서 `ctrl + c` 키 입력으로 서버 종료

### Hello World (server side)
1. webserver.js 생성
  ```javascript
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```
2. `$ㅜnode webserver.js` 서버 실행  
3. [http://127.0.0.1:3000/](http://127.0.0.1:3000/) 접속.  
4. 서버 종료시에는 터미널에서 `ctrl + c` 키 입력