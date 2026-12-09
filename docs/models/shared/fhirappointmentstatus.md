# FhirAppointmentStatus

proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist

## Example Usage

```python
from unified_python_sdk.models.shared import FhirAppointmentStatus

value = FhirAppointmentStatus.PROPOSED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PROPOSED`         | proposed           |
| `PENDING`          | pending            |
| `BOOKED`           | booked             |
| `ARRIVED`          | arrived            |
| `FULFILLED`        | fulfilled          |
| `CANCELLED`        | cancelled          |
| `NOSHOW`           | noshow             |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `CHECKED_IN`       | checked-in         |
| `WAITLIST`         | waitlist           |