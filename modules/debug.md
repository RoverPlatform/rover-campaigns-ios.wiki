---
title: RoverDebug
permalink: /v2/ios/modules/debug/
layout: module
version: v2
category: ios
system_frameworks:
    - UIKit
dependencies:
    - RoverFoundation
    - RoverData
    - RoverUI
---

# RoverDebug

The RoverDebug module adds a new `isTestDevice` boolean to each event that is tracked through the `EventQueue` and provides a view controller for managing its value.

---

## Assembler

```swift
Rover.initialize(assemblers: [
    //...
    DebugAssembler()
])
```

The `DebugAssembler` doesn't take any parameters.

---

## Services

The following services are defined in the RoverDebug module and are registered by the `DebugAssembler`:

* `TestDeviceManager`
