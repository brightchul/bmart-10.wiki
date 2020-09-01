# Context와 Reducer를 이용한 전역상태관리

일반적으로 React에서 전역상태관리를 사용하기 위해 Context API를 사용하기도 합니다.

Hooks 컴포넌트의 Reducer와 이를 조합해 전역 상태관리를 구성했습니다.

## Context

> context를 이용하면 단계마다 일일이 props를 넘겨주지 않고도 컴포넌트 트리 전체에 데이터를 제공할 수 있습니다.

즉 prop drilling을 하지 않고 데이터를 넘길 수 있는 방법입니다.

## Reducer

> Re(act State Pro)ducer => Reducer

리액트(React) 상태(State) 생성자(Producer)

액션(Action)이 날라오면 리듀서(Reducer)가 스토어(Store)의 상태(State)를 변경합니다.

액션은 다음과 같이 구성되어있는데요

```javascript
{
  type: "액션의 종류를 한번에 식별할 수 있는 문자열 혹은 심볼",
  payload: "액션의 실행에 필요한 임의의 데이터",
}
```

여기서 Reducer는 이전 상태와 Action을 합쳐, 새로운 state를 만드는 조작을 수행합니다.

## 둘을 합치자

아이디어는 이렇습니다.

Context API의 Provider와 Dispatch의 Provider로 감싸져 있는 컴포넌트를 만들고,

그 내부에서 state와 dispatch를 사용하도록 구성합니다.

이 방법대로 하면 전역 상태를 사용할 때 Consumer로 감싸지 않아도 되니까요.

또한 사용하는 state와 dispatch도 Context로 만들어져 있기 때문에 어디서나 사용할 수 있습니다.

```typescript
import React, { useReducer, useContext, createContext, Dispatch } from "react";

type State = {};

type Action = { type: string; data: any };

type SampleDispatch = Dispatch<Action>;

const StateContext = createContext<State | null>(null);
const DispatchContext = createContext<SampleDispatch | null>(null);

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "action.type":
      // 새로운 state를 반환합니다.
      return {
        ...state,
      };
    default:
      throw new Error("Unhandled action");
  }
}

export function SearchProvider({
  children,
}: {
  children: React.ReactNode;
}): JSX.Element {
  const [state, dispatch] = useReducer(reducer, {}: State);

  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

export function useCustomState(): State {
  const state = useContext(StateContext);

  if (!state) throw new Error("Cannot find SampleProvider");
  return state;
}

export function useCustomDispatch(): React.Dispatch<Action> {
  const dispatch = useContext(DispatchContext);

  if (!dispatch) throw new Error("Cannot find SampleProvider");
  return dispatch;
}
```
