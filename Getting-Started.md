# w5grid-xml-node
[W5Grid](https://w5.io)가 XML 방식으로 Server-Side 와 통신하는 예제이다.  

Front-End 와 Server-Side 의 통신에 사용되는 데이터 타입에 촛점을 맞췄기 때문에 별도의 DB를 이용하지는 않았다. 

Server-Side 는 [Express.js](http://expressjs.com) 를 사용하였다.  

W5Grid는 JSON 을 이용함으로 서버로 데이타 전송 시 XML 로 변환하고, 서버의 XML 응답을 JSON 으로 변환하는 방식으로 동작한다.  

성능을 위해서는 Server-Side 에서 데이터 변환을 추천한다.

Server-Side 에서는 `express-xml-bodyparser` 를 이용해서 XML 요청을 파싱한다.  

## Installation
npm registry 로부터 다음과 같이 설치한다.  

```
$ npm install w5grid-xml-node
```

`Bower` 를 이용해서 `w5` 와 `x2js` 를 설치한다.  

'x2js' 는 XML 과 JSON 변환에 사용된다.  

```
$ bower install w5
$ bower install x2js
```

필자는 `.bowerrc` 설정에 따라 'bower' 로 설치한 컴포넌트들이 `components` 에 설치되었지만 bower 기본 directory 는 `bower_components` 이다.  

필요한 경우 `/app.js` 의 `express.static` 부분을 수정한다.  

```
app.use(express.static(path.join(__dirname, 'components')));
```

## Execute
프로젝트는 Express 4 프로젝트 생성 시 주어지는 [템플릿](http://expressjs.com/starter/generator.html)을 기준으로 구성되었다.  

따라서 `bin/www` 가 entry point 이다.  

`3000` port 에서 listen 하며, app.js 에 bodyParser 를 포함한 설정 및 라우팅 정의가 되어 있다.  

Working directory 에서 Express 를 실행한다.  

```
$ node bin/www
```

## Test
Server-Side 와 비동기 통신하는 샘플을 위해 `Promise` 를 사용하였다.  

Browser limitation exists when using browser Native Promise object without external library.  
Check [Can I use](http://caniuse.com/promises) for the supported browers.  

샘플 프로그램들은 `public/` 디렉토리에 위치한다.  

'public' 과 'components' 디렉토리는 static path 로 지정되어 있음으로 Front-End 에서 해당 디렉토리 하위로 직접 접근한다.  

On the browser, type the following URL to see the test result.  

```
http://localhost:3000/fetch.xml.html
http://localhost:3000/sync.xml.html
```

Inswave 의 ProWorks 를 테스트하기 위해서는 아래 샘플을 이용한다.  

```
http://localhost:3000/fetch.xml.proworks.html
http://localhost:3000/sync.xml.proworks.html
```
자세한 설명은 [W5Grid](#) 가이드를 참조한다.  
