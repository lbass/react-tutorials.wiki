
<br>
Props란 컴포넌트 내부의 immutable data로 읽기 전용이라 생각하면 됩니다.<br>
컴포넌트를 사용할때 넘겨주는 인자값으로 이 Props에 따라 다르게 렌더링 또는 작동하게 됩니다.<br>
이 Props는 컴포넌트 내부적으로 this.props를 통해 접근할 수 있습니다.<br>
예를 들어 name 속성에 접근하기 위해서는 this.props.name을 사용하여 접근할 수 있습니다.<br>
다만 값을 변경 하기 위해서는 this.props.name을 사용하는 것이 아니라 this.name을 사용해야 합니다.<br>
실제로 ECMA-Script5에서는 this.props를 변경 할 수 없도록 강제하고 있습니다.<br>

<pre>
      _textChange: function(ev) {
        console.group("_textChange");
        console.log("textarea의 값 변경 시 실행합니다.");
        console.log("setState를 실행합니다.(값이 변경되지 않아도 setState를 호출하면 render가 호출됩니다.)");
        this.setState({
          text: ev.target.value
        });
        console.log("setState로 상태를 변경 시키면 render함수를 다시 실행합니다.");
        console.groupEnd("_textChange");
      },

      render: function() {
        console.group("render");
        console.log("최초 로딩시와 setState가 호출되면 화면을 갱신합니다.");
        console.log("화면을 갱신합니다.");
        console.groupEnd("render");
        return React.DOM.div(null,
          React.DOM.textarea({
            value: this.state.text,
            onChange: this._textChange
          }),
          React.DOM.h3(null, this.state.text.length)
        );
      }
</pre>

[https://github.com/lbass/react-tutorials/blob/master/page/ch_02/2.state.html 예제코드링크]