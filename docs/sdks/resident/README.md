# Resident

## Overview

### Available Operations

* [create_property_resident](#create_property_resident) - Create a resident
* [get_property_resident](#get_property_resident) - Retrieve a resident
* [list_property_residents](#list_property_residents) - List all residents
* [patch_property_resident](#patch_property_resident) - Update a resident
* [remove_property_resident](#remove_property_resident) - Remove a resident
* [update_property_resident](#update_property_resident) - Update a resident

## create_property_resident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.create_property_resident(request={
        "property_resident": {
            "balance_amount": 1150.0,
            "created_at": parse_datetime("2020-07-09T03:49:17.269Z"),
            "currency": "USD",
            "emails": [
                {
                    "email": "sallie.daniel@hotmail.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Sallie",
            "id": "4fe64b73-9ce7-460b-a27b-2438b4d77552",
            "last_name": "Daniel",
            "metadata": [],
            "move_in_at": parse_datetime("2022-12-15T17:17:10.101Z"),
            "name": "Sallie Daniel",
            "notes": "Ait canto arguo optio ventus adiuvo odio abeo.",
            "status": shared.PropertyResidentStatus.OTHER,
            "telephones": [
                {
                    "telephone": "+13365370073",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "type": shared.PropertyResidentType.CO_RESIDENT,
            "updated_at": parse_datetime("2022-01-01T00:00:29.877Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_resident is not None

    # Handle response
    print(res.property_resident)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.CreatePropertyResidentRequest](../../models/operations/createpropertyresidentrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.CreatePropertyResidentResponse](../../models/operations/createpropertyresidentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_resident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.get_property_resident(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_resident is not None

    # Handle response
    print(res.property_resident)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetPropertyResidentRequest](../../models/operations/getpropertyresidentrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetPropertyResidentResponse](../../models/operations/getpropertyresidentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_residents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.list_property_residents(request={
        "connection_id": "<id>",
    })

    assert res.property_residents is not None

    # Handle response
    print(res.property_residents)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListPropertyResidentsRequest](../../models/operations/listpropertyresidentsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListPropertyResidentsResponse](../../models/operations/listpropertyresidentsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_resident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.patch_property_resident(request={
        "property_resident": {
            "balance_amount": 1150.0,
            "created_at": parse_datetime("2020-07-09T03:49:17.269Z"),
            "currency": "USD",
            "emails": [
                {
                    "email": "sallie.daniel@hotmail.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Sallie",
            "id": "1d98ff3a-9c5f-4d73-ad33-397512e1634d",
            "last_name": "Daniel",
            "metadata": [],
            "move_in_at": parse_datetime("2022-12-15T17:17:10.101Z"),
            "name": "Sallie Daniel",
            "notes": "Ait canto arguo optio ventus adiuvo odio abeo.",
            "status": shared.PropertyResidentStatus.OTHER,
            "telephones": [
                {
                    "telephone": "+13365370073",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "type": shared.PropertyResidentType.CO_RESIDENT,
            "updated_at": parse_datetime("2022-01-01T00:00:29.879Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_resident is not None

    # Handle response
    print(res.property_resident)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.PatchPropertyResidentRequest](../../models/operations/patchpropertyresidentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.PatchPropertyResidentResponse](../../models/operations/patchpropertyresidentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_resident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.remove_property_resident(request={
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
| `request`                                                                                            | [operations.RemovePropertyResidentRequest](../../models/operations/removepropertyresidentrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.RemovePropertyResidentResponse](../../models/operations/removepropertyresidentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_resident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.resident.update_property_resident(request={
        "property_resident": {
            "balance_amount": 1150.0,
            "created_at": parse_datetime("2020-07-09T03:49:17.269Z"),
            "currency": "USD",
            "emails": [
                {
                    "email": "sallie.daniel@hotmail.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Sallie",
            "id": "1d98ff3a-9c5f-4d73-ad33-397512e1634d",
            "last_name": "Daniel",
            "metadata": [],
            "move_in_at": parse_datetime("2022-12-15T17:17:10.101Z"),
            "name": "Sallie Daniel",
            "notes": "Ait canto arguo optio ventus adiuvo odio abeo.",
            "status": shared.PropertyResidentStatus.OTHER,
            "telephones": [
                {
                    "telephone": "+13365370073",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "type": shared.PropertyResidentType.CO_RESIDENT,
            "updated_at": parse_datetime("2022-01-01T00:00:29.879Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_resident is not None

    # Handle response
    print(res.property_resident)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.UpdatePropertyResidentRequest](../../models/operations/updatepropertyresidentrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.UpdatePropertyResidentResponse](../../models/operations/updatepropertyresidentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |