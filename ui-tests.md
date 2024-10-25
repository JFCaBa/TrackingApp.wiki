# UI Tests

## Test Structure

### Base Test Class
```swift
class BaseUITests: XCTestCase {
    var app: XCUIApplication!
    
    override func setUp() {
        super.setUp()
        continueAfterFailure = false
        app = XCUIApplication()
        app.launch()
    }
}
```

## Screen Tests

### Map Screen Tests
```swift
final class MapScreenTests: BaseUITests {
    func testSpeedDisplay() {
        let speedView = app.otherElements["SpeedView"]
        XCTAssertTrue(speedView.exists)
        
        // Verify initial state
        let speedLabel = speedView.staticTexts["SpeedLabel"]
        XCTAssertEqual(speedLabel.label, "0")
    }
    
    func testTransportationModeLabel() {
        let modeLabel = app.staticTexts["TransportationModeLabel"]
        XCTAssertTrue(modeLabel.exists)
        
        // Verify initial state
        XCTAssertEqual(modeLabel.label, "Unknown")
    }
}
```

### Trip List Tests
```swift
final class TripListTests: BaseUITests {
    func testEmptyState() {
        let tripsList = app.tables["TripsList"]
        XCTAssertTrue(tripsList.exists)
        
        let emptyStateView = app.otherElements["EmptyStateView"]
        XCTAssertTrue(emptyStateView.exists)
    }
    
    func testTripSelection() {
        let tripsList = app.tables["TripsList"]
        let firstTrip = tripsList.cells.element(boundBy: 0)
        
        firstTrip.tap()
        
        let tripDetail = app.otherElements["TripDetailView"]
        XCTAssertTrue(tripDetail.exists)
    }
}
```

## Navigation Tests

### Tab Bar Navigation
```swift
func testTabBarNavigation() {
    // Map Tab
    let mapTab = app.tabBars.buttons["Map"]
    mapTab.tap()
    XCTAssertTrue(app.otherElements["MapView"].exists)
    
    // Trips Tab
    let tripsTab = app.tabBars.buttons["Trips"]
    tripsTab.tap()
    XCTAssertTrue(app.tables["TripsList"].exists)
    
    // Statistics Tab
    let statsTab = app.tabBars.buttons["Statistics"]
    statsTab.tap()
    XCTAssertTrue(app.scrollViews["StatisticsView"].exists)
}
```

## Test Helpers

### Screen Identifiers
```swift
enum AccessibilityIdentifier {
    static let mapView = "MapView"
    static let speedView = "SpeedView"
    static let tripsList = "TripsList"
    static let statisticsView = "StatisticsView"
    static let transportationModeLabel = "TransportationModeLabel"
}
```

### Common Actions
```swift
extension XCUIApplication {
    func navigateToTrips() {
        tabBars.buttons["Trips"].tap()
    }
    
    func navigateToStatistics() {
        tabBars.buttons["Statistics"].tap()
    }
    
    func navigateToMap() {
        tabBars.buttons["Map"].tap()
    }
}
```

## Screenshot Tests

### Screenshot Verification
```swift
func testMapScreenLayout() {
    let mapView = app.otherElements["MapView"]
    
    // Verify layout matches reference
    let screenshot = mapView.screenshot()
    let attachment = XCTAttachment(screenshot: screenshot)
    attachment.lifetime = .keepAlways
    add(attachment)
}
```

## Performance Tests

### Launch Time
```swift
func testLaunchPerformance() {
    measure(metrics: [XCTApplicationLaunchMetric()]) {
        XCUIApplication().launch()
    }
}
```

## Testing Different States

### Permission States
```swift
func testLocationPermissionDenied() {
    // Setup denied permission state
    let app = XCUIApplication()
    app.launchArguments = ["ui-testing", "location-denied"]
    app.launch()
    
    // Verify alert appears
    let alert = app.alerts["Location Access Required"]
    XCTAssertTrue(alert.exists)
}
```