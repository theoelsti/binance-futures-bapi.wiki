| Protocol | Method | URL |
| -------- | ------ | --- |
| HTTP     | POST   | https://www.binance.com/bapi/futures/v1/public/future/leaderboard/isBlackList |

This request is used to get a trader's blacklist status.

## Parameters

| Name          | Type   | Nullable | Description |
| ------------- | ------ | -------- | ----------- |
| encryptedUid  | string |    | Encrypted user ID Explained. [here](encryptedUid) |

### encryptedUid



## Response

| Name         | Type   | Nullable | Description                           |
|--------------|--------|----------|---------------------------------------|
| code         | string |          | The response code                     |
| message      | string | ✓        | The response message                  |
| messageDetail| string | ✓        | The detailed response message         |
| data         | bool   |          | The response data                     |
| success      | bool   |          | A boolean indicating request success  |

## Example 
```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": false,
    "success": true
}
```
