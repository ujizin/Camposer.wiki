# Taking picture

## ⚠️ WARNING

This documentation applies to versions below 1.0.0 and is DEPRECATED. If you're using version 1.0.0 or later, please refer to the updated [documentation](https://ujizin.github.io/Camposer).

it's very simple to take pictures with Camposer, there are some methods to save with CameraState:

- ContentValues + MediaStore
- File
- [ImageCapture.OutputFileOptions](https://developer.android.com/reference/androidx/camera/core/ImageCapture.OutputFileOptions)

All of these options use the method `CameraState.takePicture`, which has the last parameter: the callback with image capture result, if successful, it contains the saved URI.

Here is an example using the file:

```Kotlin
val cameraState = rememberCameraState()
val context = LocalContext.current
CameraPreview(
  cameraState = cameraState,
) {
  Box(
    onClick = { 
      cameraState.takePicture(file) { result -> 
        if (result is ImageCaptureResult.Success) { // result.savedUri might be useful to you
          Toast.makeText(context, "Success!", Toast.LENGTH_LONG).show()
        }
      } 
    }
  ) {
    Text(text = "Take picture")
  }
}
```

There's also support to suspend functions! Using suspend functions `TakePicture` it's return savedUri or throw **throwable**, so be careful when used it.

---

If you want to see some example using with androidx ViewModel, check out the [Sample Project](https://github.com/DevLucasYuji/Camposer/blob/ea763447ff4ecbc7f292467d0679ab9c178f03cf/sample) 