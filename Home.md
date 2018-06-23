### base url: [https://osu.ppy.sh/api/v2/](https://osu.ppy.sh/api/v2)

### [osu!web router](https://github.com/ppy/osu-web/blob/79596b93a35a69ed47f173086afed522e3935f71/routes/web.php#L239)

## 获取密钥
**https://osu.ppy.sh/oauth/token**


- POST
  - application/json
#### params
```javascript
{ 
  "username": "{username}", 
  "password": "{password}", 
  "grant_type": "password", 
  "client_id": "5", 
  "client_secret": "FGc9GAtyHzeQDshWP5Ah7dega8hJACAJpQtw6OXk" // https://github.com/ppy/osu/blob/7fa3ac8cf26bd16ea207ba6e0dcb5017086ab191/osu.Game/Online/API/APIAccess.cs#L24
}
```
#### response
```javascript
{
    "token_type": "Bearer",
    "expires_in": 86399,
    "access_token": "****",
    // for header
    "refresh_token": "****"
    // for refresh key
}
```

## 刷新密钥
**https://osu.ppy.sh/oauth/token**


- POST
  - application/json
#### params
```javascript
{
    "refresh_token": "{refresh_token}", // see get key response
    "grant_type": "refresh_token", 
    "client_id": "5", 
    "client_secret": "FGc9GAtyHzeQDshWP5Ah7dega8hJACAJpQtw6OXk" // https://github.com/ppy/osu/blob/7fa3ac8cf26bd16ea207ba6e0dcb5017086ab191/osu.Game/Online/API/APIAccess.cs#L24
}
```
#### response
```javascript
// same as get key
{
    "token_type": "Bearer",
    "expires_in": 86399,
    "access_token": "****",
    // for header
    "refresh_token": "****"
    // for refresh key
}
```
#### extra
检测 `Token` 是否过期 ( python )
```python
import time

expires_in = 86399
expires_time = int(time.time()) + expires_in
if expires_time - int(time.time()) > 30:
    # token vaild :)
    pass
else: 
    # update token here

```

---
将获取到的 `access_token` 放入 `Authorization` 请求头中，在 Token 开头加入 `Bearer `

如：
```
Authorization:
Bearer tokentokentokentokentokentokentokentokentokentokentokentokentokentokentokentoken
```
#### 关于 `refresh_token` 的补充说明
一旦使用 `refresh_token` 刷新 token，旧的 token 会失效。通过用户名和密码获取新的 token 不会导致旧的 token 失效。

获取和刷新 token 时，如果用户名、密码或 `refresh_token` 不正确或无效，会返回 HTTP 状态码 401 (Unauthorized)。

但是，请求 API 时如果 token 无效，返回的状态码依然是 200。此时 Content-Type 是 'text/html'。

---
## 获取用户
**users/{uid}[/mode]**   

or

**me** ( for yourself and no modes for available)

| mode        | for `mode` param           |
| ------------- |:-------------:|
| osu!standard      | osu |
| osu!taiko      | taiko      |
| osu!catch | fruits      |
| osu!mania | mania |

- GET

#### response
```
https://osu.ppy.sh/api/v2/users/10777307/taiko
```
```javascript
{
    "id": 10777307,
    "username": "-int-",
    "join_date": "2017-09-02T00:00:00+00:00",
    "country": {
        "code": "CN",
        "name": "China"
    },
    "age": null,
    "avatar_url": "https://a.ppy.sh/10777307?1509678866.jpeg",
    "isAdmin": false,
    "isSupporter": false,
    "isGMT": false,
    "isQAT": false,
    "isBNG": false,
    "is_active": true,
    "interests": "1miss",
    "occupation": null,
    "title": null,
    "location": null,
    "lastvisit": "2017-11-07T13:50:29+00:00",
    "twitter": null,
    "lastfm": null,
    "skype": null,
    "website": null,
    "playstyle": [
        "mouse",
        "keyboard",
        "tablet"
    ],
    "playmode": "osu",
    "profile_colour": null,
    "profileOrder": [
        "me",
        "recent_activities",
        "top_ranks",
        "medals",
        "historical",
        "beatmaps",
        "kudosu"
    ],
    "cover_url": "https://osu.ppy.sh/images/headers/profile-covers/c4.jpg",
    "cover": {
        "customUrl": null,
        "url": "https://osu.ppy.sh/images/headers/profile-covers/c4.jpg",
        "id": "4"
    },
    "kudosu": {
        "total": 0,
        "available": 0
    },
    "userAchievements": [
        {
            "achieved_at": "2017-11-04T05:32:11+00:00",
            "achievement_id": 176
        },
        {
            "achieved_at": "2017-11-02T12:08:41+00:00",
            "achievement_id": 132
        },{...}
    ],
    "followerCount": [
        25
    ],
    "page": {
        "html": "",
        "raw": ""
    },
    "recentActivities": [
        {
            "id": 326685981,
            "createdAt": "2017-11-06T13:22:19+00:00",
            "type": "rank",
            "scoreRank": "A",
            "rank": 549,
            "mode": "osu",
            "beatmap": {
                "title": "gi(a)rlish number - Ima wa Mijikashi Yume Miyo Otome [Insane]",
                "url": "/b/1109443?m=0"
            },
            "user": {
                "username": "-int-",
                "url": "/u/10777307"
            }
        },{...}
    ],
    "rankedAndApprovedBeatmapsetCount": [
        0
    ],
    "favouriteBeatmapsetCount": [
        0
    ],
    "statistics": {
        "level": {
            "current": 7,
            "progress": 29
        },
        "pp": 167.142,
        "pp_rank": 132413,
        "ranked_score": 813178,
        "hit_accuracy": 90.128900000000002,
        "play_count": 37,
        "total_score": 2341482,
        "total_hits": 3413,
        "maximum_combo": 154,
        "replays_watched_by_others": 0,
        "is_ranked": true,
        "grade_counts": {
            "ss": 0,
            "s": 3,
            "a": 2
        },
        "rank": {
            "global": 132413, // world rank
            "country": 5217
        },
        "scoreRanks": {
            "XH": 0,
            "SH": 0,
            "X": 0,
            "S": 3,
            "A": 2
        }
    },
    "rankHistory": { // rank changes history (day) (90days?)
        "mode": "taiko",
        "data": [ 
            0,
            ...,
            132413  // for now
        ]
    }
}
```

## 获取用户 Kudosu
**users/{uid}/kudosu**   

- GET

#### response
```javascript
[
    {
        "id": 410840,
        "action": "give",
        "amount": 1,
        "model": "forum_post",
        "created_at": "2017-10-26T10:39:35+00:00",
        "giver": {
            "url": "https://osu.ppy.sh/users/1367570",
            "username": "Rizia"
        },
        "post": {
            "url": "https://osu.ppy.sh/community/forums/posts/6318704",
            "title": "Konohana-tei Nakai no Kai - Haru Urara, Kimi to Sakihokoru"
        },
        "details": null
    },
    ...,
    {
        "id": 407777,
        "action": "revoke",
        "amount": -1,
        "model": "forum_post",
        "created_at": "2017-10-03T17:14:52+00:00",
        "giver": {
            "url": "https://osu.ppy.sh/users/3143784",
            "username": "Karen"
        },
        "post": {
            "url": "https://osu.ppy.sh/community/forums/posts/6236727",
            "title": "Shikata Akiko - Utauoka ~Ar=Ciel Ar=Dor~"
        },
        "details": null
    }
]
```

## 获取用户成绩
**users/{uid}/scores/{type}**   

| type          | description   |
|:-------------:|:-------------:|
| best          | Best Performance |
| firsts        | First Place Ranks |
| recent        | Recent Plays |

- GET

#### response
```
https://osu.ppy.sh/api/v2/users/10777307/scores/best
```
```javascript
[
    {
        "user_id": 10777307,
        "accuracy": 0.97277556440903057,
        "mods": [],
        "score": 2121644,
        "max_combo": 349,
        "perfect": true,
        "statistics": {
            "count_50": 1,
            "count_100": 9,
            "count_300": 241,
            "count_geki": 44,
            "count_katu": 5,
            "count_miss": 0
        },
        "pp": 124.726,
        "rank": "S",
        "created_at": "2017-10-24T13:22:58+00:00",
        "beatmap": {
            "id": 953394,
            "beatmapset_id": 443589,
            "mode": "osu",
            "mode_int": 0,
            "convert": null,
            "difficulty_size": 4,
            "difficulty_rating": 4.9418800000000003,
            "version": "Tears",
            "total_length": 63,
            "cs": 4,
            "drain": 6,
            "accuracy": 8,
            "ar": 9.1999999999999993,
            "playcount": 1035205,
            "passcount": 183396,
            "count_circles": 160,
            "count_sliders": 91,
            "last_updated": "2016-06-04T01:46:20+00:00",
            "ranked": 1,
            "status": "ranked",
            "url": "https://osu.ppy.sh/beatmaps/953394"
        },
        "beatmapset": {
            "id": 443589,
            "title": "Meaning",
            "artist": "Shiena Nishizawa",
            "creator": "Janpai",
            "user_id": 6204933,
            "covers": {
                "cover": "https://assets.ppy.sh//beatmaps/443589/covers/cover.jpg?1463551558",
                "cover@2x": "https://assets.ppy.sh//beatmaps/443589/covers/cover@2x.jpg?1463551558",
                "card": "https://assets.ppy.sh//beatmaps/443589/covers/card.jpg?1463551558",
                "card@2x": "https://assets.ppy.sh//beatmaps/443589/covers/card@2x.jpg?1463551558",
                "list": "https://assets.ppy.sh//beatmaps/443589/covers/list.jpg?1463551558",
                "list@2x": "https://assets.ppy.sh//beatmaps/443589/covers/list@2x.jpg?1463551558"
            },
            "favourite_count": 471,
            "play_count": 1751567,
            "preview_url": "//b.ppy.sh/preview/443589.mp3",
            "video": false,
            "source": ""
        },
        "weight": {
            "percentage": 100,
            "pp": 124.726
        }
    },
    ...
]
```

## 获取用户相关铺面
**users/{uid}/beatmapsets/{type}**   

| type          | description   |
|:-------------:|:-------------:|
| most_played          | Most Played Beatmaps |
| favourite        | Favourite Beatmaps |
| ranked_and_approved        | Ranked and Approved Beatmaps |

- GET

#### response
```
https://osu.ppy.sh/api/v2/users/10777307/beatmapsets/most_played
```
```javascript
[
    {
        "beatmap_id": 808516,
        "count": 57,
        "beatmap": {
            "id": 808516,
            "mode": "osu",
            "difficulty_rating": 4.9360400000000002,
            "version": "Lunatic"
        },
        "beatmapset": {
            "id": 153887,
            "title": "Odoru Mizushibuki",
            "artist": "Akiyama Uni",
            "creator": "Hollow Wings",
            "user_id": 416662,
            "covers": {
                "cover": "https://assets.ppy.sh//beatmaps/153887/covers/cover.jpg?1456490843",
                "cover@2x": "https://assets.ppy.sh//beatmaps/153887/covers/cover@2x.jpg?1456490843",
                "card": "https://assets.ppy.sh//beatmaps/153887/covers/card.jpg?1456490843",
                "card@2x": "https://assets.ppy.sh//beatmaps/153887/covers/card@2x.jpg?1456490843",
                "list": "https://assets.ppy.sh//beatmaps/153887/covers/list.jpg?1456490843",
                "list@2x": "https://assets.ppy.sh//beatmaps/153887/covers/list@2x.jpg?1456490843"
            },
            "favourite_count": 482,
            "play_count": 1164573,
            "preview_url": "//b.ppy.sh/preview/153887.mp3",
            "video": false,
            "source": "東方Project"
        }
    },
    ...
]
```

Update at 2017/11/8 19:52
**more sth see osu!web**