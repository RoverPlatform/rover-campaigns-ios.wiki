# Bluetooth Deprecation on iOS 13 and Later

Historically, you may have had the Rover Bluetooth module included in your app.
However, it introduces a requirement for an additional permission prompt on iOS
13 and does not add much value (the rarely used `isBluetoothEnabled` field in
Audience). As such, it should now typically be removed. Note that it is not
needed for Beacons.

## Removing the Module

First, remove it from your dependencies by removing the following like from
Podfile (or equivalent for Carthage, etc.):

```ruby
pod 'RoverCampaigns/Bluetooth' # Remove this
```

Then remove it from the list of assemblers given to
`RoverCampaigns.initialize()`:

```swift
RoverCampaigns.initialize(assemblers: [
    //...
    BluetoothAssembler() // Remove this
])
```

## Choosing to Keep the Module

If it proves important for you to keep the module, then ensure you have the
privacy prompt usage string required by Apple for use of the API. If you do not,
the app will unceremoniously crash with SIGABRT at runtime.

Add an appropriate `NSBluetoothAlwaysUsageDescription` to your app's
`Info.plist`.  You can do so in the Xcode GUI by choosing "Add Row" and selecting "Privacy - Bluetooth Always Usage Description"