Rover Campaigns allows you to track custom Events & Screens, which enables use
of Campaigns' marketing automation and analytics features.

## Tracking Custom Events

You can track events with the EventQueue's `addEvent()` method.  Use these for
discrete, transactional situations.
```swift
RoverCampaigns.shared?.resolve(EventQueue.self)?.addEvent(
    EventInfo(
        name: "Beer Purchased",
        // You can specify a free-form dictionary here with simple types, such as Strings and Ints.
        attributes: ["Beer Brand": "Duff"]
    )
)
```

## Tracking Custom Screens

You can track impressions of screens with EventQueue's `trackScreenViewed()`
method, along with some metadata.

```swift
RoverCampaigns.shared?.resolve(EventQueue.self)?.trackScreenViewed(
    // A human-readable, but fairly static, name for the screen. It may
    // express the screen's position in the hierarchy.
    screenName: "View Post",
    // The ID (of your own format) for the content being displayed by this
    // screen, if applicable.  For example, the ID of a blog post.
    contentID: "42",
    // The name of the content being displayed by this screen, if
    // applicable. For example, a blog post title.
    contentName: "The Big Game"
)
```
