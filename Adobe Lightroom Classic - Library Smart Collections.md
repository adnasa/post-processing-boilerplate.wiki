
## Label Colors

- `criteria: labelColor`
- `operation: <operation>` (see **Enum operations**)
- `value: <value>` (see **Enum values**)

### Enum operations

| Operation | Description      |
| --------- | ---------------- |
| `==`      | Maps to `is`     |
| `!=`      | Maps to `is not` |

### Enum values

| Label Color | Value |
| ----------- | ----- |
| Red         | 1     |
| Yellow      | 2     |
| Green       | 3     |
| Blue        | 4     |
| Purple      | 5     |

### Applying Label Color on `boot.config.yml`

#### Yaml

```yaml
name: RED
prefix: label
combineType: intersect
config:
  labelColor:
    criteria: labelColor
    operation: '=='
    value: 1
```

#### Output

Filename: `label - RED.lrsmcol`

```
s = {
	id = "D0ADF87E-ACAA-4078-BBD5-8178CE6DAA15",
	internalName = "label - RED",
	title = "label - RED",
	type = "LibrarySmartCollection",
	value = {
		{
			criteria = "labelColor",
			operation = "==",
			value = 1,
		},
		combine = "intersect",
	},
	version = 0,
}
```
