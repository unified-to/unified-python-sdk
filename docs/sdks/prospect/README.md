# Prospect

## Overview

### Available Operations

* [create_property_prospect](#create_property_prospect) - Create a prospect
* [get_property_prospect](#get_property_prospect) - Retrieve a prospect
* [list_property_prospects](#list_property_prospects) - List all prospects
* [patch_property_prospect](#patch_property_prospect) - Update a prospect
* [remove_property_prospect](#remove_property_prospect) - Remove a prospect
* [update_property_prospect](#update_property_prospect) - Update a prospect

## create_property_prospect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.create_property_prospect(request={
        "property_prospect": {
            "created_at": parse_datetime("2020-10-31T22:28:29.008Z"),
            "currency": "USD",
            "desired_move_in_at": parse_datetime("2024-01-28T11:44:15.995Z"),
            "emails": [
                {
                    "email": "kristian.howe@outlook.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Kristian",
            "id": "aa7f4573-7899-4370-b699-9520c406d1d4",
            "last_name": "Howe",
            "max_rent_amount": 1113.0,
            "metadata": [],
            "name": "Kristian Howe",
            "source": "Walk-in",
            "status": shared.PropertyProspectStatus.LEASED,
            "telephones": [
                {
                    "telephone": "+12616412510",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-11-16T15:34:52.516Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_prospect is not None

    # Handle response
    print(res.property_prospect)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.CreatePropertyProspectRequest](../../models/operations/createpropertyprospectrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.CreatePropertyProspectResponse](../../models/operations/createpropertyprospectresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_prospect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.get_property_prospect(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_prospect is not None

    # Handle response
    print(res.property_prospect)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetPropertyProspectRequest](../../models/operations/getpropertyprospectrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetPropertyProspectResponse](../../models/operations/getpropertyprospectresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_prospects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.list_property_prospects(request={
        "connection_id": "<id>",
    })

    assert res.property_prospects is not None

    # Handle response
    print(res.property_prospects)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListPropertyProspectsRequest](../../models/operations/listpropertyprospectsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListPropertyProspectsResponse](../../models/operations/listpropertyprospectsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_prospect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.patch_property_prospect(request={
        "property_prospect": {
            "created_at": parse_datetime("2020-10-31T22:28:29.008Z"),
            "currency": "USD",
            "desired_move_in_at": parse_datetime("2024-01-28T11:44:15.995Z"),
            "emails": [
                {
                    "email": "kristian.howe@outlook.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Kristian",
            "id": "69084f82-88c1-410a-b777-d7d2cadf7300",
            "last_name": "Howe",
            "max_rent_amount": 1113.0,
            "metadata": [],
            "name": "Kristian Howe",
            "source": "Walk-in",
            "status": shared.PropertyProspectStatus.LEASED,
            "telephones": [
                {
                    "telephone": "+12616412510",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-11-16T15:34:52.522Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_prospect is not None

    # Handle response
    print(res.property_prospect)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.PatchPropertyProspectRequest](../../models/operations/patchpropertyprospectrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.PatchPropertyProspectResponse](../../models/operations/patchpropertyprospectresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_prospect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.remove_property_prospect(request={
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
| `request`                                                                                            | [operations.RemovePropertyProspectRequest](../../models/operations/removepropertyprospectrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.RemovePropertyProspectResponse](../../models/operations/removepropertyprospectresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_prospect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.prospect.update_property_prospect(request={
        "property_prospect": {
            "created_at": parse_datetime("2020-10-31T22:28:29.008Z"),
            "currency": "USD",
            "desired_move_in_at": parse_datetime("2024-01-28T11:44:15.995Z"),
            "emails": [
                {
                    "email": "kristian.howe@outlook.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Kristian",
            "id": "69084f82-88c1-410a-b777-d7d2cadf7300",
            "last_name": "Howe",
            "max_rent_amount": 1113.0,
            "metadata": [],
            "name": "Kristian Howe",
            "source": "Walk-in",
            "status": shared.PropertyProspectStatus.LEASED,
            "telephones": [
                {
                    "telephone": "+12616412510",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-11-16T15:34:52.522Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_prospect is not None

    # Handle response
    print(res.property_prospect)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.UpdatePropertyProspectRequest](../../models/operations/updatepropertyprospectrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.UpdatePropertyProspectResponse](../../models/operations/updatepropertyprospectresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |