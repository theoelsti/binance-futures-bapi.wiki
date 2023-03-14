
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v1/public/future/leaderboard/searchNickname    |

> This request return the registered traders matching the given string


## Parameters
```
{
    "nickname":"TEST"
}
``` 
### nickname
Given string by the user to search for a user.

## Reponse 
| Name           | Type    | Nullable | Description                                  |
|----------------|---------|----------|----------------------------------------------|
| encryptedUid| string  | Yes      | Found trader (encryptedUid)[encryptedUid) |
| nickname| string  | No       | Found trader nickname                             |
| followerCount| int| No       | Found trader follower Count|
| userPhotoUrl| string| No       | Found trader photo URL|

## Example

```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": [
        {
            "encryptedUid": "62E32C4A0F326AE0B163F434A4987ED5",
            "nickname": "TEST-BOT-CNA",
            "followerCount": 0,
            "userPhotoUrl": ""
        },
{...}
    ],
    "success": true
}
```