# Basics

Symmetric Key : information leakage when A,B exchange their symmetric key

Asymmetric Key : A,B have their own private key. Thus, there is no key leakage

However, when A,B encrypt their message with asymmetric encryption algorithm(ECDSA, DES etc.) attacker can collect all the messages and expect their private key

With Ephemeral Key(short live key), A and B can safely send message. So __attacker can not collect messages that encrypted with same private key__

# Overall Procedure
A,B(user)
M(message)
M'(encrypted message)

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

# Chain Of Trust

[Chain Of Trust with Certificate Authority] root -> intermediate -> leaf

<img width="460" alt="스크린샷 2022-06-05 오후 3 16 33" src="https://user-images.githubusercontent.com/29156882/172038001-91ad5a3b-3b0c-4b03-9d86-66ba4f091f83.png">






from [TECHSCHOOL](https://www.youtube.com/watch?v=-f4Gbk-U758)

<img width="946" alt="스크린샷 2022-06-05 오후 6 15 46" src="https://user-images.githubusercontent.com/29156882/172043821-306f3847-845b-4140-9dfb-1db00ffe41a8.png">

<img width="835" alt="스크린샷 2022-06-04 오후 6 23 20" src="https://user-images.githubusercontent.com/29156882/171993269-f07264d6-9530-4d77-a114-1d16de7ddac4.png">

<img width="918" alt="스크린샷 2022-06-04 오후 6 29 15" src="https://user-images.githubusercontent.com/29156882/171993470-44d8a6be-04b1-4f35-80b8-220390552b64.png">


