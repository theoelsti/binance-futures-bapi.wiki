# Properties
| Name               | Type    | Description                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------|
| code               | string  | The response code indicating if the request was successful                     |
| message            | null or string | The message associated with the response code                                |
| messageDetail      | null or string | The detailed message associated with the response code                       |
| data               | object  | The object containing the performanceRetList and lastTradeTime fields          |
| success            | boolean | Indicates whether the request was successful or not                            |
| data.performanceRetList | array   | An array of objects containing performance data for each period and statistic  |
| data.performanceRetList.periodType | string  | The period type for which the performance data is provided (e.g. DAILY, WEEKLY) |
| data.performanceRetList.statisticsType | string | The type of statistic for which the performance data is provided (e.g. ROI)    |
| data.performanceRetList.value | float | The value of the statistic for the given period and statistic type            |
| data.performanceRetList.rank | integer | The rank of the user based on the given period and statistic type              |
| data.lastTradeTime | integer | The timestamp of the last trade made by the user on the leaderboard            |

***
### periodType
Explained [here](periodType)

### statisticsType
Explained [here](statisticsType)
