### 리액티브 프로그래밍?
1. 데이터의 흐름을 정의하고,
2. 데이터가 변경되었을때,
3. 연관되는 함수나 수식이 업데이트 되는 방식.

**기존의 프로그래밍**
-> 변경된 사항을 DB등에서 가져옴 (Pull) 

**리액티브 프로그래밍**
-> 데이터의 변경이 발생한 곳에서 새로운 데이터를 보내줌 (Push)


> * 데이터 소스를 정의할수있고, 데이터 소스의 변경사항을 받아와 내 프로그램에 알려줄 존재
> * JVM위의 Java언어로 구현해 놓은 라이브러리가 RxJava이다 'ㅅ')b


Observable의 의미 : 현재 관찰되지 않았으나, 이론을 통하여 앞으로 관찰할 가능성을 의미함.

Observable은 데이터 흐름에 맞게 알림을 보내 구독자가 데이터를 처리 할수있도록한다.
Observable Class 는 상화에 맞게 세분화 되어있다.

* Observable Class 
* Maybe Class
* Flowable Class : 데이터가 발행되는 속도가 구독자가 처리하는 속도보다 현저히 빠른경우 발생하는 배압 (back pressure)이슈에 대응하는 기능을 추가로 제공

**RxJava의 Observable의 3가지 알림**
1. onNext() : 데이터 발행을 알림, 구독자가 데이터 변화를 통지 받는다고 생각하면됨.
2. onComplete() : 모든 데이터의 발행완료. 단 한번발생 하고 이 메소드가 호출되면 dispose()를 호출하여 구독관계를 끊게됨.
3. onError() : 에러발생, onNext()나 onComplete()발생 없음. 실행종료.

**SingClass**
> Single은 Obvservable의 한 형태이지만, Observable처럼 존재하지 않는 곳에서부터 무한대까지의 임이의 연속된 값들을 배출하는 것과는 달리, 항상 한 가지 값 또는 오류 알림 둘 중 하나만 배출한다.
- 오직 한개의 데이터만 발행하도록 한정. 진짜 말그대로 하나, 2개이상 발행되면 Error를 뿜는다.
- 데이터 하나가 발행과 동시에 종료됨.
- 라이프사이클은 onSuccess(), onError()로 구성됨 
- Observable의 특수형태이므로, Observable에서 변환 할 수 있다.


**Maybe Class**
- Single class에 onComplete이벤트가 추가된 형태.
- Single class는 1개 완료, Maybe class는 0혹은 1개 완료.
- 최대 데이터 하나를 가질수있지만, 데이터 발행없이 바로 데이터 발생을 완료 할수있음.

# Hot Observable & Cold Observable

1. Hot Observable 
- 구독자가 존재여부와 관계없이 데이터를 발행, 데이터를 받는사람 생각않고 계속 보냄.
- 생성하자마자 아이템들을 흘러보내므로 중간에 subscribe하게되면 중간아이템들부터 받게된다.
- eg) 마우스이벤트, 키보드 이벤트, 센서 주식등...

2. Cold Observable
- 구독자가 구독하면 준비된 데이터를 처음부터 발행
- eg) API 요청, 디비, 파일읽기등등..

Subject Class 
> 하나의 주제는 하나의 Observable을 구독하면서, (Observable이 "차가운" Observable인 경우 즉, 옵저버가 구독을 시작하기 전까지 항목들의 배출을 지연시키는 Observable일 경우)Observable이 항목들을 배출시키도록 동작시킨다. 그 결과로 인해 원래는 "차가운" Observable이었던 주제를 "뜨거운" Observable로 만들기도 한다.

AsyncSubject Class
- onComplete()가 호출되면 제일 마지막에 발생한 데이터를 구독자에게 알려준다.

BehaviorSubject Class
- 값을 처음얻어올때 default값 설정가능
- 구독자가 구독하면 가장 최근값 혹은 기본값을 넘겨줌
- 데이터가 발행되면 모든 구독자에게 이벤트를 알려줌 (몇몇 케이스 빼고 마찬가지일거같은데.. 좀더 보자 'ㅅ')

PublishSubject Class
- subscribe()함수를 호출하면 값을 발행하기 시작함.
- subscribe()함수 호출 이후로 해당 시간에 발생한 데이터를 구독자에게 알려준다. (봐야하는부분)

ReplaySubject Class
- 새로운 구독자에게 그전에 발행된 데이터가 있으면 전부 알려준다.
- 메모리 누수의 위험이 존재함.

ConnectableObservable Class
-connect() 호출 시점부터 구독자에게 데이터발행