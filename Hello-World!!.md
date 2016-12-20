
<br></br>
리액트를 사용하기 위해서는 먼저 리액트 라이브러리가 필요합니다.<br>
더이상 http://reactjs.com에서 다운로드 링크를 제공하지 않기 때문에 https://facebook.github.io/react/docs/installation.html를 참고하여 설치를 진행합니다.<br>
npm을 사용하여 설치하므로 Nodejs를 설치하여야 합니다.<br></br>

예제는 매우 간단하게 작성할 예정으로 꼭 필요한 라이브러리만을 직접 지정하여 사용합니다.<br>

간단한 예제를 살펴보겠습니다.

<pre>
<!DOCTYPE html>
<html>
  <head>
    <title>Hello React 01</title>
    <meta charset="utf-8">
  </head>
  <body>
    <div id="app">
      <!-- 앱이 렌더링 되는 위치-->
    </div>
    <!-- 페이지 렌더링을 우선하기 위해 스크립트 참조를 하단에 위치한다.-->
    '<script src="../node_modules/react/dist/react.js"></script>
    '<script src="../node_modules/react-dom/dist/react-dom.js"></script>
    <script>
     //앱 코드
    </script>
  </body>
</html>
</pre>


 * ReactDOM은 화면에 렌더링 즉 UI를 그려주는 객체입니다.<br></br>
<br></br>
 * 이름이 비슷한 React.DOM 이라는 객체도 존재하는데 이 객체는 DOM요소를 제공합니다. (ex: span, div ...)<br></br>
<br></br>
 * ReactDOM 과 React.DOM은 성격이 다른 객체라는 것을 인식하여야 합니다.<br></br>
<br></br>
 * DOM 속성을 컨트롤할때 class와 for는 예약어로 사용할 수가 없습니다.<br></br>
<br></br> 
 * 이는 각각 ClassName과 htmlFor를 사용하도록 하고 있습니다.<br></br>
<br></br> 
 * style은 자바스크립트 객체를 사용하여야 합니다. 아래 예를 확인 합니다.<br></br>
  - font-family(X) -> fontFamily(O)<br></br>
<br></br> 
 * CSS 프로퍼티를 사용할 때에는 자바스크립트 API이름을 사용하여야 한다는 사실을 인지합니다.<br></br>
<br></br>
예)
<pre>
<code>
{
  className: "pretty",  //className 사용
  htmlFor: "me",
  style: {
    background: "black",  //css객체 이름을 사용하지 않고 javascript API를 사용
    color: "white",
    fontFamily: "Verdana"
  }
}
</code>
</pre>
<br></br>
[예제코드링크](https://github.com/lbass/react-tutorials/tree/master/page/ch_01)