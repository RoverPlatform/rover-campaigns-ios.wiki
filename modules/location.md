---
title: RoverLocation
permalink: /v2/ios/modules/location/
layout: module
version: v2
category: ios
system_frameworks:
    - CoreLocation
    - UIKit
dependencies:
    - name: RoverFoundation
      url: /ios/modules/foundation/
    - name: RoverData
      url: /ios/modules/data/
---

# RoverLocation

The RoverLocation module is a wrapper around a [`CLLocationManager`](https://developer.apple.com/documentation/corelocation/cllocationmanager) that provides functionality for automatically tracking location-related events and maintaining the `CLLocationManager`'s list of monitored regions.

---

## Assembler

```swift
Rover.initialize(assemblers: [
    //...
    LocationAssembler()
])
```

---

## Services

The following services are defined in the RoverLocation module and are registered by the `LocationAssembler`:

* `RegionManager`
