---
title: Deep Links
permalink: /v2/ios/deep-links/
layout: guide
version: v2
category: ios
required_modules:
  - RoverFoundation
  - RoverData
  - RoverUI
tertiary_navigation:
  - name: Initialize Rover
    anchor: initialize-rover
  - name: Prepare Your App
    anchor: prepare-your-app
  - name: Handling Deep Links
    anchor: handling-deep-links

---

# Deep Links

Many of the resources in the Rover SDK can be navigated to via "deep link". A Rover deep link is comprised of a scheme, a path and optional parameters. An example of a Rover deep link that presents an experience might look like: <nobr><code>rv-myapp://presentExperience?campaignID=xxx</code></nobr>. 

In this example `rv-myapp` is the _scheme_, `presentExperience` is the _path_ and `campaignID=xxx` is a _parameter_. 

A list of all the deep links supported by each module can be found in the Modules section of the documentation.

---

## Initialize Rover

Each Rover account has a unique URL scheme that is used to construct Rover deep link URLs that map to _your_ application. You can find the URL scheme assigned to your Rover account in the [Rover Settings](https://app.rover.io/settings) app.

![Settings App]({{ "/assets/v2/ios/deep-links/settings-app.jpg" | absolute_url }})

The Rover SDK needs to know the URL scheme associated with your account. When you initialize Rover, set the `urlSchemes` property of the `UIAssembler` to include the URL scheme found in the Settings app.

```swift
Rover.initialize(assemblers: [
    FoundationAssembler(),
    DataAssembler(accountToken: "YOUR_SDK_TOKEN"),
    UIAssembler(urlSchemes: ["rv-myapp"]),
    ExperiencesAssembler(),
    NotificationsAssembler(),
    LocationAssembler(),
    DebugAssembler()
])
```

---

## Prepare Your App

In order for iOS to associate Rover deep link URLs with your app, you must add your Rover assigned URL scheme to your app's `info.plist` file.

Select your app's `info.plist` from the project navigator and click the plus (+) icon next to "Information Property List" to add a new property. Start typing "URL types" and press return (twice) when the proper suggestion is highlighted.

![info.plist]({{ "/assets/v2/ios/deep-links/info-plist.jpg" | absolute_url }})

Now click the triangle icon beside the "URL types" property you just created to expand the array. Click the same triangle icon next to "Item 0" to expose the "URL identifier" property. In the value column enter a unique name for your scheme. A suggested convention is to append "rover" to the reverse of your domain. E.g. "com.example.rover".

![url-identifier]({{ "/assets/v2/ios/deep-links/url-identifier.jpg" | absolute_url }})

Next click the plus (+) icon next to the "Item 0" row to add a new property to it and name it "URL Schemes".

![URL Schemes]({{ "/assets/v2/ios/deep-links/url-schemes.jpg" | absolute_url }})

Finally, click the triangle icon beside the "URL Schemes" property you just created to expose the "Item 0" row in the array and paste the value of the URL scheme assigned to your Rover account that you found in the Rover Settings app.

![rv-myapp]({{ "/assets/v2/ios/deep-links/rv-myapp.jpg" | absolute_url }})

----

## Handling Deep Links

When a user taps a link with a URL scheme associated with your app, it calls the [`application(_:open:options:)`](https://developer.apple.com/documentation/uikit/uiapplication/openurloptionskey) method on your app delegate. Rover's `Router` service can handle the URL by delegating to the appropriate Rover module. In order to facilitate this, you need to resolve the `Router` service and call its `handle(_:)` method from within your app delegate's `application(_:open:options:)` method.

```swift

func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
    return Rover.shared?.resolve(Router.self)?.handle(url) ?? false
}
```
