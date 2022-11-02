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

The `rememberCamSelector` restore on configuration changed, using `rememberSaveable` internally. If you **DON'T** want that restore on configuration changed, you can use with `remember` like the example below:

```Kotlin
// WITHOUT RESTORE ON CONFIGURATION CHANGED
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

If you want callbacks when switch cameras, check it out on `onSwitchToFront`, `onSwitchToBack` and `onPreviewStreamChanged`

- **onSwitchToFront and onSwitchToBack** are composable callbacks to use when the camera preview is idle, there's one latest bitmap frame from the camera as a parameter
- onPreviewStreamChanged is a generic callback that's triggered when the camera is switched.