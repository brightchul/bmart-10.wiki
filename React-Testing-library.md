### 1. Enzyme 
- 리액트 테스트 라이브러리
- Airbnb에서 만들었다.
- jest와 함께 사용한다.
- Implementation Driven Test(구현 주도 테스트) 방법론을 따르는 테스트를 작성하기에 적합 => 실제 브라우저 DOM이 아닌, React가 만들어내는 가상 DOM을 기준으로 테스트를 작성해야 한다.
- Implementation Driven Test에서는 주로 애플리케이션이 어떻게 작동하는지에 대해서 초점을 두어 테스트를 작성한다.
- [enzyme 기본 사용법](https://enzymejs.github.io/enzyme/#basic-usage)

==>>> **테스트 대상 React 컴포넌트에 어떤 prop이 넘어가고, 현재 state이 어떻게 되는지에 대해서 검증하기 용이**

```
Enzyme enables you to:
- Use shallow rendering
- Access business implementations of your components
- Conduct full DOM rendering
- Use react-hooks in shallow rendering, with some limitations
```



### 2. Jest
- facebook에서 만들었다.
- javascript testing framework이다.


### 3. RTL(React Testing Library)
- react를 위한 경량 테스팅 라이브러리다.
- jest와 함께 사용한다.
- Behavior Driven Test(행위 주도 테스트) 방법론이 대두 되면서 함께 주목 받기 시작한 테스팅 라이브러리다.
- 행위 주도 테스트는 기존에 관행이던 Implementation Driven Test(구현 주도 테스트)의 단점을 보완하기 위한 방법론이다.
- jsdom이라는 라이브러리를 통해 실제 브라우저 DOM을 기준으로 테스트를 작성한다.
- 컴포넌트의 기능이 똑같이 작동한다면 컴포넌트의 내부 구현 방식이 많이 바뀌어도 테스트가 실패하지 않도록 설계되었다.
- [RTL 기본 사용법](https://testing-library.com/docs/react-testing-library/example-intro)

==>>> **어떤 React 컴포넌트를 사용하는지는 의미가 없으며, 결국 사용자 브라우저에서 랜더링하는 실제 HTML 마크업의 모습이 어떤지에 대해서 테스트하기 용이**

```
With react-testing-library, you can:
- Query your elements within text, label, displayValue, role, and testId
- Fire any event
- Wait for an element to appear with wait

However, you cannot:
- Conduct shallow rendering
- Access internal business of your components, such as states
```

#### ?? Implementation Driven Test(구현 주도 테스트)
- 이것을 넣으니 저것이 나왔다. => 구현 위주의 테스트

#### ?? Behavior Driven Test(행위 주도 테스트)
- TDD에서 파생되었다.
- 결합 테스트와 시나리오 테스트까지 확장할 수 있다.
- 이것을 하면 어떻게 된다 => 행위 위주의 테스트



### 결론?

- 테스트 패러다임 자체가 Behavior Driven Test 쪽으로 흘러가는 추세이기 때문에,
앞으로 점점 신규 프로젝트에서는 Enzyme이라는 보다는 React Testing Library가 많이 선택될 확률이 높을 것
- Enzyme 은 엄청나게 다양한 기능을 제공하는 반면, react-testing-library 에는 정말 필요한 기능들만 지원을 해줘서 매우 가볍고, 개발자들이 일관성 있고 좋은 관습을 따르는 테스트 코드를 작성 할 수 있도록 유도 해줌

참고

[enzyme](https://enzymejs.github.io/enzyme/)<br/>
[React Testing Library 사용법](https://www.daleseo.com/react-testing-library/)<br/>
[React Testing](https://www.nextree.io/react-testing-7-3/)<br/>
[comparing-react-testing-libraries - 예제 있음](https://blog.logrocket.com/comparing-react-testing-libraries/)<br/>
[react-testing-library](https://velog.io/@velopert/react-testing-library)<br/>
[velopert React testing library 비교](https://velog.io/@velopert/%EB%A6%AC%EC%95%A1%ED%8A%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%9D%98-%EC%86%8C%EA%B0%9C)<br/>
[행위 주도 개발](https://zetawiki.com/wiki/%ED%96%89%EC%9C%84_%EC%A3%BC%EB%8F%84_%EA%B0%9C%EB%B0%9C_BDD)