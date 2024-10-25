# Notification System

## Custom Notifications

### Notification Names
```swift
extension Notification.Name {
    static let locationDidUpdate = Notification.Name("locationDidUpdate")
    static let transportationModeDidChange = Notification.Name("transportationModeDidChange")
    static let tripDidStart = Notification.Name("tripDidStart")
    static let tripDidEnd = Notification.Name("tripDidEnd")
}
```

## Posting Notifications

### Location Updates
```swift
NotificationCenter.default.post(
    name: .locationDidUpdate,
    object: location,
    userInfo: [
        "speed": speed,
        "timestamp": timestamp
    ]
)
```

### Mode Changes
```swift
NotificationCenter.default.post(
    name: .transportationModeDidChange,
    object: newMode
)
```

## Observing Notifications

### Using Combine
```swift
NotificationCenter.default.publisher(for: .locationDidUpdate)
    .compactMap { $0.object as? CLLocation }
    .sink { [weak self] location in
        self?.handleLocationUpdate(location)
    }
    .store(in: &cancellables)
```

### Traditional Observer
```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(handleModeChange(_:)),
    name: .transportationModeDidChange,
    object: nil
)
```

## Testing

### Notification Tests
```swift
class NotificationTests: XCTestCase {
    func testLocationNotification() {
        let expectation = expectation(description: "Location Notification")
        
        let observer = NotificationCenter.default.addObserver(
            forName: .locationDidUpdate,
            object: nil,
            queue: .main
        ) { notification in
            XCTAssertNotNil(notification.object as? CLLocation)
            expectation.fulfill()
        }
        
        // Post test notification
        wait(for: [expectation], timeout: 1.0)
        
        NotificationCenter.default.removeObserver(observer)
    }
}
```
