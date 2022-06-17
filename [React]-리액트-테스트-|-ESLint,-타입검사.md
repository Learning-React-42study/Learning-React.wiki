# 리액트 테스트

# ESLint

- lint(linter) : 소스코드를 분석하여 프로그램 오류, 버그, 스타일 오류, 의심스러운 구조체에 표시(flag)를 달아놓기 위한 도구

## 설치 및 설정 초기화

```bash
yarn add eslint --dev
eslint --init
```


![eslint](https://user-images.githubusercontent.com/46833758/174230732-944418da-b3a9-4863-ae0e-3858a8fcdbcb.png)


- eslint --init 명령 후 일어나는 일들
    - eslint-plugin_react가 ./node_modules 아래에 로컬 설치
    - package.json 의존 관계 추가
    - .eslintrc.json 설정 파일 생성
- cli에 eslint [경로]로 실행
- .eslintignore파일로 eslint가 검사하지 않을 것을 설정 할 수 있음

## ESLint 플러그인

### plugin

- ESLint의 rule이 들어있는 하나의 rule set
- 일반적으로 `eslint-plugin-${plugin-name}` 형식의 이름을 갖는 패키지

```json
// .eslintrc.json
{	
		// ...
		"plugins": [
		    "react",
	  ],
}
```

- Plugin을 추가 할 때 prefix인 `eslint-plugin-` 부분은 생략 가능
- 플러그인은 rule set을 제공할 뿐 적용은 직접 정의해야함

```json
// .eslintrc.json
{	
		// ...
		"plugins": [
		    // ...
		    "react-hook"
	  ],
	  "rules": {
		    "react-hooks/rules-of-hooks": "error",
		    "react-hooks/exhaustive-deps": "warn"
	  }
}
```

### sharable config

- rule set을 수동으로 적용하지 않고 한번에 정의하는 방법
- `sharable config`는 일반적으로 `eslint-config-${config-name}` 형식의 이름을 갖는 패키지

```json
// .eslintrc.json
{
	// ...
  "extends": ["prettier"]
}
```

- Plugin을 추가 할 때 prefix인 `eslint-plugin-` 부분은 생략 가능

[[plugin and extends 참고자료](https://code-logs.github.io/eslint---plugin-and-extends)](https://code-logs.github.io/eslint---plugin-and-extends)

# 리액트 타입 검사

## PropsTypes

```bash
npm install prop-types --save-dev
```

- 타입 검사
    - array, object, bool, func, number, string, symbol
    - any, oneOf

```jsx
import PropTypes from "prop-types";

function App({ name }) {
	return (
		<div>
			<h1>{name}</h1>
		</div>
	);
}

App.propTypes = {
	name: PropTypes.string
};
```

```jsx
// 필수 인자
App.propTypes = {
	name: PropTypes.string.isRequired
};
```

```jsx
// enum
App.propTypes = {
	name: PropTypes.oneOf(["go", "hyewkim", "juepark"])
};
```

## 플로우

```jsx
npm install --save flow-bin
```

- 최상단에 //@flow가 있는 파일만 검사

```jsx
//@flow

import React from "react";
import ReactDOM from "react-dom";

type Props = {
	name: string
};

function App({ name }: Props) {
	return (
		<div>
			<h1>{name}</h1>
		</div>
	);
}

const root = document.getElemntById("root");
ReactDOM.render(<App name="go" />, root);
```

## 타입스크립트

```jsx
import React from "react";
import ReactDOM from "react-dom";

type Props = {
	name: string
};

function App({ name }: Props) {
	const [color, setColor] = useState("purple");
	return (
		<div>
			<h1>{color} {name}</h1>
			<button
				onClick={() => setColor("blue")}
			>
				change color blue
			</button>
		</div>
	);
}

const root = document.getElemntById("root");
ReactDOM.render(<App name="go" />, root);
```

- 타입 추론 :
    - 타입 정의 객체에 state에 대한 내용을 추가하지 않아도 state의 초기값(예시에서 ”purple”)으로 state의 타입을 추론
    - 예시에서 setColor로 숫자를 전달하면 오류 발생