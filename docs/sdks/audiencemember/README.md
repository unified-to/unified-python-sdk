# Audiencemember

## Overview

### Available Operations

* [create_ads_audiencemember](#create_ads_audiencemember) - Create an audiencemember

## create_ads_audiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audiencemember.create_ads_audiencemember(request={
        "ads_audiencemember": {
            "action": shared.Action.ADD,
            "ad_personalization_consent": shared.AdPersonalizationConsent.GRANTED,
            "ad_user_data_consent": shared.AdUserDataConsent.GRANTED,
            "company_name": "Crist, Moen and Shanahan",
            "country": "US",
            "created_at": parse_datetime("2021-05-06T13:32:24.653Z"),
            "emails": [
                "Dolly.Johnson30@gmail.com",
            ],
            "first_name": "Amber",
            "id": "c3707ad2-093d-42c4-8128-74269d38841e",
            "job_title": "Chief Assurance Administrator",
            "last_name": "O'Reilly",
            "metadata": [],
            "postal_code": "92677",
            "updated_at": parse_datetime("2025-09-06T05:24:24.416Z"),
        },
        "connection_id": "<id>",
    })

    assert res.ads_audiencemember is not None

    # Handle response
    print(res.ads_audiencemember)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.CreateAdsAudiencememberRequest](../../models/operations/createadsaudiencememberrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.CreateAdsAudiencememberResponse](../../models/operations/createadsaudiencememberresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |