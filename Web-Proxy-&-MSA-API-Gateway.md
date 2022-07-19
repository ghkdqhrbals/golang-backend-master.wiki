### Proxy
Proxy Server : 클라이언트의 Request를 Web Server에 중계하는 Server    
* 리버스 프록시 : 클라이언트에게 서버의 경로를 감추는 역할. 로드밸런싱 및 내부망 보안 **(NGINX, Apache)**
* 포워드 프록시 : 서버에게 클라이언트의 경로를 감추는 역할. 캐싱 및 제한

### API Gateway
모든 API 서버들의 엔드포인트를 단일화하여 API 인증 관리를 쉽게 담당할 수 있도록 하는 Gateway   
* 라우팅 및 로드밸런싱
* Authentication 관리 효율 향상
* 서비스 오케스트레이션
* Service Discovery

**병목현상 주의!**

![image](https://user-images.githubusercontent.com/29156882/179671420-462498ae-19bd-4fe2-b6c0-5ef08c1ff8f3.png)



