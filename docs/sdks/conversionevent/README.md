# Conversionevent

## Overview

### Available Operations

* [create_ads_conversionevent](#create_ads_conversionevent) - Create a conversionevent

## create_ads_conversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversionevent.create_ads_conversionevent(request={
        "ads_conversionevent": {
            "ad_user_data_consent": shared.AdsConversioneventAdUserDataConsent.GRANTED,
            "category": shared.AdsConversioneventCategory.PURCHASE,
            "click_identifier": "zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed",
            "click_identifier_type": shared.ClickIdentifierType.GCLID,
            "created_at": parse_datetime("2022-10-25T23:05:38.574Z"),
            "currency": "USD",
            "emails": [
                "Giuseppe71@gmail.com",
            ],
            "event_identifier": "43af85e4-db0e-4351-968f-8df92f480f7e",
            "id": "017d2f6d-df7f-4a95-bf6d-485d08af1254",
            "items": [
                {
                    "identifier": "uVc1e9Ay",
                    "price_amount": 59.20555452397093,
                    "quantity": 1.0,
                },
            ],
            "metadata": [],
            "occurred_at": parse_datetime("2022-10-25T23:05:38.574Z"),
            "order_identifier": "mkjGTPiZL0HX",
            "source": shared.Source.WEBSITE,
            "source_url": "https://circular-mixture.name/",
            "type": shared.AdsConversioneventType.CONVERSION,
            "updated_at": parse_datetime("2024-10-17T02:45:57.597Z"),
            "user_agent": "Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)",
            "value_amount": 23.588218060322106,
        },
        "connection_id": "<id>",
    })

    assert res.ads_conversionevent is not None

    # Handle response
    print(res.ads_conversionevent)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.CreateAdsConversioneventRequest](../../models/operations/createadsconversioneventrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.CreateAdsConversioneventResponse](../../models/operations/createadsconversioneventresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |