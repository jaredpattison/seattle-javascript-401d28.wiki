## JSON Web Tokens
- Three parts separated by dots:  
header.payload.signature
- Header - type of token (JWT) and signing algorithm
- Payload - contains claims:
- - Registered claims - iss(issuer), exp(expiration time), sub(subject), aud(audience)
- - Public claims
- - Private claims
- Signature - verifies that the letter wasn't changed
- Result is a Header, Payload, and a verifying signature separated by dots and output as Base64-URL
![Sample JWT](https://cdn.auth0.com/blog/legacy-app-auth/legacy-app-auth-5.png)
- When a user successfully logs in, a JSON Web Token is returned
- A valid JWT will grant user access
- JWT is lighter weight than XMLs