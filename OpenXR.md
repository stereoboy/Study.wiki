
## OpenXR Loader 
`Meta-OpenXR-SDK/Samples/XrSamples/XrControllers/Projects/Android/build.gradle`
```
dependencies {
  // Package/application AndroidManifest.xml properties, plus headers and libraries
  // exposed to CMake
  implementation 'org.khronos.openxr:openxr_loader_for_android:1.1.40'
}
```


## OpenXR Loader Explanation by ChatGPT
libopenxr_loader.so

For **OpenXR development on Android**, the **OpenXR Loader** plays a similar but slightly tailored role, ensuring that your application can work seamlessly with the OpenXR runtime provided by the Android device's platform (e.g., Meta Quest, Pico, or other VR/AR devices).

### Key Concepts of the OpenXR Loader on Android

1. **Dynamic Runtime Discovery**:
   - On Android, the OpenXR loader discovers the **device's native runtime**—this is typically pre-installed or part of the device's system software (e.g., Meta Quest runtime or other Android-compatible OpenXR runtime).
   - The loader is included as part of your application build and links your app to the runtime provided by the device.

2. **System Runtime Binding**:
   - The loader on Android interacts directly with the runtime available on the device.
   - It abstracts away the runtime specifics so that your application interacts only with the OpenXR API and doesn't need to worry about device or vendor-specific implementation details.

3. **Shared Library Integration**:
   - The Android OpenXR runtime is typically provided as a **shared library** (`libopenxr_runtime.so`).
   - The loader dynamically loads this library at runtime to bind the application with the system's OpenXR runtime.

4. **Layer and Extension Support**:
   - The loader manages any active **layers** (e.g., debugging, custom extensions) and integrates them into the application's API call flow, just as it does on other platforms.
   - It allows your app to query and use extensions supported by the runtime, enabling access to additional device-specific or vendor-specific features.

---

### Workflow of the OpenXR Loader on Android

1. **Build Phase**:
   - The OpenXR Loader library is included in your application (via the OpenXR SDK for Android).
   - You link your application to the OpenXR Loader (`libopenxr_loader.so`), which provides the OpenXR API implementation.

2. **Application Startup**:
   - When your application runs, the loader is initialized, and it attempts to locate the system's OpenXR runtime (e.g., by loading `libopenxr_runtime.so` or its equivalent).
   - On Android, the runtime is usually pre-installed by the device manufacturer and specific to the hardware.

3. **Runtime Binding**:
   - The loader binds your application's API calls to the native OpenXR runtime provided by the device.

4. **API Call Flow**:
   - Your application's OpenXR API calls are routed through the loader to the runtime. If any layers are active, the calls pass through those layers before reaching the runtime.

5. **Device-Specific Behavior**:
   - The loader ensures your app works consistently with the runtime regardless of the specific Android device or vendor.

---

### Special Considerations for Android Development

1. **Manifest Requirements**:
   - Your application's **Android manifest** must declare the use of OpenXR and any associated permissions required by the runtime. For instance:
     ```xml
     <uses-feature android:name="android.hardware.vr.headtracking" android:required="true" />
     ```
   - Some devices may also require specific metadata to identify the application as OpenXR-enabled.

2. **Runtime Pre-Installation**:
   - Unlike PC, where multiple runtimes can exist, Android devices usually come with a single pre-installed runtime provided by the hardware vendor.

3. **Extension Usage**:
   - Query the loader to determine which **extensions** are available on the device, especially for vendor-specific features (e.g., hand tracking, passthrough video).

4. **Shared Library Location**:
   - On Android, the system runtime (`libopenxr_runtime.so`) is typically located in a standard directory, but the loader ensures this is abstracted, so your application doesn't need to handle it manually.

---

### Benefits of the OpenXR Loader on Android

- **Device Independence**: Write your app once using the OpenXR API, and the loader ensures it works on any Android device with a compatible runtime.
- **Runtime Abstraction**: The loader hides vendor-specific complexities, allowing you to focus on the OpenXR API.
- **Seamless Layering**: Layers for debugging, performance profiling, or custom extensions work transparently.
- **Vendor-Specific Extensions**: Query and use features unique to specific devices while maintaining compatibility.

---

### Example for Android OpenXR Integration

1. **Include the OpenXR Loader**:
   - Add the OpenXR SDK for Android to your project, ensuring the loader (`libopenxr_loader.so`) is bundled with your APK.

2. **Initialize OpenXR**:
   - Use the standard OpenXR API to initialize a session. For example:
     ```c
     xrInitializeLoaderKHR(...);
     xrCreateInstance(...);
     ```

3. **Query Runtime Information**:
   - Query the runtime version, supported extensions, and other runtime-specific details through the loader.

4. **Run on Any Device**:
   - When deployed on a compatible Android device, the loader dynamically connects to the system's runtime, ensuring your app runs without modification.

By leveraging the OpenXR Loader on Android, you can ensure broad compatibility across devices, reduce vendor-specific dependencies, and streamline development for immersive applications.