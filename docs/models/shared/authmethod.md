# AuthMethod

How the call was authenticated

## Example Usage

```python
from unified_python_sdk.models.shared import AuthMethod

value = AuthMethod.SESSION

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `SESSION`              | session                |
| `ENTERPRISE_MANAGED`   | enterprise_managed     |
| `SERVICE_KEY`          | service_key            |
| `API_KEY`              | api_key                |
| `LEGACY_API_KEY`       | legacy_api_key         |
| `MCP_CONNECTION_TOKEN` | mcp_connection_token   |