**리액티브 프로그래밍?**
1. 데이터의 흐름을 정의하고,
2. 데이터가 변경되었을때,
3. 연관되는 함수나 수식이 업데이트 되는 방식.

***
## 기존의 프로그래밍
-> 변경된 사항을 DB등에서 가져옴 (Pull) 
## 리액티브 프로그래밍 
-> 데이터의 변경이 발생한 곳에서 새로운 데이터를 보내줌 (Push)


***
데이터 소스를 정의할수있고, 데이터 소스의 변경사항을 받아와 내 프로그램에 알려줄 존재 
-> JVM위의 Java언어로 구현해 놓은 라이브러리가 RxJava이다 'ㅅ')b

https://github.com/HanyLuv/RxJavaStudy/wiki/_new
Observable의 의미 : 현재 관찰되지 않았으나, 이론을 통하여 앞으로 관찰할 가능성을 의미함.

Observable은 데이터 흐름에 맞게 알림을 보내 구독자가 데이터를 처리 할수있도록한다.
Observable Class 는 상화에 맞게 세분화 되어있다.
* Maybe Class
-reduce()함수나  firstElement()함수와 같이 데이터가 발생될수 있거나, 혹은 발생되지않고 완료되는경우.
* Flowable Class
- Observable 에서 데이터가 발행되는 속도가 구독자가 처리하는 속도보다 현저히 빠른경우 발생하는 배압 (back pressure)이슈ㅜ에 대응하는 기능을 추가로 제공

**RxJava의 Observable의 3가지 알림**
onNext() : 데이터 발행을 알림, 구독자가 데이터 변화를 통지 받는다고 생각하면됨.
onComplete() : 모든 데이터의 발행완료. 단 한번발생 하고 이 메소드가 호출되면 dispose()를 호출하여 구독관계를 끊게됨.
onError() : 에러발생, onNext()나 onComplete()발생 없음. 실행종료.


***

***

***
