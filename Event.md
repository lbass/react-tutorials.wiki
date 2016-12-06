리액트에서는 성능과 편의성, 유효성 유지를 위해 자체 합성 이벤트 시스템을 이용합니다.
이러한 방식을 채택한 이유를 알기 위해 기존 이벤트 처리 방식을 살펴보도록 하겠습니다. 

기존의 이벤트 처리 방식

<pre><code>
<button onclick="doStuff">
</code>
</pre>

위의 방식은 인라인 이벤트 핸들러를 사용하는 방식입니다. 코드가 단순하여 읽기가 쉽습니다.
하지만 이러한 방식은 리스너를 두개 이상 추가하기가 어렵고, 만일 이러한 코드가 타 개발자로 부터 
제공받은 코드 안에 있을 경우 추적이 어렵게 됩니다.
이러한 문제점을 해결하기 위해 addEventListener를 활용한 이벤트 위임방법을 사용합니다.
이제 이벤트 위임을 이용하는 방법을 보겠습니다.
<pre>

<div id="parent">
  <button id="ok">OK</button>
  <button id="cancel">Cancel</button>
</div>

<script>
document.getElementById('parent').addEventListener('click', function(event) {
  var button = event.target;
  switch(button.id) {
    case 'ok' :
      console.info('OK!');
      break;
    case 'cancel' :
      console.info('Cancel');
      break;
    default :
      new Error('Unexcepted button ID');
  }
});
</script>

</pre>

하지만 이 이벤트 위임방식도 다음과 같은 문제가 있습니다.

1. 리스너 선언이 UI컴포넌트와 떨어져 있기 때문에 원하는 코드를 찾고 디버그하기 힘이 듭니다.
2. 브라우저 간의 차이로 코드가 길어져야 합니다.

이러한 이유들로 리액트에서는 브라우저 이벤트를 랩핑하고 정규화하는 합성이벤트를 사용합니다.
그 결과 브라우저 불일치문제를 해결하고 구문도 UI와 이벤트 리스너를 함께 유지하기 쉽도록 만들어줍니다.
리액트의 이벤트에 대해 알아보도록 하겠습니다.

### SyntheticEvent - 합성이벤트
DOM의 이벤트를 랩핑한 객체입니다. 인터페이스는 다음과 같습니다.

`boolean bubbles`
`boolean cancelable`
`DOMEventTarget currentTarget`
`boolean defaultPrevented`
`Number eventPhase`
`boolean isTrusted`
`DOMEvent nativeEvent`
`void preventDefault()`
`void stopPropagation()`
`DOMEventTarget target`
`Date timeStamp`
`String type`