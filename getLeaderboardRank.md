
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v3/public/future/leaderboard/getLeaderboardRank     |



## Parameters
```
{
  "isShared": true|false,
  "isTrader": false|true,
  "periodType": "DAILY|WEEKLY|MONTHLY|ALL",
  "statisticsType": "PNL|ROI",
  "tradeType": "DELIVERY|PERPETUAL"
}
``` 
### isShared 

Define if the trader shares his positions. You can't get opened positions but you still have access to the statistics
### isTrader 
Can be enabled to display the traders having [**Copy Trading**](https://en.wikipedia.org/wiki/Copy_trading).
### periodType
May have differents values depending on the results timeframe you want.
### statisticsType
Changes the results from **R**eturn **O**n **I**nvestment (%) to **P**rofits '**N** **L**osses ($)
### tradeType
Explained [Here ](tradeType)
## Response
| Name          | Type       | Nullable | Description                                               |
|---------------|------------|----------|-----------------------------------------------------------|
| futureUid     | string     | Yes      | Unique identifier of the future account                   |
| nickName      | string     | No       | Nickname of the trader                                     |
| userPhotoUrl  | string     | No       | URL of the trader's profile picture                        |
| rank          | integer    | No       | Rank of the trader in the leaderboard                      |
| pnl           | float      | No       | Profit and loss of the trader's position                    |
| roi           | float      | No       | Return on investment of the trader's position               |
| positionShared| boolean    | No       | Indicates whether the trader shares their position or not   |
| twitterUrl    | string     | Yes      | URL of the trader's Twitter account, null if not available  |
| encryptedUid  | string     | No       | Encrypted identifier of the trader's account                |
| updateTime    | integer    | No       | Timestamp of the last update in milliseconds               |
| followerCount | integer    | No       | Number of followers the trader has                          |
| twShared      | boolean    | Yes      | Indicates whether the trader shares their profile on Tw      |
| isTwTrader    | boolean    | No       | Indicates whether the trader is registered on Tw            |
| openId        | string     | No       | Open identifier of the trader's account                     |



## Example
> This is just an example user. 
```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": [
        {
            "futureUid": null,
            "nickName": "Jugwk19",
            "userPhotoUrl": "https://public.bnbstatic.com/image/common_notification/20211230/f6305dee-e00e-4bfe-9d13-3073ad8eb565.png",
            "rank": 29,
            "pnl": 4850.51751300,
            "roi": 2.00457000,
            "positionShared": true,
            "twitterUrl": null,
            "encryptedUid": "770FE02373DA1DFB2E3ED696C6F80DFA",
            "updateTime": 1678060800000,
            "followerCount": 264,
            "twShared": null,
            "isTwTrader": true,
            "openId": "zoh385w"
        },
        {...}
    ],
    "success": true
}
```