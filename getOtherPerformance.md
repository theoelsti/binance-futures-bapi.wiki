
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v2/public/future/leaderboard/getOtherPerformance    |

This request is used to get a trader performances in every possible timeframe. 

## Parameters :  
```
{
    "encryptedUid": "[MD5 UID]",
    "tradeType": "DELIVERY|PERPETUAL"
}
``` 
### encryptedUid 
Explained [here](encryptedUid)
### tradeType 
Explained [here](tradeType)

## Response : 

```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": {
        "performanceRetList": [
            {
                "periodType": "DAILY",
                "statisticsType": "ROI",
                "value": 27.54200000,
                "rank": 1
            }, {...}
        ],
        "lastTradeTime": 1678121660000
    },
    "success": true
}
```
## performanceRetList
Explained [here](performanceRetList)
## data
| Name               | Type    | Description                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------|
| lastTradeTime | integer | The timestamp of the last trade made by the user on the leaderboard            |
