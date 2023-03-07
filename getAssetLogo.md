
| Protocol | Method | URL |
| -------- | -------- | -------- |
| HTTP     | GET| https://www.binance.com/bapi/asset/v1/public/asset-service/product/currency    |

This request returns a huge list of evey fiat and crypto assets listed on binance with its logo.

## Response : 
> Returns Around 680 fiat&crypto logo

| Name     | Type   | Description                                          |
|----------|--------|------------------------------------------------------|
| asset    | string | The asset symbol for the given leaderboard position |
| pic      | string | The URL of the asset's icon                           |

## Example
```
{
    "code": "000000",
    "message": null,
    "messageDetail": null,
    "data": [{
        "asset": "INJ",
        "pic": "https://bin.bnbstatic.com/image/admin_mgs_image_upload/20220823/75d37589-408b-440e-bef9-a75a8736df4a.png"
    }, {
        "asset": "USDP",
        "pic": "https://bin.bnbstatic.com/image/admin_mgs_image_upload/20220126/c39c01c2-f6cc-4f18-8415-182e586fb791.png"
    }, {...}

}],
    "success": true
}
```

