## 1. Get redirect url
The customer enters the admin, but must first log in.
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

## 2. Redirect
Save `state` in a cookie for step 4. You must redirect the user to that URL so that the user can log in.

## 3. Go to callback page
The user goes to http://localhost:8000/auth/callback?code=example_code321&state=example_state321 after logging in. We can determine the URL ourselves but it must be changed in Auth0 and in .env.auth AUTH0_CALLBACK_URL.

## 4. Check state
Check (with javascript) if the `state` in the response body from step 1 is the same as the URL parameter `state` in step 3. If those 2 states are not the same, then there is a security problem. Then it is good te show an error.

## 5. Generate the access token
Make a call to retrieve the access token. With a successful response you can consider the user as logged in. You will get the profile of the user. But what ensures that the customer is logged in is the response body with the`access_token`. Store the access token in a cookie. For a maximum of 10 hours and only on the current domain. Later we will have to use httpOnly cookies.

**Request:**
```curl
curl --location --request GET 'localhost:3010/api/callback?code=example_code321'
```
**Response:**
```json
{
    "profile": {
        "sub": "github|16726304"
        "name": "Reindert",
        "nickname": "reindert-vetter",
        "picture": "https://avatars.githubusercontent.com/u/16726304?v=4",
        "updated_at": "2023-01-21T17:22:09.535Z"
    },
    "auth": {
        "access_token": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiaXNzIjoiaHR0cHM6Ly9kZXYtZXN6Nm13dG5lcmVra3lpNS5ldS5hdXRoMC5jb20vIn0..Y-YVofWsKZq5fR3h.Cene8_gy0gtjjVu1yL7r32EL3E7bAF0wTi35zsYoq9cy-Fvfnr1XPJ5iOGNWTz0-9Xfwni86155nx8BlcXr9ITNytmUXFctg4eqqKPvp44As0vtGNPHdiNUuQFW0sADns3urzZJ9vtQaztrFQdHImrIEZMMP_S_fugt9eAR7BGnn-iBgmZgvW-xA_7TmKRTgJTPs_ouihkUsh0hUCqu1Ju88haXVh9xPW6lSxPEPaGCZJhrOZep3ACvm9YDnjDzS1qeDFHE90v547LExdJjcKlaa2W3smcNJQGynwEecoVOwsQbuI8QKVMSR_oqs.PBEkx0caSkPBegOgVwhkCw",
        "aud": "ToFvV9xEki1amSf9iw8Amq5dBm0X7A3A",
        "exp": 1674459823,
        "iat": 1674423823,
        "iss": "https://dev-esz6mwtnerekkyi5.eu.auth0.com/",
        "sid": "kn_a2j3mgI3mEebeP5Qe2fimrMGRBJIQ"
    }
}
```

## 6. Get profile
Use HTTP://localhost:3010/api/users/me to retrieve the profile at another time.

**Request:**
```curl
curl --location --request GET 'localhost:3010/api/users/me' \
--header 'Authorization: Bearer eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwiaXNzIjoiaHR0cHM6Ly9kZXYtZXN6Nm13dG5lcmVra3lpNS5ldS5hdXRoMC5jb20vIn0..Y-YVofWsKZq5fR3h.Cene8_gy0gtjjVu1yL7r32EL3E7bAF0wTi35zsYoq9cy-Fvfnr1XPJ5iOGNWTz0-9Xfwni86155nx8BlcXr9ITNytmUXFctg4eqqKPvp44As0vtGNPHdiNUuQFW0sADns3urzZJ9vtQaztrFQdHImrIEZMMP_S_fugt9eAR7BGnn-iBgmZgvW-xA_7TmKRTgJTPs_ouihkUsh0hUCqu1Ju88haXVh9xPW6lSxPEPaGCZJhrOZep3ACvm9YDnjDzS1qeDFHE90v547LExdJjcKlaa2W3smcNJQGynwEecoVOwsQbuI8QKVMSR_oqs.PBEkx0caSkPBegOgVwhkCw; secure; httpOnly; sameSite=Lax;'
```

**Response:**
```json
{
    "sub": "github|16726304",
    "nickname": "reindert-vetter",
    "name": "Reindert",
    "picture": "https://avatars.githubusercontent.com/u/16726304?v=4",
    "updated_at": "2023-01-21T17:22:09.535Z"
}
```