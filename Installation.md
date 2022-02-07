Thanks for choosing EasyFirebase! 🎉 Follow these steps to implement EasyFirebase into your iOS or macOS project.

## Create a Firebase Project

If you haven't already, [create a Firebase project](https://console.firebase.google.com/) and follow the steps outlined on the Firebase website. You only need to follow Steps 1-2 (_Register App_ and _Download Config File_). Ignore the remaining steps.

⚠️ **Note:** Don't forget to add **GoogleService-Info.plist** to your project!

<img src="https://i.ibb.co/Nr8yrdP/Screen-Shot-2022-02-06-at-4-32-14-PM.png" width="400"/>

## Add Package

Add the [EasyFirebase](https://github.com/Flowductive/easy-firebase) package to your Xcode project by navigating to **File** > **Add Packages...** and enter the following URL into the search bar:
```
https://github.com/Flowductive/easy-firebase
```

Import EasyFirebase wherever necessary:
```swift
import EasyFirebase
```

## Configure EasyFirebase

Configure EasyFirebase at app launch.

### UIKit + iOS

```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: NSDictionary?) -> Bool {
  EasyFirebase.configure()
  return true
}
```

### UIKit + macOS
```swift
func applicationDidFinishLaunching(_ aNotification: Notification) {
  EasyFirebase.configure()
}
```

### SwiftUI
```swift
var body: some Scene {
  WindowGroup {
    ContentView()
      .onAppear {
        EasyFirebase.configure()
      }
  }
}
```