# Audiencemember

## Overview

### Available Operations

* [create_ads_audiencemember](#create_ads_audiencemember) - Create an audiencemember

## create_ads_audiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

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
            "created_at": parse_datetime("2021-05-06T13:32:24.653Z"),
            "id": "e75216f6-52d1-494e-9a8e-ce58445931d5",
            "is_hashed": False,
            "member_count": 4.0,
            "members": [
                {
                    "ad_personalization_consent": shared.AdsAudiencememberPersonAdPersonalizationConsent.GRANTED,
                    "ad_user_data_consent": shared.AdsAudiencememberPersonAdUserDataConsent.GRANTED,
                    "company_name": "Crist, Moen and Shanahan",
                    "country": "US",
                    "emails": [
                        "Dolly.Johnson30@gmail.com",
                    ],
                    "first_name": "Amber",
                    "job_title": "Chief Assurance Administrator",
                    "last_name": "O'Reilly",
                    "postal_code": "92677",
                },
                {
                    "ad_personalization_consent": shared.AdsAudiencememberPersonAdPersonalizationConsent.GRANTED,
                    "ad_user_data_consent": shared.AdsAudiencememberPersonAdUserDataConsent.GRANTED,
                    "country": "US",
                    "emails": [
                        "Isabell.Rowe@gmail.com",
                    ],
                    "first_name": "Antoinette",
                    "job_title": "Senior Mobility Officer",
                    "last_name": "Grady",
                    "postal_code": "59733",
                },
                {
                    "ad_personalization_consent": shared.AdsAudiencememberPersonAdPersonalizationConsent.GRANTED,
                    "ad_user_data_consent": shared.AdsAudiencememberPersonAdUserDataConsent.GRANTED,
                    "company_name": "Considine, Hyatt and D'Amore",
                    "country": "US",
                    "emails": [
                        "Fannie_Veum@hotmail.com",
                    ],
                    "first_name": "Nayeli",
                    "last_name": "Hoeger",
                    "postal_code": "86782",
                },
                {
                    "ad_personalization_consent": shared.AdsAudiencememberPersonAdPersonalizationConsent.GRANTED,
                    "ad_user_data_consent": shared.AdsAudiencememberPersonAdUserDataConsent.GRANTED,
                    "country": "US",
                    "emails": [
                        "Zelma_Wunsch@gmail.com",
                    ],
                    "first_name": "Gloria",
                    "last_name": "Bins",
                    "postal_code": "23737",
                },
            ],
            "metadata": [],
            "updated_at": parse_datetime("2025-07-07T02:10:14.090Z"),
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