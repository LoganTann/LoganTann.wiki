## Context

To take a picture with the camera, you can start an intent and receive result, as documented here : https://developer.android.com/media/camera/camera-intents

You should use the method `registerForActivityResult`, because `startActivityForResult` is deprecated.

## Error faced

When activating the result launcher, **the result callback is not called, and the activity is killed**. The app launchs on the previous activity.

## Solution

Go to AndroidManifest.xml. Make sure that your activity do NOT have the `android:noHistory="true"` property !

![image](https://github.com/LoganTann/LoganTann/assets/28659185/cd250247-6321-4df1-9ad8-e1b979ac5d07)

