# Basics

Symmetric Key : information leakage when A,B exchange their symmetric key

Asymmetric Key : A,B have their own private key. Thus, there is no key leakage

However, when A,B encrypt their message with asymmetric encryption algorithm(ECDSA, DES etc.) attacker can collect all the messages and expect their private key

With Ephemeral Key(short live key), A and B can safely send message. So __attacker can not collect messages that encrypted with same private key__

__Where is TLS?__

<img width="624" alt="스크린샷 2022-06-06 오후 4 16 39" src="https://user-images.githubusercontent.com/29156882/172114080-11040953-31bc-4485-bf4b-ef11580b3f89.png">

## Before TLS, Server create CSR

[CSR]
* Country Name : 이것은 두 자로 된 ISO 형식의 국가 코드입니다.
* State or Province Name : 시 이름을 입력해야 하며 약어를 사용할 수 없습니다.
* Locality Name : 이 필드는 대부분의 경우 생략이 가능하며 업체가 위치한 곳를 나타냅니다.
* Organization : 사업자 등록증에 있는 회사명과 일치되는 영문 회사명을 입력하시면 됩니다.
* Organization Unit : "리눅스 관리팀", "윈도우 관리팀" 등과 같이 업체의 부서를 입력할 수 있습니다.
* Common Name : 인증받을 도메인 주소를 입력하시면 됩니다.

![스크린샷 2022-06-06 오후 11 22 58](https://user-images.githubusercontent.com/29156882/172180295-9be06b69-8497-4bbe-baf7-d0a7a69cbabd.png)

         Server                               CA
         [CSR]CSR data + public key + Server's algorithm + sign
         -------->
                                              verify
                                   <-------- [Certificate] CSR + CA public key + CA's algorithm + CA's sign

                                              
## TLS Handshake Protocol
__TLS Initial Handshake__

         Client                                               Server

         [ClientHello]:"TLS versions, random number, cipher suites, ALPNs(http/2), session ID(x)"
         (empty SessionTicket extension)-------->
                                                         [ServerHello]:"TLS version, random number, cipher suite, compression method, session ID(x)"
                                     (empty SessionTicket extension)
                                                        [Certificate]*
                                                  [ServerKeyExchange]*:"DHE Server's public key"
                                                 [CertificateRequest]*
                                      <--------      ServerHelloDone
         Certificate*
         ClientKeyExchange
         CertificateVerify*
         [ChangeCipherSpec]
         Finished                     -------->
                                                    NewSessionTicket
                                                  [ChangeCipherSpec]
                                      <--------             Finished
         Application Data             <------->     Application Data








# Overall Procedure
A,B(user)
M(message)
M'(encrypted message)



<img width="639" alt="스크린샷 2022-06-06 오후 4 18 53" src="https://user-images.githubusercontent.com/29156882/172114584-64a3d33e-59b7-421a-9d26-0796ea68cc60.png">


__TLS Session Resumption__

<img width="632" alt="스크린샷 2022-06-06 오후 4 20 05" src="https://user-images.githubusercontent.com/29156882/172114506-85909307-0632-4fb7-9355-5ce2065ac882.png">



1. A -> Certificate Authority 

CSR(Certificate Signing Request) : A's pub_key + identity + sign(A's priv_key,(A's pub_key, identity))

2. Certificate Authority -> A

check A's sign and sign with Certificate Authority's priv_key

A's Certificate : CSR + sign(Certificate Authority's priv_key, content1)

3. A -> B

with A's Certificate

4. B

verify A's Certificate with Certificate Authority's pub_key

Man in the Middle can not replace A's pub_key with their pub_key.

# Details

[Chain Of Trust with Certificate Authority] root -> intermediate -> leaf

<img width="460" alt="스크린샷 2022-06-05 오후 3 16 33" src="https://user-images.githubusercontent.com/29156882/172038001-91ad5a3b-3b0c-4b03-9d86-66ba4f091f83.png">






from [TECHSCHOOL](https://www.youtube.com/watch?v=-f4Gbk-U758)

<img width="946" alt="스크린샷 2022-06-05 오후 6 15 46" src="https://user-images.githubusercontent.com/29156882/172043821-306f3847-845b-4140-9dfb-1db00ffe41a8.png">

For __TLS_AES256_GCM_SHA384__, 

1. SHA384 algorithm hashing handshake data+verification data in 384 bits.
2. 384 into 3 blocks(128 bits), and with GCM encryption algorithms Server generate last GMAC(TAG) that also encrypt AEAD.
3. Thus Server MAC = TAG from GCM



<img width="949" alt="스크린샷 2022-06-05 오후 6 23 04" src="https://user-images.githubusercontent.com/29156882/172044053-fd03aa8a-d3cf-4021-b455-2f9c767bc879.png">

After Initial handshakes Client receive PSK(Pre-Shared Key) identity, i.e. token.

In Server, they store like this

Client's PSK ---- ticket1, ticket2, ticket3, ticket4, ...

And later when Client want to handshake with Server again, send ([ticket1, ticket2, ...], client's DHE pub_key)

Server inspect whether Client's tickets are expired(failed to provide forward secrecy). If failed, full-handshake start with Client.


<img width="916" alt="스크린샷 2022-06-05 오후 6 23 27" src="https://user-images.githubusercontent.com/29156882/172044058-3cf4b760-c2a4-4cbe-a7ac-bcf55ae2658b.png">

<img width="1018" alt="스크린샷 2022-06-05 오후 6 27 04" src="https://user-images.githubusercontent.com/29156882/172044176-a68941c2-47c2-4025-bae1-33cb92128e90.png">



