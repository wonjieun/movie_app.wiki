# Requirements

### [install the Ubuntu Bash Shell](https://blogs.msdn.microsoft.com/eva/?p=7633)
### [npm](https://www.npmjs.com/)
### [Node.js](https://nodejs.org/en/)
### [Yarn](https://yarnpkg.com/lang/en/)

***

# Create React App

CRA (Create-React-App) 장점 : <em>Configuration</em>을 하지 않아도 된다 !<br/>

> **webpack**

* React 코드를 브라우저가 이해할 수 있는 코드인 Javascript로 변경
* 최근 자바스크립트 버전(ECMAscript 6)을 브라우저가 이해할 수 있도록 변경
* React 코드를 Javascript로 바꿔주는 툴이 필요하다. = 트랜스파일러 (Transfiler) = webpack
* React를 사용하려면 webpack과 같은 모듈번들러 (Module Bundler)가 필요
* 페이스북이 제공하는 '**create-react-app**'을 통해 해결<br/>
[webpack 참고1](https://webpack.github.io/)<br/>
[webpack 참고2](https://webpack.js.org/)

### [create-react-app](https://github.com/facebook/create-react-app)

> webpack과 같은 툴을 사용할 필요 없이 React Application을 만들어주는 툴<br>
> create-react-app 문구 안에 webpack 파일이 숨어있다

    npm install -g create-react-app

    npx create-react-app movie_app
    cd movie_app
    yarn start
    code .


## <em>쉽게 install, 바로 코딩 시작 !</em>
