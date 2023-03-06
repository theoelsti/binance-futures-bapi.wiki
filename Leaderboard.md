
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v3/public/future/leaderboard/getLeaderboardRank     |



## Parameters : 
```
{
  "isShared": true,
  "isTrader": false|true,
  "periodType": "DAILY|WEEKLY|MONTHLY|ALL",
  "statisticsType": "PNL|ROI",
  "tradeType": "DELIVERY|PERPETUAL"
}
``` 
### isShared 
Must be on True since it's asking to show all the traders that have public positions.
### isTrader 
Can be enabled to display the traders having [**Copy Trading**](https://en.wikipedia.org/wiki/Copy_trading).
### periodType
May have differents values depending on the results timeframe you want.
### statisticsType
Changes the results from **R**eturn **O**n **I**nvestment (%) to **P**rofits '**N** **L**osses ($)
### tradeType
Changes the trade type : Perpetual futures support up to 125x leverage, while delivery futures only support up to 20x leverage

##### Response : 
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