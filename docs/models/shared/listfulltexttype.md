# ListFulltextType

How deep query and fulltext search with parent_id: children = direct children only (expand is ignored), subtree = every level below, both = direct children unless expand=true

## Example Usage

```python
from unified_python_sdk.models.shared import ListFulltextType

value = ListFulltextType.CHILDREN

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `CHILDREN` | children   |
| `SUBTREE`  | subtree    |
| `BOTH`     | both       |