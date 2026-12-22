# Workorder

## Overview

### Available Operations

* [create_property_workorder](#create_property_workorder) - Create a workorder
* [get_property_workorder](#get_property_workorder) - Retrieve a workorder
* [list_property_workorders](#list_property_workorders) - List all workorders
* [patch_property_workorder](#patch_property_workorder) - Update a workorder
* [remove_property_workorder](#remove_property_workorder) - Remove a workorder
* [update_property_workorder](#update_property_workorder) - Update a workorder

## create_property_workorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.create_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-16T00:43:28.216Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "251755b3-21fd-4ee1-99d8-9878699e95a8",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T05:03:16.052Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_workorder is not None

    # Handle response
    print(res.property_workorder)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.CreatePropertyWorkorderRequest](../../models/operations/createpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.CreatePropertyWorkorderResponse](../../models/operations/createpropertyworkorderresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_workorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.get_property_workorder(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_workorder is not None

    # Handle response
    print(res.property_workorder)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.GetPropertyWorkorderRequest](../../models/operations/getpropertyworkorderrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.GetPropertyWorkorderResponse](../../models/operations/getpropertyworkorderresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_workorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.list_property_workorders(request={
        "connection_id": "<id>",
    })

    assert res.property_workorders is not None

    # Handle response
    print(res.property_workorders)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.ListPropertyWorkordersRequest](../../models/operations/listpropertyworkordersrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.ListPropertyWorkordersResponse](../../models/operations/listpropertyworkordersresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_workorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.patch_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-16T00:43:28.217Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "323448ab-eca8-4bf4-a05d-7f27800a8f85",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T05:03:16.053Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_workorder is not None

    # Handle response
    print(res.property_workorder)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.PatchPropertyWorkorderRequest](../../models/operations/patchpropertyworkorderrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.PatchPropertyWorkorderResponse](../../models/operations/patchpropertyworkorderresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_workorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.remove_property_workorder(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.RemovePropertyWorkorderRequest](../../models/operations/removepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.RemovePropertyWorkorderResponse](../../models/operations/removepropertyworkorderresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_workorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.workorder.update_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-16T00:43:28.217Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "323448ab-eca8-4bf4-a05d-7f27800a8f85",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T05:03:16.053Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_workorder is not None

    # Handle response
    print(res.property_workorder)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.UpdatePropertyWorkorderRequest](../../models/operations/updatepropertyworkorderrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.UpdatePropertyWorkorderResponse](../../models/operations/updatepropertyworkorderresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |