<br></br>
* React에서는 컴포넌트가 자신을 렌더링할때 사용하는 데이터인 상태 개념이 있습니다.<br></br>
<br></br>
* 상태를 변경할 때 React는 UI를 재구축하게 되는데 상태의 변경은 setState()를 호출합니다.<br></br>
<br></br>
* 값이 바뀌지 않아도 setState()가 호출되면 리액트는 UI를 업데이트합니다.<br></br>
<br></br>
* UI의 업데이트는 리액트에서 담당을 하므로 개발자는 state의 데이터만 신경을 쓰면 됩니다.<br></br>
<br></br>
* state 객체는 접근이 가능하지만 setState()를 통해 접근하여야 내부적인 메커니즘이 사용됩니다.<br></br>
<br></br>
* 따라서 this.state 직접 업데이트 하는 것은 예기치 못한 상황을 불러오게 됩니다. (this.props의 경우와 비슷합니다.)<br></br>
<br></br>

[예제코드링크](https://github.com/lbass/react-tutorials/blob/master/page/ch_02/2.state.html)