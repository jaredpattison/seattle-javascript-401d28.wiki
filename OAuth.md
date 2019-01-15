## OAuth 2.0
- provides secure access to web APIs
### Access Google APIs with OAuth
- uses [OAuth 2.0 protocol](http://tools.ietf.org/html/rfc6749)
- obtain OAuth 2.0 client credentials from Google API console
- Obtain an access token from the Google Authorization Server
- Send the access token to an API
- Refresh the access token if invalid
- Your app redirects a browser to a Google URL with query parameters indicating the type of access being requested
- Google handles user authorization, responds with an authorization code which the app can exchange for an access token and a refresh token
- The Google OAuth 2.0 endpoint supports JavaScript applications that run in a browser
- The authorization sequence begins when your application redirects a browser to a Google URL
- The URL includes query parameters that indicate the type of access being requested
- Google handles the user authentication, session selection, and user consent
- A refresh token might stop working for one of these reasons:
- - The user has revoked your app's access.
- - The refresh token has not been used for six months.
- - The user changed passwords and the refresh token contains Gmail scopes.
- - The user account has exceeded a maximum number of granted (live) refresh tokens.
