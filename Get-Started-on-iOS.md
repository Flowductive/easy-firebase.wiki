Thanks for choosing EasyFirebase! 🎉 Follow these steps to implement EasyFirebase into your iOS or macOS project.

1. If you haven't already, [create a Firebase project](https://console.firebase.google.com/) and follow the steps outlined on the Firebase website.
2. Add the [EasyFirebase](https://github.com/Flowductive/easy-firebase) package to your Xcode project by navigating to **File** > **Add Packages...** and enter the following URL into the search bar:
```
https://github.com/Flowductive/easy-firebase
```
3. Import EasyFirebase wherever necessary:
```swift
import EasyFirebase
```
4. Configure EasyFirebase at app launch.
  - If using the UIKit lifecycle on iOS:
```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: NSDictionary?) -> Bool {
  EasyFirebase.configure()
  return true
}
```
  - If using the UIKit lifecycle on macOS:
```swift
func applicationDidFinishLaunching(_ aNotification: Notification) {
  NSAppleEventManager.shared().setEventHandler(self, andSelector: #selector(handleEvent(event:replyEvent:)), forEventClass: AEEventClass(kInternetEventClass), andEventID: AEEventID(kAEGetURL))
}
```
  - If using any SwiftUI lifecycle:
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