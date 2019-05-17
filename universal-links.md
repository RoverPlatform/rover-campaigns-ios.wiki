---
title: Universal Links
permalink: /v2/ios/universal-links/
layout: guide
version: v2
category: ios
required_modules:
  - RoverFoundation
  - RoverData
  - RoverUI
  - RoverExperiences
tertiary_navigation:
  - name: Initialize Rover
    anchor: initialize-rover
  - name: Prepare Your App
    anchor: prepare-your-app
  - name: Site Association
    anchor: site-association
  - name: Handling Universal Links
    anchor: handling-universal-links
---

# Universal Links

[Universal Links](https://developer.apple.com/ios/universal-links/) is a feature of iOS that allows seamless linking of content that can be accessed through both a browser and within your app. Rover supports Universal Links for presenting Experiences. 

An example of a universal Experience URL might look like <nobr><code>https://myapp.rover.io/my-great-experience</code></nobr>. When a user opens this URL on a mobile device it will present the Experience directly in your app. If the user doesn't have your app installed it will fall-back to viewing the web-based version of the Experience in the browser.

---

## Initialize Rover

Similar to the URL scheme used by <a href="{{ site.baseurl }}{% link v2/ios/deep-links.md %}">Deep Links</a>, each Rover account has a unique domain that is used to construct Rover universal links. You can find the domain assigned to your Rover account in the [Rover Settings](https://app.rover.io/settings) app next to the URL scheme.

![Settings App]({{ "/assets/v2/ios/universal-links/settings-app.jpg" | absolute_url }})

Also similar to Deep Links, the Rover SDK needs to know the domain associated with your account. When you initialize Rover, set the `associatedDomains` property of the `UIAssembler` to include the domain found in the Settings app.

```swift
Rover.initialize(assemblers: [
    FoundationAssembler(),
    DataAssembler(accountToken: "YOUR_SDK_TOKEN"),
    UIAssembler(associatedDomains: ["myapp.rover.io"], urlSchemes: ["rv-myapp"]),
    ExperiencesAssembler(),
    NotificationsAssembler(),
    LocationAssembler(),
    DebugAssembler()
])
```

---

## Prepare Your App

In order for the domain assigned to your Rover account to be associated with your app, you need to add the Associated Domains feature to your App ID and add your Rover domain to the list of associated domains in the entitlement. This can be done directly from within Xcode. Open your Xcode project or workspace and select your app from the Project Navigator. Then select your app's _target_ and the "Capabilities" tab.

![Xcode Capabilities Tab]({{ "/assets/v2/ios/universal-links/xcode-capabilities-tab.jpg" | absolute_url }})

Third from the top you will find the Associated Domains capability. Enable it and add your Rover domain prefixed with `applinks:` to the list of associated domains.

![applinks]({{ "/assets/v2/ios/universal-links/applinks.jpg" | absolute_url }})

---

## Site Association

Before iOS will open URLs with an associated domain, it needs to verify permssion from the domain owner. It does by checking for the presence of a special file named `apple-app-site-association` uploaded to the domain's web server. Rover will create this file for you and serve it at your associated domain but you need to provide your App ID Prefix and App Store ID which is used in the file's contents.

<p class="read-more">
    {% include icons/book.svg %}
    To learn more about site association read the <a href="https://developer.apple.com/library/archive/documentation/General/Conceptual/AppSearch/UniversalLinks.html?utm_source=revxblog">Support Universal Links</a> guide on Apple's Developer Center.
</p>

### App ID Prefix

To find your App ID Prefix, sign-in to the [Apple Developer Centre](https://developer.apple.com/account/) and click on "Certificates, Identifiers & Profiles".

![Developer Portal]({{ "/assets/v2/ios/universal-links/developer-portal.jpg" | absolute_url }})

Click on "App IDs" in the sidebar, and find your App ID in the list.

![App IDs]({{ "/assets/v2/ios/universal-links/app-ids.jpg" | absolute_url }})

Click on your App ID and you will see a value labelled "Prefix".

![Prefix]({{ "/assets/v2/ios/universal-links/prefix.jpg" | absolute_url }})

### App Store ID

To find your App Store ID visit the [iTunes Link Maker](https://linkmaker.itunes.apple.com/en-us). Select the appropriate country and change the media type to "iOS Apps". Now type the name of your app in the search field and submit.

![Link Maker]({{ "/assets/v2/ios/universal-links/link-maker.jpg" | absolute_url }})

In the results, click on your app and you will see a "Direct Link" on the bottom of the page. Your App Store ID is the nine-digit number in between `id` and `?mt`.

![App Store ID]({{ "/assets/v2/ios/universal-links/app-store-id.jpg" | absolute_url }})

### iOS Settings

Visit the [iOS Settings](https://app.rover.io/settings/ios) page of the Rover Settings app. Beside the "Universal Links" heading, click the plus (+) icon and enter your App ID Prefix and App Store ID.

![Enter Settings]({{ "/assets/v2/ios/universal-links/enter-settings.jpg" | absolute_url }})

<aside class="info">If you've already setup APNS, the Bundle Identifier field will be filled in for you. If not, you will need to fill that field in as well.</aside>

Save the form and verify the `apple-app-site-association` file is available in the `.well-known` directory of your Rover associated domain. 

Example: <nobr><a href="https://myapp.rover.io/.well-known/apple-app-site-association">https://myapp.rover.io/.well-known/apple-app-site-association</a></nobr>.

---

## Handling Universal Links

When a user taps a link with a domain that is associated with your app, iOS calls the [`application(_:continue:restorationHandler:)`](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1623072-application) method. The URL of the link that was tapped is contained within the `userActivity` argument. Rover's `Router` service can handle the `userActivity` by delegating to the appropriate Rover module. In order to facilitate this, you need to resolve the `Router` service and call its `handle(_:)` method from with your app delegate's `application(_:continue:restorationHandler:)` method.

```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
    return Rover.shared?.resolve(Router.self)?.handle(userActivity) ?? false
}
```

<aside class="important">Universal Links are notoriously difficult to test. iOS will only verify the associated domain when a "production" release of your app is installed. Until that happens your Rover domain will not be associated with your app and Universal Links will not function. TestFlight does count as a "production" release and deploying a build through TestFlight may be a viable workaround.</aside>
