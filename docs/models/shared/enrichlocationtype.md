# EnrichLocationType

How precisely the result matches: a rooftop or interpolated address, an intersection, a street, or a postal code, city, region, country or place

## Example Usage

```python
from unified_python_sdk.models.shared import EnrichLocationType

value = EnrichLocationType.ROOFTOP

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ROOFTOP`      | ROOFTOP        |
| `INTERPOLATED` | INTERPOLATED   |
| `INTERSECTION` | INTERSECTION   |
| `STREET`       | STREET         |
| `POSTAL_CODE`  | POSTAL_CODE    |
| `CITY`         | CITY           |
| `REGION`       | REGION         |
| `COUNTRY`      | COUNTRY        |
| `PLACE`        | PLACE          |
| `OTHER`        | OTHER          |