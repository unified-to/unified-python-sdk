# AdsConversionType

How conversions are recorded (website tag, app, phone call, offline upload, import)

## Example Usage

```python
from unified_python_sdk.models.shared import AdsConversionType

value = AdsConversionType.WEBSITE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `WEBSITE`        | WEBSITE          |
| `APP`            | APP              |
| `PHONE_CALL`     | PHONE_CALL       |
| `OFFLINE_UPLOAD` | OFFLINE_UPLOAD   |
| `IMPORT`         | IMPORT           |
| `OTHER`          | OTHER            |