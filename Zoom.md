# Zoom

## ⚠️ WARNING

This documentation applies to versions below 1.0.0 and is DEPRECATED. If you're using version 1.0.0 or later, please refer to the updated [documentation](https://ujizin.github.io/Camposer).

To initialize zoom as a state, just use the code like the example below:

```Kotlin
val cameraState = rememberCameraState()
var zoomRatio by remember { mutableStateOf(cameraState.minZoom) }

CameraPreview(
  cameraState = cameraState,
  zoomRatio = zoomRatio 
  onZoomRatioChanged = { zoomRatio = it },
  isPinchToZoomEnabled = true, // default is true
)
```

**addition**: `isPinchToZoomEnabled` just works if you set `zoom` + `onZoomRatioChanged`, otherwise doesn't apply the zoom because the `CameraPreview` is stateless.

## CameraState zoom properties

The camera state has some properties it might be useful for you

- minZoom: get min zoom from [CamSelector](https://github.com/DevLucasYuji/Camposer/wiki/Cam-Selector-(Lens-Facing))
- maxZoom: get max zoom from [CamSelector](https://github.com/DevLucasYuji/Camposer/wiki/Cam-Selector-(Lens-Facing))
- isZoomSupported: check if zoom is supported in the [CamSelector](https://github.com/DevLucasYuji/Camposer/wiki/Cam-Selector-(Lens-Facing))
