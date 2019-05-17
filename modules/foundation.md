---
title: RoverFoundation
permalink: /v2/ios/modules/foundation/
layout: module
version: v2
category: ios
system_frameworks:
    - Foundation
---

# RoverFoundation

The RoverFoundation module contains common services, types and utilities used by the other Rover modules. The Rover dependency injection framework and the shared Rover instance are defined in the RoverFoundation module. Every other module depends on RoverFoundation.

---

## Assembler

```swift
Rover.initialize(assemblers: [
    FoundationAssembler()
])
```

---

## Services

The following services are defined in the RoverFoundation module and are registered by the `FoundationAssembler`:

* `Dispatcher`
