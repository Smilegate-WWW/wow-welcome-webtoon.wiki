# Ngnix

## proxy server?
![wiki 프록시서버](https://upload.wikimedia.org/wikipedia/commons/thumb/2/27/Open_proxy_h2g2bob.svg/525px-Open_proxy_h2g2bob.svg.png)
> 프록시 서버(proxy server)는 클라이언트가 자신을 통해서 다른 네트워크 서비스에 간접적으로 접속할 수 있게 해 주는 컴퓨터 시스템이나 응용 프로그램을 가리킨다. 서버와 클라이언트 사이에 중계기로서 대리로 통신을 수행하는 것을 가리켜 '프록시', 그 중계 기능을 하는 것을 프록시 서버라고 부른다. 


## reverse proxy server?
![wiki 리버스 프록시서버](https://upload.wikimedia.org/wikipedia/commons/thumb/6/67/Reverse_proxy_h2g2bob.svg/330px-Reverse_proxy_h2g2bob.svg.png)
> 리버스 프록시는 인터넷으로부터 요청을 받아와서 이것들을 내부망의 서버로 포워드한다. 프록시에 요청을 하는 대상은 내부망을 인지하지 못할 수 있다.

* 리버스 프록시는 유저의 요청을 받아서 반대편(reverse)네트워크에 있는 인터넷 서버에 전달 하는 일을 한다. 
* 리버스 프록시 서버는 단순히 요청을 전달하기만 할 뿐으로 요청의 처리는 뒷단에 있는 웹 서버들이 맡아서 한다. 
* 따라서 하나의 리버스 프록시 서버가 여러 웹 서버로 요청을 전달하도록 구성 할 수 있다. 예컨데 로드 밸런서로의 역할을 수행 할 수 있다. 
* 실제 HAProxy, NginX, Apache 웹서버들이 가지고 있는 리버스 프록시 기능을 이용해서 소프트웨어 기반의 로드밸런싱 환경을 구축하기도 한다. 
    + [출처: [https://www.joinc.co.kr/w/man/12/proxy](출처) ]