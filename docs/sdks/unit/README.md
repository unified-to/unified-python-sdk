# Unit

## Overview

### Available Operations

* [create_property_unit](#create_property_unit) - Create an unit
* [get_property_unit](#get_property_unit) - Retrieve an unit
* [list_property_units](#list_property_units) - List all units
* [patch_property_unit](#patch_property_unit) - Update an unit
* [remove_property_unit](#remove_property_unit) - Remove an unit
* [update_property_unit](#update_property_unit) - Update an unit

## create_property_unit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.create_property_unit(request={
        "property_unit": {
            "amenities": [
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            ],
            "bathrooms": 3.0,
            "bedrooms": 2.0,
            "created_at": parse_datetime("2022-05-30T23:01:41.452Z"),
            "currency": "USD",
            "description": "Conqueror optio vix fuga voveo.",
            "floor": "2",
            "id": "59f0cdcc-a3eb-4643-a7d2-6b2407a2c57f",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-27T20:15:55.771Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_unit is not None

    # Handle response
    print(res.property_unit)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.CreatePropertyUnitRequest](../../models/operations/createpropertyunitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.CreatePropertyUnitResponse](../../models/operations/createpropertyunitresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_unit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.get_property_unit(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_unit is not None

    # Handle response
    print(res.property_unit)

```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `request`                                                                              | [operations.GetPropertyUnitRequest](../../models/operations/getpropertyunitrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `retries`                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                       | :heavy_minus_sign:                                                                     | Configuration to override the default retry behavior of the client.                    |

### Response

**[operations.GetPropertyUnitResponse](../../models/operations/getpropertyunitresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_units

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.list_property_units(request={
        "connection_id": "<id>",
    })

    assert res.property_units is not None

    # Handle response
    print(res.property_units)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.ListPropertyUnitsRequest](../../models/operations/listpropertyunitsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.ListPropertyUnitsResponse](../../models/operations/listpropertyunitsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_unit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.patch_property_unit(request={
        "property_unit": {
            "amenities": [
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            ],
            "bathrooms": 3.0,
            "bedrooms": 2.0,
            "created_at": parse_datetime("2022-05-30T23:01:41.452Z"),
            "currency": "USD",
            "description": "Conqueror optio vix fuga voveo.",
            "floor": "2",
            "id": "67ff6db7-adbd-4ed5-8432-07e2d081f9bd",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-27T20:15:55.778Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_unit is not None

    # Handle response
    print(res.property_unit)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.PatchPropertyUnitRequest](../../models/operations/patchpropertyunitrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.PatchPropertyUnitResponse](../../models/operations/patchpropertyunitresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_unit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.remove_property_unit(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.RemovePropertyUnitRequest](../../models/operations/removepropertyunitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.RemovePropertyUnitResponse](../../models/operations/removepropertyunitresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_unit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.unit.update_property_unit(request={
        "property_unit": {
            "amenities": [
                "Dishwasher",
                "In-unit laundry",
                "Balcony",
            ],
            "bathrooms": 3.0,
            "bedrooms": 2.0,
            "created_at": parse_datetime("2022-05-30T23:01:41.452Z"),
            "currency": "USD",
            "description": "Conqueror optio vix fuga voveo.",
            "floor": "2",
            "id": "67ff6db7-adbd-4ed5-8432-07e2d081f9bd",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-27T20:15:55.778Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_unit is not None

    # Handle response
    print(res.property_unit)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.UpdatePropertyUnitRequest](../../models/operations/updatepropertyunitrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.UpdatePropertyUnitResponse](../../models/operations/updatepropertyunitresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |