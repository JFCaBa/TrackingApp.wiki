# Combine Integration

## Overview
Our app uses Combine for reactive programming, handling asynchronous events, and data binding.

## Key Publishers

### Location Updates
```swift
class AppLocationManager {
    @Published private(set) var currentLocation: CLLocation?
    @Published private(set) var currentSpeed: Double
    @Published var isTracking = false
}
```

### Transportation Mode
```swift
class TransportationModeService {
    @Published private(set) var currentMode: TransportationMode
    
    private var cancellables = Set<AnyCancellable>()
}
```

## View Model Bindings

### State Management
```swift
final class MapViewModel {
    @Published private(set) var state: LoadingState<Data>
    
    private var cancellables = Set<AnyCancellable>()
    
    init() {
        setupSubscriptions()
    }
    
    private func setupSubscriptions() {
        NotificationCenter.default.publisher(for: .locationDidUpdate)
            .compactMap { $0.object as? CLLocation }
            .sink { [weak self] location in
                self?.handleLocationUpdate(location)
            }
            .store(in: &cancellables)
    }
}
```

## Custom Publishers

### Location Permission
```swift
extension LocationPermissionChecker {
    var authorizationPublisher: AnyPublisher<CLAuthorizationStatus, Never> {
        NotificationCenter.default.publisher(
            for: .locationPermissionChanged
        )
        .compactMap { $0.object as? CLAuthorizationStatus }
        .eraseToAnyPublisher()
    }
}
```

## Error Handling

### Error Types
```swift
enum AppError: Error {
    case locationError(LocationError)
    case dataError(CoreDataError)
    case networkError(NetworkError)
}
```

### Error Handling Pipeline
```swift
somePublisher
    .mapError { error -> AppError in
        // Convert to AppError
    }
    .catch { error -> AnyPublisher<Success, Never> in
        // Handle error
    }
    .receive(on: DispatchQueue.main)
```

## Testing

### Publisher Testing
```swift
class CombineTests: XCTestCase {
    var cancellables: Set<AnyCancellable>!
    
    func testLocationUpdates() {
        let expectation = expectation(description: "Location Update")
        
        locationManager.$currentLocation
            .dropFirst()
            .sink { location in
                XCTAssertNotNil(location)
                expectation.fulfill()
            }
            .store(in: &cancellables)
            
        wait(for: [expectation], timeout: 1.0)
    }
}
```
