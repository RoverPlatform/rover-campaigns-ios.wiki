---
title: Syncing Data
permalink: /v2/ios/syncing-data/
layout: guide
version: v2
category: ios
required_modules:
  - RoverFoundation
  - RoverData
tertiary_navigation:
  - name: Foreground Syncing
    anchor: foreground-syncing
  - name: Background App Refresh
    anchor: background-app-refresh
  - name: Remote Notifications
    anchor: remote-notifications
---

# Syncing Data

Syncing data from Rover's servers&mdash;such as geofence regions to monitor and notifications to display in the Notification Center&mdash;is done through the `SyncCoordinator` service. You can control when your app performs a sync. The recommended approach is to perform a sync every time your app enters the foreground as well as periodically in the background.

---

## Foreground Syncing

There are two places in your app delegate where you want to perform a sync in order to ensure the most recent data is always fetched when the user opens the app: [`application(_:didFinishLaunchingWithOptions:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1622921-application) and [`applicationWillEnterForeground(_:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1623076-applicationwillenterforeground). Implement both of these methods in your app delegate and call the `sync()` method of the Rover `SyncCoordinator`. 

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // ...
    Rover.shared?.resolve(SyncCoordinator.self)?.sync()
    return true
}

func applicationWillEnterForeground(_ application: UIApplication) {
    Rover.shared?.resolve(SyncCoordinator.self)?.sync()
}

```

---

## Background App Refresh

[Background App Refresh](https://developer.apple.com/documentation/uikit/core_app/managing_your_app_s_life_cycle/preparing_your_app_to_run_in_the_background/updating_your_app_with_background_app_refresh) lets your app run periodically in the background so that it can update its content. iOS determines when to allow your app to perform a refresh based on network and power conditions. This is an ideal time to sync the latest content from Rover's servers. 

### Prepare Your App

To support background fetch you need to add the Background Modes key to your `info.plist` file. The easiest way to do this is from the Capabilities tab in Xcode. Select your app from the Project Navigator. Then select your app’s target and the Capabilities tab. 

Background Modes is the fourth capability in the list. Turn it on and enable Background fetch.

![Xcode Capabilities Tab]({{ "/assets/v2/ios/fetching-data/xcode-capabilities-tab.jpg" | absolute_url }})

### Set the Minimum Fetch Interval

Next you will need to call the [`setMinimumBackgroundFetchInterval(_:)`](https://developer.apple.com/documentation/uikit/uiapplication/1623100-setminimumbackgroundfetchinterva) method of [`UIApplication`](https://developer.apple.com/documentation/uikit/uiapplication) from within your [`application(_:didFinishLaunchingWithOptions:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1622921-application) method.

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // ...
    application.setMinimumBackgroundFetchInterval(UIApplication.backgroundFetchIntervalMinimum)
    return true
}
```

The default fetch interval for apps is [`backgroundFetchIntervalNever`](https://developer.apple.com/documentation/uikit/uiapplication/1623023-backgroundfetchintervalnever). Therefore, you _must_ call this method and set a fetch interval before your app is given background execution time.

### Perform the Sync

The last step is to implement the [`application(_:performFetchWithCompletionHandler:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1623125-application) method in your app delegate and tell the Rover `SyncCoordinator` to perform a sync.

```swift
func application(_ application: UIApplication, performFetchWithCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    Rover.shared?.resolve(SyncCoordinator.self)?.sync(completionHandler: completionHandler)
}
```

---

## Remote Notifications

When Rover sends a notification to your app it may include a special flag that tells your app there is data to be fetched. If your app is in the background when a notification arrives, iOS will launch your app and give it time to update its content. Just like Background App Refresh, you should take advantage of this opportunity to sync the latest content from Rover's servers. 

### Prepare Your App

Under the same Capabilities tab used to enable Background App Refresh, enable the "Remote notifications" feature.

![Remote Notifications]({{ "/assets/v2/ios/fetching-data/remote-notifications.jpg" | absolute_url }})

### Perform the Sync

implement the [`application(_:didReceiveRemoteNotification:fetchCompletionHandler:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1623013-application) method in your app delegate and tell the Rover `SyncCoordinator` to perform a sync.

```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    Rover.shared?.resolve(SyncCoordinator.self)?.sync(completionHandler: completionHandler)
}
```