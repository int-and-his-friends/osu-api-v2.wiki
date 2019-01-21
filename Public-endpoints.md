For full endpoints list, check [ppy/osu-web:/routes/web.php@line`//API`](https://github.com/ppy/osu-web/blob/master/routes/web.php#L296-L378)

Ref: [API v2 knowledge](API-v2-knowledge)  
Don't forget to add `Authorization: {$token_type} {$token}`

# `/me`
Require scope: `identify`

Return profile data.
## Request
```http
GET /me
```
## Response
`statistics` is related to his `playmode`. You can't access any mode except his default mode, at least now.
```json
{
  "id": 9367540,
  "username": "kj415j45",
  ...
  "playmode": "osu",
  ...
  "statistics": {
    "level": {
      "current": 83,
      "progress": 39
    },
    "pp": 1740.15,
    "pp_rank": 173525,
    ...
  },
  ...
}
```

# `/friends`
Require scope: `friends.read`

Return friends list.
## Request
```http
GET /friends
```
## Response
Sort by username asc
```json
[
  {
    "id": 3,
    "username": "BanchoBot",
    "profile_colour": "#e45678",
    "avatar_url": "https:\/\/a.ppy.sh\/3?1528948612.png",
    "country_code": "SH",
    "default_group": "bot",
    "is_active": true,
    "is_bot": true,
    "is_online": false,
    "is_supporter": false,
    "pm_friends_only": false,
    "country": {
      "code": "SH",
      "name": "Saint Helena"
    },
    "cover": {
      "custom_url": null,
      "url": "https:\/\/osu.ppy.sh\/images\/headers\/profile-covers\/c4.jpg",
      "id": "4"
    }
  },{...},
  ...
]
```