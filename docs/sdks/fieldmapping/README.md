# Fieldmapping

## Overview

### Available Operations

* [create_unified_fieldmapping](#create_unified_fieldmapping) - Create field mappings for an integration and object
* [get_unified_fieldmapping](#get_unified_fieldmapping) - Retrieve field mappings
* [list_unified_fieldmappings](#list_unified_fieldmappings) - List field mappings
* [patch_unified_fieldmapping](#patch_unified_fieldmapping) - Update field mappings
* [remove_unified_fieldmapping](#remove_unified_fieldmapping) - Remove field mappings
* [update_unified_fieldmapping](#update_unified_fieldmapping) - Update field mappings

## create_unified_fieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="python" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.create_unified_fieldmapping(request={
        "integration_type": "<value>",
        "mappings": [
            {
                "name": "<value>",
                "source": "<value>",
            },
        ],
        "object_type": shared.FieldmappingObjectType.HRIS_EMPLOYEE,
    })

    assert res.fieldmapping is not None

    # Handle response
    print(res.fieldmapping)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [shared.Fieldmapping](../../models/shared/fieldmapping.md)          | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[operations.CreateUnifiedFieldmappingResponse](../../models/operations/createunifiedfieldmappingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_unified_fieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="python" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.get_unified_fieldmapping(request={
        "id": "<id>",
    })

    assert res.fieldmapping is not None

    # Handle response
    print(res.fieldmapping)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.GetUnifiedFieldmappingRequest](../../models/operations/getunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.GetUnifiedFieldmappingResponse](../../models/operations/getunifiedfieldmappingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_unified_fieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="python" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.list_unified_fieldmappings(request={})

    assert res.fieldmappings is not None

    # Handle response
    print(res.fieldmappings)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.ListUnifiedFieldmappingsRequest](../../models/operations/listunifiedfieldmappingsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.ListUnifiedFieldmappingsResponse](../../models/operations/listunifiedfieldmappingsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_unified_fieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="python" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.patch_unified_fieldmapping(request={
        "fieldmapping": {
            "integration_type": "<value>",
            "mappings": [],
            "object_type": shared.FieldmappingObjectType.FORMS_FORM,
        },
        "id": "<id>",
    })

    assert res.fieldmapping is not None

    # Handle response
    print(res.fieldmapping)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.PatchUnifiedFieldmappingRequest](../../models/operations/patchunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.PatchUnifiedFieldmappingResponse](../../models/operations/patchunifiedfieldmappingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_unified_fieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="python" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.remove_unified_fieldmapping(request={
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.RemoveUnifiedFieldmappingRequest](../../models/operations/removeunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.RemoveUnifiedFieldmappingResponse](../../models/operations/removeunifiedfieldmappingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_unified_fieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="python" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.fieldmapping.update_unified_fieldmapping(request={
        "fieldmapping": {
            "integration_type": "<value>",
            "mappings": [],
            "object_type": shared.FieldmappingObjectType.GENAI_EMBEDDING,
        },
        "id": "<id>",
    })

    assert res.fieldmapping is not None

    # Handle response
    print(res.fieldmapping)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.UpdateUnifiedFieldmappingRequest](../../models/operations/updateunifiedfieldmappingrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.UpdateUnifiedFieldmappingResponse](../../models/operations/updateunifiedfieldmappingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |