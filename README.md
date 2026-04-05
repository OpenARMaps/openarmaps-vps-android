# OpenARMaps VPS SDK — Android

Visual Positioning System SDK for native Android apps. Built on ARCore and SceneForm to deliver centimeter-level 6DoF localization via the OpenARMaps spatial network.

## Features

- **5 cm accuracy** — centimeter-level 6DoF pose estimation
- **Auto-search** — no location ID required; VPS searches the entire network automatically
- **ARCore integration** — built on SceneForm Maintained
- **Drop-in Fragment** — `OAMVPSArFragment` for zero-boilerplate setup
- **Lifecycle-aware** — clean pause/resume/destroy hooks

## Requirements

- Android SDK 24+
- [ARCore](https://developers.google.com/ar/develop) supported device

## Installation

Add `mavenCentral` to your root `build.gradle` if not already present:

```gradle
allprojects {
    repositories {
        mavenCentral()
    }
}
```

Add the dependency to your module's `build.gradle`:

```gradle
dependencies {
    implementation "com.openarmaps:vps-sdk:1.0.0"
}
```

Sync Gradle files.

## Setup

### AndroidManifest.xml

If your `minSdk` is below 24:

```xml
<uses-sdk tools:overrideLibrary="com.openarmaps.vps_sdk" />
```

By default the SDK restricts visibility to ARCore-supported devices. To override:

```xml
<uses-feature
    android:name="android.hardware.camera.ar"
    android:required="false"
    tools:replace="android:required" />
```

## Quick Start

### 1. Add the Fragment

`res/layout/activity_main.xml`:

```xml
<androidx.fragment.app.FragmentContainerView
    android:id="@+id/arContainer"
    android:name="com.openarmaps.vps_sdk.ui.OAMVPSArFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

### 2. Configure and Start VPS

`MainActivity.kt`:

```kotlin
import com.openarmaps.vps_sdk.OAMVPSArFragment
import com.openarmaps.vps_sdk.OAMVPSConfig
import com.openarmaps.vps_sdk.VpsCallback
import com.openarmaps.vps_sdk.State

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val arFragment = supportFragmentManager
            .findFragmentById(R.id.arContainer) as OAMVPSArFragment

        arFragment.arSceneView.scene.addOnUpdateListener {
            val vpsService = arFragment.vpsService

            // Indoor config — pass empty list for auto-search
            val config = OAMVPSConfig.getIndoorConfig(
                apiKey      = "oam_live_YOUR_KEY",
                locationIds = emptyList()          // auto-search entire network
            )
            vpsService.setVpsConfig(config)

            vpsService.setVpsCallback(object : VpsCallback {
                override fun onSuccess()                    { /* localized */ }
                override fun onFail()                       { /* retry */ }
                override fun onStateChange(state: State)    { }
                override fun onError(error: Throwable)      { }
            })

            vpsService.startVpsService()
        }
    }
}
```

> **Auto-search**: pass `locationIds = emptyList()` to search the entire OpenARMaps network. Pass specific IDs to speed up search in a known area.

### 3. Place 3D Content

All objects placed under `vpsService.worldNode` are automatically repositioned to the correct global coordinates after each localization:

```kotlin
val anchor = arFragment.vpsService.worldNode
// Add your SceneForm Renderable as a child of anchor
```

## Custom ArFragment

To use VPS with your own `ArFragment`:

```kotlin
// In Application.onCreate()
OAMVPSSdk.init(this)

// Create service
val vpsService = OAMVPSService.newInstance()

// Sync lifecycle in your Fragment
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    vpsService.bindArSceneView(arSceneView)
}
override fun onResume()  { super.onResume();  vpsService.resume()  }
override fun onPause()   { super.onPause();   vpsService.pause()   }
override fun onDestroy() { super.onDestroy(); vpsService.destroy() }
```

## Sample Project

A runnable sample is included in [`/sample`](/sample). Clone the repo, open it in Android Studio, add your API key, and build.

## Get an API Key

1. Sign up at [space.web-ar.studio](https://space.web-ar.studio)
2. Create a project → copy your `oam_live_...` key
3. Free tier: 1,000 localizations/month, unlimited public maps

## Contributing

See [CONTRIBUTING.md](https://github.com/OpenARMaps/openarmaps/blob/main/CONTRIBUTING.md).

## License

[MIT License](LICENSE)
