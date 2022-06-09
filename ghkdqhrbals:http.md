[Header Fields](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields)




Name | Description | Example | Status | Standard
-- | -- | -- | -- | --
Authorization | Authentication credentials for HTTP authentication. | Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ== | Permanent

Here, in Authorization [TYPE] [TOKEN], we use bearer type.

Bearer type is type for JWT/OAuth.

Basically, when we use bearer for authorization type, everyone who have this TOKEN **can freely access** with the server.

So for the security purposes, generally we make TOKEN by encrypting some information with symmetric key that both user and server have.

Thus, if user send server with TOKEN and encrypted data with symmetric key, 