# Employee

## Overview

### Available Operations

* [create_hris_employee](#create_hris_employee) - Create an employee
* [get_hris_employee](#get_hris_employee) - Retrieve an employee
* [list_hris_employees](#list_hris_employees) - List all employees
* [patch_hris_employee](#patch_hris_employee) - Update an employee
* [remove_hris_employee](#remove_hris_employee) - Remove an employee
* [update_hris_employee](#update_hris_employee) - Update an employee

## create_hris_employee

Creates a HrisEmployee. Provide the unified HrisEmployee fields in the request body; they are mapped to the provider's API. Returns the created HrisEmployee.

### Example Usage

<!-- UsageSnippet language="python" operationID="createHrisEmployee" method="post" path="/hris/{connection_id}/employee" example="hris_employee" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.create_hris_employee(request={
        "hris_employee": {
            "address": {
                "address1": "1636 Anissa Circle",
                "address2": "Suite 844",
                "city": "North Breanneberg",
                "country_code": "US",
                "postal_code": "18978",
                "region": "South Dakota",
                "region_code": "MN",
            },
            "bio": "sushi devotee, singer",
            "compensation": [
                {
                    "amount": 159000.0,
                    "currency": "USD",
                    "frequency": shared.HrisCompensationFrequency.YEAR,
                    "notes": "Soleo.",
                    "start_at": parse_datetime("2019-09-16T15:08:53.262Z"),
                    "type": shared.HrisCompensationType.COMMISSION,
                },
            ],
            "created_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "currency": "USD",
            "date_of_birth": parse_datetime("1989-02-27"),
            "emails": [
                {
                    "email": "milo.padberg@known-petal.com",
                    "type": shared.HrisEmailType.WORK,
                },
            ],
            "employee_number": "3qaL1eiPnL",
            "employment_status": shared.EmploymentStatus.ACTIVE,
            "employment_type": shared.HrisEmployeeEmploymentType.INTERN,
            "first_name": "Milo",
            "flsa_status": shared.FlsaStatus.NON_EXEMPT,
            "gender": shared.HrisEmployeeGender.TRANS,
            "has_mfa": True,
            "hired_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "id": "4fd04585-4c8e-4b2e-a9ee-2a4b66be279e",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg",
            "is_i9_verified": False,
            "job_level": "Intermediate",
            "language_locale": "en",
            "last_name": "Padberg",
            "locations": [],
            "marital_status": shared.HrisEmployeeMaritalStatus.SINGLE,
            "metadata": [
                {
                    "extra_data": {
                        "display_name": "Custom Property",
                    },
                    "format_": shared.HrisMetadataFormat.TEXT,
                    "id": "a848a1bf-ac65-4f1a-a25f-a8014b59d171",
                    "namespace": "custom",
                    "slug": "custom_property",
                    "value": "teneo",
                },
            ],
            "name": "Milo Padberg",
            "pay_frequency": shared.PayFrequency.BIWEEKLY,
            "pronouns": "he/him",
            "relationships": [
                {
                    "emails": [
                        {
                            "email": "amanda.padberg@outlook.com",
                        },
                    ],
                    "name": "Amanda Padberg",
                    "type": shared.HrisEmployeerelationshipType.CHILD,
                },
                {
                    "emails": [
                        {
                            "email": "alex.padberg@hotmail.com",
                        },
                    ],
                    "name": "Alex Padberg",
                    "type": shared.HrisEmployeerelationshipType.EMERGENCY,
                },
            ],
            "salutation": "Miss",
            "seniority_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "service_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "skills": [
                {
                    "level": "Advanced",
                    "name": "Customer Service",
                },
            ],
            "ssn_sin": "755-85-7843",
            "storage_quota_allocated": 8366932.0,
            "storage_quota_available": 1546194.0,
            "storage_quota_used": 657657.0,
            "telephones": [
                {
                    "telephone": "(980) 337-0594",
                    "type": shared.HrisTelephoneType.WORK,
                },
                {
                    "telephone": "(840) 216-6463",
                    "type": shared.HrisTelephoneType.WORK,
                },
            ],
            "timeoff_days_total": 17.0,
            "timeoff_days_used": 11.0,
            "timezone": "America/Nome",
            "title": "Corporate Functionality Executive",
            "updated_at": parse_datetime("2023-11-30T00:38:56.602Z"),
        },
        "connection_id": "<id>",
    })

    assert res.hris_employee is not None

    # Handle response
    print(res.hris_employee)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.CreateHrisEmployeeRequest](../../models/operations/createhrisemployeerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.CreateHrisEmployeeResponse](../../models/operations/createhrisemployeeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_hris_employee

Retrieves a single HrisEmployee by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getHrisEmployee" method="get" path="/hris/{connection_id}/employee/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.get_hris_employee(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.hris_employee is not None

    # Handle response
    print(res.hris_employee)

```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `request`                                                                              | [operations.GetHrisEmployeeRequest](../../models/operations/gethrisemployeerequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `retries`                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                       | :heavy_minus_sign:                                                                     | Configuration to override the default retry behavior of the client.                    |

### Response

**[operations.GetHrisEmployeeResponse](../../models/operations/gethrisemployeeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_hris_employees

Returns a list of HrisEmployees. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listHrisEmployees" method="get" path="/hris/{connection_id}/employee" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.list_hris_employees(request={
        "connection_id": "<id>",
    })

    assert res.hris_employees is not None

    # Handle response
    print(res.hris_employees)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.ListHrisEmployeesRequest](../../models/operations/listhrisemployeesrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.ListHrisEmployeesResponse](../../models/operations/listhrisemployeesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_hris_employee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchHrisEmployee" method="patch" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.patch_hris_employee(request={
        "hris_employee": {
            "address": {
                "address1": "1636 Anissa Circle",
                "address2": "Suite 844",
                "city": "North Breanneberg",
                "country_code": "US",
                "postal_code": "18978",
                "region": "South Dakota",
                "region_code": "MN",
            },
            "bio": "sushi devotee, singer",
            "compensation": [
                {
                    "amount": 159000.0,
                    "currency": "USD",
                    "frequency": shared.HrisCompensationFrequency.YEAR,
                    "notes": "Soleo.",
                    "start_at": parse_datetime("2019-09-16T15:08:53.262Z"),
                    "type": shared.HrisCompensationType.COMMISSION,
                },
            ],
            "created_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "currency": "USD",
            "date_of_birth": parse_datetime("1989-02-27"),
            "emails": [
                {
                    "email": "milo.padberg@known-petal.com",
                    "type": shared.HrisEmailType.WORK,
                },
            ],
            "employee_number": "3qaL1eiPnL",
            "employment_status": shared.EmploymentStatus.ACTIVE,
            "employment_type": shared.HrisEmployeeEmploymentType.INTERN,
            "first_name": "Milo",
            "flsa_status": shared.FlsaStatus.NON_EXEMPT,
            "gender": shared.HrisEmployeeGender.TRANS,
            "has_mfa": True,
            "hired_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "id": "893cc2fc-66dd-49ea-9343-5dfcf9679921",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg",
            "is_i9_verified": False,
            "job_level": "Intermediate",
            "language_locale": "en",
            "last_name": "Padberg",
            "locations": [],
            "marital_status": shared.HrisEmployeeMaritalStatus.SINGLE,
            "metadata": [
                {
                    "extra_data": {
                        "display_name": "Custom Property",
                    },
                    "format_": shared.HrisMetadataFormat.TEXT,
                    "id": "dc06fbd7-5e42-42f7-94a0-9f16d3571817",
                    "namespace": "custom",
                    "slug": "custom_property",
                    "value": "teneo",
                },
            ],
            "name": "Milo Padberg",
            "pay_frequency": shared.PayFrequency.BIWEEKLY,
            "pronouns": "he/him",
            "relationships": [
                {
                    "emails": [
                        {
                            "email": "amanda.padberg@outlook.com",
                        },
                    ],
                    "name": "Amanda Padberg",
                    "type": shared.HrisEmployeerelationshipType.CHILD,
                },
                {
                    "emails": [
                        {
                            "email": "alex.padberg@hotmail.com",
                        },
                    ],
                    "name": "Alex Padberg",
                    "type": shared.HrisEmployeerelationshipType.EMERGENCY,
                },
            ],
            "salutation": "Miss",
            "seniority_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "service_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "skills": [
                {
                    "level": "Advanced",
                    "name": "Customer Service",
                },
            ],
            "ssn_sin": "755-85-7843",
            "storage_quota_allocated": 8366932.0,
            "storage_quota_available": 1546194.0,
            "storage_quota_used": 657657.0,
            "telephones": [
                {
                    "telephone": "(980) 337-0594",
                    "type": shared.HrisTelephoneType.WORK,
                },
                {
                    "telephone": "(840) 216-6463",
                    "type": shared.HrisTelephoneType.WORK,
                },
            ],
            "timeoff_days_total": 17.0,
            "timeoff_days_used": 11.0,
            "timezone": "America/Nome",
            "title": "Corporate Functionality Executive",
            "updated_at": parse_datetime("2023-11-30T00:38:56.629Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.hris_employee is not None

    # Handle response
    print(res.hris_employee)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.PatchHrisEmployeeRequest](../../models/operations/patchhrisemployeerequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.PatchHrisEmployeeResponse](../../models/operations/patchhrisemployeeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_hris_employee

Deletes the HrisEmployee identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeHrisEmployee" method="delete" path="/hris/{connection_id}/employee/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.remove_hris_employee(request={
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
| `request`                                                                                    | [operations.RemoveHrisEmployeeRequest](../../models/operations/removehrisemployeerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.RemoveHrisEmployeeResponse](../../models/operations/removehrisemployeeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_hris_employee

Updates the HrisEmployee identified by `id`. Provide the unified HrisEmployee fields to change in the request body.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateHrisEmployee" method="put" path="/hris/{connection_id}/employee/{id}" example="hris_employee" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.employee.update_hris_employee(request={
        "hris_employee": {
            "address": {
                "address1": "1636 Anissa Circle",
                "address2": "Suite 844",
                "city": "North Breanneberg",
                "country_code": "US",
                "postal_code": "18978",
                "region": "South Dakota",
                "region_code": "MN",
            },
            "bio": "sushi devotee, singer",
            "compensation": [
                {
                    "amount": 159000.0,
                    "currency": "USD",
                    "frequency": shared.HrisCompensationFrequency.YEAR,
                    "notes": "Soleo.",
                    "start_at": parse_datetime("2019-09-16T15:08:53.262Z"),
                    "type": shared.HrisCompensationType.COMMISSION,
                },
            ],
            "created_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "currency": "USD",
            "date_of_birth": parse_datetime("1989-02-27"),
            "emails": [
                {
                    "email": "milo.padberg@known-petal.com",
                    "type": shared.HrisEmailType.WORK,
                },
            ],
            "employee_number": "3qaL1eiPnL",
            "employment_status": shared.EmploymentStatus.ACTIVE,
            "employment_type": shared.HrisEmployeeEmploymentType.INTERN,
            "first_name": "Milo",
            "flsa_status": shared.FlsaStatus.NON_EXEMPT,
            "gender": shared.HrisEmployeeGender.TRANS,
            "has_mfa": True,
            "hired_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "id": "893cc2fc-66dd-49ea-9343-5dfcf9679921",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/male/512/52.jpg",
            "is_i9_verified": False,
            "job_level": "Intermediate",
            "language_locale": "en",
            "last_name": "Padberg",
            "locations": [],
            "marital_status": shared.HrisEmployeeMaritalStatus.SINGLE,
            "metadata": [
                {
                    "extra_data": {
                        "display_name": "Custom Property",
                    },
                    "format_": shared.HrisMetadataFormat.TEXT,
                    "id": "dc06fbd7-5e42-42f7-94a0-9f16d3571817",
                    "namespace": "custom",
                    "slug": "custom_property",
                    "value": "teneo",
                },
            ],
            "name": "Milo Padberg",
            "pay_frequency": shared.PayFrequency.BIWEEKLY,
            "pronouns": "he/him",
            "relationships": [
                {
                    "emails": [
                        {
                            "email": "amanda.padberg@outlook.com",
                        },
                    ],
                    "name": "Amanda Padberg",
                    "type": shared.HrisEmployeerelationshipType.CHILD,
                },
                {
                    "emails": [
                        {
                            "email": "alex.padberg@hotmail.com",
                        },
                    ],
                    "name": "Alex Padberg",
                    "type": shared.HrisEmployeerelationshipType.EMERGENCY,
                },
            ],
            "salutation": "Miss",
            "seniority_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "service_started_at": parse_datetime("2019-09-16T15:08:53.262Z"),
            "skills": [
                {
                    "level": "Advanced",
                    "name": "Customer Service",
                },
            ],
            "ssn_sin": "755-85-7843",
            "storage_quota_allocated": 8366932.0,
            "storage_quota_available": 1546194.0,
            "storage_quota_used": 657657.0,
            "telephones": [
                {
                    "telephone": "(980) 337-0594",
                    "type": shared.HrisTelephoneType.WORK,
                },
                {
                    "telephone": "(840) 216-6463",
                    "type": shared.HrisTelephoneType.WORK,
                },
            ],
            "timeoff_days_total": 17.0,
            "timeoff_days_used": 11.0,
            "timezone": "America/Nome",
            "title": "Corporate Functionality Executive",
            "updated_at": parse_datetime("2023-11-30T00:38:56.629Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.hris_employee is not None

    # Handle response
    print(res.hris_employee)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.UpdateHrisEmployeeRequest](../../models/operations/updatehrisemployeerequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.UpdateHrisEmployeeResponse](../../models/operations/updatehrisemployeeresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |