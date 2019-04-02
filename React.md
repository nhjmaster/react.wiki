-- 리액트 수업

title: 2-2:JSX의 특징

설명
JSX
  1. Nested Element (container elements 안에 포함되어야 함)
	1.1 에러인경우	
	render(){
		return(
			<h1>Hi</h1>
			<h2>i am error </h2>
		)
	}
	
	1.2 에러가 아닌경우
	render(){
		return(
		  <div>	
			<h1>Hi</h1>
			<h2>YES error is gone!!!!! </h2>
		  </div>	
		)
	}
 
 
  2. JavaScript Expression 
	2.1 JSX안에서 javascript 를 쓸땐 {}(브라켓)으로 감싸고 써야된다. let??
	render(){
		let text="Hello React";
		return(
			<div>{text}</div>
		);	
	}
	
  	2.2 if else 문은 JSX에서 사용불가 합니다. 이에대한 대안은 tenary expression condition ? true: false 로 써야됩니다.
	render(){
		return(
			<P>{1==1 ? 'True':'False'}</p>
		);
	}

  3. Inline Style
    3.1 JSX 안에서 style 을 설정할때는, String 형식을 사용하지 않고, key 가 camelCase인 객체가 사용됩니다.
	render(){
		let style = {
			color:'aqua',
			backgroundColor:'black'
		};
		
		return(
			<div style={style}> React CodeLab </div>
		);
	}
	
	3.2 JSX안에서 class를 설정 할 때는 class=가 아닌 className= 을 사용하세요.
	render(){
		return(
			<div className='box'>React CodeLab</div> 
		);
	}
	
  4. Comments 
	4.1 JSX안에서 주석을 작성 할 때는{ /*.....*/} 형식으로 작성하세요.
	    주의하실점은 이역시 Nested Element 부분에 설명했던것과 같이 container element 안에 주석이 작성 되어야 합니다.
			
	render(){
		return(
			<div>
				{/* This is How You Comment*/}
				{/* Multi-line Testing */}
				ReactCodeLab
			</div>
		);
	}
	
	let text ='Hi i am codelab';
    let style={
      backgroundColor:'aqua'      
    };
	
예제코드
JS(Babel)

class Codelab extends React.Component{
  render(){
    let text='Hi I am Codelab';
    let style = {
      backgroundColor:'aqua'
    }
    
    return(
      <div style={style}>{text}</div>
    );    
  }  
}

class App extends React.Component{
  render(){
    return(
        <Codelab/>
    );
  }    
}

ReactDOM.render(<App/>, document.getElementById('root'));	

html

<div id="root"></div>
	
title 2-3:props & state	

설명
- 컴포넌트 내부의 Immutable Data(변하지 않는 데이터)
- JSX내부에 { this.props.propsName }
- 컴포넌트를 사용 할때,<> 괄호 안에 propsName="value"
- this.props.children은 기본적으로 갖고있는 props 로서, <Cpnt>여기에 있는 값이 들어간다.</Cpnt>

기본값 설정

Component.defaultProps={...}

class App extends React.Component{
	render(){
		return(
			<div>{this.props.value}</div>
		);
	}
};

App.defaultProps ={
	value:0
};

Type 검증

Component.propTypes = {...}

class App extends React.Component{
	render(){
		return(
			<div>
				{this.props.value}
				{this.props.secondValue}
				{this.props.thirdValue}
			</div>
		);
	}
};

App.propTypes = {
	value: React.PropTypes.string,
	secondValue: React.PropType.number,
	thirdValue: React.PropTypes.any.isRequired
};



코드
class Codelab extends React.Component{
  render(){
       
    return(
      <div>
        <h1>Hello {this.props.name}</h1>
        <div>{this.props.children}</div>
      </div>
    );    
  }  
}

class App extends React.Component{
  render(){
    return(
        <Codelab name="velopert">이사이에 있는게 나옵니다.</Codelab>
    );
  }    
}

ReactDOM.render(<App/>, document.getElementById('root'));



