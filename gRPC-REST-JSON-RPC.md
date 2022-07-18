옛날에는 모놀리식 아키텍처로 설계를 하였음으로 하나의 거대한 어플리케이션으로 제작되었었다.    
ex) 뱅킹 서비스 + UI + AD로직 + DB엑세스 로직 + ... = Application   

하지만 최근 다양한 서비스들을 유동적으로 제공하기 위한 MSA(Micro Service Architecture)를 채택하다보니 다양한 언어로 제작되어있다.    
ex) 뱅킹 서비스 = API(Application Programming Interface), UI 관리 = API, DB 엑세스 = API, API1+2+3 = Application    
ex) ID 관리 및 제어 서비스(C++) 서버, 뱅킹 서비스 서버(Golang), UI 관리 서버(Python), ...    

즉, 각각의 서비스가 독립적으로 동작하며, 팀 단위로 빌드/테스트/배포 가능. 그리고 이러한 서비스들은 서로 http 통신을 수행함으로써 정보교환이 가능하다. HTTP 통신의 아키텍처 중 RESTFUL과 JSON-RPC 가 존재한다.  


## REST API
REST는 HTTP 프로토콜을 효과적으로 사용하기 위한 아키텍처이다. 그리고 이러한 REST 아키텍처로 제공되는 API를 REST API라 한다.   
REST API는 다음으로 구성되어있다.   
* 자원 [URI]
* 행위 [GET,POST, ...]
* 표현 [JSON, XML, TEXT, ...]    

그러나 REST 방식은 CRUD(Create/Read/Update/Delete) 기능을 나타내는데 적합하기 때문에 구체적인 동작을 나타내기에는 쉽지 않다.     


> 만일 클라이언트는 서버로부터 특정 유저의 ID를 가져오고 싶다라고 가정하자.    
> 이를 위해서 클라이언트는 서버에게 [자원] : /user, [행위] : GET, [표현] : JSON{"limit",...} 형태로 HTTP를 전송한다.     
> 클라이언트는 전체 유저목록을 반환 받고, 이 중 원하는 특정 유저의 ID 필드를 검색하여 가져간다.  
> 이 때, 클라이언트가 반환받는 Payload가 상당히 커진다. 이는 세부적인 표현이 힘든 REST API가 가지는 일반적인 딜레마이다.    
> 즉, 일반적인 CRUD 행위가 아닌 추가적인 행위가 필요할 때 클라이언트의 부담이 커지는 경향이 존재한다.   

## JSON-RPC
하지만, **JSON-RPC**는 GetUser(String username)와 JSON형태의 데이터를 http body에 담아 전송함으로써 구체적인 표현이 가능하다.    
ex) BODY: {"**jsonrpc**":"2.0", "**method**":"GetUser", "username":"Hwangbo Gyumin"}      
따라서 JSON-RPC는 High performance이며, Payload가 작다.    
반면 서버 마음대로 표준을 생성하기에, (1) 표준화를 할 수 없다. 또한 (2) 실제 function이 노출되는 위험이 존재한다(이는 거꾸로 말하면 API를 노출시키기 좋다라는 것임).    
 

## gRPC
JSON-RPC는 JSON 형태로 주고받지만, gRPC는 Protocol-Buffer 형태로 주고받는다. 차이점은 아래와 같다.   
<html>
<body>
<!--StartFragment-->

기능 | gRPC | JSON-RPC
-- | -- | --
계약 | 필수(.proto) | 선택 사항(OpenAPI)
프로토콜 | HTTP/2 | HTTP
Payload | Protobuf(소형, 이진), JSON도 사용 가능 | JSON(대형, 사람이 읽을 수 있음)
규범 | 엄격한 사양 | 느슨함. 모든 HTTP가 유효합니다.
스트리밍 | 클라이언트, 서버, 양방향 | 클라이언트, 서버
브라우저 지원 | 아니요(gRPC-웹 필요) | 예
보안 | 전송(TLS) | 전송(TLS)
클라이언트 코드 생성 | 예 | OpenAPI + 타사 도구

<!--EndFragment-->
</body>
</html>

gRPC는 MSA 및 Docker-based application들의 RPC 설계를 단순화 시킴으로써 충분히 사용가치가 뛰어나다.






