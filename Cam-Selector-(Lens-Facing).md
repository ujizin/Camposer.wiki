## ⚠️ WARNING

This documentation applies to versions below 1.0.0 and is DEPRECATED. If you're using version 1.0.0 or later, please refer to the updated [documentation](https://ujizin.github.io/Camposer).

## CamSelector

There are 2 selectors, `CamSelector.Back` and `CamSelector.Front`

You can use and switch cameras like any state from compose, here is an example:

```Kotlin
@Composable
fun Camera() {
  var camSelector by rememberCamSelector(CamSelector.Back) // Or CamSelector.Front
  CameraPreview(camSelector = camSelector) {
    Button(onClick = {
      camSelector = camSelector.reverse // Switch Camera
    }) { 
       Text("Switch") 
    }
  }
}
```

## Why use rememberCamSelector?

The `rememberCamSelector` restore on configuration changed, using `rememberSaveable` internally. If you **DON'T** want that restore on configuration changed, you can use `remember` like the example below:

```Kotlin
// WITHOUT RESTORING ON CONFIGURATION CHANGED
val camSelector by remember { mutableStateOf(CamSelector.Back) }
```

## Switch Cameras

To switch cameras from front to back or vice versa, use `CamSelector.reverse`:

```Kotlin
Button(onClick = {
  camSelector = camSelector.reverse // Switch Camera
}) { /* code... /* }
```

### **On** Switch camera

If you want callbacks when switching cameras, check it out on `onSwitchToFront(Bitmap)`, `onSwitchToBack(Bitmap)`, and `onPreviewStreamChanged`

- **onSwitchToFront(Bitmap)**: composable callback triggered when the camera preview is switched to the front camera, it contains the latest bitmap frame from the camera as a parameter.
- **onSwitchToBack(Bitmap)**: is a composable callback triggered when the camera preview is switched to the back camera, it contains the latest bitmap frame from the camera as a parameter.
- **onPreviewStreamChanged**: is a generic callback that's triggered when the camera is switched.