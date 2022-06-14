
## Test Env: Component and SDK Tool Description
| Name    |  Version |
| --- | --- |
| Android Studio | 3.1.4 |
| Android Gradle Plugin | 3.1.4 |
| Gradle | 4.4 |
| NDK | 21.4.7075529 |

* Android Studio-AGP-Gradle Version reference
  * https://developer.android.com/studio/releases/gradle-plugin
### Grid Search for matched-versions
| No  | Android Studio | AGP | Gradle | NDK | Descriptions |
| --- | ---            | --- | ---    | --- | ---          |
|     | 3.1.4 | 3.1.4 | 4.4 | 21.4.7075529 | Error while starting native debug session: com.intellij.execution.ExecutionException: LLDB package hasn't been found |


## env Setup
* Environment Variables
```
ANDROID_HOME=/home/wom/android-sdk/
ANDROID_SDK_ROOT=/home/wom/android-sdk/
ANDROID_NDK_HOME=/home/wom/android-sdk/ndk/21.4.7075529
GSTREAMER_ROOT_ANDROID=/home/wom/jylee/gstreamer_1_16_3
```
* Match `gst-docs version` by git-tag to `gstreamer-binaries's version` (https://gstreamer.freedesktop.org/data/pkg/android/)
* Open `Gstreamer Tutorials`
  * Open `./gst-docs/examples/tutorials/android/build.gradle`

| Name    |  Version |
| --- | --- |
| gst-docs | 1.19.2 |
|gstreamer-binary | 1.19.2 |