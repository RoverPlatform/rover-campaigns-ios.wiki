# Installation and Initialization

The Rover Campaigns SDK is a collection of Cocoa Touch Frameworks written in Swift. Instead of a single monolithic framework, the Rover Campaigns SDK takes a modular approach, allowing you to include only the functionality relevant to your application. The SDK is 100% open-source and available on [GitHub](https://github.com/RoverPlatform/rover-ios).

**Note:** The Rover Campaigns SDK is used in concert with the [main Rover
SDK](https://github.com/RoverPlatform/rover-ios).  The main Rover SDK renders
graphical Rover content (Experiences), while this SDK (Rover Campaigns) offers
additional marketing automation and analytics functionality. You don't need to
worry about setting up the main Rover SDK; that is largely done for you by the
Campaigns SDK.

## Install the SDK

The recommended way to install the Rover Campaigns SDK is via [Cocoapods](http://cocoapods.org/).

The Rover Campaigns [Podspec](https://guides.cocoapods.org/syntax/podspec.html) breaks each of the Rover Campaigns frameworks out into a separate [Subspec](https://guides.cocoapods.org/syntax/podspec.html#group_subspecs).

The simplest approach is to specify `Rover` as a dependency of your app's target which will add the core modules–Notifications, Location and Debug–to your project.

```ruby
target 'MyAppTarget' do
  pod 'RoverCampaigns', '~> 3.0.0'
end
```

If you don't want to include all the core modules or you want to include any of the other modules (e.g. Bluetooth or Ticketmaster) you will need to specify the set of subspecs explicitly.

Include _all_ Rover modules:

```ruby
target 'MyAppTarget' do
    pod 'RoverCampaigns/Core',          '~> 3.0.0'
    pod 'RoverCampaigns/Bluetooth',     '~> 3.0.0'
    pod 'RoverCampaigns/Ticketmaster'   '~> 3.0.0'
end
```

Include _only_ Location:

```ruby
target 'MyAppTarget' do
    pod 'RoverCampaigns/Location',      '~> 3.0.0'
end
```

There are various reasons why you may not want to include all the Rover frameworks in your project. For example, you may wish to omit the `RoverCampaignsBluetooth` module to avoid your application having a dependency on [CoreBluetooth](https://developer.apple.com/documentation/corebluetooth?changes=_5).

Cocoapods will compile all the subspecs you've included into a single framework named `RoverCampaigns`. This means anywhere you want to use functionality from the Rover Campaigns SDK you only need a single important statement, regardless of the module the functionality is defined in.

```swift
import RoverCampaigns
```

### Carthage

CocoaPods is the simplest approach to installing the Rover Campaigns SDK but you can also use [Carthage](https://github.com/Carthage/Carthage).

Add the following entry to your `Cartfile`:

```ruby
github "RoverPlatform/rover-campaigns-ios" ~> 3.0.0
```

When you run `carthage update` it will compile _all_ the Rover Campaigns modules into individual frameworks and place them in your Carthage/Build directory but you do not have to add them all to your project. You can still select the specific frameworks that are relevant to your application and add them to your project via the [standard Carthage procedure](https://github.com/Carthage/Carthage#if-youre-building-for-ios-tvos-or-watchos).

Because Carthage compiles individual frameworks you need to import the proper Rover module depending on the functionality you need. For example, to access the Rover Campaigns `NotificationHandler` you need to import `RoverCampaignsNotifications`.

An example of importing all Rover modules would look like the following:

```swift
import RoverCampaignsFoundation
import RoverCampaignsData
import RoverCampaignsUI
import RoverCampaignsNotifications
import RoverCampaignsLocation
import RoverCampaignsDebug
```

---

## Install the Main Rover SDK

Follow the [Installation and Initialization](https://developer.rover.io/v3/ios/) procedure given in main Rover SDK documentation, and carry on to complete the other sections.

---

## Initialize the Rover Campaigns SDK

The shared Rover Campaigns instance is initialized with a set of assemblers. Each assembler has its own parameters but the only one that is required is the `accountToken` parameter on the `DataAssembler`.

You can learn more about assemblers and their parameters at [Customizing Services](Customizing-Services).

You can find your `accountToken` token in the Rover <a href="https://app.rover.io/settings">Settings app</a>. Find the token labelled "SDK Token" and click the icon next to it to copy it to your clipboard.

[[/assets/installation-initialization/settings-app.jpg|Settings App]]

From within your `application(_:didFinishLaunchingWithOptions:)` method call the `RoverCampaigns.initialize(assemblers:)` method passing in the assemblers for each of the Rover modules you want to use. Replace `YOUR_SDK_TOKEN` in the below code sample with the token you copied from the Rover Settings app.


```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // ...
    // Initialize Rover Campagins with its modules
    RoverCampaigns.initialize(assemblers: [
        FoundationAssembler(),
        DataAssembler(accountToken: "YOUR_SDK_TOKEN"),
        UIAssembler(),
        NotificationsAssembler(),
        LocationAssembler(),
        DebugAssembler()
    ])
    return true
}
```
