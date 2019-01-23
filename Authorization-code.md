When user authorize you to access his data, you'll get the authorization code. You should convert it into his token, then you will be able to access his data. This article will explain how to implement this workflow.

There are three characters in this article: App, osu-web and User.

# Step 1: Build a link [App -> User] 

Build a link for user to click.

>`https://osu.ppy.sh/oauth/authorize?response_type=code&client_id={$client_id}&redirect_uri={$redirect_uri}&state={$state}&scope={$scope}`

| Parameter | Description |
| :-- | :-- |
| $client_id | * Client ID |
| $redirect_uri | * Client redirect URI (URLencoded) |
| $state | An optional parameter which will be passed back to the redirect URI exactly like it got sent |
| $scope | Access scope. `identify` will be applied whatever you request. Other possible value:`friends.read` (to apply more than one scope, separate them with space character `%20`) |

Mark "*" means required

# Step 2: User authorize application [User -> osu-web]

That link will open osu-web's authorization page. User can accept or deny your application.

We assume user click `Authorize`.

**_Note: If user click `Cancel`, see [Extra](#Extra)._**

# Step 3: osu-web redirect [osu-web -> User -> App]

osu-web will redirect user to following URI:
>`{$redirect_uri}?code={$code}&state={$state}`

| Parameter | Description |
| :-- | :-- |
| $redirect_uri | Client redirect URI |
| $code | Authorization code |
| $state | Equals to the state you have previously passed to the authorize URL |

You (App) should handle this request and identify who click the link through the `$state`. We will use the `$code` in the next step.

# Step 4: Converting authorization code to access token [App -> osu-web]

We get the authorization code in the previous step, but it's useless. What we need is user's token. Let's convert it!

## Request

```http
POST https://osu.ppy.sh/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&client_id={$client_id}
&client_secret={$client_secret}
&redirect_uri={$redirect_uri}
&code={$code}
```

| Parameter | Description |
| :-- | :-- |
| $client_id | Client ID |
| $client_secret | Client secret |
| $redirect_uri | Client redirect URI (URLencoded) |
| $code | Authorization code |

## Response

```json
{
    "token_type": "Bearer",
    "expires_in": 86400,
    "access_token": "****",
    "refresh_token": "****"
}
```

Now you have user's token.

-----

# Extra

If user deny your request, user will be redirect to
>`{$redirect_uri}?error=access_denied&state={$state}`