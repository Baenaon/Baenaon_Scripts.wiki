## ajax (Asynschronous Javascript and XML)

AJA란 비동기 자바스크립트와 XML을 말합니다.
서버와 통신하기 위해 XMLHttpRequest 객체를 사용하는 것을 말합니다.

간단히 말하면, 비동기로 서버와 통신하는 방식입니다.
서버 요청 후 비동기적으로 서버와 통신하는 동안 다른 일을 수행할 수 있습니다.

반대로, 동기로 서버와 통신한다면 서버와 통신하는 동안 다른 일은 수행할 수 없습니다.


##  javascript callback 

일급객체 : 변수가 될 수 있는 값 (숫자, 함수)

```javascript
val = function () {
         return 
      }

function fn(arg) {
         arg();
       }

fn(val)
```

val이라는 함수가 fn의 함수의 매개변수로 인해서 호출된다.
이때, val은 callback 함수이다.

filter라는 함수를 콜백함수를 입력받아 배열을 반환한다.
```javascript
arr.filter(callback)

const words = ['spray', 'limit', 'elite', 'exuberant', 'destruction'];
const result = words.filter(word => word.length > 6);

console.log(result);
// expected output: Array ["exuberant", "destruction", "present"]
```

## Promise