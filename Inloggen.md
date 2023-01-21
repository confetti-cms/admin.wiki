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
    "state": "/WckeWUV+pPvRcWH/EvF5qQ2M0tUsUxaWQaQLawMwlE="
}
```

2. You must redirect the user to that URL, so the user can log in.
3. The user goes to http://localhost:8000?code=... after logging in. This is a url that we can determine ourselves, but must be changed in Auth0 and in .env.auth AUTH0_CALLBACK_URL.
4. 


