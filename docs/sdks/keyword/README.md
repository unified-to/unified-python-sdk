# Keyword

## Overview

### Available Operations

* [create_ads_keyword](#create_ads_keyword) - Create a keyword
* [get_ads_keyword](#get_ads_keyword) - Retrieve a keyword
* [list_ads_keywords](#list_ads_keywords) - List all keywords
* [patch_ads_keyword](#patch_ads_keyword) - Update a keyword
* [remove_ads_keyword](#remove_ads_keyword) - Remove a keyword
* [update_ads_keyword](#update_ads_keyword) - Update a keyword

## create_ads_keyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.create_ads_keyword(request={
        "ads_keyword": {
            "approval_status": shared.AdsKeywordApprovalStatus.APPROVED_LIMITED,
            "bid_amount": 1.4326869390904902,
            "created_at": parse_datetime("2019-02-09T06:31:13.682Z"),
            "final_url": "https://focused-utilization.info/",
            "id": "28e8a0a4-417e-4f7f-945a-0475bfa7013b",
            "is_negative": False,
            "match_type": shared.AdsKeywordMatchType.PHRASE,
            "metadata": [],
            "quality_score": 10.0,
            "status": shared.AdsKeywordStatus.PAUSED,
            "text": "trail running shoes",
            "updated_at": parse_datetime("2020-12-18T12:37:10.698Z"),
        },
        "connection_id": "<id>",
    })

    assert res.ads_keyword is not None

    # Handle response
    print(res.ads_keyword)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.CreateAdsKeywordRequest](../../models/operations/createadskeywordrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.CreateAdsKeywordResponse](../../models/operations/createadskeywordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_ads_keyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.get_ads_keyword(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_keyword is not None

    # Handle response
    print(res.ads_keyword)

```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `request`                                                                          | [operations.GetAdsKeywordRequest](../../models/operations/getadskeywordrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `retries`                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                   | :heavy_minus_sign:                                                                 | Configuration to override the default retry behavior of the client.                |

### Response

**[operations.GetAdsKeywordResponse](../../models/operations/getadskeywordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_ads_keywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.list_ads_keywords(request={
        "connection_id": "<id>",
    })

    assert res.ads_keywords is not None

    # Handle response
    print(res.ads_keywords)

```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `request`                                                                              | [operations.ListAdsKeywordsRequest](../../models/operations/listadskeywordsrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `retries`                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                       | :heavy_minus_sign:                                                                     | Configuration to override the default retry behavior of the client.                    |

### Response

**[operations.ListAdsKeywordsResponse](../../models/operations/listadskeywordsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_ads_keyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.patch_ads_keyword(request={
        "ads_keyword_patch": {
            "approval_status": shared.AdsKeywordPatchApprovalStatus.APPROVED_LIMITED,
            "bid_amount": 1.4326869390904902,
            "created_at": parse_datetime("2019-02-09T06:31:13.682Z"),
            "final_url": "https://focused-utilization.info/",
            "id": "05827ac0-ada2-4de0-b8ef-629a8b4884c5",
            "is_negative": False,
            "match_type": shared.AdsKeywordPatchMatchType.PHRASE,
            "metadata": [],
            "quality_score": 10.0,
            "status": shared.AdsKeywordPatchStatus.PAUSED,
            "text": "trail running shoes",
            "updated_at": parse_datetime("2020-12-18T12:37:10.700Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_keyword is not None

    # Handle response
    print(res.ads_keyword)

```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `request`                                                                              | [operations.PatchAdsKeywordRequest](../../models/operations/patchadskeywordrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `retries`                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                       | :heavy_minus_sign:                                                                     | Configuration to override the default retry behavior of the client.                    |

### Response

**[operations.PatchAdsKeywordResponse](../../models/operations/patchadskeywordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_ads_keyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.remove_ads_keyword(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.RemoveAdsKeywordRequest](../../models/operations/removeadskeywordrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.RemoveAdsKeywordResponse](../../models/operations/removeadskeywordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_ads_keyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.keyword.update_ads_keyword(request={
        "ads_keyword": {
            "approval_status": shared.AdsKeywordApprovalStatus.APPROVED_LIMITED,
            "bid_amount": 1.4326869390904902,
            "created_at": parse_datetime("2019-02-09T06:31:13.682Z"),
            "final_url": "https://focused-utilization.info/",
            "id": "8aa93d65-8f5e-409b-b404-fb27dd81d488",
            "is_negative": False,
            "match_type": shared.AdsKeywordMatchType.PHRASE,
            "metadata": [],
            "quality_score": 10.0,
            "status": shared.AdsKeywordStatus.PAUSED,
            "text": "trail running shoes",
            "updated_at": parse_datetime("2020-12-18T12:37:10.699Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_keyword is not None

    # Handle response
    print(res.ads_keyword)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.UpdateAdsKeywordRequest](../../models/operations/updateadskeywordrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.UpdateAdsKeywordResponse](../../models/operations/updateadskeywordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |