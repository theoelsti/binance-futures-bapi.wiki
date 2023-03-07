
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v1/public/future/leaderboard/getOtherPosition    |



## Parameters : 
```
{
    "encryptedUid": "9B42368BEA38E3FBE1A8852BBA83403E",
    "tradeType": "PERPETUAL"
}
``` 
### encryptedUid 
Explained [here](encryptedUid)
### tradeType 
Explained [here](tradeType)


## Response : 
### otherPositionRetList

| Name         | Type       | Description                                                                         |
|--------------|------------|-------------------------------------------------------------------------------------|
| symbol       | string     | The trading symbol of the position.                                                 |
| entryPrice   | float      | The average price at which the position was opened.                                 |
| markPrice    | float      | The current mark price of the position.                                             |
| pnl          | float      | The profit or loss of the position, calculated as mark price minus entry price.     |
| roe          | float      | The return on equity of the position, calculated as pnl divided by the entry price. |
| updateTime   | array[int] | The timestamp of the last update to the position.                                    |
| amount       | float      | The size of the position.                                                            |
| updateTimeStamp | int      | The Unix timestamp in milliseconds of the last update to the position.              |
| yellow       | bool       | A boolean value indicating whether the position is in a yellow margin call state.  |
| tradeBefore  | bool       | A boolean value indicating whether the user has traded before.                      |
| leverage     | int        | The leverage used for the position.                                                  |

### data
| Name             | Type             | Description                                                                                                        |
|------------------|------------------|--------------------------------------------------------------------------------------------------------------------|
| otherPositionRetList | array of objects | An array of objects representing the leaderboard positions held by other traders on Binance Futures                 |
| updateTime       | array            | The UTC timestamp of the last update of the trader, in the format `[year, month, day, hour, minute, second, millisecond]` |
| updateTimeStamp  | integer          | The UNIX timestamp of the last update of the trader, in milliseconds                               |
| success          | boolean          | Whether the request was successful                                                                                   |
| code             | string           | The status code for the response                                                                                     |
| message          | string           | A short description of the status code                                                                               |
| messageDetail    | string           | A more detailed description of the status code                                                                       |


## Example : 
```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": {
        "otherPositionRetList": [
            {
                "symbol": "STXUSDT",
                "entryPrice": 0.8476866893214,
                "markPrice": 0.66232347,
                "pnl": -72253.65244195,
                "roe": -2.79868098,
                "updateTime": [
                    2023,
                    3,
                    4,
                    20,
                    58,
                    52,
                    48000000
                ],
                "amount": 389795,
                "updateTimeStamp": 1677963532048,
                "yellow": false,
                "tradeBefore": false,
                "leverage": 10
            }
        ],
        "updateTime": [
            2023,
            3,
            4,
            20,
            58,
            52,
            48000000
        ],
        "updateTimeStamp": 1677963532048
    },
    "success": true
}
```