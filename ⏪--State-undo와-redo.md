무언가 편집을 하는 애플리케이션 대부분은 undo, redo 기능을 가지고 있습니다.  
grida pixel에서도 필요하기 때문에 기능 추가를 해야했습니다.  

**어떻게 구현해야할까요?**  
고민을 하던 중 [React 공식문서의 Tic-Tac-Toe](https://react.dev/learn/tutorial-tic-tac-toe#adding-time-travel)가 불현듯이 떠올랐습니다. 
해당 tutorial에서는 time travel을 위해 배열로 state를 기록하고 있습니다. 
```js
[
  // Before first move
  [null, null, null, null, null, null, null, null, null],
  // After first move
  [null, null, null, null, 'X', null, null, null, null],
  // After second move
  [null, null, null, null, 'X', null, null, null, 'O'],
  // ...
]
```
"state"를 단순히 원래 형태로 저장하면 구현이 매우 어려울 것입니다.  
하지만 React에서 state를 **"불변"** 으로 처리하기 때문에 tutorial에서 배열로 state를 기록한 것처럼, 모든 state의 과거 버전을 저장할 수 있고 탐색도 가능합니다.

## State 형태

[Redux 공식 문서](https://redux.js.org/usage/implementing-undo-history)에서 undo/redo 기능을 구현할 수 있는 내용을 발견했습니다.

undo/redo 기능을 위해 생각해야 할 사항이 있습니다.
- undo/redo할 내용이 있나?
- 현재 상태
- undo/redo 처리 후 state는 무엇인가?

위 내용을 고려해서 공식 문서에서 제안한 state 형태는 다음과 같습니다.  
```js
// 기존 state
{
  counter: 10
}

// 기록을 위한 state
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
    present: 10,
    future: []
  }  
}
```

위 state에서 undo를 실행하면 다음과 같이 변경됩니다.
```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8],
    present: 9,
    future: [10]
  }  
}
```

또 undo를 실행하면 다음과 같이,
```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7],
    present: 8,
    future: [9, 10]
  }  
}
```

위 상태에서 redo를 실행하면,
```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8],
    present: 9,
    future: [10]
  }  
}
```

그리고 undo/redo 외 state를 변경하는 작업을 수행한다면 기존 `future`는 삭제됩니다! (redo라는 것은 undo했다가 기존 state로 돌아가는 것이기 때문. 여기서는 undo한 것이 아니라 새로운 state로 바뀐 것)  

```js
// counter가 8이 된다면
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
    present: 8,
    future: []
  }  
}
```

데이터 유형은 위 예시에서는 `number` 였지만 무엇이든 상관이 없습니다.  
```ts
{
  past: Array<T>,
  present: T,
  future: Array<T>
}
```

## undo/redo 수행하기

Redux에서 state를 변경하기 위해 reducer를 사용합니다. undo/redo를 위한 reducer를 만들어봅시다.  
이전 단락에서 살펴본 로직을 코드로 구현하면 됩니다.  

### undo

```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
    present: 10,
    future: []
  }  
}
// ⬇️ undo
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8],
    present: 9,
    future: [10]
  }  
}
```
- `past`에서 마지막 요소 제거
- `present`를 앞서 제거한 요소로 설정
- `future` 맨 앞에 이전 `present`를 삽입


### redo
```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7],
    present: 8,
    future: [9, 10]
  }  
}
// ⬇️ redo
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8],
    present: 9,
    future: [10]
  }  
}
```
- `future`에서 첫 번째 요소 제거
- `present`를 앞서 제거한 요소로 설정
- `past` 마지막에 이전 `present`를 삽입


### 다른 작업
```js
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8],
    present: 9,
    future: [10]
  }  
}
// ⬇️  counter가 8이 된다면
{
  counter: {
    past: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
    present: 8,
    future: []
  }  
}
```
- `past` 마지막에 `present` 삽입
- 작업 후 `present`에 새 state 설정
- `future` 비우기

### reducer 작성하기

공식 문서 내용에 따라 `undoable`이라는 reducer의 내용을 작성하면 다음과 같습니다.
```js
const initialState = {
  past: [],
  present: null, // 🤔 present를 초기화하려면 어떻게 해야 하나?
  future: []
}

function undoable(state = initialState, action) {
  const { past, present, future } = state

  switch (action.type) {
    case 'UNDO':
      const previous = past[past.length - 1]
      const newPast = past.slice(0, past.length - 1)
      return {
        past: newPast,
        present: previous,
        future: [present, ...future]
      }
    case 'REDO':
      const next = future[0]
      const newFuture = future.slice(1)
      return {
        past: [...past, present],
        present: next,
        future: newFuture
      }
    default:
      // 🤔 undo/redo 외 다른 작업은 어떻게 처리하나?
      return state
  }
}
```
undo/redo는 생각해본 내용으로 로직을 구현할 수 있습니다. 하지만 주석에 나와있는 대로 `present`의 초기 상태, 그리고 undo/redo 외 작업을 수행했을 때 어떻게 처리할지가 관건입니다.  

**이 문제는 Reducer Enhancer라는 것으로 해결할 수 있습니다.**


### reducer enhancer

reducer enhancer는 `reducer`를 파라미터로 받아서 새로운 action을 처리할 수 있는 새로운 reducer를 반환하고, 이해하지 못하는 action에 대한 제어권을 전달받은 `reducer`에 위임합니다.  

앞서 작성했던 `undoable`을 reducer enhancer로 만들면 되겠습니다. `reducer`를 전달받고 `undo/redo` 작업을 처리한 후 이해하지 못하는 action, 즉 그외 action에 대해서는 전달받은 `reducer`에게 처리를 위임하면 됩니다! 

```js
function undoable(reducer) {
  // 초기 상태를 채우기 위해 빈 action으로 reducer 호출
  const initialState = {
    past: [],
    present: reducer(undefined, {}),
    future: []
  }

  // undo와 redo를 처리하는 reducer를 반환
  return function (state = initialState, action) {
    const { past, present, future } = state

    switch (action.type) {
      case 'UNDO':
        const previous = past[past.length - 1]
        const newPast = past.slice(0, past.length - 1)
        return {
          past: newPast,
          present: previous,
          future: [present, ...future]
        }
      case 'REDO':
        const next = future[0]
        const newFuture = future.slice(1)
        return {
          past: [...past, present],
          present: next,
          future: newFuture
        }
      default:
        // 전달된 reducer에게 action 처리를 위임
        const newPresent = reducer(present, action)
        if (present === newPresent) {
          return state
        }
        return {
          past: [...past, present],
          present: newPresent,
          future: []
        }
    }
  }
}
```

이제 store에 reducer를 연결할 때 `undoable`이라는 reducer enhancer로 래핑하면 됩니다.  
```js
function counter(state = [], action) {
  /* do something */
}
const undoableCounter = undoable(counter)

import { createStore } from 'redux'
const store = createStore(undoableCounter)
```

**마지막으로 가장 중요한 것은 selector로 state를 가져올 때 `.present`를 추가해야한다는 것입니다!**

```js
const counter = useSelector((state) => state.counter.present);
```e

## `redux-undo`

grida pixel에서는 지금까지 만들어본 reducer enhancer를 제공하는 패키지를 사용했습니다. 바로 `redux-undo`입니다.  

```sh
npm i redux-udno
```

undo/redo를 사용할 reducer를 `undoable` 함수로 래핑합니다. 
프로젝트에서 그림 그리는 작업과 관련있는 reducer는 `project`입니다.  
```js
const rootReducer = combineReducers({
  auth: authReducer,
  projects: undoable(projectsReducer, {
    limit: 10, // 기록 크기를 10으로 제한했습니다.
  }),
  // ...
});
```

해당 reducer와 연관된 state를 가져오는 부분을 `.present`로 수정해야 했습니다.
[작업 내용](https://github.com/LemonScone/pixel-art/pull/116/commits/76b16f24d6e5bd6ff9059ed53e4f4c66e907c16c)
```js
const { data } = useAppSelector((state) => state.projects.present);
```

그리고 `undo/redo`를 수행하기 위해 action creator를 작성해야 하는데, `redux-undo`가 이미 제공하므로 그것을 사용했습니다.
```js
import { useAppDispatch, useAppSelector } from "../hooks/useRedux";
import { ActionCreators } from "redux-undo";

const UndoRedo = () => {
  const dispatch = useAppDispatch();

  return (
    <>
      <button
        type="button"
        onClick={() => dispatch(ActionCreators.undo())}
      >
       undo
      </button>
      <button
        type="button"
        onClick={() => dispatch(ActionCreators.redo())}
      >
        redo
      </button>
    </>
  );
```

그리고 `undo/redo`가 불가능할 경우 style 변경 및 `button` `disabled` 처리를 위해 `.past`, `future`의 `length`를 비교했습니다.  
```js
import { useAppDispatch, useAppSelector } from "../hooks/useRedux";
import { ActionCreators } from "redux-undo";

const UndoRedo = () => {
  const dispatch = useAppDispatch();
  const past = useAppSelector((state) => state.projects.past);
  const future = useAppSelector((state) => state.projects.future);

  return (
    <>
      <button
        type="button"
        disabled={past.length === 0}
        onClick={() => dispatch(ActionCreators.undo())}
      >
       undo
      </button>
      <button
        type="button"
        disabled={future.length === 0}
        onClick={() => dispatch(ActionCreators.redo())}
      >
        redo
      </button>
    </>
  );
```

## 배운 것

- React에서 state의 "불변성"을 유지하는 것의 장점을 더 알게되었습니다. (undo/redo를 구현할 수 있다.)
- "고차 함수"라는 것을 용어만 알고 막연했는데 reducer enhancer라는 고차 함수를 배웠습니다.