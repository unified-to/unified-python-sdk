# Partner

## Overview

### Available Operations

* [create_affiliate_partner](#create_affiliate_partner) - Create a partner
* [get_affiliate_partner](#get_affiliate_partner) - Retrieve a partner
* [list_affiliate_partners](#list_affiliate_partners) - List all partners
* [patch_affiliate_partner](#patch_affiliate_partner) - Update a partner
* [remove_affiliate_partner](#remove_affiliate_partner) - Remove a partner
* [update_affiliate_partner](#update_affiliate_partner) - Update a partner

## create_affiliate_partner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.create_affiliate_partner(request={
        "affiliate_partner": {
            "avatar_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
            "created_at": parse_datetime("2020-05-07T10:20:02.883Z"),
            "description": "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
            "has_collaborated": False,
            "id": "20bfb271-9500-4d1c-830a-1366fd068569",
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.FOLLOWERS,
                    "value": 1077486.0,
                },
                {
                    "currency": "USD",
                    "type": shared.AffiliateMetricType.REVENUE,
                    "value": 8212.79,
                },
                {
                    "type": shared.AffiliateMetricType.UNITS_SOLD,
                    "value": 25160.0,
                },
                {
                    "type": shared.AffiliateMetricType.ENGAGEMENT_RATE,
                    "value": 13.37,
                },
            ],
            "name": "Harry Schumm",
            "region": "VN",
            "updated_at": parse_datetime("2024-09-04T20:56:50.613Z"),
            "username": "harry.grant",
        },
        "connection_id": "<id>",
    })

    assert res.affiliate_partner is not None

    # Handle response
    print(res.affiliate_partner)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.CreateAffiliatePartnerRequest](../../models/operations/createaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.CreateAffiliatePartnerResponse](../../models/operations/createaffiliatepartnerresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_affiliate_partner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.get_affiliate_partner(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_partner is not None

    # Handle response
    print(res.affiliate_partner)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetAffiliatePartnerRequest](../../models/operations/getaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetAffiliatePartnerResponse](../../models/operations/getaffiliatepartnerresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_affiliate_partners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.list_affiliate_partners(request={
        "connection_id": "<id>",
    })

    assert res.affiliate_partners is not None

    # Handle response
    print(res.affiliate_partners)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListAffiliatePartnersRequest](../../models/operations/listaffiliatepartnersrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListAffiliatePartnersResponse](../../models/operations/listaffiliatepartnersresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_affiliate_partner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.patch_affiliate_partner(request={
        "affiliate_partner": {
            "avatar_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
            "created_at": parse_datetime("2020-05-07T10:20:02.883Z"),
            "description": "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
            "has_collaborated": False,
            "id": "8376be81-45ca-4cff-b533-fed4214d916d",
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.FOLLOWERS,
                    "value": 1077486.0,
                },
                {
                    "currency": "USD",
                    "type": shared.AffiliateMetricType.REVENUE,
                    "value": 8212.79,
                },
                {
                    "type": shared.AffiliateMetricType.UNITS_SOLD,
                    "value": 25160.0,
                },
                {
                    "type": shared.AffiliateMetricType.ENGAGEMENT_RATE,
                    "value": 13.37,
                },
            ],
            "name": "Harry Schumm",
            "region": "VN",
            "updated_at": parse_datetime("2024-09-04T20:56:50.618Z"),
            "username": "harry.grant",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_partner is not None

    # Handle response
    print(res.affiliate_partner)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.PatchAffiliatePartnerRequest](../../models/operations/patchaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.PatchAffiliatePartnerResponse](../../models/operations/patchaffiliatepartnerresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_affiliate_partner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.remove_affiliate_partner(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.RemoveAffiliatePartnerRequest](../../models/operations/removeaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.RemoveAffiliatePartnerResponse](../../models/operations/removeaffiliatepartnerresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_affiliate_partner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.partner.update_affiliate_partner(request={
        "affiliate_partner": {
            "avatar_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
            "created_at": parse_datetime("2020-05-07T10:20:02.883Z"),
            "description": "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
            "has_collaborated": False,
            "id": "8376be81-45ca-4cff-b533-fed4214d916d",
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.FOLLOWERS,
                    "value": 1077486.0,
                },
                {
                    "currency": "USD",
                    "type": shared.AffiliateMetricType.REVENUE,
                    "value": 8212.79,
                },
                {
                    "type": shared.AffiliateMetricType.UNITS_SOLD,
                    "value": 25160.0,
                },
                {
                    "type": shared.AffiliateMetricType.ENGAGEMENT_RATE,
                    "value": 13.37,
                },
            ],
            "name": "Harry Schumm",
            "region": "VN",
            "updated_at": parse_datetime("2024-09-04T20:56:50.618Z"),
            "username": "harry.grant",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_partner is not None

    # Handle response
    print(res.affiliate_partner)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.UpdateAffiliatePartnerRequest](../../models/operations/updateaffiliatepartnerrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.UpdateAffiliatePartnerResponse](../../models/operations/updateaffiliatepartnerresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |