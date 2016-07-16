## supervisor란
node.js 프로그램을 실행시켜주는 프로그램.  
`node`명령어로 실행시 server side javascript 파일이 변경시 node 서버를 개발자가 직접 다시 실행해주어야 변경된 내용이 반영된다.  
하지만 supervisor로 실행 하면 파일 변경시 자동으로 재시작 해준다.  
[supervisor 가이드](https://www.npmjs.com/package/supervisor)

## 설치
`$ npm install supervisor -g`  

## 사용법
`$ supervisor 파일명`  
ex)`$ supervisor test.js`
