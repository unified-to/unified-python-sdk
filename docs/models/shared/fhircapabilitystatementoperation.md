# FhirCapabilityStatementOperation


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `definition`                                                    | *str*                                                           | :heavy_check_mark:                                              | The defined operation/query (canonical OperationDefinition URL) |
| `documentation`                                                 | *Optional[str]*                                                 | :heavy_minus_sign:                                              | Specific details about operation behavior                       |
| `name`                                                          | *str*                                                           | :heavy_check_mark:                                              | Name by which the operation/query is invoked                    |