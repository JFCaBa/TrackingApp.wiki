# Location Tracking

## Overview
The location tracking system provides continuous user location monitoring with optimized battery usage and accuracy.

## Core Components

### AppLocationManager
- Singleton service managing location updates
- Handles permission states
- Manages tracking sessions
- Optimizes battery usage

### LocationPermissionChecker
- Handles permission requests
- Monitors authorization changes
- Provides permission state

### GeofencingService
- Detects trip start/end
- Manages geofence regions
- Handles parking detection

## Configuration

### Location Accuracy
```swift
// High accuracy for active tracking
locationManager.desiredAccuracy = kCLLocationAccuracyBest

// Battery efficient for background
locationManager.desiredAccuracy = kCLLocationAccuracyNearestTenMeters
```

### Background Modes
```swift
locationManager.allowsBackgroundLocationUpdates = true
locationManager.showsBackgroundLocationIndicator = true
```

### Distance Filters
```swift
// Update distance threshold
locationManager.distanceFilter = 10 // meters

// Significant location changes
locationManager.startMonitoringSignificantLocationChanges()
```

## Battery Optimization

### Adaptive Updates
```swift
// Check charging state
if UIDevice.current.batteryState == .charging {
    // Use highest accuracy
} else {
    // Use battery-efficient settings
}
```

### Background Handling
```swift
// Background task management
private func beginBackgroundTask()
private func endBackgroundTask()
```

## State Management

### Tracking States
```swift
@Published private(set) var isTracking: Bool
@Published private(set) var currentLocation: CLLocation?
```

### Authorization States
```swift
@Published private(set) var authorizationStatus: CLAuthorizationStatus
```

## Trip Detection

### Start Detection
- Speed threshold
- Movement patterns
- Geofence exits

### End Detection
- Parking detection
- Extended stops
- Geofence entries

## Data Flow
```
Location Update → Filter/Process → Store → Notify
```

## Error Handling
```swift
enum LocationError: Error {
    case servicesDisabled
    case permissionDenied
    case accuracyTooLow
}
```

## Testing
```swift
// Mock locations
let mockLocation = CLLocation(
    coordinate: CLLocationCoordinate2D(
        latitude: 37.3317,
        longitude: -122.0325
    ),
    altitude: 0,
    horizontalAccuracy: 5,
    verticalAccuracy: 5,
    timestamp: Date()
)
```
