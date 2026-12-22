# Conversion

## Overview

### Available Operations

* [create_ads_conversion](#create_ads_conversion) - Create a conversion
* [get_ads_conversion](#get_ads_conversion) - Retrieve a conversion
* [get_affiliate_conversion](#get_affiliate_conversion) - Retrieve a conversion
* [list_ads_conversions](#list_ads_conversions) - List all conversions
* [list_affiliate_conversions](#list_affiliate_conversions) - List all conversions
* [patch_ads_conversion](#patch_ads_conversion) - Update a conversion
* [remove_ads_conversion](#remove_ads_conversion) - Remove a conversion
* [update_ads_conversion](#update_ads_conversion) - Update a conversion

## create_ads_conversion

Creates a AdsConversion. Provide the unified AdsConversion fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversion.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAdsConversion" method="post" path="/ads/{connection_id}/conversion" example="ads_conversion" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.create_ads_conversion(request={
        "ads_conversion": {
            "category": shared.AdsConversionCategory.DOWNLOAD,
            "count_type": shared.CountType.ONE,
            "created_at": parse_datetime("2023-01-11T01:33:27.791Z"),
            "currency": "USD",
            "default_value_amount": 61.52031909348443,
            "id": "a5e1b3e7-6d42-49db-9636-d434baf6b19d",
            "metadata": [],
            "name": "Phone call",
            "post_click_window_days": 30.0,
            "post_view_window_days": 1.0,
            "status": shared.AdsConversionStatus.ACTIVE,
            "type": shared.AdsConversionType.OTHER,
            "updated_at": parse_datetime("2026-10-27T14:01:43.614Z"),
            "url_rules": [
                {
                    "match_type": shared.MatchType.CONTAINS,
                    "value": "thank-you",
                },
            ],
        },
        "connection_id": "<id>",
    })

    assert res.ads_conversion is not None

    # Handle response
    print(res.ads_conversion)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.CreateAdsConversionRequest](../../models/operations/createadsconversionrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.CreateAdsConversionResponse](../../models/operations/createadsconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_ads_conversion

Retrieves a single AdsConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAdsConversion" method="get" path="/ads/{connection_id}/conversion/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.get_ads_conversion(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_conversion is not None

    # Handle response
    print(res.ads_conversion)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.GetAdsConversionRequest](../../models/operations/getadsconversionrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.GetAdsConversionResponse](../../models/operations/getadsconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_affiliate_conversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.get_affiliate_conversion(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_conversion is not None

    # Handle response
    print(res.affiliate_conversion)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.GetAffiliateConversionRequest](../../models/operations/getaffiliateconversionrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.GetAffiliateConversionResponse](../../models/operations/getaffiliateconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_ads_conversions

Returns a list of AdsConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAdsConversions" method="get" path="/ads/{connection_id}/conversion" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.list_ads_conversions(request={
        "connection_id": "<id>",
    })

    assert res.ads_conversions is not None

    # Handle response
    print(res.ads_conversions)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.ListAdsConversionsRequest](../../models/operations/listadsconversionsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.ListAdsConversionsResponse](../../models/operations/listadsconversionsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_affiliate_conversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.list_affiliate_conversions(request={
        "connection_id": "<id>",
    })

    assert res.affiliate_conversions is not None

    # Handle response
    print(res.affiliate_conversions)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.ListAffiliateConversionsRequest](../../models/operations/listaffiliateconversionsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.ListAffiliateConversionsResponse](../../models/operations/listaffiliateconversionsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_ads_conversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAdsConversion" method="patch" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.patch_ads_conversion(request={
        "ads_conversion": {
            "category": shared.AdsConversionCategory.DOWNLOAD,
            "count_type": shared.CountType.ONE,
            "created_at": parse_datetime("2023-01-11T01:33:27.791Z"),
            "currency": "USD",
            "default_value_amount": 61.52031909348443,
            "id": "f5c15c7a-6d6b-49d7-aaea-ca601914a6c5",
            "metadata": [],
            "name": "Phone call",
            "post_click_window_days": 30.0,
            "post_view_window_days": 1.0,
            "status": shared.AdsConversionStatus.ACTIVE,
            "type": shared.AdsConversionType.OTHER,
            "updated_at": parse_datetime("2026-10-27T14:01:43.619Z"),
            "url_rules": [
                {
                    "match_type": shared.MatchType.CONTAINS,
                    "value": "thank-you",
                },
            ],
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_conversion is not None

    # Handle response
    print(res.ads_conversion)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.PatchAdsConversionRequest](../../models/operations/patchadsconversionrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.PatchAdsConversionResponse](../../models/operations/patchadsconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_ads_conversion

Deletes the AdsConversion identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAdsConversion" method="delete" path="/ads/{connection_id}/conversion/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.remove_ads_conversion(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.RemoveAdsConversionRequest](../../models/operations/removeadsconversionrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.RemoveAdsConversionResponse](../../models/operations/removeadsconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_ads_conversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAdsConversion" method="put" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.conversion.update_ads_conversion(request={
        "ads_conversion": {
            "category": shared.AdsConversionCategory.DOWNLOAD,
            "count_type": shared.CountType.ONE,
            "created_at": parse_datetime("2023-01-11T01:33:27.791Z"),
            "currency": "USD",
            "default_value_amount": 61.52031909348443,
            "id": "f5c15c7a-6d6b-49d7-aaea-ca601914a6c5",
            "metadata": [],
            "name": "Phone call",
            "post_click_window_days": 30.0,
            "post_view_window_days": 1.0,
            "status": shared.AdsConversionStatus.ACTIVE,
            "type": shared.AdsConversionType.OTHER,
            "updated_at": parse_datetime("2026-10-27T14:01:43.619Z"),
            "url_rules": [
                {
                    "match_type": shared.MatchType.CONTAINS,
                    "value": "thank-you",
                },
            ],
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.ads_conversion is not None

    # Handle response
    print(res.ads_conversion)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.UpdateAdsConversionRequest](../../models/operations/updateadsconversionrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.UpdateAdsConversionResponse](../../models/operations/updateadsconversionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |