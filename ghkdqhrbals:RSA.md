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


# Padding Scheme2(Optimal Asymmetric Encryption Padding)

MGF : [mask generating function](https://en.wikipedia.org/wiki/Mask_generation_function)

Input words(variable length) -> Output string(desired length)

ex) MGF1

1. Hash the label L using the chosen hash function Hash(L)

L is an optional label to be associated with the message (the label is the empty string by default)

2. Generate a padding string PS. length : k-mLen -2*hLen -2, value : 0x00

3. Concatenate! DB = Hash(L) || PS || 0x01 || M

M is the message to be padded.

<img width="615"
![OAEP_encoding_schema svg](https://user-images.githubusercontent.com/29156882/172066157-2665d4b9-9087-424c-9177-1b7cc58fe5ce.png)
 alt="스크린샷 2022-06-05 오후 4 29 41" src="https://user-images.githubusercontent.com/29156882/172040377-dc98b9a1-29ca-4db3-8e90-1cdd678f5c1f.png">

1. Hash the label L using the chosen hash function: {\displaystyle \mathrm {lHash} =\mathrm {Hash} (L)}{\displaystyle \mathrm {lHash} =\mathrm {Hash} (L)}
2. Generate a padding string PS consisting of {\displaystyle k-\mathrm {mLen} -2\cdot \mathrm {hLen} -2}{\displaystyle k-\mathrm {mLen} -2\cdot \mathrm {hLen} -2} bytes with the value 0x00.






# Padding Scheme3(RSAES-PKCS1.5)

# Encoding
1. Pain Text = 'HI'
2. Convert letters to numbers : H  = 8 and I = 9
3. Encrypted Data c(m) = m^e (mod n)       =   89^3 (mod 3127)     = 1394
4. Decrypted Data m(c) = c^d (mod n)       =   c^2011 (mod 3127)   = 89

# Notice!
1. The padded message(in this case, 89) cannot be longer than the modulus(3127), which implies a strict maximum length on the raw message.
2. 2 padding scheme : [RSAES-OAEP](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding), [RSAES-PKCS1-v1_5]


