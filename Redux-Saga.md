## 왜 Redux Saga or thunk를 이용하게 되었는가?
 바로 Redux의 비동기 처리를 위함이다!

## 세개가 삼박자로 조금 복잡하게 돌아간다!
reducer => store 안에 있는 state를 바꾸는 방법, 현재의 state + action -> new state
dispatch => state 업데이트를 위한 요구
action => 요구의 내용

```javascript
import {createStore} from 'redux';
import {Provider, useSelector, useDispatch } from 'react-redux';

function reducer(currentState, action) {
      if (currentState === undefined) {
         return {
             number: 1,
         };
       }
      const newState = {...currentState};
      if (action.type === "PLUS") {
          newState.number ++;
      }
      return new State    
   }

const store = createStore(reducer);
```

새로운 component
```javascript
function Left3() {
   const dispatch = useDispatch();
   const number = useSelector((state) => state.number);
     return (
       <div>number</div>
       <input onClick = {() => { dispatch({type: "PLUS"});} ></input> // dispatch 가 일어나면 reducer가 호출된다.

   );
}

```


## Redux thunk
코드가 간단하다.
하지만 다양한 기능을 가지고 있지 않는다.(delay 기능)

```javascript
export const loginAction = (data) => {
    return (dispatch, getState) => {
       const state = getState();
       dispatch(loginRequestAction());
       axios.post('/api/login')
         .then(()=> {
            dispatch(loginSuccessAction());
         })
         .catch(() => {
             dispatch(loginFailureAction());
         })
     }
}

export const loginRequestAction = (data) => {
     return {
        type: 'LOG_IN_RQUEST',
        data,
     }
};
```

## thunk 대신 saga를 사용하는 이유  
실수로 클릭을 두번하거나, thunk 2번의 클릭에 요청이 모두 간다.
하지만 saga의 경우는 마지막 경우만 진행
스크롤 이벤트를 1초에 수백번 일어난다.
하지만, 그때 비동기 통신을 걸어두면 서버에 요청이 수백개 날아간다.
이때 DDOS 공격이 생길 수 있다. 
프론트 실력과 연관될 수 있다.

## 공포의 saga 문법
어려운 이유는 제너레이터를 사용하기 때문이다.

```javascript
const gen = function* () {
   console.log(1);
   yield;
   console.log(2);
   yield;
   console.log(3);
   yield;
}
const generate = gen();
generate.next()
//1

generate.next()
//2

generate.next()
//3
```
제너레이터는 yield를 기준으로 중단점이 있는 함수이다.


```javascript
export default function* rootSaga() {

}
```

## saga effect



