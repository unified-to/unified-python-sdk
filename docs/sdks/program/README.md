# Program

## Overview

### Available Operations

* [create_affiliate_program](#create_affiliate_program) - Create a program
* [get_affiliate_program](#get_affiliate_program) - Retrieve a program
* [list_affiliate_programs](#list_affiliate_programs) - List all programs
* [patch_affiliate_program](#patch_affiliate_program) - Update a program
* [remove_affiliate_program](#remove_affiliate_program) - Remove a program
* [update_affiliate_program](#update_affiliate_program) - Update a program

## create_affiliate_program

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.create_affiliate_program(request={
        "affiliate_program": {
            "commission_rate": 23.1,
            "created_at": parse_datetime("2022-01-28T02:01:16.336Z"),
            "description": "Summopere acervus triumphus est necessitatibus.",
            "end_at": parse_datetime("2025-03-30T09:38:38.607Z"),
            "has_free_sample": True,
            "id": "81a89569-86f7-41d9-b181-27921ae22ac5",
            "item_ids": [],
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.INVITED_PARTNERS,
                    "value": 0.0,
                },
                {
                    "type": shared.AffiliateMetricType.PRODUCTS,
                    "value": 0.0,
                },
            ],
            "name": "Handcrafted Baby collaboration",
            "partner_ids": [],
            "start_at": parse_datetime("2025-03-11T13:11:33.474Z"),
            "status": shared.AffiliateProgramStatus.ACTIVE,
            "type": shared.AffiliateProgramType.OTHER,
            "updated_at": parse_datetime("2026-07-31T02:46:38.760Z"),
        },
        "connection_id": "<id>",
    })

    assert res.affiliate_program is not None

    # Handle response
    print(res.affiliate_program)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.CreateAffiliateProgramRequest](../../models/operations/createaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.CreateAffiliateProgramResponse](../../models/operations/createaffiliateprogramresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_affiliate_program

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.get_affiliate_program(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_program is not None

    # Handle response
    print(res.affiliate_program)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetAffiliateProgramRequest](../../models/operations/getaffiliateprogramrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetAffiliateProgramResponse](../../models/operations/getaffiliateprogramresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_affiliate_programs

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.list_affiliate_programs(request={
        "connection_id": "<id>",
    })

    assert res.affiliate_programs is not None

    # Handle response
    print(res.affiliate_programs)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListAffiliateProgramsRequest](../../models/operations/listaffiliateprogramsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListAffiliateProgramsResponse](../../models/operations/listaffiliateprogramsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_affiliate_program

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.patch_affiliate_program(request={
        "affiliate_program": {
            "commission_rate": 23.1,
            "created_at": parse_datetime("2022-01-28T02:01:16.336Z"),
            "description": "Summopere acervus triumphus est necessitatibus.",
            "end_at": parse_datetime("2025-03-30T09:38:38.611Z"),
            "has_free_sample": True,
            "id": "31c199ca-ff00-4100-afb5-a4aae1214b99",
            "item_ids": [],
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.INVITED_PARTNERS,
                    "value": 0.0,
                },
                {
                    "type": shared.AffiliateMetricType.PRODUCTS,
                    "value": 0.0,
                },
            ],
            "name": "Handcrafted Baby collaboration",
            "partner_ids": [],
            "start_at": parse_datetime("2025-03-11T13:11:33.478Z"),
            "status": shared.AffiliateProgramStatus.ACTIVE,
            "type": shared.AffiliateProgramType.OTHER,
            "updated_at": parse_datetime("2026-07-31T02:46:38.765Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_program is not None

    # Handle response
    print(res.affiliate_program)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.PatchAffiliateProgramRequest](../../models/operations/patchaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.PatchAffiliateProgramResponse](../../models/operations/patchaffiliateprogramresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_affiliate_program

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.remove_affiliate_program(request={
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
| `request`                                                                                            | [operations.RemoveAffiliateProgramRequest](../../models/operations/removeaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.RemoveAffiliateProgramResponse](../../models/operations/removeaffiliateprogramresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_affiliate_program

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.program.update_affiliate_program(request={
        "affiliate_program": {
            "commission_rate": 23.1,
            "created_at": parse_datetime("2022-01-28T02:01:16.336Z"),
            "description": "Summopere acervus triumphus est necessitatibus.",
            "end_at": parse_datetime("2025-03-30T09:38:38.611Z"),
            "has_free_sample": True,
            "id": "31c199ca-ff00-4100-afb5-a4aae1214b99",
            "item_ids": [],
            "metadata": [],
            "metrics": [
                {
                    "type": shared.AffiliateMetricType.INVITED_PARTNERS,
                    "value": 0.0,
                },
                {
                    "type": shared.AffiliateMetricType.PRODUCTS,
                    "value": 0.0,
                },
            ],
            "name": "Handcrafted Baby collaboration",
            "partner_ids": [],
            "start_at": parse_datetime("2025-03-11T13:11:33.478Z"),
            "status": shared.AffiliateProgramStatus.ACTIVE,
            "type": shared.AffiliateProgramType.OTHER,
            "updated_at": parse_datetime("2026-07-31T02:46:38.765Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.affiliate_program is not None

    # Handle response
    print(res.affiliate_program)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.UpdateAffiliateProgramRequest](../../models/operations/updateaffiliateprogramrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.UpdateAffiliateProgramResponse](../../models/operations/updateaffiliateprogramresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |