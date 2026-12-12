# PropertyAdsReportMetricsAdEffectiveStatus

read-only; whether / why the ad can serve, like the campaign and group effective_status

## Example Usage

```python
from unified_python_sdk.models.shared import PropertyAdsReportMetricsAdEffectiveStatus

value = PropertyAdsReportMetricsAdEffectiveStatus.UNSPECIFIED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `UNSPECIFIED`   | UNSPECIFIED     |
| `SERVING`       | SERVING         |
| `LIMITED`       | LIMITED         |
| `LEARNING`      | LEARNING        |
| `PAUSED`        | PAUSED          |
| `PENDING`       | PENDING         |
| `ENDED`         | ENDED           |
| `MISCONFIGURED` | MISCONFIGURED   |
| `NOT_ELIGIBLE`  | NOT_ELIGIBLE    |
| `ARCHIVED`      | ARCHIVED        |
| `REMOVED`       | REMOVED         |