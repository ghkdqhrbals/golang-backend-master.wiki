# Basics

Symmetric Key : information leakage when A,B exchange their symmetric key

Asymmetric Key : A,B have their own private key. Thus, there is no key leakage

However, when A,B encrypt their message with asymmetric encryption algorithm(ECDSA, DES etc.) attacker can collect all the messages and expect their private key

With Ephemeral Key(short live key), A and B can safely send message. So __attacker can not collect messages that encrypted with same private key__