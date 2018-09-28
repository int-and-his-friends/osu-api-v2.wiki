In the previous article, [Oauth clients](Oauth-clients), we successfully create a client. If you do not want to make application that provide cross-site login, and you just want to fetch data from osu-web, this article will tell you how to create a token for yourself to use.

Do you remember your client-id and its secret we create just now? If you forgot to record it, don't worry. Check the last article, we told you how to get your clients. 😉 

Now let the bass kick~
~~O-oooooooooo AAAAE-A-A-I-A-U- JO-oooooooooooo AAE-O-A-A-U-U-A- E-eee-ee-eee AAAAE-A-E-I-E-A- JO-ooo-oo-oo-oo EEEEO-A-AAA-AAAA~~

# [Create from authorization code](Authorization-code)

# ~~Create from password~~

### Warning: This method require your client has `"password_client": true`, which is not available for us now.

## Request

```http
POST https://osu.ppy.sh/oauth/token
Content-Type: application/json

{ 
  "username": "{$username}", 
  "password": "{$password}", 
  "grant_type": "password", 
  "client_id": "{$client_id}", 
  "client_secret": "********************"
}
```

| Parameter | Description |
| :-- | :-- |
| $username | Username |
| $password | User's password |
| $client_id | Client ID |

## Response

```json
{
    "token_type": "Bearer",
    "expires_in": 86400,
    "access_token": "****",
    "refresh_token": "****"
}
```
