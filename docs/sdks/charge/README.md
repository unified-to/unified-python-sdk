# Charge

## Overview

### Available Operations

* [create_property_charge](#create_property_charge) - Create a charge
* [get_property_charge](#get_property_charge) - Retrieve a charge
* [list_property_charges](#list_property_charges) - List all charges
* [patch_property_charge](#patch_property_charge) - Update a charge
* [remove_property_charge](#remove_property_charge) - Remove a charge
* [update_property_charge](#update_property_charge) - Update a charge

## create_property_charge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.create_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "3e09b4b1-f95e-4fbb-86d7-0d5fb7a0c024",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T08:35:53.302Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_charge is not None

    # Handle response
    print(res.property_charge)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.CreatePropertyChargeRequest](../../models/operations/createpropertychargerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.CreatePropertyChargeResponse](../../models/operations/createpropertychargeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_charge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.get_property_charge(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_charge is not None

    # Handle response
    print(res.property_charge)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.GetPropertyChargeRequest](../../models/operations/getpropertychargerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.GetPropertyChargeResponse](../../models/operations/getpropertychargeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_charges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.list_property_charges(request={
        "connection_id": "<id>",
    })

    assert res.property_charges is not None

    # Handle response
    print(res.property_charges)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.ListPropertyChargesRequest](../../models/operations/listpropertychargesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.ListPropertyChargesResponse](../../models/operations/listpropertychargesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_charge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.patch_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "c8f5e14f-77e9-40ed-ae26-6c8e78295603",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T08:35:53.304Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_charge is not None

    # Handle response
    print(res.property_charge)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.PatchPropertyChargeRequest](../../models/operations/patchpropertychargerequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.PatchPropertyChargeResponse](../../models/operations/patchpropertychargeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_charge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.remove_property_charge(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.RemovePropertyChargeRequest](../../models/operations/removepropertychargerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.RemovePropertyChargeResponse](../../models/operations/removepropertychargeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_charge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.charge.update_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "c8f5e14f-77e9-40ed-ae26-6c8e78295603",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T08:35:53.304Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_charge is not None

    # Handle response
    print(res.property_charge)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.UpdatePropertyChargeRequest](../../models/operations/updatepropertychargerequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.UpdatePropertyChargeResponse](../../models/operations/updatepropertychargeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |