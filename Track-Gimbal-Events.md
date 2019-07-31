
# Sending Gimbal Events to Rover


If you're using Gimbal for location related updates you can track the reception of these events with Rover Campaigns. These events can then be used to trigger Rover related events such as sending a push notification that launches an experience. An example of tracking a Gimbal Visit Started event is shown below. The same logic can be applied for other Gimbal events.

***

In your app initialization logic in your AppDelegate, perhaps in `didFinishLaunchingWithOptions`:

```swift
let placeManager = GMBLPlaceManager()
placeManager.delegate = self
self.gimbalPlaceManager = placeManager
GMBLPlaceManager.startMonitoring()
        
return true
```

And implement the Gimbal location manager delegate conformance:

```swift
extension AppDelegate : GMBLPlaceManagerDelegate {
    func placeManager(_ manager: GMBLPlaceManager!, didBegin visit: GMBLVisit!) {
        let attributes: [String: Any] = [
            "arrivalDate": Int(visit.arrivalDate.timeIntervalSince1970 * 1000),
            "departureDate": Int(visit.departureDate.timeIntervalSince1970 * 1000),
            "dwellTime": Int(visit.dwellTime * 1000),
            "place": ["name": visit.place.name, "identifier": visit.place.identifier],
            "visitID": visit.visitID ?? "null"
        ]
        let roverEvent = EventInfo(name: "Visit Started", namespace: "gimbal", attributes: Attributes(rawValue: attributes), timestamp: nil)
        RoverCampaigns.shared!.resolve(EventQueue.self)!.addEvent(roverEvent)

    }
}
```