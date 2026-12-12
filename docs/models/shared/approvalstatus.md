# ApprovalStatus

read-only; provider policy review outcome

## Example Usage

```python
from unified_python_sdk.models.shared import ApprovalStatus

value = ApprovalStatus.APPROVED

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `APPROVED`         | APPROVED           |
| `APPROVED_LIMITED` | APPROVED_LIMITED   |
| `DISAPPROVED`      | DISAPPROVED        |
| `UNDER_REVIEW`     | UNDER_REVIEW       |