# Getting Started

The Rover SDK has been split into two components: the new version of the Rover
SDK itself which contains only the Experiences rendering functionality, and the
new Rover Campaigns SDK which contains the automation and campaigns
functionality.  The gives you the benefit of being able to upgrade Rover
components independently of one another going forward.

# Change Rover Dependencies

The first step will be to link against the Rover Campaigns 3.0 SDK in lieu of
the old Rover 2.x SDK.  It is largely a drop-in replacement.

## With Cocoapods

First off, make sure your local copy of Cocoapods is up to date, to 1.7.1 as of
time of writing: `brew upgrade cocoapods`.

Change the Rover 2.x Cocoapods entries to their Rover Campaigns 3.0 equivalents.

For example, given a `Podfile` that looks something like the following:

```ruby
target 'MyApp' do
    ...
    # If you have an entry to bring in the entire SDK:
    pod 'Rover', '~> 2.4.0'

    # or, perhaps, you have specified individual modules instead:
    pod 'Rover/Core',          '~> 2.4.0'
    pod 'Rover/Bluetooth',     '~> 2.4.0'
    pod 'Rover/Ticketmaster',   '~> 2.4.0'
    pod 'Rover/AdSupport',     '~> 2.4.0'
    pod 'Rover/Telephony',     '~> 2.4.0'
end

# And, if you have a notification extension:
target 'NotificationService' do
    ...
    pod 'RoverAppExtensions', '~> 2.4.0'
end
```

The only change you will need to make is to change `Rover` to `RoverCampaigns`
(although not for the Notification Extension, if you have one), and bump the
version number to `3.0`:

```ruby
target 'MyApp' do
    ...
    # Again, in the case of the entire SDK:
    pod 'RoverCampaigns', '~> 3.0.0'

    # or, again, you have specified individual modules:
    pod 'RoverCampaigns/Core',          '~> 3.0.0'
    pod 'RoverCampaigns/Bluetooth',     '~> 3.0.0'
    pod 'RoverCampaigns/Ticketmaster',   '~> 3.0.0'
    pod 'RoverCampaigns/AdSupport',     '~> 3.0.0'
    pod 'RoverCampaigns/Telephony',     '~> 3.0.0'
end

# The Notification extension is not renamed, but you still need to bump
# the version number:
target 'NotificationService' do
    ...
    pod 'RoverAppExtensions', '~> 3.0.0'
end
```

Now you can update the pods from your shell:

    $ pod update

## Xcode 10.1 / Swift 4.2

Rover Campaigns supports Swift 5 out of the box.

However, if you are held back on an old version of Xcode (and thus the Swift
toolchain), perhaps because of a Ticketmaster dependency, then you need to
inform Cocoapods that you want it to install Rover in Swift 4.2 mode instead of
Swift 5 mode, otherwise you might get `SWIFT_VERSION '5.0' unsupported` errors.

In that case you should add the following directive to your Cocoapods `target`
blocks:

```ruby
target 'MyApp' do
    supports_swift_versions '4.2'
    ...
end
```

# Update References
