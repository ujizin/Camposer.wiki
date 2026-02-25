# Image Analyzer

## ⚠️ WARNING

This documentation applies to versions below 1.0.0 and is DEPRECATED. If you're using version 1.0.0 or later, please refer to the updated [documentation](https://ujizin.github.io/Camposer).

## Requirements

To use image analyzer, your hardware must be level 3, you can check using this:

```Kotlin
val cameraState = rememberCameraState()

// returns if image analysis is supported or not
cameraState.isImageAnalysisSupported 
```

## How to use
To initialize imageAnalyzer, add `CameraState` to use a image analyzer remember:

```Kotlin
val cameraState = rememberCameraState()
val imageAnalyzer = cameraState.rememberImageAnalyzer(
  imageAnalysisBackpressureStrategy = ImageAnalysisBackpressureStrategy.BlockProducer, // optioanl, default is ImageAnalysisBackpressureStrategy.KeepOnlyLatest
  imageAnalysisTargetSize = ImageAnalysisTargetSize(AspectoRatio.RATIO_16_9), // optional, default it's from cameraX's library
  imageAnalysisImageQueueDepth = 4, // optional, default is 6, from cameraX's library,
  analyze = { imageProxy -> /* code... */ } // image analyze callback
)

CameraPreview(
  cameraState = cameraState,
  imageAnalyzer = imageAnalyzer
)
```

## Properties

### imageAnalysisBackpressureStrategy 

Use this with you want to handle with camera operation Mode, the default is KeepOnlyLatest.

- BlockProducer: add multiple images to the internal image queue and begin dropping frames only when the queue is full, used for blocking operation.
- KeepOnlyLatest:  always caches the latest image, used for non-blocking operation.

**addition**: to more information, see [CameraX docs](https://developer.android.com/training/camerax/analyze#operating-modes).

### imageAnalysisTargetSize

Intermediate of [CameraController.OutputSize](https://developer.android.com/reference/androidx/camera/view/CameraController.OutputSize), is used to target a resolution/size to image analysis. The constructors accept AspectoRatio and Size.

### imageAnalysisImageQueueDepth

Sets the number of images available to the camera pipeline for [ImageAnalysisBackpressureStrategy.BlockProducer](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis#STRATEGY_BLOCK_PRODUCER()) mode.

### analyze

Callback from image analysis, there's an example using QRCode reader on [Sample Project](https://github.com/DevLucasYuji/Camposer/blob/57c02b06492cb5e364dc30fcb810662b69ba4891/sample/src/main/java/br/com/devlucasyuji/sample/feature/camera/CameraViewModel.kt#L91-L106).
