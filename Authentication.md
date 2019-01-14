## JSON Web Tokens
- Three parts separated by dots:  
header.payload.signature
- Header - type of token (JWT) and signing algorithm
- Payload - contains claims:
- - Registered claims - iss(issuer), exp(expiration time), sub(subject), aud(audience)
- - Public claims
- - Private claims
- Signature - verifies that the letter wasn't changed
- 