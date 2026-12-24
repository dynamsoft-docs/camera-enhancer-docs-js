---
layout: default-layout
title: Initialization - Dynamsoft Camera Enhancer JavaScript API
description: This page shows the Initialization of Dynamsoft Camera Enhancer JavaScript SDK Initialization.
keywords: camera enhancer, initialization, javascript, js
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
breadcrumbText: Initialization
permalink: /programming/javascript/api-reference/initialization.html
---

# Initialization APIs

| Name| Description |
|---|---|
| [createInstance()](#createinstance) | Creates a `CameraEnhancer` instance. |
| [onWarning](#onwarning) | A callback which is triggered when the running environment is not ideal. |
| [testCameraAccess](#testcameraaccess) | Test whether there is an available camera. |

## createInstance

Creates a `CameraEnhancer` instance.

```typescript
static createInstance(cameraView?: CameraView): Promise<CameraEnhancer>;
```

**Parameters**

`cameraView`: [Optional] specifies a `CameraView` instance to be used by the `CameraEnhancer` instance.

**Return value**

A promise resolving to the created `CameraEnhancer` object.

**Code Snippet**

```javascript
(async () => {
    let cameraEnhancer = await Dynamsoft.DCE.CameraEnhancer.createInstance();
})();
```

## onWarning

A callback which is triggered when the running environment is not ideal. In this version, it may get triggered in two scenarios:

1. If the page is opened from the disk;
2. The page is hosted in an HTTP site without SSL;

The following two warnings are returned respectively:

```json
{
    id: 1,
    message: "The page is opened over file:// and Dynamsoft Camera Enhancer may not work properly. Please open the page via https://."
}
```

```json
{
    id: 2,
    message: "Dynamsoft Camera Enhancer may not work properly in a non-secure context. Please open the page via https://."
}
```

**Code Snippet**

```javascript
Dynamsoft.DCE.CameraEnhancer.onWarning = warning => console.log(warning);
```

**See also**

[Warning](https://www.dynamsoft.com/capture-vision/docs/web/programming/javascript/api-reference/core/basic-structures/warning.html)

## testCameraAccess

Test whether there is an available camera.

```typescript
static testCameraAccess(): Promise<{ ok: boolean, message: string }>;
```

**Parameters**

None.

**Return value**

A promise resolving to an object with properties `ok` and `message`.

`ok`: Indicates whether the camera access test was successful (true) or not (false).

`message`: A string type message to provide additional information or details about the camera access test.

**Code Snippet**

```javascript
const testResponse = await Dynamsoft.DCE.CameraEnhancer.testCameraAccess();
if (testResponse.ok) {
    console.log(testResponse.message);
}
```