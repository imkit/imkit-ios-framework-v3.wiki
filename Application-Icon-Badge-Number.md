We provide `numberOfUnreadMessages` which you may need on application icon badge number.
```swift
IMKit.numberOfUnreadMessages
```
Recommend put following code at `AppDelegate`, then the app icon will show badge number. Also you can mix badge number with your other business logic.
```Swift
func applicationWillResignActive(_ application: UIApplication) {
    application.applicationIconBadgeNumber = IMKit.numberOfUnreadMessages
    // application.applicationIconBadgeNumber = IMKit.numberOfUnreadMessages + otherVariable
}
```