
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/futures/v1/public/future/leaderboard/getPositionStatus    |

> This request return the global situation of a Trader


## Parameters
```
{
    "tradeType": "PERPETUAL",
    "encryptedUidList": [
        "770FE02373DA1DFB2E3ED696C6F80DFA",
        "..."
    ]
}
``` 
### tradeType
Explained [here](tradeType)
### encryptedUidList

A list of the user's encryptedUid you want


## Reponse 
| Name           | Type    | Nullable | Description                                  |
|----------------|---------|----------|----------------------------------------------|
| futureUid      | string  | Yes      | Unique identifier of the user's futures account |
| encryptedUid   | string  | No       | Encrypted user ID                             |
| positionShared | boolean | No       | Indicates whether the user's position is shared |
| hasPosition    | boolean | No       | Indicates whether the user has a position      |
| lastTradeTime  | long    | Yes      | The timestamp of the user's last trade         |

## Example

```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": [
        {
            "futureUid": null,
            "encryptedUid": "6D91AD431D6690C1DA32C6BCC57ABA70",
            "positionShared": true,
            "hasPosition": true,
            "lastTradeTime": null
        },
        {...}
    ],
    "success": true
}
```