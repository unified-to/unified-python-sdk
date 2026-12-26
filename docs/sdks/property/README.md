# Property

## Overview

### Available Operations

* [create_analytics_property](#create_analytics_property) - Create a property
* [create_property_building](#create_property_building) - Create a building
* [create_property_charge](#create_property_charge) - Create a charge
* [create_property_conversation](#create_property_conversation) - Create a conversation
* [create_property_guest](#create_property_guest) - Create a guest
* [create_property_lease](#create_property_lease) - Create a lease
* [create_property_listing](#create_property_listing) - Create a listing
* [create_property_payment](#create_property_payment) - Create a payment
* [create_property_prospect](#create_property_prospect) - Create a prospect
* [create_property_quote](#create_property_quote) - Create a quote
* [create_property_reservation](#create_property_reservation) - Create a reservation
* [create_property_resident](#create_property_resident) - Create a resident
* [create_property_unit](#create_property_unit) - Create an unit
* [create_property_workorder](#create_property_workorder) - Create a workorder
* [get_analytics_property](#get_analytics_property) - Retrieve a property
* [get_property_building](#get_property_building) - Retrieve a building
* [get_property_charge](#get_property_charge) - Retrieve a charge
* [get_property_conversation](#get_property_conversation) - Retrieve a conversation
* [get_property_guest](#get_property_guest) - Retrieve a guest
* [get_property_lease](#get_property_lease) - Retrieve a lease
* [get_property_listing](#get_property_listing) - Retrieve a listing
* [get_property_payment](#get_property_payment) - Retrieve a payment
* [get_property_prospect](#get_property_prospect) - Retrieve a prospect
* [get_property_rateplan](#get_property_rateplan) - Retrieve a rateplan
* [get_property_reservation](#get_property_reservation) - Retrieve a reservation
* [get_property_resident](#get_property_resident) - Retrieve a resident
* [get_property_review](#get_property_review) - Retrieve a review
* [get_property_unit](#get_property_unit) - Retrieve an unit
* [get_property_unittype](#get_property_unittype) - Retrieve an unittype
* [get_property_workorder](#get_property_workorder) - Retrieve a workorder
* [list_analytics_properties](#list_analytics_properties) - List all properties
* [list_property_availabilities](#list_property_availabilities) - List all availabilities
* [list_property_buildings](#list_property_buildings) - List all buildings
* [list_property_charges](#list_property_charges) - List all charges
* [list_property_conversations](#list_property_conversations) - List all conversations
* [list_property_guests](#list_property_guests) - List all guests
* [list_property_leases](#list_property_leases) - List all leases
* [list_property_listings](#list_property_listings) - List all listings
* [list_property_payments](#list_property_payments) - List all payments
* [list_property_prospects](#list_property_prospects) - List all prospects
* [list_property_rateplans](#list_property_rateplans) - List all rateplans
* [list_property_reservations](#list_property_reservations) - List all reservations
* [list_property_residents](#list_property_residents) - List all residents
* [list_property_reviews](#list_property_reviews) - List all reviews
* [list_property_units](#list_property_units) - List all units
* [list_property_unittypes](#list_property_unittypes) - List all unittypes
* [list_property_workorders](#list_property_workorders) - List all workorders
* [patch_analytics_property](#patch_analytics_property) - Update a property
* [patch_property_building](#patch_property_building) - Update a building
* [patch_property_charge](#patch_property_charge) - Update a charge
* [patch_property_guest](#patch_property_guest) - Update a guest
* [patch_property_lease](#patch_property_lease) - Update a lease
* [patch_property_listing](#patch_property_listing) - Update a listing
* [patch_property_payment](#patch_property_payment) - Update a payment
* [patch_property_prospect](#patch_property_prospect) - Update a prospect
* [patch_property_reservation](#patch_property_reservation) - Update a reservation
* [patch_property_resident](#patch_property_resident) - Update a resident
* [patch_property_review](#patch_property_review) - Update a review
* [patch_property_unit](#patch_property_unit) - Update an unit
* [patch_property_workorder](#patch_property_workorder) - Update a workorder
* [remove_analytics_property](#remove_analytics_property) - Remove a property
* [remove_property_building](#remove_property_building) - Remove a building
* [remove_property_charge](#remove_property_charge) - Remove a charge
* [remove_property_guest](#remove_property_guest) - Remove a guest
* [remove_property_lease](#remove_property_lease) - Remove a lease
* [remove_property_listing](#remove_property_listing) - Remove a listing
* [remove_property_payment](#remove_property_payment) - Remove a payment
* [remove_property_prospect](#remove_property_prospect) - Remove a prospect
* [remove_property_reservation](#remove_property_reservation) - Remove a reservation
* [remove_property_resident](#remove_property_resident) - Remove a resident
* [remove_property_unit](#remove_property_unit) - Remove an unit
* [remove_property_workorder](#remove_property_workorder) - Remove a workorder
* [update_analytics_property](#update_analytics_property) - Update a property
* [update_property_building](#update_property_building) - Update a building
* [update_property_charge](#update_property_charge) - Update a charge
* [update_property_guest](#update_property_guest) - Update a guest
* [update_property_lease](#update_property_lease) - Update a lease
* [update_property_listing](#update_property_listing) - Update a listing
* [update_property_payment](#update_property_payment) - Update a payment
* [update_property_prospect](#update_property_prospect) - Update a prospect
* [update_property_reservation](#update_property_reservation) - Update a reservation
* [update_property_resident](#update_property_resident) - Update a resident
* [update_property_review](#update_property_review) - Update a review
* [update_property_unit](#update_property_unit) - Update an unit
* [update_property_workorder](#update_property_workorder) - Update a workorder

## create_analytics_property

Creates a AnalyticsProperty. Provide the unified AnalyticsProperty fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsProperty.

### Example Usage

<!-- UsageSnippet language="python" operationID="createAnalyticsProperty" method="post" path="/analytics/{connection_id}/property" example="analytics_property" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_analytics_property(request={
        "analytics_property": {
            "created_at": parse_datetime("2021-09-05T19:04:58.430Z"),
            "currency": "USD",
            "id": "02ed1102-740e-4337-aae4-12a15c128626",
            "name": "Graham - Glover",
            "timezone": "UTC",
            "updated_at": parse_datetime("2021-09-15T04:05:27.512Z"),
        },
        "connection_id": "<id>",
    })

    assert res.analytics_property is not None

    # Handle response
    print(res.analytics_property)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.CreateAnalyticsPropertyRequest](../../models/operations/createanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.CreateAnalyticsPropertyResponse](../../models/operations/createanalyticspropertyresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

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

    res = unified_to.property.create_property_building(request={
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
            "id": "37519976-40f3-47c8-8f5a-3e0475f62f4f",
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
            "updated_at": parse_datetime("2026-10-10T09:20:13.094Z"),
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

    res = unified_to.property.create_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "f1daff3f-e973-4d93-a09d-d77150f27482",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T13:34:54.584Z"),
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

## create_property_conversation

Creates a PropertyConversation. Provide the unified PropertyConversation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyConversation.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyConversation" method="post" path="/property/{connection_id}/conversation" example="property_conversation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_conversation(request={
        "property_conversation": {
            "created_at": parse_datetime("2022-06-20T00:02:46.530Z"),
            "guest_name": "Maida Funk",
            "id": "c9ef9841-bb73-4855-897c-6c3bac8d6434",
            "is_unread": False,
            "messages": [
                {
                    "attachments": [],
                    "created_at": parse_datetime("2025-05-29T10:28:26.089Z"),
                    "id": "57958135-4d17-4edd-aa00-62d2cc6e4ca4",
                    "is_automatic": False,
                    "message": "Sophismata admitto colo.",
                    "sender_name": "Maida Funk",
                    "sender_type": shared.SenderType.GUEST,
                },
                {
                    "attachments": [],
                    "created_at": parse_datetime("2026-06-25T04:57:40.729Z"),
                    "id": "04e92bd0-b947-4349-a9dd-cc06f160f005",
                    "message": "Aufero torrens tonsor aequitas torqueo curiositas cimentarius repellendus auditor.",
                    "sender_name": "Alysson Sanford",
                    "sender_type": shared.SenderType.HOST,
                },
            ],
            "metadata": [],
            "source": "Airbnb",
            "updated_at": parse_datetime("2026-06-25T04:57:40.729Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_conversation is not None

    # Handle response
    print(res.property_conversation)

```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                    | [operations.CreatePropertyConversationRequest](../../models/operations/createpropertyconversationrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `retries`                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                             | :heavy_minus_sign:                                                                                           | Configuration to override the default retry behavior of the client.                                          |

### Response

**[operations.CreatePropertyConversationResponse](../../models/operations/createpropertyconversationresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## create_property_guest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_guest(request={
        "property_guest": {
            "address": {
                "address1": "5781 Jules Rest",
                "city": "Brandiborough",
                "country": "Uruguay",
                "country_code": "IS",
                "postal_code": "29167",
                "region": "Mississippi",
            },
            "company_name": "Hettinger - Lockman",
            "created_at": parse_datetime("2021-10-17T05:59:05.070Z"),
            "emails": [
                {
                    "email": "ed.pacocha@icloud.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Ed",
            "id": "4b05ee7d-cd14-4aff-8e21-b0747be55d67",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
            "language": "es",
            "last_name": "Pacocha",
            "metadata": [],
            "name": "Ed Pacocha",
            "nationality": "AW",
            "notes": "Officia cinis corrumpo conspergo delibero contra bos repellat.",
            "telephones": [
                {
                    "telephone": "+14843285877",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2025-08-14T11:19:48.800Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_guest is not None

    # Handle response
    print(res.property_guest)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.CreatePropertyGuestRequest](../../models/operations/createpropertyguestrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.CreatePropertyGuestResponse](../../models/operations/createpropertyguestresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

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

    res = unified_to.property.create_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "d52a6b08-9db8-450f-8c14-6134a8803bff",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T20:20:49.909Z"),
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

## create_property_listing

Creates a PropertyListing. Provide the unified PropertyListing fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyListing.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyListing" method="post" path="/property/{connection_id}/listing" example="property_listing" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_listing(request={
        "property_listing": {
            "address": {
                "address1": "7424 1st Avenue",
                "city": "Porterville",
                "country": "United States",
                "country_code": "US",
                "postal_code": "95594-3059",
                "region": "Louisiana",
                "region_code": "ID",
            },
            "amenities": [
                "Wifi",
                "Kitchen",
                "Free parking",
            ],
            "bathrooms": 1.0,
            "bedrooms": 4.0,
            "beds": 8.0,
            "channels": [
                {
                    "name": "Booking.com",
                    "web_url": "https://gentle-flat.name",
                },
            ],
            "check_in_end_time": "22:00",
            "check_in_start_time": "15:00",
            "check_out_time": "11:00",
            "cleaning_fee_amount": 134.0,
            "created_at": parse_datetime("2021-01-08T09:27:35.485Z"),
            "currency": "USD",
            "description": "Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.",
            "house_rules": "No smoking. No parties or events.",
            "id": "bf06a4bd-8eab-4b83-9589-b78af6c6f4c0",
            "image_urls": [
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            ],
            "latitude": -73.4369,
            "longitude": 97.314,
            "max_nights": 15.0,
            "max_occupancy": 5.0,
            "metadata": [],
            "min_nights": 1.0,
            "name": "ironclad Loft",
            "rating": 4.9,
            "review_count": 343.0,
            "start_price_amount": 470.0,
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyListingType.ROOM,
            "updated_at": parse_datetime("2026-11-01T07:40:44.802Z"),
            "web_url": "https://oval-junior.info",
        },
        "connection_id": "<id>",
    })

    assert res.property_listing is not None

    # Handle response
    print(res.property_listing)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.CreatePropertyListingRequest](../../models/operations/createpropertylistingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.CreatePropertyListingResponse](../../models/operations/createpropertylistingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## create_property_payment

Creates a PropertyPayment. Provide the unified PropertyPayment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyPayment.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyPayment" method="post" path="/property/{connection_id}/payment" example="property_payment" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_payment(request={
        "property_payment": {
            "created_at": parse_datetime("2021-04-12T17:20:54.352Z"),
            "currency": "USD",
            "id": "78091cc2-592c-4488-8fed-876d8b9995cf",
            "metadata": [],
            "method": shared.Method.DEBIT_CARD,
            "notes": "Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.",
            "paid_at": parse_datetime("2023-12-18T07:11:07.579Z"),
            "status": shared.PropertyPaymentStatus.OTHER,
            "total_amount": 4484.0,
            "updated_at": parse_datetime("2021-12-24T10:47:57.009Z"),
        },
        "connection_id": "<id>",
    })

    assert res.property_payment is not None

    # Handle response
    print(res.property_payment)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.CreatePropertyPaymentRequest](../../models/operations/createpropertypaymentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.CreatePropertyPaymentResponse](../../models/operations/createpropertypaymentresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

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

    res = unified_to.property.create_property_prospect(request={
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
            "id": "7ec43368-d69e-404c-bf75-adcd1994ee7a",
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
            "updated_at": parse_datetime("2026-11-20T14:04:56.339Z"),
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

## create_property_quote

Creates a PropertyQuote. Provide the unified PropertyQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyQuote.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyQuote" method="post" path="/property/{connection_id}/quote" example="property_quote" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_quote(request={
        "property_quote": {
            "adults": 1.0,
            "children": 1.0,
            "created_at": parse_datetime("2020-12-18T19:14:11.415Z"),
            "currency": "USD",
            "deposit_amount": 594.54,
            "end_at": parse_datetime("2027-01-09"),
            "guests": 2.0,
            "id": "6c3351bb-7a44-4a37-9f4e-42e126f1e0d5",
            "line_items": [
                {
                    "amount": 1665.0,
                    "description": "9 nights",
                    "is_mandatory": True,
                    "name": "Accommodation",
                    "type": shared.PropertyLineitemType.BASE,
                },
                {
                    "amount": 117.0,
                    "is_mandatory": True,
                    "name": "Cleaning fee",
                    "type": shared.PropertyLineitemType.FEE,
                },
                {
                    "amount": 199.8,
                    "is_mandatory": True,
                    "name": "Lodging tax",
                    "type": shared.PropertyLineitemType.TAX,
                },
            ],
            "start_at": parse_datetime("2026-12-31"),
            "total_amount": 1981.8,
        },
        "connection_id": "<id>",
    })

    assert res.property_quote is not None

    # Handle response
    print(res.property_quote)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.CreatePropertyQuoteRequest](../../models/operations/createpropertyquoterequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.CreatePropertyQuoteResponse](../../models/operations/createpropertyquoteresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## create_property_reservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="python" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.create_property_reservation(request={
        "property_reservation": {
            "adults": 4.0,
            "balance_amount": 2181.6,
            "children": 2.0,
            "confirmation_code": "TDDQ88ZYCY",
            "created_at": parse_datetime("2022-06-03T01:40:03.655Z"),
            "currency": "USD",
            "end_at": parse_datetime("2022-10-06T17:17:08.838Z"),
            "estimated_departure_time": "10:00",
            "guest_email": "mariam.metz@hotmail.com",
            "guest_name": "Mariam Metz",
            "guests": 6.0,
            "id": "1d7fba68-6c18-43bf-b0b8-5cd2f3eedc6a",
            "line_items": [
                {
                    "amount": 1980.0,
                    "description": "11 nights",
                    "is_mandatory": True,
                    "name": "Accommodation",
                    "type": shared.PropertyLineitemType.BASE,
                },
                {
                    "amount": 162.0,
                    "is_mandatory": True,
                    "name": "Cleaning fee",
                    "type": shared.PropertyLineitemType.FEE,
                },
                {
                    "amount": 237.6,
                    "is_mandatory": True,
                    "name": "Lodging tax",
                    "type": shared.PropertyLineitemType.TAX,
                },
                {
                    "amount": -198.0,
                    "is_mandatory": False,
                    "name": "Weekly discount",
                    "type": shared.PropertyLineitemType.DISCOUNT,
                },
            ],
            "metadata": [],
            "nights": 11.0,
            "notes": "Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.",
            "paid_amount": 0.0,
            "pets": 1.0,
            "source": "Vrbo",
            "start_at": parse_datetime("2022-09-25T17:17:08.838Z"),
            "status": shared.PropertyReservationStatus.PENDING,
            "total_amount": 2181.6,
            "updated_at": parse_datetime("2022-11-22T07:48:27.611Z"),
            "web_url": "https://winged-lox.name/",
        },
        "connection_id": "<id>",
    })

    assert res.property_reservation is not None

    # Handle response
    print(res.property_reservation)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.CreatePropertyReservationRequest](../../models/operations/createpropertyreservationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.CreatePropertyReservationResponse](../../models/operations/createpropertyreservationresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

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

    res = unified_to.property.create_property_resident(request={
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
            "id": "59d82bb8-0b14-4253-8d6a-0756dcefbe30",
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
            "updated_at": parse_datetime("2022-01-02T08:07:55.232Z"),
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

    res = unified_to.property.create_property_unit(request={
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
            "id": "78e886ff-4291-49f1-b209-0f5d51028826",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-29T11:39:27.216Z"),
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

    res = unified_to.property.create_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-17T02:01:33.368Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "7a6bf3a7-7577-4f74-897e-e6a01cd65736",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T15:37:04.378Z"),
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

## get_analytics_property

Retrieves a single AnalyticsProperty by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getAnalyticsProperty" method="get" path="/analytics/{connection_id}/property/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_analytics_property(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.analytics_property is not None

    # Handle response
    print(res.analytics_property)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.GetAnalyticsPropertyRequest](../../models/operations/getanalyticspropertyrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.GetAnalyticsPropertyResponse](../../models/operations/getanalyticspropertyresponse.md)**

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

    res = unified_to.property.get_property_building(request={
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

    res = unified_to.property.get_property_charge(request={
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

## get_property_conversation

Retrieves a single PropertyConversation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyConversation" method="get" path="/property/{connection_id}/conversation/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_conversation(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_conversation is not None

    # Handle response
    print(res.property_conversation)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.GetPropertyConversationRequest](../../models/operations/getpropertyconversationrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.GetPropertyConversationResponse](../../models/operations/getpropertyconversationresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_guest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_guest(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_guest is not None

    # Handle response
    print(res.property_guest)

```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `request`                                                                                | [operations.GetPropertyGuestRequest](../../models/operations/getpropertyguestrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `retries`                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                         | :heavy_minus_sign:                                                                       | Configuration to override the default retry behavior of the client.                      |

### Response

**[operations.GetPropertyGuestResponse](../../models/operations/getpropertyguestresponse.md)**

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

    res = unified_to.property.get_property_lease(request={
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

## get_property_listing

Retrieves a single PropertyListing by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyListing" method="get" path="/property/{connection_id}/listing/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_listing(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_listing is not None

    # Handle response
    print(res.property_listing)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.GetPropertyListingRequest](../../models/operations/getpropertylistingrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.GetPropertyListingResponse](../../models/operations/getpropertylistingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_payment

Retrieves a single PropertyPayment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyPayment" method="get" path="/property/{connection_id}/payment/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_payment(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_payment is not None

    # Handle response
    print(res.property_payment)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.GetPropertyPaymentRequest](../../models/operations/getpropertypaymentrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.GetPropertyPaymentResponse](../../models/operations/getpropertypaymentresponse.md)**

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

    res = unified_to.property.get_property_prospect(request={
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

## get_property_rateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_rateplan(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_rateplan is not None

    # Handle response
    print(res.property_rateplan)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetPropertyRateplanRequest](../../models/operations/getpropertyrateplanrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetPropertyRateplanResponse](../../models/operations/getpropertyrateplanresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## get_property_reservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_reservation(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_reservation is not None

    # Handle response
    print(res.property_reservation)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.GetPropertyReservationRequest](../../models/operations/getpropertyreservationrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.GetPropertyReservationResponse](../../models/operations/getpropertyreservationresponse.md)**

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

    res = unified_to.property.get_property_resident(request={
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

## get_property_review

Retrieves a single PropertyReview by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyReview" method="get" path="/property/{connection_id}/review/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_review(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_review is not None

    # Handle response
    print(res.property_review)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.GetPropertyReviewRequest](../../models/operations/getpropertyreviewrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.GetPropertyReviewResponse](../../models/operations/getpropertyreviewresponse.md)**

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

    res = unified_to.property.get_property_unit(request={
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

## get_property_unittype

Retrieves a single PropertyUnittype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="python" operationID="getPropertyUnittype" method="get" path="/property/{connection_id}/unittype/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.get_property_unittype(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_unittype is not None

    # Handle response
    print(res.property_unittype)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.GetPropertyUnittypeRequest](../../models/operations/getpropertyunittyperequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.GetPropertyUnittypeResponse](../../models/operations/getpropertyunittyperesponse.md)**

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

    res = unified_to.property.get_property_workorder(request={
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

## list_analytics_properties

Returns a list of AnalyticsProperties. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listAnalyticsProperties" method="get" path="/analytics/{connection_id}/property" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_analytics_properties(request={
        "connection_id": "<id>",
    })

    assert res.analytics_properties is not None

    # Handle response
    print(res.analytics_properties)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.ListAnalyticsPropertiesRequest](../../models/operations/listanalyticspropertiesrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.ListAnalyticsPropertiesResponse](../../models/operations/listanalyticspropertiesresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_availabilities

Returns a list of PropertyAvailabilities. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyAvailabilities" method="get" path="/property/{connection_id}/availability" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_availabilities(request={
        "connection_id": "<id>",
    })

    assert res.property_availabilities is not None

    # Handle response
    print(res.property_availabilities)

```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                    | [operations.ListPropertyAvailabilitiesRequest](../../models/operations/listpropertyavailabilitiesrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `retries`                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                             | :heavy_minus_sign:                                                                                           | Configuration to override the default retry behavior of the client.                                          |

### Response

**[operations.ListPropertyAvailabilitiesResponse](../../models/operations/listpropertyavailabilitiesresponse.md)**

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

    res = unified_to.property.list_property_buildings(request={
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

    res = unified_to.property.list_property_charges(request={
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

## list_property_conversations

Returns a list of PropertyConversations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyConversations" method="get" path="/property/{connection_id}/conversation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_conversations(request={
        "connection_id": "<id>",
    })

    assert res.property_conversations is not None

    # Handle response
    print(res.property_conversations)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.ListPropertyConversationsRequest](../../models/operations/listpropertyconversationsrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.ListPropertyConversationsResponse](../../models/operations/listpropertyconversationsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_guests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_guests(request={
        "connection_id": "<id>",
    })

    assert res.property_guests is not None

    # Handle response
    print(res.property_guests)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.ListPropertyGuestsRequest](../../models/operations/listpropertyguestsrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.ListPropertyGuestsResponse](../../models/operations/listpropertyguestsresponse.md)**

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

    res = unified_to.property.list_property_leases(request={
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

## list_property_listings

Returns a list of PropertyListings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyListings" method="get" path="/property/{connection_id}/listing" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_listings(request={
        "connection_id": "<id>",
    })

    assert res.property_listings is not None

    # Handle response
    print(res.property_listings)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.ListPropertyListingsRequest](../../models/operations/listpropertylistingsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.ListPropertyListingsResponse](../../models/operations/listpropertylistingsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_payments

Returns a list of PropertyPayments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyPayments" method="get" path="/property/{connection_id}/payment" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_payments(request={
        "connection_id": "<id>",
    })

    assert res.property_payments is not None

    # Handle response
    print(res.property_payments)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.ListPropertyPaymentsRequest](../../models/operations/listpropertypaymentsrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.ListPropertyPaymentsResponse](../../models/operations/listpropertypaymentsresponse.md)**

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

    res = unified_to.property.list_property_prospects(request={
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

## list_property_rateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_rateplans(request={
        "connection_id": "<id>",
    })

    assert res.property_rateplans is not None

    # Handle response
    print(res.property_rateplans)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListPropertyRateplansRequest](../../models/operations/listpropertyrateplansrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListPropertyRateplansResponse](../../models/operations/listpropertyrateplansresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## list_property_reservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_reservations(request={
        "connection_id": "<id>",
    })

    assert res.property_reservations is not None

    # Handle response
    print(res.property_reservations)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.ListPropertyReservationsRequest](../../models/operations/listpropertyreservationsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.ListPropertyReservationsResponse](../../models/operations/listpropertyreservationsresponse.md)**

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

    res = unified_to.property.list_property_residents(request={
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

## list_property_reviews

Returns a list of PropertyReviews. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyReviews" method="get" path="/property/{connection_id}/review" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_reviews(request={
        "connection_id": "<id>",
    })

    assert res.property_reviews is not None

    # Handle response
    print(res.property_reviews)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.ListPropertyReviewsRequest](../../models/operations/listpropertyreviewsrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.ListPropertyReviewsResponse](../../models/operations/listpropertyreviewsresponse.md)**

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

    res = unified_to.property.list_property_units(request={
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

## list_property_unittypes

Returns a list of PropertyUnittypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPropertyUnittypes" method="get" path="/property/{connection_id}/unittype" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.list_property_unittypes(request={
        "connection_id": "<id>",
    })

    assert res.property_unittypes is not None

    # Handle response
    print(res.property_unittypes)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.ListPropertyUnittypesRequest](../../models/operations/listpropertyunittypesrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.ListPropertyUnittypesResponse](../../models/operations/listpropertyunittypesresponse.md)**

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

    res = unified_to.property.list_property_workorders(request={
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

## patch_analytics_property

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchAnalyticsProperty" method="patch" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_analytics_property(request={
        "analytics_property": {
            "created_at": parse_datetime("2021-09-05T19:04:58.430Z"),
            "currency": "USD",
            "id": "a08038a5-f85d-43ed-95fa-7e09ffb99bf8",
            "name": "Graham - Glover",
            "timezone": "UTC",
            "updated_at": parse_datetime("2021-09-15T04:05:27.512Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.analytics_property is not None

    # Handle response
    print(res.analytics_property)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `request`                                                                                            | [operations.PatchAnalyticsPropertyRequest](../../models/operations/patchanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[operations.PatchAnalyticsPropertyResponse](../../models/operations/patchanalyticspropertyresponse.md)**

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

    res = unified_to.property.patch_property_building(request={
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
            "id": "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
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
            "updated_at": parse_datetime("2026-10-10T09:20:13.103Z"),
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

    res = unified_to.property.patch_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "9a9722a3-c455-477b-979c-4a418b6448f9",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T13:34:54.586Z"),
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

## patch_property_guest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_property_guest(request={
        "property_guest": {
            "address": {
                "address1": "5781 Jules Rest",
                "city": "Brandiborough",
                "country": "Uruguay",
                "country_code": "IS",
                "postal_code": "29167",
                "region": "Mississippi",
            },
            "company_name": "Hettinger - Lockman",
            "created_at": parse_datetime("2021-10-17T05:59:05.070Z"),
            "emails": [
                {
                    "email": "ed.pacocha@icloud.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Ed",
            "id": "db1dc1db-35cb-42cd-b9ac-a2ba534e648b",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
            "language": "es",
            "last_name": "Pacocha",
            "metadata": [],
            "name": "Ed Pacocha",
            "nationality": "AW",
            "notes": "Officia cinis corrumpo conspergo delibero contra bos repellat.",
            "telephones": [
                {
                    "telephone": "+14843285877",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2025-08-14T11:19:48.806Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_guest is not None

    # Handle response
    print(res.property_guest)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `request`                                                                                    | [operations.PatchPropertyGuestRequest](../../models/operations/patchpropertyguestrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[operations.PatchPropertyGuestResponse](../../models/operations/patchpropertyguestresponse.md)**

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

    res = unified_to.property.patch_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T20:20:49.910Z"),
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

## patch_property_listing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyListing" method="patch" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_property_listing(request={
        "property_listing": {
            "address": {
                "address1": "7424 1st Avenue",
                "city": "Porterville",
                "country": "United States",
                "country_code": "US",
                "postal_code": "95594-3059",
                "region": "Louisiana",
                "region_code": "ID",
            },
            "amenities": [
                "Wifi",
                "Kitchen",
                "Free parking",
            ],
            "bathrooms": 1.0,
            "bedrooms": 4.0,
            "beds": 8.0,
            "channels": [
                {
                    "name": "Booking.com",
                    "web_url": "https://gentle-flat.name",
                },
            ],
            "check_in_end_time": "22:00",
            "check_in_start_time": "15:00",
            "check_out_time": "11:00",
            "cleaning_fee_amount": 134.0,
            "created_at": parse_datetime("2021-01-08T09:27:35.485Z"),
            "currency": "USD",
            "description": "Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.",
            "house_rules": "No smoking. No parties or events.",
            "id": "8e17be2b-f93c-42df-8d9b-6b2623efc30f",
            "image_urls": [
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            ],
            "latitude": -73.4369,
            "longitude": 97.314,
            "max_nights": 15.0,
            "max_occupancy": 5.0,
            "metadata": [],
            "min_nights": 1.0,
            "name": "ironclad Loft",
            "rating": 4.9,
            "review_count": 343.0,
            "start_price_amount": 470.0,
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyListingType.ROOM,
            "updated_at": parse_datetime("2026-11-01T07:40:44.813Z"),
            "web_url": "https://oval-junior.info",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_listing is not None

    # Handle response
    print(res.property_listing)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.PatchPropertyListingRequest](../../models/operations/patchpropertylistingrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.PatchPropertyListingResponse](../../models/operations/patchpropertylistingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patch_property_payment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyPayment" method="patch" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_property_payment(request={
        "property_payment": {
            "created_at": parse_datetime("2021-04-12T17:20:54.352Z"),
            "currency": "USD",
            "id": "8742f974-4cc1-499d-b114-68cb9003d408",
            "metadata": [],
            "method": shared.Method.DEBIT_CARD,
            "notes": "Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.",
            "paid_at": parse_datetime("2023-12-18T07:11:07.579Z"),
            "status": shared.PropertyPaymentStatus.OTHER,
            "total_amount": 4484.0,
            "updated_at": parse_datetime("2021-12-24T10:47:57.010Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_payment is not None

    # Handle response
    print(res.property_payment)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.PatchPropertyPaymentRequest](../../models/operations/patchpropertypaymentrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.PatchPropertyPaymentResponse](../../models/operations/patchpropertypaymentresponse.md)**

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

    res = unified_to.property.patch_property_prospect(request={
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
            "id": "c1fd5abf-443e-4af7-9ddd-bc3980136704",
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
            "updated_at": parse_datetime("2026-11-20T14:04:56.346Z"),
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

## patch_property_reservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_property_reservation(request={
        "property_reservation": {
            "adults": 4.0,
            "balance_amount": 2181.6,
            "children": 2.0,
            "confirmation_code": "TDDQ88ZYCY",
            "created_at": parse_datetime("2022-06-03T01:40:03.655Z"),
            "currency": "USD",
            "end_at": parse_datetime("2022-10-06T17:17:08.838Z"),
            "estimated_departure_time": "10:00",
            "guest_email": "mariam.metz@hotmail.com",
            "guest_name": "Mariam Metz",
            "guests": 6.0,
            "id": "a636f5e8-e7b7-4a11-b77c-d19458673647",
            "line_items": [
                {
                    "amount": 1980.0,
                    "description": "11 nights",
                    "is_mandatory": True,
                    "name": "Accommodation",
                    "type": shared.PropertyLineitemType.BASE,
                },
                {
                    "amount": 162.0,
                    "is_mandatory": True,
                    "name": "Cleaning fee",
                    "type": shared.PropertyLineitemType.FEE,
                },
                {
                    "amount": 237.6,
                    "is_mandatory": True,
                    "name": "Lodging tax",
                    "type": shared.PropertyLineitemType.TAX,
                },
                {
                    "amount": -198.0,
                    "is_mandatory": False,
                    "name": "Weekly discount",
                    "type": shared.PropertyLineitemType.DISCOUNT,
                },
            ],
            "metadata": [],
            "nights": 11.0,
            "notes": "Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.",
            "paid_amount": 0.0,
            "pets": 1.0,
            "source": "Vrbo",
            "start_at": parse_datetime("2022-09-25T17:17:08.838Z"),
            "status": shared.PropertyReservationStatus.PENDING,
            "total_amount": 2181.6,
            "updated_at": parse_datetime("2022-11-22T07:48:27.612Z"),
            "web_url": "https://winged-lox.name/",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_reservation is not None

    # Handle response
    print(res.property_reservation)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                | [operations.PatchPropertyReservationRequest](../../models/operations/patchpropertyreservationrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |

### Response

**[operations.PatchPropertyReservationResponse](../../models/operations/patchpropertyreservationresponse.md)**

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

    res = unified_to.property.patch_property_resident(request={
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
            "id": "0a71995c-a1fb-495e-846a-d45383e06d35",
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
            "updated_at": parse_datetime("2022-01-02T08:07:55.235Z"),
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

## patch_property_review

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="patchPropertyReview" method="patch" path="/property/{connection_id}/review/{id}" example="property_review" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.patch_property_review(request={
        "property_review": {
            "author_name": "Hilma Volkman",
            "category_ratings": [
                {
                    "category": shared.PropertyCategoryratingCategory.CLEANLINESS,
                    "comment": "Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.",
                    "rating": 5.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.ACCURACY,
                    "comment": "Avarus caelum curvo utor odit arcesso quisquam.",
                    "rating": 4.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.COMMUNICATION,
                    "rating": 1.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.CHECKIN,
                    "rating": 1.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.LOCATION,
                    "rating": 2.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.VALUE,
                    "comment": "Iusto artificiose odit nemo sui.",
                    "rating": 5.0,
                },
            ],
            "content": "Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.",
            "created_at": parse_datetime("2022-10-17T11:17:07.682Z"),
            "id": "c39c3201-5fdc-4d29-bfef-f5929d7ab9d8",
            "is_public": True,
            "metadata": [],
            "private_feedback": "Patria stella magni.",
            "rating": 3.0,
            "source": "Airbnb",
            "updated_at": parse_datetime("2026-04-06T11:14:15.104Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_review is not None

    # Handle response
    print(res.property_review)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.PatchPropertyReviewRequest](../../models/operations/patchpropertyreviewrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.PatchPropertyReviewResponse](../../models/operations/patchpropertyreviewresponse.md)**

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

    res = unified_to.property.patch_property_unit(request={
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
            "id": "7cd27031-0132-4b03-9cbf-58fd7d4b8cf0",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-29T11:39:27.225Z"),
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

    res = unified_to.property.patch_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-17T02:01:33.369Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "10bdc378-b215-44b7-917d-dffc5abf82ad",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T15:37:04.378Z"),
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

## remove_analytics_property

Deletes the AnalyticsProperty identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeAnalyticsProperty" method="delete" path="/analytics/{connection_id}/property/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.remove_analytics_property(request={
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
| `request`                                                                                              | [operations.RemoveAnalyticsPropertyRequest](../../models/operations/removeanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.RemoveAnalyticsPropertyResponse](../../models/operations/removeanalyticspropertyresponse.md)**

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

    res = unified_to.property.remove_property_building(request={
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

    res = unified_to.property.remove_property_charge(request={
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

## remove_property_guest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.remove_property_guest(request={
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
| `request`                                                                                      | [operations.RemovePropertyGuestRequest](../../models/operations/removepropertyguestrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.RemovePropertyGuestResponse](../../models/operations/removepropertyguestresponse.md)**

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

    res = unified_to.property.remove_property_lease(request={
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

## remove_property_listing

Deletes the PropertyListing identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyListing" method="delete" path="/property/{connection_id}/listing/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.remove_property_listing(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.RemovePropertyListingRequest](../../models/operations/removepropertylistingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.RemovePropertyListingResponse](../../models/operations/removepropertylistingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## remove_property_payment

Deletes the PropertyPayment identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyPayment" method="delete" path="/property/{connection_id}/payment/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.remove_property_payment(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.RemovePropertyPaymentRequest](../../models/operations/removepropertypaymentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.RemovePropertyPaymentResponse](../../models/operations/removepropertypaymentresponse.md)**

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

    res = unified_to.property.remove_property_prospect(request={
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

## remove_property_reservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="python" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.remove_property_reservation(request={
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res is not None

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.RemovePropertyReservationRequest](../../models/operations/removepropertyreservationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.RemovePropertyReservationResponse](../../models/operations/removepropertyreservationresponse.md)**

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

    res = unified_to.property.remove_property_resident(request={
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

    res = unified_to.property.remove_property_unit(request={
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

    res = unified_to.property.remove_property_workorder(request={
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

## update_analytics_property

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateAnalyticsProperty" method="put" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_analytics_property(request={
        "analytics_property": {
            "created_at": parse_datetime("2021-09-05T19:04:58.430Z"),
            "currency": "USD",
            "id": "a08038a5-f85d-43ed-95fa-7e09ffb99bf8",
            "name": "Graham - Glover",
            "timezone": "UTC",
            "updated_at": parse_datetime("2021-09-15T04:05:27.512Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.analytics_property is not None

    # Handle response
    print(res.analytics_property)

```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `request`                                                                                              | [operations.UpdateAnalyticsPropertyRequest](../../models/operations/updateanalyticspropertyrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `retries`                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                       | :heavy_minus_sign:                                                                                     | Configuration to override the default retry behavior of the client.                                    |

### Response

**[operations.UpdateAnalyticsPropertyResponse](../../models/operations/updateanalyticspropertyresponse.md)**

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

    res = unified_to.property.update_property_building(request={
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
            "id": "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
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
            "updated_at": parse_datetime("2026-10-10T09:20:13.103Z"),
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

    res = unified_to.property.update_property_charge(request={
        "property_charge": {
            "balance_amount": 2174.0,
            "created_at": parse_datetime("2020-02-13T15:06:35.052Z"),
            "currency": "USD",
            "due_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "id": "9a9722a3-c455-477b-979c-4a418b6448f9",
            "is_recurring": True,
            "metadata": [],
            "name": "Rent",
            "posted_at": parse_datetime("2023-06-13T08:54:02.758Z"),
            "total_amount": 2174.0,
            "type": shared.PropertyChargeType.RENT,
            "updated_at": parse_datetime("2021-08-09T13:34:54.586Z"),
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

## update_property_guest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_property_guest(request={
        "property_guest": {
            "address": {
                "address1": "5781 Jules Rest",
                "city": "Brandiborough",
                "country": "Uruguay",
                "country_code": "IS",
                "postal_code": "29167",
                "region": "Mississippi",
            },
            "company_name": "Hettinger - Lockman",
            "created_at": parse_datetime("2021-10-17T05:59:05.070Z"),
            "emails": [
                {
                    "email": "ed.pacocha@icloud.com",
                    "type": shared.PropertyEmailType.HOME,
                },
            ],
            "first_name": "Ed",
            "id": "db1dc1db-35cb-42cd-b9ac-a2ba534e648b",
            "image_url": "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
            "language": "es",
            "last_name": "Pacocha",
            "metadata": [],
            "name": "Ed Pacocha",
            "nationality": "AW",
            "notes": "Officia cinis corrumpo conspergo delibero contra bos repellat.",
            "telephones": [
                {
                    "telephone": "+14843285877",
                    "type": shared.PropertyTelephoneType.MOBILE,
                },
            ],
            "updated_at": parse_datetime("2025-08-14T11:19:48.806Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_guest is not None

    # Handle response
    print(res.property_guest)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.UpdatePropertyGuestRequest](../../models/operations/updatepropertyguestrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.UpdatePropertyGuestResponse](../../models/operations/updatepropertyguestresponse.md)**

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

    res = unified_to.property.update_property_lease(request={
        "property_lease": {
            "balance_amount": 0.0,
            "created_at": parse_datetime("2023-06-18T17:26:45.443Z"),
            "currency": "USD",
            "end_at": parse_datetime("2023-10-11T17:49:50.467Z"),
            "id": "0e77e12f-5a4d-4c4d-9c14-fa5e7b3505e0",
            "is_month_to_month": True,
            "metadata": [],
            "move_in_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "notes": "Ascisco aliquam vulariter brevis amissio.",
            "rent_amount": 974.0,
            "start_at": parse_datetime("2022-10-11T17:49:50.467Z"),
            "status": shared.PropertyLeaseStatus.ACTIVE,
            "updated_at": parse_datetime("2024-01-27T20:20:49.910Z"),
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

## update_property_listing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyListing" method="put" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_property_listing(request={
        "property_listing": {
            "address": {
                "address1": "7424 1st Avenue",
                "city": "Porterville",
                "country": "United States",
                "country_code": "US",
                "postal_code": "95594-3059",
                "region": "Louisiana",
                "region_code": "ID",
            },
            "amenities": [
                "Wifi",
                "Kitchen",
                "Free parking",
            ],
            "bathrooms": 1.0,
            "bedrooms": 4.0,
            "beds": 8.0,
            "channels": [
                {
                    "name": "Booking.com",
                    "web_url": "https://gentle-flat.name",
                },
            ],
            "check_in_end_time": "22:00",
            "check_in_start_time": "15:00",
            "check_out_time": "11:00",
            "cleaning_fee_amount": 134.0,
            "created_at": parse_datetime("2021-01-08T09:27:35.485Z"),
            "currency": "USD",
            "description": "Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.",
            "house_rules": "No smoking. No parties or events.",
            "id": "8e17be2b-f93c-42df-8d9b-6b2623efc30f",
            "image_urls": [
                "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                "https://picsum.photos/seed/nH6zsBCr/1004/2259",
            ],
            "latitude": -73.4369,
            "longitude": 97.314,
            "max_nights": 15.0,
            "max_occupancy": 5.0,
            "metadata": [],
            "min_nights": 1.0,
            "name": "ironclad Loft",
            "rating": 4.9,
            "review_count": 343.0,
            "start_price_amount": 470.0,
            "timezone": "America/Los_Angeles",
            "type": shared.PropertyListingType.ROOM,
            "updated_at": parse_datetime("2026-11-01T07:40:44.813Z"),
            "web_url": "https://oval-junior.info",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_listing is not None

    # Handle response
    print(res.property_listing)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.UpdatePropertyListingRequest](../../models/operations/updatepropertylistingrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.UpdatePropertyListingResponse](../../models/operations/updatepropertylistingresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## update_property_payment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyPayment" method="put" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_property_payment(request={
        "property_payment": {
            "created_at": parse_datetime("2021-04-12T17:20:54.352Z"),
            "currency": "USD",
            "id": "8742f974-4cc1-499d-b114-68cb9003d408",
            "metadata": [],
            "method": shared.Method.DEBIT_CARD,
            "notes": "Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.",
            "paid_at": parse_datetime("2023-12-18T07:11:07.579Z"),
            "status": shared.PropertyPaymentStatus.OTHER,
            "total_amount": 4484.0,
            "updated_at": parse_datetime("2021-12-24T10:47:57.010Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_payment is not None

    # Handle response
    print(res.property_payment)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `request`                                                                                          | [operations.UpdatePropertyPaymentRequest](../../models/operations/updatepropertypaymentrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |

### Response

**[operations.UpdatePropertyPaymentResponse](../../models/operations/updatepropertypaymentresponse.md)**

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

    res = unified_to.property.update_property_prospect(request={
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
            "id": "c1fd5abf-443e-4af7-9ddd-bc3980136704",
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
            "updated_at": parse_datetime("2026-11-20T14:04:56.346Z"),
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

## update_property_reservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_property_reservation(request={
        "property_reservation": {
            "adults": 4.0,
            "balance_amount": 2181.6,
            "children": 2.0,
            "confirmation_code": "TDDQ88ZYCY",
            "created_at": parse_datetime("2022-06-03T01:40:03.655Z"),
            "currency": "USD",
            "end_at": parse_datetime("2022-10-06T17:17:08.838Z"),
            "estimated_departure_time": "10:00",
            "guest_email": "mariam.metz@hotmail.com",
            "guest_name": "Mariam Metz",
            "guests": 6.0,
            "id": "a636f5e8-e7b7-4a11-b77c-d19458673647",
            "line_items": [
                {
                    "amount": 1980.0,
                    "description": "11 nights",
                    "is_mandatory": True,
                    "name": "Accommodation",
                    "type": shared.PropertyLineitemType.BASE,
                },
                {
                    "amount": 162.0,
                    "is_mandatory": True,
                    "name": "Cleaning fee",
                    "type": shared.PropertyLineitemType.FEE,
                },
                {
                    "amount": 237.6,
                    "is_mandatory": True,
                    "name": "Lodging tax",
                    "type": shared.PropertyLineitemType.TAX,
                },
                {
                    "amount": -198.0,
                    "is_mandatory": False,
                    "name": "Weekly discount",
                    "type": shared.PropertyLineitemType.DISCOUNT,
                },
            ],
            "metadata": [],
            "nights": 11.0,
            "notes": "Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.",
            "paid_amount": 0.0,
            "pets": 1.0,
            "source": "Vrbo",
            "start_at": parse_datetime("2022-09-25T17:17:08.838Z"),
            "status": shared.PropertyReservationStatus.PENDING,
            "total_amount": 2181.6,
            "updated_at": parse_datetime("2022-11-22T07:48:27.612Z"),
            "web_url": "https://winged-lox.name/",
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_reservation is not None

    # Handle response
    print(res.property_reservation)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                  | [operations.UpdatePropertyReservationRequest](../../models/operations/updatepropertyreservationrequest.md) | :heavy_check_mark:                                                                                         | The request object to use for the request.                                                                 |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |

### Response

**[operations.UpdatePropertyReservationResponse](../../models/operations/updatepropertyreservationresponse.md)**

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

    res = unified_to.property.update_property_resident(request={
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
            "id": "0a71995c-a1fb-495e-846a-d45383e06d35",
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
            "updated_at": parse_datetime("2022-01-02T08:07:55.235Z"),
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

## update_property_review

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePropertyReview" method="put" path="/property/{connection_id}/review/{id}" example="property_review" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared
from unified_python_sdk.utils import parse_datetime


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.property.update_property_review(request={
        "property_review": {
            "author_name": "Hilma Volkman",
            "category_ratings": [
                {
                    "category": shared.PropertyCategoryratingCategory.CLEANLINESS,
                    "comment": "Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.",
                    "rating": 5.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.ACCURACY,
                    "comment": "Avarus caelum curvo utor odit arcesso quisquam.",
                    "rating": 4.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.COMMUNICATION,
                    "rating": 1.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.CHECKIN,
                    "rating": 1.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.LOCATION,
                    "rating": 2.0,
                },
                {
                    "category": shared.PropertyCategoryratingCategory.VALUE,
                    "comment": "Iusto artificiose odit nemo sui.",
                    "rating": 5.0,
                },
            ],
            "content": "Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.",
            "created_at": parse_datetime("2022-10-17T11:17:07.682Z"),
            "id": "c39c3201-5fdc-4d29-bfef-f5929d7ab9d8",
            "is_public": True,
            "metadata": [],
            "private_feedback": "Patria stella magni.",
            "rating": 3.0,
            "source": "Airbnb",
            "updated_at": parse_datetime("2026-04-06T11:14:15.104Z"),
        },
        "connection_id": "<id>",
        "id": "<id>",
    })

    assert res.property_review is not None

    # Handle response
    print(res.property_review)

```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `request`                                                                                        | [operations.UpdatePropertyReviewRequest](../../models/operations/updatepropertyreviewrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `retries`                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                 | :heavy_minus_sign:                                                                               | Configuration to override the default retry behavior of the client.                              |

### Response

**[operations.UpdatePropertyReviewResponse](../../models/operations/updatepropertyreviewresponse.md)**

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

    res = unified_to.property.update_property_unit(request={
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
            "id": "7cd27031-0132-4b03-9cbf-58fd7d4b8cf0",
            "image_urls": [],
            "is_available": False,
            "market_rent_amount": 3829.0,
            "metadata": [],
            "name": "1946",
            "square_feet": 598.0,
            "status": shared.PropertyUnitStatus.UNAVAILABLE,
            "updated_at": parse_datetime("2026-04-29T11:39:27.225Z"),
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

    res = unified_to.property.update_property_workorder(request={
        "property_workorder": {
            "category": "General",
            "completed_at": parse_datetime("2021-12-17T02:01:33.369Z"),
            "cost_amount": 1363.0,
            "created_at": parse_datetime("2020-02-29T13:01:14.602Z"),
            "currency": "USD",
            "description": "Substantia confido accommodo verumtamen valetudo numquam.",
            "due_at": parse_datetime("2024-01-05T21:50:39.334Z"),
            "id": "10bdc378-b215-44b7-917d-dffc5abf82ad",
            "is_entry_permitted": False,
            "metadata": [],
            "name": "Broken dishwasher",
            "priority": shared.Priority.HIGH,
            "scheduled_at": parse_datetime("2024-01-02T03:43:37.840Z"),
            "status": shared.PropertyWorkorderStatus.COMPLETED,
            "updated_at": parse_datetime("2020-11-29T15:37:04.378Z"),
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