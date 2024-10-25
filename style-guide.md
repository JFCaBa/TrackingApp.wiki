# Code Style Guide

## Swift Style Guidelines

### Naming

#### Types and Protocols
```swift
// Types start with capital letter
struct Trip { }
class LocationManager { }
enum TransportationMode { }

// Protocols typically end with 'able', 'ing' or 'Protocol'
protocol Trackable { }
protocol LocationTracking { }
protocol CoordinatorProtocol { }
```

#### Variables and Functions
```swift
// Variables and functions use camelCase
let maximumSpeed: Double
var currentLocation: CLLocation?

// Function names should be verbs
func startTracking()
func updateLocation(_ location: CLLocation)
func calculateDistance() -> Double
```

### Access Control
```swift
final class LocationService {
    // Public interface
    public func startUpdating()
    
    // Internal properties
    let manager = CLLocationManager()
    
    // Private implementation details
    private func setupManager()
    
    // File-private if needed
    fileprivate let constants = Constants()
}
```

### Documentation
```swift
/// Manages location updates and tracking states
final class LocationManager {
    /// Starts location updates with specified accuracy
    /// - Parameter accuracy: The desired accuracy level
    /// - Throws: LocationError if services are disabled
    func startUpdating(accuracy: CLLocationAccuracy) throws
}
```

## Project Organization

### File Structure
```
// One type per file
LocationManager.swift
LocationManagerDelegate.swift

// Extensions in separate files
LocationManager+Geofencing.swift
LocationManager+CoreData.swift
```

### Group Organization
```
Features/
  Map/
    Views/
    ViewModels/
    Models/
    Extensions/
```

## Coding Patterns

### Use of Self
- Explicit `self` in closures
- Implicit in methods
```swift
func updateLocation() {
    locationManager.requestLocation { [weak self] location in
        self?.handle(location)
    }
}
```

### Optionals
```swift
// Prefer optional binding
if let location = currentLocation {
    // Use location
}

// Avoid force unwrapping
// Bad: location!
// Good: guard let location = location else { return }
```

### Final Classes
```swift
// Mark classes as final by default
final class MapViewController: UIViewController

// Only remove final when inheritance is needed
class BaseViewController: UIViewController
```

## SwiftFormat Configuration
```
--allman false
--indent 4
--stripunusedargs unnamed-only
--header strip
--self insert-in-closures
--importgrouping testable-last
```

## Git Commit Messages
```
feat: add transportation mode detection
fix: resolve background tracking issue
docs: update readme
refactor: improve location management
test: add unit tests for trip calculation
```

## Testing Conventions
```swift
final class LocationManagerTests: XCTestCase {
    // Given/When/Then format
    func testLocationUpdate() {
        // Given
        let manager = LocationManager()
        
        // When
        manager.startUpdating()
        
        // Then
        XCTAssertTrue(manager.isUpdating)
    }
}
```
