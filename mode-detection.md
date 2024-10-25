# Transportation Mode Detection

## Overview
The transportation mode detection system automatically identifies the user's current mode of transportation using motion and location data.

## Modes
```swift
enum TransportationMode {
    case walking    // 0-7 km/h
    case cycling    // 7-30 km/h
    case automotive // 25-200 km/h
    case unknown
}
```

## Detection Algorithm

### Speed-Based Detection
```swift
func detect(speed: Double) -> TransportationMode {
    let speedKmh = speed * 3.6 // m/s to km/h
    
    switch speedKmh {
    case 0..<7:    return .walking
    case 7..<30:   return .cycling
    case 25..200:    return .automotive
    default:       return .unknown
    }
}
```

### Confidence Scoring
```swift
class DetectionConfidence {
    // Base confidence from speed
    var speedConfidence: Double
    
    // Motion activity confidence
    var motionConfidence: Double
    
    // Historical pattern confidence
    var patternConfidence: Double
    
    // Combined confidence score
    var totalConfidence: Double {
        return (speedConfidence * 0.5) +
               (motionConfidence * 0.3) +
               (patternConfidence * 0.2)
    }
}
```

## Data Sources

### CoreMotion
- Walking
- Running
- Automotive
- Stationary
- Activity confidence

### Location
- Speed
- Course
- Accuracy
- Update frequency

### Historical
- Previous modes
- Usual patterns
- Time of day

## State Management

### Mode Updates
```swift
// Publisher for mode changes
@Published private(set) var currentMode: TransportationMode

// Notification for mode changes
NotificationCenter.default.post(
    name: .transportationModeDidChange,
    object: newMode
)
```

### Debouncing
- Prevent rapid mode switches
- Require minimum duration
- Confidence threshold

## Testing
```swift
func testModeDetection() {
    // Test walking speed
    XCTAssertEqual(
        TransportationMode.detect(speed: 5.0),
        .walking
    )
    
    // Test cycling speed
    XCTAssertEqual(
        TransportationMode.detect(speed: 15.0),
        .cycling
    )
    
    // Test driving speed
    XCTAssertEqual(
        TransportationMode.detect(speed: 50.0),
        .automotive
    )
}
```
