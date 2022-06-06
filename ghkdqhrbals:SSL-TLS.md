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

                                              
## TLS Handshake Protocol
__TLS Initial Handshake__

         Client                                               Server

         [ClientHello]:"TLS versions, random number, cipher suites, ALPNs(http/2), session ID(x)"
         (empty SessionTicket extension)-------->
                                                         [ServerHello]:"TLS version, Server's random number, cipher suite, compression method, session ID(x)"
                                     (empty SessionTicket extension)
                                                        [Certificate]*:"RSA public key"
                                                  [ServerKeyExchange]*:"DHE Server's public key"
                                                 [CertificateRequest]* (if it is needed)
                                      <--------     [ServerHelloDone]*:"empty"
         [Certificate]* (if it is needed)
         [ClientKeyExchange]:"DHE Client's public key, Client's random number, "
         [CertificateVerify]* (if it is needed)
         caculate pre_master_secret: combine(Client's private key, Server's public key), this is symmetric key = 1024/2048 bits
         caculate master_secret: (GMAC or HMAC): PRF(pre_master_secret + "master secret" + ClientHello.random + ServerHello.random) 48 bytes
         [ChangeCipherSpec]:""
         Finished                     -------->
                                                    NewSessionTicket
                                                  [ChangeCipherSpec]
                                      <--------             Finished
         Application Data             <------->     Application Data


master_secret generation in Golang

   106  // masterFromPreMasterSecret generates the master secret from the pre-master
      107  // secret. See RFC 5246, Section 8.1.
      108  func masterFromPreMasterSecret(version uint16, suite *cipherSuite, preMasterSecret, clientRandom, serverRandom []byte) []byte {
      109  	seed := make([]byte, 0, len(clientRandom)+len(serverRandom))
      110  	seed = append(seed, clientRandom...)
      111  	seed = append(seed, serverRandom...)
      112  
      113  	masterSecret := make([]byte, masterSecretLength)
      114  	prfForVersion(version, suite)(masterSecret, preMasterSecret, masterSecretLabel, seed)
      115  	return masterSecret
      116  }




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



