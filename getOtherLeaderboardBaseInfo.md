
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v2/public/future/leaderboard/getOtherLeaderboardBaseInfo    |

This request is used to get a trader profiles infos

## Parameters :  
```
{
    "encryptedUid": "A6CCDBA73F3002E07F19C2D196E3CEA6"
}
``` 
### encryptedUid 
Explained [here](encryptedUid)

## Response : 

| Name                   | Type    | Description                                                                                                                |
|------------------------|---------|----------------------------------------------------------------------------------------------------------------------------|
| deliveryPositionShared | boolean | Indicates if the trader shares their delivery position                                                                     |
| followerCount          | integer | The number of followers the trader has on the platform                                                                      |
| followingCount         | integer | The number of people the trader is following on the platform                                                                |
| introduction           | string  | The introduction or description of the trader on the platform                                                              |
| isTwTrader             | boolean | Indicates if the trader is a verified Tradewagon trader                                                                      |
| nickName               | string  | The nickname of the trader on the leaderboard                                                                              |
| openId                 | string  | The unique identifier of the trader on the platform                                                                          |
| portfolioId            | string  | The unique identifier of the trader's portfolio on the platform (null if not applicable)                                    |
| positionShared         | boolean | Indicates if the trader shares their position                                                                               |
| twShared               | boolean | Indicates if the trader shares their Tradewagon account                                                                      |
| twitterUrl             | string  | The URL of the trader's Twitter profile                                                                                     |
| userPhotoUrl           | string  | The URL of the trader's profile picture                                                                                     |
## Example 
```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": {
        "nickName": "Degen-Ape-Trader",
        "userPhotoUrl": "https://public.nftstatic.com/static/nft/res/e2ed788b4c004bdd90b90d93e9a7de91.png",
        "positionShared": true,
        "deliveryPositionShared": true,
        "followingCount": 0,
        "followerCount": 8504,
        "twitterUrl": "https://twitter.com/oesnetwork",
        "introduction": "Follow me on Twitter for Trading tips and Giveaways",
        "twShared": true,
        "isTwTrader": true,
        "openId": "zoh3eay",
        "portfolioId": null
    },
    "success": true
}
```
