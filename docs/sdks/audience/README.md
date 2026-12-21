# Audience

## Overview

### Available Operations

* [create_ads_audience](#create_ads_audience) - Create an audience
* [get_ads_audience](#get_ads_audience) - Retrieve an audience
* [list_ads_audiences](#list_ads_audiences) - List all audiences
* [patch_ads_audience](#patch_ads_audience) - Update an audience
* [remove_ads_audience](#remove_ads_audience) - Remove an audience
* [update_ads_audience](#update_ads_audience) - Update an audience

## create_ads_audience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.create_ads_audience(request={
        "ads_audience": {
            "created_at": parse_datetime("2023-11-10T10:18:59.315Z"),
            "id": "b74be5a2-c6cf-4d48-bf29-7f614d0f1177",
            "is_read_only": False,
            "match_rate_percent": 32.0,
            "membership_duration_days": 30.0,
            "metadata": [],
            "name": "Customers",
            "size": 352652.0,
            "status": shared.AdsAudienceStatus.ACTIVE,
            "type": shared.AdsAudienceType.LOOKALIKE,
            "updated_at": parse_datetime("2024-09-21T04:44:47.933Z"),
        },
        "connection_id": "<id>",
    })

    assert res.ads_audience is not None

    # Handle response
    print(res.ads_audience)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.CreateAdsAudienceRequest](../../models/operations/createadsaudiencerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.CreateAdsAudienceResponse](../../models/operations/createadsaudienceresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_ads_audience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.get_ads_audience(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_audience is not None

    # Handle response
    print(res.ads_audience)

```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `request`                                                                            | [operations.GetAdsAudienceRequest](../../models/operations/getadsaudiencerequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `retries`                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                     | :heavy_minus_sign:                                                                   | Configuration to override the default retry behavior of the client.                  |

### Response

**[operations.GetAdsAudienceResponse](../../models/operations/getadsaudienceresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_ads_audiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.list_ads_audiences(request={
        "connection_id": "<id>",
    })

    assert res.ads_audiences is not None

    # Handle response
    print(res.ads_audiences)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.ListAdsAudiencesRequest](../../models/operations/listadsaudiencesrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.ListAdsAudiencesResponse](../../models/operations/listadsaudiencesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_ads_audience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.patch_ads_audience(request={
        "ads_audience": {
            "created_at": parse_datetime("2023-11-10T10:18:59.315Z"),
            "id": "e747a46a-7418-40a7-a957-33a4427b3412",
            "is_read_only": False,
            "match_rate_percent": 32.0,
            "membership_duration_days": 30.0,
            "metadata": [],
            "name": "Customers",
            "size": 352652.0,
            "status": shared.AdsAudienceStatus.ACTIVE,
            "type": shared.AdsAudienceType.LOOKALIKE,
            "updated_at": parse_datetime("2024-09-21T04:44:47.951Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_audience is not None

    # Handle response
    print(res.ads_audience)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.PatchAdsAudienceRequest](../../models/operations/patchadsaudiencerequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.PatchAdsAudienceResponse](../../models/operations/patchadsaudienceresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_ads_audience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.remove_ads_audience(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.RemoveAdsAudienceRequest](../../models/operations/removeadsaudiencerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.RemoveAdsAudienceResponse](../../models/operations/removeadsaudienceresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_ads_audience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.audience.update_ads_audience(request={
        "ads_audience": {
            "created_at": parse_datetime("2023-11-10T10:18:59.315Z"),
            "id": "e747a46a-7418-40a7-a957-33a4427b3412",
            "is_read_only": False,
            "match_rate_percent": 32.0,
            "membership_duration_days": 30.0,
            "metadata": [],
            "name": "Customers",
            "size": 352652.0,
            "status": shared.AdsAudienceStatus.ACTIVE,
            "type": shared.AdsAudienceType.LOOKALIKE,
            "updated_at": parse_datetime("2024-09-21T04:44:47.951Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_audience is not None

    # Handle response
    print(res.ads_audience)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.UpdateAdsAudienceRequest](../../models/operations/updateadsaudiencerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.UpdateAdsAudienceResponse](../../models/operations/updateadsaudienceresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |