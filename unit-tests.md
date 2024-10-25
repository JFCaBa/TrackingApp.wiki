# Unit Tests Guide

## Test Structure

### Test Class Template
```swift
final class MapViewModelTests: XCTestCase {
    // MARK: - Properties
    private var sut: MapViewModel!
    private var mockLocationService: MockLocationService!
    private var cancellables: Set<AnyCancellable>!
    
    // MARK: - Setup
    override func setUp() {
        super.setUp()
        mockLocationService = MockLocationService()
        sut = MapViewModel(locationService: mockLocationService)
        cancellables = []
    }
    
    override func tearDown() {
        sut = nil
        mockLocationService = nil
        cancellables = nil
        super.tearDown()
    }
}
```

## Mock Objects

### Location Service Mock
```swift
final class MockLocationService: LocationServicing {
    var currentLocation: CLLocation?
    var isTracking = false
    private let locationSubject = PassthroughSubject<CLLocation, Never>()
    
    func startUpdatingLocation() {
        isTracking = true
    }
    
    func stopUpdatingLocation() {
        isTracking = false
    }
    
    func simulateLocationUpdate(_ location: CLLocation) {
        currentLocation = location
        locationSubject.send(location)
    }
}
```

## Test Cases

### ViewModel Tests
```swift
func testLocationUpdate() {
    // Given
    let expectation = expectation(description: "Location Update")
    let location = CLLocation(latitude: 37.3317, longitude: -122.0325)
    
    // When
    sut.$currentLocation
        .dropFirst()
        .sink { receivedLocation in
            // Then
            XCTAssertEqual(receivedLocation?.coordinate.latitude, location.coordinate.latitude, accuracy: 0.0001)
            XCTAssertEqual(receivedLocation?.coordinate.longitude, location.coordinate.longitude, accuracy: 0.0001)
            expectation.fulfill()
        }
        .store(in: &cancellables)
    
    mockLocationService.simulateLocationUpdate(location)
    
    wait(for: [expectation], timeout: 1.0)
}
```

### Transportation Mode Tests
```swift
func testTransportationModeDetection() {
    // Given
    let speeds: [(speed: Double, expectedMode: TransportationMode)] = [
        (5.0, .walking),
        (15.0, .cycling),
        (40.0, .automotive)
    ]
    
    // When/Then
    speeds.forEach { speed, expectedMode in
        let detectedMode = TransportationMode.detect(speed: speed)
        XCTAssertEqual(detectedMode, expectedMode)
    }
}
```

## Performance Tests

### Time Measurements
```swift
func testTripCalculationPerformance() {
    measure {
        // Given
        let trip = createMockTrip()
        
        // When
        let stats = trip.calculateStatistics()
        
        // Then
        XCTAssertNotNil(stats)
    }
}
```

## Async Testing

### Combine Publishers
```swift
func testAsyncLocationUpdates() async {
    // Given
    let location = CLLocation(latitude: 37.3317, longitude: -122.0325)
    
    // When
    let receivedLocation = try? await sut.$currentLocation
        .dropFirst()
        .first(where: { $0 != nil })
    
    mockLocationService.simulateLocationUpdate(location)
    
    // Then
    XCTAssertEqual(receivedLocation?.coordinate.latitude, location.coordinate.latitude, accuracy: 0.0001)
}
```

## CoreData Tests

### In-Memory Store
```swift
final class CoreDataTests: XCTestCase {
    var container: NSPersistentContainer!
    var context: NSManagedObjectContext!
    
    override func setUp() {
        super.setUp()
        container = NSPersistentContainer(name: "TrackingApp")
        let description = NSPersistentStoreDescription()
        description.type = NSInMemoryStoreType
        container.persistentStoreDescriptions = [description]
        
        container.loadPersistentStores { _, error in
            XCTAssertNil(error)
        }
        
        context = container.viewContext
    }
}
```

## Test Helpers

### Location Generator
```swift
struct LocationGenerator {
    static func generateLocations(count: Int) -> [CLLocation] {
        var locations: [CLLocation] = []
        let startCoordinate = CLLocationCoordinate2D(latitude: 37.3317, longitude: -122.0325)
        
        for i in 0..<count {
            let location = CLLocation(
                coordinate: CLLocationCoordinate2D(
                    latitude: startCoordinate.latitude + Double(i) * 0.001,
                    longitude: startCoordinate.longitude + Double(i) * 0.001
                ),
                altitude: 0,
                horizontalAccuracy: 5,
                verticalAccuracy: 5,
                timestamp: Date().addingTimeInterval(Double(i) * 60)
            )
            locations.append(location)
        }
        
        return locations
    }
}
```

## Test Coverage

### Coverage Targets
```swift
// Minimum coverage requirements
class: 85%
method: 90%
line: 85%
```

### Coverage Report Generation
```bash
xcodebuild test \
  -scheme TrackingApp \
  -destination 'platform=iOS Simulator,name=iPhone 14' \
  -enableCodeCoverage YES \
  -resultBundlePath TestResults.xcresult
```
