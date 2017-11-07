### base url: [https://osu.ppy.sh/api/v2](https://osu.ppy.sh/api/v2)

### [osu!web router](https://github.com/ppy/osu-web/blob/79596b93a35a69ed47f173086afed522e3935f71/routes/web.php#L239)

## 获取密钥
**https://osu.ppy.sh/oauth/token**


- POST
- application/json
#### params
```json
{ 
  "username":"{username}", 
  "password":"{password}", 
  "grant_type":"password", 
  "client_id":"5", 
  "client_secret": "FGc9GAtyHzeQDshWP5Ah7dega8hJACAJpQtw6OXk"
}
```
