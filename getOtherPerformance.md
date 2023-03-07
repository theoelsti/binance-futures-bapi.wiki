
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

### performanceRetList

| Name               | Type    | Description                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------|
| periodType | string  | The period type for which the performance data is provided (e.g. DAILY, WEEKLY) |
| statisticsType | string | The type of statistic for which the performance data is provided (e.g. ROI)    |
|value | float | The value of the statistic for the given period and statistic type            |
| rank | integer | The rank of the user based on the given period and statistic type              |



### periodType
Explained [here](periodType)

### statisticsType
Explained [here](statisticsType)
### data
| Name               | Type    | Description                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------|
| lastTradeTime | integer | The timestamp of the last trade made by the user on the leaderboard            |

## Example : 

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
