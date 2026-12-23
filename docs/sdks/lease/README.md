# Lease

## Overview

### Available Operations

* [create_property_lease](#create_property_lease) - Create a lease
* [get_property_lease](#get_property_lease) - Retrieve a lease
* [list_property_leases](#list_property_leases) - List all leases
* [patch_property_lease](#patch_property_lease) - Update a lease
* [remove_property_lease](#remove_property_lease) - Remove a lease
* [update_property_lease](#update_property_lease) - Update a lease

## create_property_lease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.create_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "7071c2ba-9253-46df-b72a-7dc0cbf8c20a",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T08:17:44.104Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_lease is not None

    # Handle response
    print(res.property_lease)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.CreatePropertyLeaseRequest](../../models/operations/createpropertyleaserequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.CreatePropertyLeaseResponse](../../models/operations/createpropertyleaseresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_lease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.get_property_lease(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_lease is not None

    # Handle response
    print(res.property_lease)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.GetPropertyLeaseRequest](../../models/operations/getpropertyleaserequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.GetPropertyLeaseResponse](../../models/operations/getpropertyleaseresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_leases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.list_property_leases(request={
        "connection_id": "<id>",
    })

    assert res.property_leases is not None

    # Handle response
    print(res.property_leases)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.ListPropertyLeasesRequest](../../models/operations/listpropertyleasesrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.ListPropertyLeasesResponse](../../models/operations/listpropertyleasesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_lease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.patch_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "24dbd596-28a0-4ed2-ad3a-35b98063a844",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T08:17:44.105Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_lease is not None

    # Handle response
    print(res.property_lease)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.PatchPropertyLeaseRequest](../../models/operations/patchpropertyleaserequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.PatchPropertyLeaseResponse](../../models/operations/patchpropertyleaseresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_lease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.remove_property_lease(request={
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
| `request`                                                                                      | [operations.RemovePropertyLeaseRequest](../../models/operations/removepropertyleaserequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.RemovePropertyLeaseResponse](../../models/operations/removepropertyleaseresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_lease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.lease.update_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "24dbd596-28a0-4ed2-ad3a-35b98063a844",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T08:17:44.105Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_lease is not None

    # Handle response
    print(res.property_lease)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.UpdatePropertyLeaseRequest](../../models/operations/updatepropertyleaserequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.UpdatePropertyLeaseResponse](../../models/operations/updatepropertyleaseresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |