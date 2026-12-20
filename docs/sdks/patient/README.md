# Patient

## Overview

### Available Operations

* [create_healthcare_patient](#create_healthcare_patient) - Create a patient
* [get_fhir_patient](#get_fhir_patient) - Read a Patient
* [get_fhir_patient_dollar_everything](#get_fhir_patient_dollar_everything) - Get patient everything
* [get_healthcare_patient](#get_healthcare_patient) - Retrieve a patient
* [get_healthcare_patient_record](#get_healthcare_patient_record) - Retrieve a patient record
* [list_fhir_patients](#list_fhir_patients) - Search Patient resources
* [list_healthcare_patients](#list_healthcare_patients) - List all patients
* [patch_healthcare_patient](#patch_healthcare_patient) - Update a patient
* [update_healthcare_patient](#update_healthcare_patient) - Update a patient

## create_healthcare_patient

Creates a HealthcarePatient. Provide the unified HealthcarePatient fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created HealthcarePatient.

### Example Usage

<!-- UsageSnippet language="python" operationID="createHealthcarePatient" method="post" path="/healthcare/{connection_id}/patient" example="healthcare_patient" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.create_healthcare_patient(request={
        "healthcare_patient": {
            "address": {
                "address1": "3645 Leonardo Place",
                "city": "Estelleland",
                "country": "US",
                "postal_code": "99263-6004",
                "region": "New Jersey",
            },
            "birthdate": "1942-01-18",
            "contacts": [
                {
                    "emails": [],
                    "name": "Ambrose Welch",
                    "relationship": "Spouse",
                    "telephones": [
                        {
                            "telephone": "323.524.3947 x89014",
                            "type": shared.HealthcareTelephoneType.MOBILE,
                        },
                    ],
                },
            ],
            "created_at": parse_datetime("2021-06-05T21:08:04.917Z"),
            "emails": [
                {
                    "email": "monroe.bauch@icloud.com",
                    "type": shared.HealthcareEmailType.HOME,
                },
            ],
            "first_name": "Monroe",
            "gender": shared.HealthcarePatientGender.FEMALE,
            "id": "f62e98d7-2e34-4040-98df-db05095fc61a",
            "identifiers": [
                {
                    "type": shared.HealthcareIdentifierType.MRN,
                    "value": "51559512",
                },
            ],
            "is_active": True,
            "is_deceased": False,
            "language": "zh",
            "last_name": "Bauch",
            "metadata": [],
            "name": "Monroe Bauch",
            "practitioner_ids": [],
            "telephones": [
                {
                    "telephone": "1-555-902-3082 x9590",
                    "type": shared.HealthcareTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-08-18T04:30:36.989Z"),
        },
        "connection_id": "<id>",
    })

    assert res.healthcare_patient is not None

    # Handle response
    print(res.healthcare_patient)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.CreateHealthcarePatientRequest](../../models/operations/createhealthcarepatientrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.CreateHealthcarePatientResponse](../../models/operations/createhealthcarepatientresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_fhir_patient

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="python" operationID="getFhirPatient" method="get" path="/fhir/{connection_id}/Patient/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.get_fhir_patient(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.fhir_patient is not None

    # Handle response
    print(res.fhir_patient)

```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `request`                                                                            | [operations.GetFhirPatientRequest](../../models/operations/getfhirpatientrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `retries`                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                     | :heavy_minus_sign:                                                                   | Configuration to override the default retry behavior of the client.                  |

### Response

**[operations.GetFhirPatientResponse](../../models/operations/getfhirpatientresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_fhir_patient_dollar_everything

The Patient and every resource in its compartment this connection's integration can search by patient, plus the Practitioners they reference, in one searchset Bundle (Patient: search.mode match, the rest: include). Each resource type is searched like the search route (and billed and logged as such), at most 500 resources per type. A resource type that was capped, failed or could not be filtered as asked is reported in an OperationOutcome entry (search.mode outcome) instead of failing the call. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="python" operationID="getFhirPatient$everything" method="get" path="/fhir/{connection_id}/Patient/{id}/$everything" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.get_fhir_patient_dollar_everything(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.fhir_bundle is not None

    # Handle response
    print(res.fhir_bundle)

```

### Parameters

| Parameter                                                                                                            | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                            | [operations.GetFhirPatientDollarEverythingRequest](../../models/operations/getfhirpatientdollareverythingrequest.md) | :heavy_check_mark:                                                                                                   | The request object to use for the request.                                                                           |
| `retries`                                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                     | :heavy_minus_sign:                                                                                                   | Configuration to override the default retry behavior of the client.                                                  |

### Response

**[operations.GetFhirPatientDollarEverythingResponse](../../models/operations/getfhirpatientdollareverythingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_healthcare_patient

Retrieves a single HealthcarePatient by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getHealthcarePatient" method="get" path="/healthcare/{connection_id}/patient/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.get_healthcare_patient(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.healthcare_patient is not None

    # Handle response
    print(res.healthcare_patient)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.GetHealthcarePatientRequest](../../models/operations/gethealthcarepatientrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.GetHealthcarePatientResponse](../../models/operations/gethealthcarepatientresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_healthcare_patient_record

Returns the patient and their encounters, conditions, allergies, medications, observations, immunizations, documents, procedures, reports, care plans, goals, coverages and appointments in one response. Each object type is read with its own list endpoint (`patient_id` filter), which is billed and logged as a separate API call; this endpoint adds no call of its own. Each object type is read up to 500 items, in at most 10 pages. An object type that the integration doesn't support, that the connection may not read, that was cut off or that failed is listed in `issues` instead of failing the request. `updated_gte`, `start_gte` and `end_lt` only filter the object types whose integration supports that filter on its list endpoint; the other object types are returned unfiltered.

### Example Usage

<!-- UsageSnippet language="python" operationID="getHealthcarePatientRecord" method="get" path="/healthcare/{connection_id}/patient/{id}/record" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.get_healthcare_patient_record(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.healthcare_patient_record is not None

    # Handle response
    print(res.healthcare_patient_record)

```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                    | [operations.GetHealthcarePatientRecordRequest](../../models/operations/gethealthcarepatientrecordrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `retries`                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                             | :heavy_minus_sign:                                                                                           | Configuration to override the default retry behavior of the client.                                          |

### Response

**[operations.GetHealthcarePatientRecordResponse](../../models/operations/gethealthcarepatientrecordresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_fhir_patients

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="python" operationID="listFhirPatients" method="get" path="/fhir/{connection_id}/Patient" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.list_fhir_patients(request={
        "connection_id": "<id>",
    })

    assert res.fhir_bundle is not None

    # Handle response
    print(res.fhir_bundle)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.ListFhirPatientsRequest](../../models/operations/listfhirpatientsrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.ListFhirPatientsResponse](../../models/operations/listfhirpatientsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_healthcare_patients

Returns a list of HealthcarePatients. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listHealthcarePatients" method="get" path="/healthcare/{connection_id}/patient" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.list_healthcare_patients(request={
        "connection_id": "<id>",
    })

    assert res.healthcare_patients is not None

    # Handle response
    print(res.healthcare_patients)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.ListHealthcarePatientsRequest](../../models/operations/listhealthcarepatientsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.ListHealthcarePatientsResponse](../../models/operations/listhealthcarepatientsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_healthcare_patient

Updates the HealthcarePatient identified by `id`. Provide the unified HealthcarePatient fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchHealthcarePatient" method="patch" path="/healthcare/{connection_id}/patient/{id}" example="healthcare_patient" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.patch_healthcare_patient(request={
        "healthcare_patient": {
            "address": {
                "address1": "3645 Leonardo Place",
                "city": "Estelleland",
                "country": "US",
                "postal_code": "99263-6004",
                "region": "New Jersey",
            },
            "birthdate": "1942-01-18",
            "contacts": [
                {
                    "emails": [],
                    "name": "Ambrose Welch",
                    "relationship": "Spouse",
                    "telephones": [
                        {
                            "telephone": "323.524.3947 x89014",
                            "type": shared.HealthcareTelephoneType.MOBILE,
                        },
                    ],
                },
            ],
            "created_at": parse_datetime("2021-06-05T21:08:04.917Z"),
            "emails": [
                {
                    "email": "monroe.bauch@icloud.com",
                    "type": shared.HealthcareEmailType.HOME,
                },
            ],
            "first_name": "Monroe",
            "gender": shared.HealthcarePatientGender.FEMALE,
            "id": "75e4dc33-a1fd-4611-80ae-523a7d702464",
            "identifiers": [
                {
                    "type": shared.HealthcareIdentifierType.MRN,
                    "value": "51559512",
                },
            ],
            "is_active": True,
            "is_deceased": False,
            "language": "zh",
            "last_name": "Bauch",
            "metadata": [],
            "name": "Monroe Bauch",
            "practitioner_ids": [],
            "telephones": [
                {
                    "telephone": "1-555-902-3082 x9590",
                    "type": shared.HealthcareTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-08-18T04:30:37.001Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.healthcare_patient is not None

    # Handle response
    print(res.healthcare_patient)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.PatchHealthcarePatientRequest](../../models/operations/patchhealthcarepatientrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.PatchHealthcarePatientResponse](../../models/operations/patchhealthcarepatientresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_healthcare_patient

Updates the HealthcarePatient identified by `id`. Provide the unified HealthcarePatient fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateHealthcarePatient" method="put" path="/healthcare/{connection_id}/patient/{id}" example="healthcare_patient" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.patient.update_healthcare_patient(request={
        "healthcare_patient": {
            "address": {
                "address1": "3645 Leonardo Place",
                "city": "Estelleland",
                "country": "US",
                "postal_code": "99263-6004",
                "region": "New Jersey",
            },
            "birthdate": "1942-01-18",
            "contacts": [
                {
                    "emails": [],
                    "name": "Ambrose Welch",
                    "relationship": "Spouse",
                    "telephones": [
                        {
                            "telephone": "323.524.3947 x89014",
                            "type": shared.HealthcareTelephoneType.MOBILE,
                        },
                    ],
                },
            ],
            "created_at": parse_datetime("2021-06-05T21:08:04.917Z"),
            "emails": [
                {
                    "email": "monroe.bauch@icloud.com",
                    "type": shared.HealthcareEmailType.HOME,
                },
            ],
            "first_name": "Monroe",
            "gender": shared.HealthcarePatientGender.FEMALE,
            "id": "75e4dc33-a1fd-4611-80ae-523a7d702464",
            "identifiers": [
                {
                    "type": shared.HealthcareIdentifierType.MRN,
                    "value": "51559512",
                },
            ],
            "is_active": True,
            "is_deceased": False,
            "language": "zh",
            "last_name": "Bauch",
            "metadata": [],
            "name": "Monroe Bauch",
            "practitioner_ids": [],
            "telephones": [
                {
                    "telephone": "1-555-902-3082 x9590",
                    "type": shared.HealthcareTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2026-08-18T04:30:37.001Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.healthcare_patient is not None

    # Handle response
    print(res.healthcare_patient)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.UpdateHealthcarePatientRequest](../../models/operations/updatehealthcarepatientrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.UpdateHealthcarePatientResponse](../../models/operations/updatehealthcarepatientresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |