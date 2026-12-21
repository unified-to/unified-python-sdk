# Building

## Overview

### Available Operations

* [create_property_building](#create_property_building) - Create a building
* [get_property_building](#get_property_building) - Retrieve a building
* [list_property_buildings](#list_property_buildings) - List all buildings
* [patch_property_building](#patch_property_building) - Update a building
* [remove_property_building](#remove_property_building) - Remove a building
* [update_property_building](#update_property_building) - Update a building

## create_property_building

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.create_property_building(request={
        "property_building": {
            "address": {
                "address1": "29067 West Street",
                "city": "West Noemy",
                "country": "United States",
                "country_code": "US",
                "postal_code": "72912-3359",
                "region": "Arkansas",
                "region_code": "NJ",
            },
            "created_at": parse_datetime("2023-05-07T18:53:59.761Z"),
            "description": "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
            "emails": [
                {
                    "email": "Nathan_Walter@gmail.com",
                    "type": shared.PropertyEmailType.WORK,
                },
            ],
            "id": "9860d1f6-bc18-4a7b-8de5-e987bbaf0bf8",
            "image_urls": [
                "https://picsum.photos/seed/iKwTH/3933/54",
            ],
            "is_active": False,
            "latitude": -57.9167,
            "longitude": 167.1389,
            "metadata": [],
            "name": "Murphy Ways Lofts",
            "telephones": [
                {
                    "telephone": "+19309710348",
                    "type": shared.PropertyTelephoneType.WORK,
                },
            ],
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyBuildingType.STUDENT,
            "unit_count": 132.0,
            "updated_at": parse_datetime("2026-10-04T21:31:16.876Z"),
            "year_built": 1963.0,
        },
        "connection_id": "<id>",
    })

    assert res.property_building is not None

    # Handle response
    print(res.property_building)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.CreatePropertyBuildingRequest](../../models/operations/createpropertybuildingrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.CreatePropertyBuildingResponse](../../models/operations/createpropertybuildingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_building

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.get_property_building(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_building is not None

    # Handle response
    print(res.property_building)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetPropertyBuildingRequest](../../models/operations/getpropertybuildingrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetPropertyBuildingResponse](../../models/operations/getpropertybuildingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_buildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.list_property_buildings(request={
        "connection_id": "<id>",
    })

    assert res.property_buildings is not None

    # Handle response
    print(res.property_buildings)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListPropertyBuildingsRequest](../../models/operations/listpropertybuildingsrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListPropertyBuildingsResponse](../../models/operations/listpropertybuildingsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_building

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.patch_property_building(request={
        "property_building": {
            "address": {
                "address1": "29067 West Street",
                "city": "West Noemy",
                "country": "United States",
                "country_code": "US",
                "postal_code": "72912-3359",
                "region": "Arkansas",
                "region_code": "NJ",
            },
            "created_at": parse_datetime("2023-05-07T18:53:59.761Z"),
            "description": "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
            "emails": [
                {
                    "email": "Nathan_Walter@gmail.com",
                    "type": shared.PropertyEmailType.WORK,
                },
            ],
            "id": "adad23a5-09e3-4da9-9710-aa3eaa622310",
            "image_urls": [
                "https://picsum.photos/seed/iKwTH/3933/54",
            ],
            "is_active": False,
            "latitude": -57.9167,
            "longitude": 167.1389,
            "metadata": [],
            "name": "Murphy Ways Lofts",
            "telephones": [
                {
                    "telephone": "+19309710348",
                    "type": shared.PropertyTelephoneType.WORK,
                },
            ],
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyBuildingType.STUDENT,
            "unit_count": 132.0,
            "updated_at": parse_datetime("2026-10-04T21:31:16.887Z"),
            "year_built": 1963.0,
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_building is not None

    # Handle response
    print(res.property_building)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.PatchPropertyBuildingRequest](../../models/operations/patchpropertybuildingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.PatchPropertyBuildingResponse](../../models/operations/patchpropertybuildingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_building

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.remove_property_building(request={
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
| `request`                                                                                            | [operations.RemovePropertyBuildingRequest](../../models/operations/removepropertybuildingrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.RemovePropertyBuildingResponse](../../models/operations/removepropertybuildingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_building

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.building.update_property_building(request={
        "property_building": {
            "address": {
                "address1": "29067 West Street",
                "city": "West Noemy",
                "country": "United States",
                "country_code": "US",
                "postal_code": "72912-3359",
                "region": "Arkansas",
                "region_code": "NJ",
            },
            "created_at": parse_datetime("2023-05-07T18:53:59.761Z"),
            "description": "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
            "emails": [
                {
                    "email": "Nathan_Walter@gmail.com",
                    "type": shared.PropertyEmailType.WORK,
                },
            ],
            "id": "adad23a5-09e3-4da9-9710-aa3eaa622310",
            "image_urls": [
                "https://picsum.photos/seed/iKwTH/3933/54",
            ],
            "is_active": False,
            "latitude": -57.9167,
            "longitude": 167.1389,
            "metadata": [],
            "name": "Murphy Ways Lofts",
            "telephones": [
                {
                    "telephone": "+19309710348",
                    "type": shared.PropertyTelephoneType.WORK,
                },
            ],
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyBuildingType.STUDENT,
            "unit_count": 132.0,
            "updated_at": parse_datetime("2026-10-04T21:31:16.887Z"),
            "year_built": 1963.0,
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_building is not None

    # Handle response
    print(res.property_building)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.UpdatePropertyBuildingRequest](../../models/operations/updatepropertybuildingrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.UpdatePropertyBuildingResponse](../../models/operations/updatepropertybuildingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |