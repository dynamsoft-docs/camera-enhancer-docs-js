---
layout: default-layout
title: JavaScript API Reference - Dynamsoft Camera Enhancer
description: "Learn what API Reference does in Dynamsoft Camera Enhancer JavaScript API, including its purpose, key data, and how it supports capture workflows today."
keywords: camera enhancer, api reference, javascript, js
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
breadcrumbText: API Reference
---

# Dynamsoft Camera Enhancer JavaScript API Reference

## Class CameraEnhancer

### Create and Destroy Instances

| Name                                                         | Description                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------------- |
| `static` [createInstance()](./instantiate.md#createinstance) | Initializes a new instance of the `CameraEnhancer` class.           |
| [dispose()](./instantiate.md#dispose)                        | Releases all resources used by the `CameraEnhancer` instance.       |
| [disposed](./instantiate.md#disposed)                        | Returns whether the `CameraEnhancer` instance has been disposed of. |
| `static` [onWarning](./instantiate.md#onwarning)             | Event triggered when the running environment is not ideal.          |

### Basic Camera Control

| Name                                                                   | Description                                                                                                                    |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [cameraOpenTimeout](./camera-control.md#cameraopentimeout)             | Specifies the timeout in milliseconds for opening the camera.                                                                  |
| [close](./camera-control.md#close)                                     | Closes the currently active camera and stops the video stream.                                                                 |
| [getAllCameras](./camera-control.md#getallcameras)                     | Retrieves a list of all available video input devices (cameras) on the current device.                                         |
| [getAvailableResolutions](./camera-control.md#getavailableresolutions) | Retrieves a list of available resolutions supported by the currently selected camera.                                          |
| [getCameraState](./camera-control.md#getcamerastate)                   | Retrieves the current state of the camera.                                                                                     |
| [getResolution](./camera-control.md#getresolution)                     | Gets the current resolution of the video stream.                                                                               |
| [getSelectedCamera](./camera-control.md#getselectedcamera)             | Returns the currently selected camera device.                                                                                  |
| [getVideoSettings](./camera-control.md#getvideosettings)               | Retrieves the current video settings applied to the camera stream.                                                             |
| [ifSaveLastUsedCamera](./camera-control.md#ifsavelastusedcamera)       | Determines whether the last used camera settings should be saved and reused the next time the `CameraEnhancer` is initialized. |
| [ifSkipCameraInspection](./camera-control.md#ifskipcamerainspection)   | Determines whether to skip the initial camera inspection process.                                                              |
| [isOpen](./camera-control.md#isopen)                                   | Checks if the camera is currently open and streaming video.                                                                    |
| [isPaused](./camera-control.md#ispaused)                               | Checks if the video stream is currently paused.                                                                                |
| [open](./camera-control.md#open)                                       | Opens the currently selected camera and starts the video stream.                                                               |
| [pause](./camera-control.md#pause)                                     | Pauses the video stream without closing the camera.                                                                            |
| [resume](./camera-control.md#resume)                                   | Resumes the video stream from a paused state.                                                                                  |
| [selectCamera](./camera-control.md#selectcamera)                       | Selects a specific camera for use by the `CameraEnhancer`.                                                                     |
| [setResolution](./camera-control.md#setresolution)                     | Sets the resolution of the video stream to a specified value.                                                                  |
| [testCameraAccess](./camera-control.md#testcameraaccess)               | Tests whether the application has access to the camera.                                                                        |
| [updateVideoSettings](./camera-control.md#updatevideosettings)         | Updates the video settings for the camera stream with new constraints.                                                         |
| [videoSrc](./camera-control.md#videosrc)                               | Sets or returns the source URL for the video stream to be used by the `CameraEnhancer`.                                        |

### Advanced Camera Control

| Name                                                                   | Description                                                                     |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [disableEnhancedFeatures](./camera-control.md#disableenhancedfeatures) | Disables one or more previously enabled enhanced features.                      |
| [enableEnhancedFeatures](./camera-control.md#enableenhancedfeatures)   | Enables one or more enhanced features that require a license.                   |
| [getAutoZoomRange](./camera-control.md#getautozoomrange)               | Retrieves the current auto zoom range settings for the camera.                  |
| [getCameraSettings](./camera-control.md#getcamerasettings)             | Retrieves the current settings of the camera.                                   |
| [getCapabilities](./camera-control.md#getcapabilities)                 | Gets the capabilities of the current camera.                                    |
| [getColorTemperature](./camera-control.md#getcolortemperature)         | Retrieves the current color temperature setting of the camera's video feed.     |
| [getExposureCompensation](./camera-control.md#getexposurecompensation) | Retrieves the current exposure compensation setting of the camera's video feed. |
| [getFocusSettings](./camera-control.md#getfocussettings)               | Retrieves the current focus settings of the camera.                             |
| [getFrameRate](./camera-control.md#getframerate)                       | Retrieves the current frame rate of the camera's video stream.                  |
| [getZoomSettings](./camera-control.md#getzoomsettings)                 | Retrieves the current zoom settings of the camera.                              |
| [isTorchOn](./camera-control.md#istorchon)                             | Indicates whether the camera's torch (flashlight) is on.                        |
| [resetZoom](./camera-control.md#resetzoom)                             | Resets the zoom level of the camera to its default value.                       |
| [setAutoZoomRange](./camera-control.md#setautozoomrange)               | Sets the auto zoom range for the camera.                                        |
| [setColorTemperature](./camera-control.md#setcolortemperature)         | Sets the color temperature of the camera's video feed.                          |
| [setExposureCompensation](./camera-control.md#setexposurecompensation) | Sets the exposure compensation of the camera's video feed.                      |
| [setFocus](./camera-control.md#setfocus)                               | Sets the focus mode of the camera.                                              |
| [setFrameRate](./camera-control.md#setframerate)                       | Sets the frame rate of the camera's video stream.                               |
| [setTorchMode](./camera-control.md#settorchmode)                       | Sets the camera's torch mode to on, off, or automatic.                          |
| [setZoom](./camera-control.md#setzoom)                                 | Sets the zoom level of the camera.                                              |
| [turnAutoTorch](./camera-control.md#turnautotorch)                     | Enables automatic torch control based on image brightness.                     |
| [turnOffTorch](./camera-control.md#turnofftorch)                       | Turns off the camera's torch (flashlight) mode.                                 |
| [turnOnTorch](./camera-control.md#turnontorch)                         | Turns on the camera's torch (flashlight) mode, if supported.                    |

### Frame Acquisition

| Name                                                                                | Description                                                                                                            |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [fetchImage](./acquisition.md#fetchimage)                                           | Fetches the current frame from the camera's video feed.                                                                |
| [getColourChannelUsageType](./acquisition.md#getcolourchannelusagetype)             | Retrieves the current usage type for color channels in images.                                                         |
| [getImage](./acquisition.md#getimage)                                               | Retrieves a buffered image, of type `DSImageData`.                                                                     |
| [getPixelFormat](./acquisition.md#getpixelformat)                                   | Retrieves the current pixel format used for images fetched from the camera.                                            |
| [getScanRegion](./acquisition.md#getscanregion)                                     | Retrieves the current scan region set within the camera's view.                                                        |
| [hasNextImageToFetch](./acquisition.md#hasnextimagetofetch)                         | Determines whether there are more images available to fetch.                                                           |
| [isBufferEmpty](./acquisition.md#isbufferempty)                                     | Determines whether the buffer is currently empty.                                                                      |
| [setColourChannelUsageType](./acquisition.md#setcolourchannelusagetype)             | Sets the usage type for color channels in images.                                                                      |
| [setPixelFormat](./acquisition.md#setpixelformat)                                   | Sets the pixel format for the images fetched from the camera.                                                          |
| [setScanRegion](./acquisition.md#setscanregion)                                     | Sets the scan region within the camera's view which limits the frame acquisition to a specific area of the video feed. |
| [singleFrameMode](./acquisition.md#singleframemode)                                 | Controls the single-frame mode of the `CameraEnhancer`.                                                                |
| [takePhoto](./acquisition.md#takephoto)                                             | Initiates a sequence to capture a single frame/image, halting the video stream temporarily.                            |

### UI

| Name                                                                         | Description                                                                                         |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [convertToPageCoordinates](./ui.md#converttopagecoordinates)                 | Converts coordinates from the video's coordinate system to coordinates relative to the whole page.  |
| [convertToClientCoordinates](./ui.md#converttoclientcoordinates)             | Converts coordinates from the video's coordinate system to coordinates relative to the viewport.    |
| [convertToScanRegionCoordinates](./ui.md#converttoscanregioncoordinates)     | Converts coordinates from the video's coordinate system to coordinates relative to the scan region. |
| [convertToContainCoordinates](./ui.md#converttocontaincoordinates)         | Converts coordinates from the `fit: cover` to `fit: contain` mode.                                  |
| [setCameraView](./ui.md#setcameraview)                                       | Sets the `CameraView` instance to be used with the `CameraEnhancer`.                                |
| [getCameraView](./ui.md#getcameraview)                                       | Retrieves the current `CameraView` instance associated with the `CameraEnhancer`.                   |

### Auxiliary

| Name                        | Description                                                           |
| --------------------------- | --------------------------------------------------------------------- |
| [on()](./auxiliary.md#on)   | Registers an event listener for specific camera-related events.       |
| [off()](./auxiliary.md#off) | Removes an event listener previously registered with the `on` method. |

## View Classes

### Class CameraView

| Name                                                                           | Description                                                                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `static`  [createInstance](./cameraview.md#createinstance)                     | Initializes a new instance of the `CameraView` class with optional UI customization.        |
| [dispose](./cameraview.md#dispose)                                             | Releases all resources used by the `CameraView` instance.                                   |
| [disposed](./cameraview.md#disposed)                                           | Returns whether the `CameraView` instance has been disposed of.                             |
| `static` [defaultUIElementURL](./cameraview.md#defaultuielementurl)            | Specifies the URL to a default UI definition file.                                          |
| [getUIElement](./cameraview.md#getuielement)                                   | Retrieves the current UI element associated with the `CameraView` instance.                 |
| [setUIElement](./cameraview.md#setuielement)                                   | Sets a specific `HTMLDivElement` as the UI element for the `CameraView` instance.           |
| [createDrawingLayer](./cameraview.md#createdrawinglayer)                       | Creates a new `DrawingLayer` object.                                                        |
| [getDrawingLayer](./cameraview.md#getdrawinglayer)                             | Retrieves a `DrawingLayer` object by its unique identifier (ID).                            |
| [getAllDrawingLayers](./cameraview.md#getalldrawinglayers)                     | Returns an array of all `DrawingLayer` objects managed by this instance.                    |
| [clearUserDefinedDrawingLayers](./cameraview.md#clearuserdefineddrawinglayers) | Clears all user-defined `DrawingLayer` objects.                                             |
| [deleteUserDefinedDrawingLayer](./cameraview.md#deleteuserdefineddrawinglayer) | Deletes a user-defined `DrawingLayer` object by ID.                                         |
| [getSelectedDrawingItems](./cameraview.md#getselecteddrawingitems)             | Returns an array of all selected `DrawingItem` instances across different layers.           |
| [clearAllInnerDrawingItems](./cameraview.md#clearallinnerdrawingitems)         | Clears all system-defined `DrawingItem` objects while keeping user-defined ones.            |
| [getVideoElement](./cameraview.md#getvideoelement)                             | Retrieves the `HTMLVideoElement` used for displaying video.                                 |
| [setVideoFit](./cameraview.md#setvideofit)                                     | Sets the `object-fit` CSS property of the `HTMLVideoElement`.                               |
| [getVideoFit](./cameraview.md#getvideofit)                                     | Retrieves the current value of the `object-fit` CSS property.                               |
| [getVisibleRegionOfVideo](./cameraview.md#getvisibleregionofvideo)             | Returns the region of the video that is currently visible to the user.                      |
| [setScanRegionMaskStyle](./cameraview.md#setscanregionmaskstyle)               | Sets the style of the scan region mask, including line width, stroke color, and fill color. |
| [getScanRegionMaskStyle](./cameraview.md#getscanregionmaskstyle)               | Retrieves the current style of the scan region mask.                                        |
| [setScanRegionMaskVisible](./cameraview.md#setscanregionmaskvisible)           | Sets the visibility of the scan region mask.                                                |
| [isScanRegionMaskVisible](./cameraview.md#isscanregionmaskvisible)             | Checks if the scan region mask is currently visible.                                        |
| [setScanLaserVisible](./cameraview.md#setscanlaservisible)                     | Sets the visibility of the scan laser effect.                                               |
| [isScanLaserVisible](./cameraview.md#isscanlaservisible)                       | Checks if the scan laser effect is currently visible.                                       |
| [getTipConfig](./cameraview.md#gettipconfig)                                   | Retrieves the current configuration of the tip message box.                                 |
| [setTipConfig](./cameraview.md#settipconfig)                                   | Applies configuration settings to the tip message box.                                      |
| [setTipVisible](./cameraview.md#settipvisible)                                 | Controls the visibility of the tip message box on the screen.                               |
| [isTipVisible](./cameraview.md#istipvisible)                                   | Checks whether the tip message box is currently visible.                                    |
| [updateTipMessage](./cameraview.md#updatetipmessage)                           | Updates the message displayed in the tip message box.                                       |
| [setPowerByMessageVisible](./cameraview.md#setpowerbymessagevisible)           | Sets the visibility of the `Powered by Dynamsoft` message.                                  |
| [isPowerByMessageVisible](./cameraview.md#ispowerbymessagevisible)             | Checks if the `Powered by Dynamsoft` message is currently visible.                          |
             
### Class ImageEditorView

| Name                                                                                | Description                                                                                      |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `static` [createInstance](./imageeditorview.md#createinstance)                      | Initializes a new instance of the `ImageEditorView` class.                                       |
| [dispose](./imageeditorview.md#dispose)                                             | Releases all resources used by the `ImageEditorView` instance.                                   |
| [disposed](./imageeditorview.md#disposed)                                           | Returns whether the `ImageEditorView` instance has been disposed of.                             |
| [getUIElement](./imageeditorview.md#getuielement)                                   | Returns the `HTMLDivElement`, where the `ImageEditorView` UI is loaded.                          |
| [setUIElement](./imageeditorview.md#setuielement)                                   | Sets a specific `HTMLDivElement`, where the UI element for the `ImageEditorView` will be loaded. |
| [setOriginalImage](./imageeditorview.md#setoriginalimage)                           | Sets the image to be drawn on the `ImageEditorView`.                                             |
| [getOriginalImage](./imageeditorview.md#getoriginalimage)                           | Returns the current image drawn on the `ImageEditorView`.                                        |
| [createDrawingLayer](./imageeditorview.md#createdrawinglayer)                       | Creates a new `DrawingLayer` object and returns it.                                              |
| [getDrawingLayer](./imageeditorview.md#getdrawinglayer)                             | Retrieves a `DrawingLayer` object by its unique identifier (ID).                                 |
| [getAllDrawingLayers](./imageeditorview.md#getalldrawinglayers)                     | Returns an array of all `DrawingLayer` objects managed by this `DrawingLayerManager`.            |
| [clearUserDefinedDrawingLayers](./imageeditorview.md#clearuserdefineddrawinglayers) | Clears all user-defined `DrawingLayer` objects.                                                  |
| [deleteUserDefinedDrawingLayer](./imageeditorview.md#deleteuserdefineddrawinglayer) | Deletes a user-defined `DrawingLayer` object specified by its unique identifier (ID).            |
| [getSelectedDrawingItems](./imageeditorview.md#getselecteddrawingitems)             | Returns an array of all selected DrawingItem instances across different layers.   |

## Auxiliary Classes

### CameraEnhancerModule

| Name                                               | Description                                         |
| -------------------------------------------------- | --------------------------------------------------- |
| `static` [getVersion()](./cameraenhancermodule.md) | Returns the version of the `CameraEnhancer` Module. |

### DrawingItem

| Name                                              | Description                                                                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [drawingLayerId](./drawingitem.md#drawinglayerid) | Returns the numeric ID for the `DrawingLayer` this `DrawingItem` belongs to.                           |
| [drawingStyleId](./drawingitem.md#drawingstyleid) | Returns or sets the numeric ID for the `DrawingStyle` that applies to this `DrawingItem`.              |
| [mediaType](./drawingitem.md#mediatype)           | Returns an enumeration value which indicates the type of this `DrawingItem` (e.g., image, line, text). |
| [getState()](./drawingitem.md#getstate)           | Returns the current state of the `DrawingItem`                                                         |
| [on()](./drawingitem.md#on)                       | Binds a listener for a specific event. `eventName`.                                                    |
| [off()](./drawingitem.md#off)                     | Unbinds a listener for a specific event.                                                               |
| [addNote()](./drawingitem.md#addnote)             | Adds a `Note` object to this `DrawingItem`.                                                            |
| [getNote()](./drawingitem.md#getnote)             | Returns a `Note` object specified by its name, if it exists.                                           |
| [getNotes()](./drawingitem.md#getnotes)           | Returns a collection of all existing `Note` objects on this `DrawingItem`.                             |
| [hasNote()](./drawingitem.md#hasnote)             | Checks if a `Note` object with the specified name exists.                                              |
| [updateNote()](./drawingitem.md#updatenote)       | Updates the content of a specified `Note` object.                                                      |
| [deleteNote()](./drawingitem.md#deletenote)       | Deletes a `Note` object specified by its name.                                                         |
| [clearNotes()](./drawingitem.md#clearnotes)       | Deletes all `Note` objects on this `DrawingItem`.                                                      |

Child classes based on `DrawingItem`

#### ImageDrawingItem

| Name                                                                  | Description                                                                        |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `constructor` [ImageDrawingItem()](./imagedrawingitem.md#imagedrawingitem) | Constructor for the class.                                                         |
| [maintainAspectRatio](./imagedrawingitem.md#maintainaspectratio)           | Determines whether the image's aspect ratio should be maintained when it is drawn. |
| [getImage()](./imagedrawingitem.md#getimage)                               | Retrieves the current image being used for drawing.                                |
| [setImage()](./imagedrawingitem.md#setimage)                               | Sets the image to be used for drawing.                                             |
| [getImageRect()](./imagedrawingitem.md#getimagerect)                       | Returns the rectangle area within which the image is drawn.                        |
| [setImageRect()](./imagedrawingitem.md#setimagerect)                       | Sets the rectangle area within which the image should be drawn.                    |

#### LineDrawingItem

| Name                                                                | Description                                        |
| ------------------------------------------------------------------- | -------------------------------------------------- |
| `constructor` [LineDrawingItem()](./linedrawingitem.md#linedrawingitem) | Constructor for the class.                         |
| [getLine()](./linedrawingitem.md#getline)                               | Retrieves the current line being used for drawing. |
| [setLine()](./linedrawingitem.md#setline)                               | Sets the line to be used for drawing.              |

#### QuadDrawingItem

| Name                                                                | Description                                                 |
| ------------------------------------------------------------------- | ----------------------------------------------------------- |
| `constructor` [QuadDrawingItem()](./quaddrawingitem.md#quaddrawingitem) | Constructor for the class.                                  |
| [getQuad()](./quaddrawingitem.md#getquad)                               | Retrieves the current quadrilateral being used for drawing. |
| [setQuad()](./quaddrawingitem.md#setquad)                               | Sets the quadrilateral to be used for drawing.              |

#### RectDrawingItem

| Name                                                                | Description                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------- |
| `constructor` [RectDrawingItem()](./rectdrawingitem.md#rectdrawingitem) | Constructor for the class.                              |
| [getRect()](./rectdrawingitem.md#getrect)                               | Retrieves the current rectangle being used for drawing. |
| [setRect()](./rectdrawingitem.md#setrect)                               | Sets the rectangle to be used for drawing.              |

#### TextDrawingItem

| Name                                                                | Description                                                    |
| ------------------------------------------------------------------- | -------------------------------------------------------------- |
| `constructor` [TextDrawingItem()](./textdrawingitem.md#textdrawingitem) | Constructor for the class.                                     |
| [getText()](./textdrawingitem.md#gettext)                               | Retrieves the current text being used for drawing.             |
| [setText()](./textdrawingitem.md#settext)                               | Sets the text to be used for drawing.                          |
| [getTextRect()](./textdrawingitem.md#gettextrect)                       | Returns the rectangle area within which the text is drawn.     |
| [setTextRect()](./textdrawingitem.md#settextrect)                       | Sets the rectangle area within which the text should be drawn. |

### DrawingLayer

| Name                                                         | Description                                                                               |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| [getId()](./drawinglayer.md#getid)                           | Retrieves the unique identifier of the layer.                                             |
| [isVisible()](./drawinglayer.md#isvisible)                   | Retrieves the visibility status of the layer.                                             |
| [setVisible()](./drawinglayer.md#setvisible)                 | Sets the visibility of the layer.                                                         |
| [setDefaultStyle()](./drawinglayer.md#setdefaultstyle)       | Establishes the baseline styling preferences for `DrawingItem` objects on the layer.      |
| [addDrawingItems()](./drawinglayer.md#adddrawingitems)       | Adds an array of `DrawingItem` objects to the layer.                                      |
| [removeDrawingItems()](./drawinglayer.md#removedrawingitems) | Removes specified `DrawingItem` objects from the layer.                                   |
| [setDrawingItems()](./drawinglayer.md#setdrawingitems)       | Sets the layer's `DrawingItem` objects, replacing any existing items.                     |
| [getDrawingItems()](./drawinglayer.md#getdrawingitems)       | Retrieves `DrawingItem` objects from the layer, optionally filtered by a custom function. |
| [getSelectedDrawingItems()](./drawinglayer.md#getselecteddrawingitems) | Returns the selected `DrawingItem` objects of the layer.                                  |
| [hasDrawingItem()](./drawinglayer.md#hasdrawingitem)         | Checks if a specific `DrawingItem` exists within the layer.                               |
| [clearDrawingItems()](./drawinglayer.md#cleardrawingitems)   | Clears all `DrawingItem` objects from the layer.                                          |
| [renderAll()](./drawinglayer.md#renderall)                   | Forces a re-render of all `DrawingItem` objects on the layer.                             |
| [onSelectionChanged()](./drawinglayer.md#onselectionchanged) | Event triggered when `DrawingItem` objects are selected or deselected.                    |
| [setMode()](./drawinglayer.md#setmode)                       | Changes the mode of the layer.                                                            |
| [getMode()](./drawinglayer.md#getmode)                       | Returns the current mode.                                                                 |

### DrawingStyleManager

| Name                                                                       | Description                                                     |
| -------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `static` [createDrawingStyle()](drawingstylemanager.md#createdrawingstyle) | Generates a new `DrawingStyle` object, providing its unique ID. |
| `static` [getDrawingStyle()](drawingstylemanager.md#getdrawingstyle)       | Retrieves a specific `DrawingStyle` object using its ID.        |
| `static` [getAllDrawingStyles()](drawingstylemanager.md#getalldrawingstyles) | Fetches a collection of all available `DrawingStyle` objects.   |
| `static` [updateDrawingStyle()](drawingstylemanager.md#updatedrawingstyle) | Modifies an identified `DrawingStyle` object by its ID.         |

### Feedback

| Name                                                    | Description                                          |
| ------------------------------------------------------- | ---------------------------------------------------- |
| `static` [allowBeep](feedback.md#allowbeep)             | Determines whether `beep()` plays a sound.           |
| `static` [allowVibrate](feedback.md#allowvibrate)       | Determines whether `vibrate()` vibrates the device.  |
| `static` [beep()](feedback.md#beep)                     | Initiates a beep sound upon invocation.              |
| `static` [beepSoundSource](feedback.md#beepsoundsource) | Returns or sets the beep's sound source.             |
| `static` [vibrate()](feedback.md#vibrate)               | Activates device vibration upon invocation.          |
| `static` [vibrateDuration](feedback.md#vibrateduration) | Determines the vibration's duration in milliseconds. |

## Interfaces

* [CameraTestResponse](interface/cameratestresponse.md)
* [DCEFrame](interface/dceframe.md)
* [DrawingItemEvent](interface/drawingitemevent.md)
* [DrawingStyle](interface/drawingstyle.md)
* [Note](interface/note.md)
* [PlayCallbackInfo](interface/playcallbackinfo.md)
* [Resolution](interface/resolution.md)
* [TipConfig](interface/tipconfig.md)
* [VideoDevice](interface/videodevice.md)
* [VideoDeviceInfo](interface/videodeviceinfo.md)
* [VideoFrameTag](interface/videoframetag.md)

## Enumerations

* [EnumDrawingItemMediaType](enum/enumdrawingitemmediatype.md)
* [EnumDrawingItemState](enum/enumdrawingitemstate.md)
* [EnumEnhancedFeatures](enum/enumenhancedfeatures.md)
