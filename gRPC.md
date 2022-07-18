옛날에는 모놀리식 아키텍처로 설계를 하였음으로 하나의 거대한 어플리케이션으로 제작되었었다.
ex) 뱅킹 서비스 + UI + AD로직 + DB엑세스 로직 + ... = Application

하지만 최근 다양한 서비스들을 유동적으로 제공하기 위한 MSA(Micro Service Architecture)를 채택하다보니 다양한 언어로 제작되어있다.
ex) 뱅킹 서비스 = API(Application Programming Interface), UI 관리 = API, DB 엑세스 = API, API1+2+3 = Application
ex) ID 관리 및 제어 서비스(C++) 서버, 뱅킹 서비스 서버(Golang), UI 관리 서버(Python), ...

즉, 각각의 서비스가 독립적으로 동작하며, 팀 단위로 빌드/테스트/배포 가능. 그리고 이러한 서비스 간 통신은 http로 json포멧으로 전달받아 RPC

REST API는 HTTP 프로토콜을 효과적으로 사용하기 위한 아키텍처이다.
REST 방식은 CRUD(Create/Read/Update/Delete) 기능을 나타내는데 적합하기 때문에 구체적인 동작을 나타내기에는 쉽지 않다.
예로 REST API는 **자원, 행위, 표현** 이 세 가지로 구성되는데 자원은 [URI], 행위는 [GET,POST, ...], 표현은 [JSON, XML, TEXT, ...]이다.
만일 '우리가 주택을 구매한다' 라고 하였을 때, [URI]:/apartment, [행위]:POST, [표현]:JSON{"money",...} 이런 형태로 HTTP 전송한다.
하지만 '주택을 **임대**한다' 는 어떻게 달라질까?


