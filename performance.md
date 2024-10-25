# Performance Testing

## Launch Time Testing

### App Launch
```swift
final class LaunchPerformanceTests: XCTestCase {
    func testLaunchPerformance() {
        measure(metrics: [XCTApplicationLaunchMetric()]) {
            XCUIApplication().launch()
        }
    }
    
    func testColdLaunch() {
        // Set baseline: 2 seconds
        let metric = XCTClockMetric()
        measure(metrics: [metric]) {
            let app = XCUIApplication()
            app.terminate()
            app.launch()
        }
    }
}
```

## Memory Testing

### Memory Leaks
```swift
final class MemoryTests: XCTestCase {
    func testMemoryLeaksInMapScreen() {
        let app = XCUIApplication()
        app.launch()
        
        measure(metrics: [XCTMemoryMetric()]) {
            // Navigate to map and back multiple times
            for _ in 0..<10 {
                app.tabBars.buttons["Map"].tap()
                app.tabBars.buttons["Trips"].tap()
            }
        }
    }
}
```

## CPU Usage

### Location Updates
```swift
final class CPUPerformanceTests: XCTestCase {
    func testLocationUpdatesCPUUsage() {
        let app = XCUIApplication()
        app.launch()
        
        measure(metrics: [XCTCPUMetric()]) {
            // Simulate rapid location updates
            for _ in 0..<100 {
                NotificationCenter.default.post(
                    name: .locationDidUpdate,
                    object: CLLocation(
                        latitude: 37.3317,
                        longitude: -122.0325
                    )
                )
                RunLoop.current.run(until: Date().addingTimeInterval(0.1))
            }
        }
    }
}
```

## Core Data Performance

### Batch Operations
```swift
final class CoreDataPerformanceTests: XCTestCase {
    var coreDataStack: CoreDataTestStack!
    
    func testBatchInsertPerformance() {
        measure {
            // Insert 1000 locations
            for _ in 0..<1000 {
                let location = LocationEntity(context: coreDataStack.viewContext)
                location.latitude = Double.random(in: 37...38)
                location.longitude = Double.random(in: -122...(-121))
                location.timestamp = Date()
            }
            
            try? coreDataStack.viewContext.save()
        }
    }
    
    func testFetchPerformance() {
        measure {
            let request: NSFetchRequest<TripEntity> = TripEntity.fetchRequest()
            _ = try? coreDataStack.viewContext.fetch(request)
        }
    }
}
```

## UI Performance

### Scrolling
```swift
final class UIPerformanceTests: XCTestCase {
    func testTripsListScrolling() {
        let app = XCUIApplication()
        app.launch()
        
        let table = app.tables.firstMatch
        
        measure(metrics: [XCTOSSignpostMetric.scrollingAndDecelerationMetric]) {
            table.swipeUp(velocity: .fast)
            table.swipeDown(velocity: .fast)
        }
    }
}
```

## Battery Usage

### Background Operations
```swift
final class BatteryPerformanceTests: XCTestCase {
    func testBackgroundLocationBatteryImpact() {
        let metric = XCTCPUMetric()
        
        measure(metrics: [metric]) {
            let expectation = expectation(description: "Background Location")
            
            // Run background location updates for 5 minutes
            DispatchQueue.main.asyncAfter(deadline: .now() + 300) {
                expectation.fulfill()
            }
            
            wait(for: [expectation], timeout: 301)
        }
    }
}
```

## Network Performance

### Location Services
```swift
final class LocationPerformanceTests: XCTestCase {
    func testLocationAccuracyVsPerformance() {
        measure {
            let manager = CLLocationManager()
            manager.desiredAccuracy = kCLLocationAccuracyBest
            
            let expectation = expectation(description: "Location")
            
            // Measure time to get high accuracy location
            DispatchQueue.main.asyncAfter(deadline: .now() + 5) {
                expectation.fulfill()
            }
            
            wait(for: [expectation], timeout: 6)
        }
    }
}
```

## Custom Performance Metrics

### Trip Processing
```swift
final class TripProcessingTests: XCTestCase {
    func testTripCalculationPerformance() {
        let locations = generateTestLocations(count: 1000)
        
        measure {
            let trip = Trip(id: UUID(), startDate: Date(), locations: locations)
            _ = trip.calculateStatistics()
        }
    }
    
    func testTransportationModeDetection() {
        measure {
            for speed in stride(from: 0, through: 100, by: 0.1) {
                _ = TransportationMode.detect(speed: speed)
            }
        }
    }
}
```

## Baseline Requirements

```swift
extension XCTestCase {
    func assertPerformanceRequirements() {
        // Launch time < 2 seconds
        XCTAssertLessThan(
            XCTApplicationLaunchMetric().averageDuration,
            2.0
        )
        
        // Memory usage < 100MB
        XCTAssertLessThan(
            XCTMemoryMetric().averageMemoryIncrease,
            100_000_000
        )
        
        // CPU usage < 80%
        XCTAssertLessThan(
            XCTCPUMetric().averageCPUUsage,
            80.0
        )
    }
}
```

## Performance Testing Tools

### Instruments Profiling
```bash
xctrace record --template 'Time Profiler' --launch your-app-scheme

xctrace record --template 'Allocations' --launch your-app-scheme

xctrace record --template 'Energy Log' --launch your-app-scheme
```

### Command Line Testing
```bash
xcodebuild test \
  -scheme YourScheme \
  -destination 'platform=iOS Simulator,name=iPhone 14' \
  -only-testing:PerformanceTests
```