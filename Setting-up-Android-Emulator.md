## Getting Started
> Prerequisites.

Download [Android Studio](https://developer.android.com/studio)

### Connect Code To Android Studios

1. Open Android Studio
2. Open Project `~/my-app/android/`

> At this point the project should "sync"

### Set up Virtual Device

* Open Tools > SDK Manager
* Android SDK (side panel ) > SDK Platforms (main panel) > Select Android 6.0 (Marshmallow)
* Android SDK (side panel ) > SDK Tools (main panel) > Select The following:

    *  Google Play APK Expansion Library
    *  Google Play Instant Development SDK
    *  Google Play Licensing Library
    *  Google Play Services
    *  Google Web Driver 
    *  Android SDK Platform-Tools
    *  Intel x86 Emulator Accelerator (HAXM installer)
    *  Android SDK Build-Tools
    *  Select Apply > Okay
  
* Open Tools > AVD Manager
* Click + Create Virtual Device
* Click Phone under Category
* Click a device (Pixel 3 is suggested), then next
* Click "Download next to "Pie" for the system image, then next
* (Optional) Change configuration
* Click Finish

### Starting Simulator and Running Code

* On Android Studios > Tools > AVD Manager
* Find Virtual Devices > Actions > Play
* Go To Your terminal and run `npm run run:android`