# Installation and Initialization

The Rover Campaigns SDK is a collection of Cocoa Touch Frameworks written in Swift. Instead of a single monolithic framework, the Rover Campaigns SDK takes a modular approach, allowing you to include only the functionality relevant to your application. The SDK is 100% open-source and available on [GitHub](https://github.com/RoverPlatform/rover-ios).

**Note:** The Rover Campaigns SDK is used in concert with the [main Rover
SDK](https://github.com/RoverPlatform/rover-ios).  The main Rover SDK renders
graphical Rover content (Experiences), while this SDK (Rover Campaigns) offers
additional marketing automation and analytics functionality. You don't need to
worry about setting up the main Rover SDK; that is largely done for you by the
Campaigns SDK.

## Install the SDK


**Note:** Historically, you may have had the Rover Bluetooth module present.  It introduces an additional permission prompt on iOS 13, and no longer adds much value (the rarely used `isBluetoothEnabled` field in Audience), and so it should typically be removed.  See our [Bluetooth Deprecation](Bluetooth-Deprecation) guide.

## Install the SDK

### SwiftPM

The recommended way to install the Rover Campaigns SDK is via SwiftPM.

In Xcode, in your Project Settings, under Package Dependencies, add a new dependency with the URL of this repository: `https://github.com/roverplatform/rover-campaigns-ios`.

Note that as of Xcode 13, you have to type the repository URL into the search box and press return.

[[/assets/installation-initialization/swiftpm-select-repo.png|SwiftPM Repo Dialog Box]]

Leave the dependency rule at the default, "Up To Next Major Version".  Rover follows the standard semver semantic versioning rules.

Then, in the subsequent dialog box, choose the Package Products (frameworks) you wish to use.

[[/assets/installation-initialization/readme-images/swiftpm-select-targets.png|SwiftPM Target Dialog Box]]

### Cocoapods

As an alternative, you can use [Cocoapods](http://cocoapods.org/).

The Rover [Podspec](https://guides.cocoapods.org/syntax/podspec.html) breaks each of the Rover frameworks out into a separate [Subspec](https://guides.cocoapods.org/syntax/podspec.html#group_subspecs).

The simplest approach is to specify `Rover` as a dependency of your app's target which will add all required and optional subspecs to your project.

```ruby
target 'MyAppTarget' do
  pod 'RoverCampaigns', '~> 3.7.7'
end
```

Alternatively you can specify the exact set of subspecs you want to include.

```ruby
target 'MyAppTarget' do
    pod 'RoverCampaigns/Foundation',    '~> 3.7.7'
    pod 'RoverCampaigns/Data',          '~> 3.7.7'
    pod 'RoverCampaigns/UI',            '~> 3.7.7'
    pod 'RoverCampaigns/Notifications', '~> 3.7.7'
    pod 'RoverCampaigns/Location',      '~> 3.7.7'
    pod 'RoverCampaigns/Debug',         '~> 3.7.7'
end
```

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
        ExperiencesAssembler(),
        NotificationsAssembler(),
        LocationAssembler(),
        DebugAssembler()
    ])
    return true
}
```