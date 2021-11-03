This Wiki shows some common patterns and idioms while using the combination of steelbreeze/pivot and steelbreeze/landscape.

## Dimension manipulation
### Labelled dimensions
To create a label for a dimension, create the following function:
```javascript
function labelled(key) {
	return value => [
		{ key: "Label", value: key, predicate: () => true },
		{ key, value, predicate: row => row['position'] === value }
	];
}
```
Then use it in the last parameter of the dimension function:
```
const dim = pivot.dimension(values, "position", labelled("position"));
```