# Basics

Symmetric Key : information leakage when A,B exchange their symmetric key

Asymmetric Key : A,B have their own private key. Thus, there is no key leakage

However, when A,B encrypt their message with asymmetric encryption algorithm(ECDSA, DES etc.) attacker can collect all the messages and expect their private key

With Ephemeral Key(short live key), A and B can safely send message. So __attacker can not collect messages that encrypted with same private key__

__Where is TLS?__

<img width="624" alt="스크린샷 2022-06-06 오후 4 16 39" src="https://user-images.githubusercontent.com/29156882/172114080-11040953-31bc-4485-bf4b-ef11580b3f89.png">

## Before TLS, Server create CSR

[CSR]
* Country Name, State or Province Name, Locality Name, Organization, Organization Unit, Common Name

![스크린샷 2022-06-06 오후 11 22 58](https://user-images.githubusercontent.com/29156882/172180295-9be06b69-8497-4bbe-baf7-d0a7a69cbabd.png)

         Server                               CA
         [CSR]CSR data + public key + Server's algorithm + sign
         -------->
                                              verify
                                   <-------- [Certificate] CSR + CA public key + CA's algorithm + CA's sign

                                              
# TLS Handshake Protocol
## TLS Initial Handshake

         Client                                               Server

         [ClientHello]:"TLS versions, random number, cipher suites, ALPNs(http/2), session Ticket or ID(0 length)"
         (empty SessionTicket extension)-------->
                                                        [ServerHello]:"TLS version, Server's random number, cipher suite, compression method, session Ticket or ID(0 length)"
                                                        [Certificate]*:"RSA public key"
                                                  [ServerKeyExchange]*:"DHE Server's public key"
                                                 [CertificateRequest]* (if it is needed)
                                      <--------     [ServerHelloDone]*:"empty"
         [Certificate]* (if it is needed, in here we only describe one way)
         [ClientKeyExchange]:"DHE Client's public key, Client's random number"
         [CertificateVerify]* (if it is needed)
         caculate pre_master_secret: combine(Client's private key, Server's public key), this is symmetric key = 1024/2048 bits
         generate master_secret: (TLS 1.2 use HMAC): PRF(pre_master_secret + "master secret" + ClientHello.random + ServerHello.random) 48 bytes
         ChangeCipherSpec:(Tell Server that just from now on, every msg will be encrypted)
         [Finished]:"master_secret, HASH([ClientHello] ~ [Finished]), string('finished')"
                                      -------->
                                                  verify Client's [Finished], if hash and keys driven from master_secret are correct, NewSessionTicket starts
                                                  [NewSessionTicket]:"HASH(Client's [Finished], Server's [Finished])"
                                                      This
                                                      message MUST NOT be sent if the server did not include a
                                                      SessionTicket extension in the ServerHello
                                                  [ChangeCipherSpec]:(Tell Client that just from now on, every msg will be encrypted)
                                      <--------           [Finished]:"master_secret, HASH([ServerHello]~[Finished])"
         Application Data             <------->     Application Data


implementations of master_secret generation in [Golang](https://go.dev/src/crypto/tls/prf.go#L145) with [RFC#5246 Section 5](https://datatracker.ietf.org/doc/html/rfc5246#section-5) and [RFC#2104](https://datatracker.ietf.org/doc/html/rfc2104)

![스크린샷 2022-06-07 오전 12 47 48](https://user-images.githubusercontent.com/29156882/172196735-4d0683c2-d626-469f-9557-b7088398c417.png)

![스크린샷 2022-06-07 오전 12 48 08](https://user-images.githubusercontent.com/29156882/172196759-b6e2d3c8-a814-44c2-a247-4edbd59a9c7a.png)

![스크린샷 2022-06-07 오전 12 48 14](https://user-images.githubusercontent.com/29156882/172196795-22a965c5-4aca-4d16-a20e-fd4c55f1910b.png)

![스크린샷 2022-06-07 오전 12 49 27](https://user-images.githubusercontent.com/29156882/172196986-35db0b99-5a60-41ed-93fe-fd1543325a70.png)

![스크린샷 2022-06-07 오전 12 50 20](https://user-images.githubusercontent.com/29156882/172197142-2c0ef9b6-c789-43d9-adff-a4d8fe6431f8.png)

* Here, A(0) = seed = concatenate(Server's random number, Client's random number)
* pHash = HMAC(pre_master_secret, A(0)) + HMAC(pre_master_secret, A(1)) + HMAC(pre_master_secret, A(2)) + ...
(where + indicates concatenation.)
* master_secret = pHash

## Resume TLS handshake

As public key operation(e.g. RSA) takes such computational resource of server, TLS provides session ID for __shortcut__

## TLS Record Protocol

TLS record protocol is a separate sub-protocol which is used to actually __encrypt__ and __transmit__ upper level protocol data such as HTTP

The master secret is “expanded” into more secrets using a PRF in the TLS record protocol



# Overall Procedure
A,B(user)
M(message)
M'(encrypted message)



<img width="639" alt="스크린샷 2022-06-06 오후 4 18 53" src="https://user-images.githubusercontent.com/29156882/172114584-64a3d33e-59b7-421a-9d26-0796ea68cc60.png">


__TLS Session Resumption__
![스크린샷 2022-06-07 오전 12 47 13](https://user-images.githubusercontent.com/29156882/172196523-39195116-fa5c-44ab-b78c-b52eaaeeff43.png)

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



