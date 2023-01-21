1. The customer enters the admin, but must first log in.
Make an API request to get a valid URL.

**Request:**
```curl
curl --location --request GET 'localhost:3010/api/login' \
--header 'Accept: application/json'
```
**Response:**
```json
{
    "redirect_url": "https://dev-esz6mwtnerekkyi5.eu.auth0.com/authorize?client_id=ToFvV9xEki1asfd23iw8Amq5dBm0X7A3A&redirect_uri=http%3A%2F%2Flocalhost%3A3010%2Fauth%2Fcallback&response_type=code&scope=openid+profile&state=%2FWckeWUV%2BpPvRcWH%2FEvF5qQ2M0tUsUxaWQaQLawMwlE%3D",
    "state": "example_state321"
}
```

2. You must redirect the user to that URL so that the user can log in.
3. The user goes to http://localhost:8000/auth/callback?code=example_code321&state=example_state321 after logging in. We can determine the URL ourselves but it must be changed in Auth0 and in .env.auth AUTH0_CALLBACK_URL.
4. Check if the `state` in the response body from step 1 is the same as the URL parameter `state` in step 3. If those 2 states are not the same, then there is a security problem. Then it is good te show an error.
5. Make a call to get an access token. With that token you can make all subsequent calls. Use the code from step 3 (in the URL parameter) in this request. With a successful response you can consider the user as logged in. You will immediately receive the profile of the user in the response.

**Request:**
```curl
curl --location --request GET 'localhost:3010/api/callback?code=example_code321'
```
**Response:**
```json
{
    "access_token": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiaXNzIjoiaHR0cHM6Ly9kZXYtZXN6Nm13dG5lcmVra3lpNS5ldS5hdXRoMC5jb20vIn0..f8BMZKoWe1iB5BoJ.FHSeMfIl3v0Fe2agK1-7ZKFRaBEYZ8igu8m67vCUEJRsVeopGhvvu1Qpn9KaY45gGB4QPHmmlFWQemzTE2wPdnmnHbuoN54S_s3acYi79ca8aTnOkEsUn3bGIkkmyHg9W-xmKJi-wv5lkflFsA5VbPbL1b114JcpwKdwfDQdD7VXAYp1c5jVTkCxwU_D5ld7XCLDNkcYPFKpbXhbdBE-8zuugU8LX5s5kU7TNkPQOCQozWUtclVLRSgZYwE9CR4rmsvRmcu-ubu3kaoy4yUpHw2rb_fetJbVNhHeIRQadAN4KO7UlzP2sSvWjmea.BK06Per63tbFMMuZpwg_Pg",
    "profile": {
        "aud": "ToFvV9xEki1amSf9iw8Amq5dBm0X7A3A",
        "exp": 1674358208,
        "iat": 1674322208,
        "iss": "https://dev-esz6mwtnerekkyi5.eu.auth0.com/",
        "name": "Reindert",
        "nickname": "reindert-vetter",
        "picture": "https://avatars.githubusercontent.com/u/16726304?v=4",
        "sid": "kn_a2j3mgI3mEebeP5Qe2fimrMGRBJIQ",
        "sub": "github|16726304",
        "updated_at": "2023-01-21T17:22:09.535Z"
    }
}
```
6. Store the access token in a cookie. For example `secure;` may not be possible on localhost (without https). That must be given on production.
```
Cookie: access_token=erthbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiaXNzIjoiaHR0cHM6Ly9kZXYtZXN6Nm13dG5lcmVra3lpNS5ldS5hdXRoMC5jb20vIn0..f8BMZKoWe1iB5BoJ.FHSeMfIl3v0Fe2agK1-7ZKFRaBEYZ8igu8m67vCUEJRsVeopGhvvu1Qpn9KaY45gGB4QPHmmlFWQemzTE2wPdnmnHbuoN54S_s3acYi79ca8aTnOkEsUn3bGIkkmyHg9W-xmKJi-wv5lkflFsA5VbPbL1b114JcpwKdwfDQdD7VXAYp1c5jVTkCxwU_D5ld7XCLDNkcYPFKpbXhbdBE-8zuugU8LX5s5kU7TNkPQOCQozWUtclVLRSgZYwE9CR4rmsvRmcu-ubu3kaoy4yUpHw2rb_fetJbVNhHeIRQadAN4KO7UlzP2sSvWjmea.BK06Per63tbFMMuZpwg_Pg; secure; httpOnly; sameSite=Lax;
```