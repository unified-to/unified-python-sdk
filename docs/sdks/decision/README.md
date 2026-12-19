# Decision

## Overview

### Available Operations

* [create_genai_decision](#create_genai_decision) - Create a decision

## create_genai_decision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="python" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
```python
from unified_python_sdk import UnifiedTo
from unified_python_sdk.models import shared


with UnifiedTo(
    security=shared.Security(
        jwt="<YOUR_API_KEY_HERE>",
    ),
) as unified_to:

    res = unified_to.decision.create_genai_decision(request={
        "genai_decision": {
            "answers": [
                {
                    "confidence": 0.7631093072704971,
                    "id": "o0ysSc4S",
                    "probabilities": [
                        {
                            "option": "qui",
                            "probability": 0.1041784395929426,
                        },
                        {
                            "option": "advenio",
                            "probability": 0.020018219016492367,
                        },
                    ],
                    "score": 0.19052154896780849,
                    "type": shared.GenaiAnswerType.SCORE,
                    "value": "conor",
                },
                {
                    "confidence": 0.8946057627908885,
                    "id": "clBft6dQ",
                    "probabilities": [
                        {
                            "option": "comitatus",
                            "probability": 0.7115685022436082,
                        },
                    ],
                    "score": 0.9313188439700752,
                    "type": shared.GenaiAnswerType.CHOICE,
                    "value": "spoliatio",
                },
            ],
            "messages": [
                {
                    "content": "Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.",
                    "images": [],
                    "role": shared.Role.USER,
                },
                {
                    "content": "Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.",
                    "images": [],
                    "role": shared.Role.SYSTEM,
                },
            ],
            "questions": [
                {
                    "id": "x3Rd3fyG",
                    "instructions": "Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.",
                    "options": [
                        "vulgo",
                        "caterva",
                    ],
                    "type": shared.GenaiQuestionType.BOOLEAN,
                },
                {
                    "id": "MXDj653v",
                    "instructions": "Voluptatem centum unde cervus defessus allatus amitto summisse.",
                    "options": [
                        "vita",
                        "sursum",
                    ],
                    "type": shared.GenaiQuestionType.BOOLEAN,
                },
            ],
            "tokens_used": 325.0,
        },
        "connection_id": "<id>",
    })

    assert res.genai_decision is not None

    # Handle response
    print(res.genai_decision)

```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `request`                                                                                      | [operations.CreateGenaiDecisionRequest](../../models/operations/creategenaidecisionrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `retries`                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                               | :heavy_minus_sign:                                                                             | Configuration to override the default retry behavior of the client.                            |

### Response

**[operations.CreateGenaiDecisionResponse](../../models/operations/creategenaidecisionresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |