# 🌟Through account settings

Check the bottom of your [account settings](https://osu.ppy.sh/home/account/edit)

# ~~Through http request (not recommend)~~

Original document can be found in [Laravel 5.6 Document](https://laravel.com/docs/5.6/passport#managing-clients#)

## Create an client

### Request

```http
POST https://osu.ppy.sh/oauth/clients
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json
Cookie: osu_session={Your osu_session in cookies};

{
    "name": "Example client",
    "redirect": "https://example.com/callback"
}
```

`CSRF Token` and `osu_session` can be found in your cookies when you visit osu-web with your account logged in.

Only the first request require `osu_session`, further request don't require it. @_@(WTF happened???)  
So remove `Cookie: osu_session=xxxxxxxxx;` after your first request.

### Response

```json
{
  "user_id": 9367540,
  "name": "Example client",
  "secret": "****************************",
  "redirect": "https:\/\/example.com\/callback",
  "personal_access_client": false,
  "password_client": false,
  "revoked": false,
  "updated_at": "2020-01-31 11:45:14",
  "created_at": "2020-01-31 11:45:14",
  "id": 1
}
```

## Get your existing clients

### Request

```http
GET https://osu.ppy.sh/oauth/clients
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json
```

### Response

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
	  "updated_at": "2020-01-31 11:45:14",
	  "created_at": "1919-08-10 11:45:14",
	  "id": 1
	},{},...
]
```

## Edit your client

### Request

```http
PUT https://osu.ppy.sh/oauth/clients/{client-id}
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json

{
    "name": "Example client",
    "redirect": "https://example.com/callback"
}
```

### Response

```json
{
  "user_id": 9367540,
  "name": "Example client",
  "redirect": "https:\/\/example.com\/callback",
  "personal_access_client": false,
  "password_client": false,
  "revoked": false,
  "updated_at": "2020-01-31 11:45:14",
  "created_at": "1919-08-10 11:45:14",
  "id": 1
}
```

## Revoke your client

### Request

```http
DELETE https://osu.ppy.sh/oauth/clients/{client-id}
X-CSRF-TOKEN: {Your CSRF Token here}
Content-Type: application/json
```

### Response

```http
200 OK
```
If you try to delete a revoked client, it will also return 200. ¯\\\_(ツ)\_/¯

If you try to delete a client that does not belongs to you, it will return `404 Not Found`.