Original document can be found in [Laravel 5.6 Document](https://laravel.com/docs/5.6/passport#managing-clients# )

# Create an client

## Request

```http
POST https://osu.ppy.sh/oauth/clients
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json

{
    "name": "Example client",
    "redirect": "https://example.com/callback"
}
```

CSRF Token can be found in your cookies when you visit osu-web with your account logged in.

## Return

```json
{
  "user_id": 9367540,
  "name": "Example client",
  "secret": "****************************",
  "redirect": "https:\/\/example.com\/callback",
  "personal_access_client": false,
  "password_client": false,
  "revoked": false,
  "updated_at": "YYYY-mm-dd HH:ii:ss",
  "created_at": "YYYY-mm-dd HH:ii:ss",
  "id": 1
}
```

# Get your existing clients

## Request

```http
GET https://osu.ppy.sh/oauth/clients
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json
```

## Return

```json
[
	{
	  "user_id": 9367540,
	  "name": "Example client",
	  "secret": "****************************",
	  "redirect": "https:\/\/example.com\/callback",
	  "personal_access_client": false,
	  "password_client": false,
	  "revoked": false,
	  "updated_at": "YYYY-mm-dd HH:ii:ss",
	  "created_at": "YYYY-mm-dd HH:ii:ss",
	  "id": 1
	},{},...
]
```

# Revoke your client

## Request

```http
DELETE https://osu.ppy.sh/oauth/clients/{client-id}
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json
```

## Return

```http
200 OK
```
If you try to delete a revoked client, it return 200 too. ¯\\\_(ツ)\_/¯

If you try to delete a client that not belongs to you, it return `404 Not Found`.