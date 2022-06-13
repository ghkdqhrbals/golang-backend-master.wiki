# Generate A's __public/private key__
1. A generate random prime number p,q = 53, 59
2. n = p*q = 3127
3. Φ(n) = (p-1)*(q-1) = 3016
4. A generate random number k = 2
5. A generate small public exponent e (must be odd number and not share factors with n) = 3
6. d(priv_key) = (k * Φ(n) + 1) / e
7. __pub_key__ = e, n = 3, 3127
8. __priv_key__ = d = 2011

However adaptive chosen-ciphertext attack occured.

Adaptive here means we choose the following ciphertext based on information derived from the previous one

Remind that 

**c(m) = m^e (mod n)**

c^d (mod n)

= m^ed (mod n)_**[1]**_  'd = (k*Φ(n)+1)/e = (k*Φ(pq)+1)/e = (k*Φ(q)*Φ(q)+1)/e = (k*(p-1)*(q-1)+1)/e'

= m^(k*(p-1)*(q-1)+1) (mod n)_**[2]**_

= [(m (mod n)) * m^(k*(p-1)*(q-1)) (mod n)] (mod n)_**[3]**_

'm^(k*(p-1)*(q-1)) (mod p) = 1 (mod p)' && 'm^(k*(p-1)*(q-1)) (mod q) = 1 (mod q)'

x ≡ a (mod m) and x ≡ a(mod n) implies x ≡ a (mod mn) if m and n are two relative prime positive integers.

Thus, M=m^(k*(p-1)*(q-1)), M (mod n) ≡ 1, 

≡ m (mod n)_**[4]**_

n should be larger than m. So we can get m from m (mod n)

To summary, **m(c) = c^d (mod n)**

In actual message exchange.
1. A send c = encrypt(m,B's pub_key:n,e) to B
2. B get m = decrypt(c,B's priv_key:d)
3. Here 'Me' seize c. and send c' = c * r^e(r:arbitrary value) to B.
4. 'Me' get c'^d = (c * r^e)^d = (m*r)^(e*d) from B. Because B can not understand the message.

Again, 
__ed = (k * Φ(n) + 1)__
and

<img width="530" alt="스크린샷 2022-06-06 오후 3 48 25" src="https://user-images.githubusercontent.com/29156882/172110152-0c65d5ab-fc81-4277-a987-7f6d6a7f95b4.png">

5. message from B = (m*r)^(e*d), now with mod n, => m*r.
6. we can get m! as we already know about r value.

따라서 padding값과 추가 연산하여 같은 문자라도 다른 결과값이 나오도록 하고 있는데, 이를 OAEP라고 한다

# Padding Scheme(RSA- OAEP) Optimal Asymmetric Encryption Padding

MGF : [mask generating function](https://en.wikipedia.org/wiki/Mask_generation_function)

Input words(variable length) -> Output string(desired length)

ex) MGF1

1. Hash the label L using the chosen hash function Hash(L)

L is an optional label to be associated with the message (the label is the empty string by default)

2. Generate a padding string PS. length : k-mLen -2*hLen -2, value : 0x00

3. Concatenate! DB = Hash(L) || PS || 0x01 || M

M is the message to be padded.

![9jQ2B](https://user-images.githubusercontent.com/29156882/172103665-61fcbabf-a794-4515-b3bf-cad1da72d975.png)



# Padding Scheme(RSA-PSS) probabilistic signature scheme
![N9uL6](https://user-images.githubusercontent.com/29156882/172111176-e1cf4311-741a-48c8-8bcf-798da55971aa.png)




# Padding Scheme3(RSAES-PKCS1.5)

# Encoding
1. Pain Text = 'HI'
2. Convert letters to numbers : H  = 8 and I = 9
3. Encrypted Data c(m) = m^e (mod n)       =   89^3 (mod 3127)     = 1394
4. Decrypted Data m(c) = c^d (mod n)       =   c^2011 (mod 3127)   = 89

# Notice!
1. The padded message(in this case, 89) cannot be longer than the modulus(3127), which implies a strict maximum length on the raw message.
2. 2 padding scheme : [RSAES-OAEP](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding), [RSAES-PKCS1-v1_5]

# References
1. [RSA-OAEP choosen cyphertext attack](https://link.springer.com/content/pdf/10.1007/3-540-44647-8_14.pdf)


