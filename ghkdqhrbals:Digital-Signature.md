Overall Procedure

1. Document -> Hashed Doc.

Why hashing Document?

when Signer use RSA algorithm for encryption, there is a maximum length of pain text(cause of modulus)

Thus, The purposes of hashing are **(1) they make perfect length for encryption, (2) unchangable pain text**.

2. Sign = Encrpyt(priv_key, Hashed Doc.)

send(Document + Sign, to)