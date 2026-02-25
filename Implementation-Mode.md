## ⚠️ WARNING

This documentation applies to versions below 1.0.0 and is DEPRECATED. If you're using version 1.0.0 or later, please refer to the updated [documentation](https://ujizin.github.io/Camposer).

There are two implementation modes:

- ImplementationMode.Performance
- ImplementationMode.Compatible

To use follow the example below:

```Kotlin

var implementationMode by remember { mutableStateOf(ImplementationMode.Compatible) }

CameraPreview(
  //...
  implementationMode = implementationMode // default is ImplementationMode.Performance
) {
  Button(
    onClick = { implementationMode = implementationMode.reverse } // reverse the currently implementation mode
  )
}
```
