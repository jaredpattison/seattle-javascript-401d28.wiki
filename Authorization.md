## JWT 
- JWTs are commonly used for authorization, 
- Once logged in, each request includes a JWT
- Single Sign On usually uses this
- JWTs also used for information exchange, you can tell if content was tampered with
### Structure:
- Header - type of token and type of signing algorithm
- Payload
- - Registered (issuer, expiration time, subject, audience, etc.) 
- - Public 
- - Private (custom claims to share info between parties)
- Signature - encoded header, encoded payload, a secret, specified algorithm (see header)
- xxxxx.yyyyy.zzzzz
- Output is three Base64-URL strings separated by dots
- For Authorization JWTs should be in the Authorization header using the Bearer schema

