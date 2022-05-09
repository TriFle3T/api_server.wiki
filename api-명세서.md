# auth 관련 -> Using third-party OAuth token ( google )

# 유저 관련 ( token required )
Authorization header : Bearer "Token"

## 닉네임 변경
### /api/v1/user/nickname
Put <br>
{<br>
    "nickname" : "변경할 닉네임", <br>
    "email" : "example@example.com"<br>
}<br>


