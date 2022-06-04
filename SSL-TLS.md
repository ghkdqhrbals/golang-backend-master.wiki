# Basics

Symmetric Key : information leakage when A,B exchange their symmetric key

Asymmetric Key : A,B have their own private key. Thus, there is no key leakage

However, when A,B encrypt their message with asymmetric encryption algorithm(ECDSA, DES etc.) attacker can collect all the messages and expect their private key

With Ephemeral Key(short live key), A and B can safely send message. So __attacker can not collect messages that encrypted with same private key__

<img width="835" alt="스크린샷 2022-06-04 오후 6 23 20" src="https://user-images.githubusercontent.com/29156882/171993269-f07264d6-9530-4d77-a114-1d16de7ddac4.png">

from TECHSCHOOL(https://www.youtube.com/watch?v=-f4Gbk-U758)

[TECHSCHOOL](https://www.youtube.com/watch?v=-f4Gbk-U758)


<img width="918" alt="스크린샷 2022-06-04 오후 6 29 15" src="https://user-images.githubusercontent.com/29156882/171993470-44d8a6be-04b1-4f35-80b8-220390552b64.png">


