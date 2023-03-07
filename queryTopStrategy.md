| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | POST     | https://www.binance.com/bapi/capital/v1/public/future/common/strategy/landing-page/queryTopStrategy    |

This request is used to get the best trading stategies

## Parameters :  
```
{
"strategyType": 1,
"sort": "roi",
"page": 1,
"rows": 10
}
```
## Reponse
|Name | Type | Description |
|-----|------|-------------|
|code | int | Status code. If successful, 000000 is returned. |
|message | string | The message will be returned only when an error occurs. |
|messageDetail | string | Details of the message when an error occurs |
|data | list | Contains a list of strategy objects|
|symbol | string | trading pair name|
|copyCount | int | The number of people copying the strategy|
|roi | float | Return on investment. Learn more [here](statisticsType)
|pnl | float | Profit and loss. Learn more [here](statisticsType)
|runningTime | int | Time elapsed in seconds since the strategy was started|
|strategyId | int | The unique identifier for the strategy|
|strategyType | int | The type of strategy used|
|direction | int | The direction of the strategy|
|userId | int | The unique identifier of the user who created the strategy|
|strategyParams | object | The parameters of the strategy used|
|type | string | The type of strategy used (ARITH, GEO)|
|lowerLimit | string | The lower limit of the strategy|
|upperLimit | string | The upper limit of the strategy|
|gridCount | int | The number of grids the strategy uses|
|triggerPrice | string | The trigger price of the strategy|
|stopLowerLimit | string | The lower stop-loss limit of the strategy|
|stopUpperLimit | string | The upper stop-loss limit of the strategy|
|baseAsset | string | The base asset of the trading pair|
|quoteAsset | string | The quote asset of the trading pair|
