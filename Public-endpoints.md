For a full endpoints list, check [ppy/osu-web:/routes/web.php@line`//API`](https://github.com/ppy/osu-web/blob/master/routes/web.php#L296-L378)

Related: [API v2 knowledge](API-v2-knowledge)  
Don't forget to add the `Authorization: {$token_type} {$token}` HTTP Header

# `/me`
Required scope: `identify`

Returns the profile data for the currently authorized user which contains the information which is on the users profile page.
## Request
```http
GET /me
```
## Response
`statistics` is related to his `playmode`. You can't access any mode except his default mode, at least now.
```js
{
  "id": 9367540,
  "username": "kj415j45",
  "previous_usernames": [
    "strings",
    ...
  ],
  "is_bot": false,
  "is_active": true,
  "is_qat": false,
  "is_bng": false,
  "is_supporter": true,
  "has_supported": true,
  "max_friends": 500,
  "max_blocks": 50,
  ...
  "playmode": "osu",
  ...
  "statistics": {
    "rank": {
      "global": 19049,
      "country": 565
    },
    "total_score": 116323479,
    "replays_watched_by_others": 1,
    "maximum_combo": 541,
    "level": {
      "current": 83,
      "progress": 39
    },
    "pp": 1740.15,
    "pp_rank": 173525,
    "hit_accuracy": 97.3955,
    "play_time": 55647,
    "grade_counts": {
      "a": 46,
      "s": 22,
      "sh": 0,
      "ssh": 0,
      "ss": 0
    },
    "scoreRanks": {
      "SH": 0,
      "S": 22,
      "X": 0,
      "XH": 0,
      "A": 46
    },
    "total_hits": 194703,
    "pp": 1708.55,
    "ranked_score": 37637392,
    "play_count": 706,
    "is_ranked": true
  },
  "account_history": [],
  "last_visit": "2019-01-22T21:58:00+00:00",
  ...
}
```

# `/friends`
Required scope: `friends.read`

Returns the friends list for the currently authorized user.
## Request
```http
GET /friends
```
## Response
Sort by username asc
```js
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
  }, {...},
  ...
]
```