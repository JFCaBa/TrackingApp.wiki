# Map Screen

## Overview
The Map screen is the primary interface for real-time trip tracking and location visualization.

## Components

### Screen Layout
```
MapViewController
├── MapView (MKMapView)
├── SpeedView
│   ├── Speed Label
│   └── Unit Label
├── TrackingButton
├── TransportationModeLabel
└── LocationButton
```

### Visual Design
- Full-screen map
- Floating speed indicator (top-left)
- Mode label (bottom-left)
- Location button (bottom-right)
- Dark mode compatible
- Native iOS map styling

## Features

### Real-Time Updates
- Current location tracking
- Speed monitoring
- Transportation mode detection
- Route drawing
- Map auto-follow

### Speed Display
```swift
private let speedView = SpeedView()

func updateSpeed(_ speed: Double) {
    speedView.updateSpeed(speed)  // km/h
}
```

### Transportation Mode
```swift
private let modeLabel = PaddedLabel()

func updateMode(_ mode: TransportationMode) {
    modeLabel.text = mode.displayName
    modeLabel.backgroundColor = mode.color
}
```

### Map Controls
```swift
private let userTrackingButton: MKUserTrackingButton = {
    let button = MKUserTrackingButton(mapView: mapView)
    button.translatesAutoresizingMaskIntoConstraints = false
    return button
}()
```

## Layout

### Constraints
```swift
NSLayoutConstraint.activate([
    mapView.topAnchor.constraint(equalTo: view.topAnchor),
    mapView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
    mapView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
    mapView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
    
    speedView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 16),
    speedView.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16),
    speedView.widthAnchor.constraint(equalToConstant: 100),
    speedView.heightAnchor.constraint(equalToConstant: 100),
    
    modeLabel.bottomAnchor.constraint(equalTo: userTrackingButton.bottomAnchor),
    modeLabel.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16),
    
    userTrackingButton.bottomAnchor.constraint(equalTo: view.bottomAnchor, constant: -100),
    userTrackingButton.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -16)
])
```

## Interactions

### Map Gestures
- Pan to move
- Pinch to zoom
- Double tap to zoom in
- Two finger tap to zoom out

### Location Button
- Centers map on user location
- Shows heading when available
- Toggles tracking modes

### Mode Label
- Shows current transportation mode
- Updates color based on mode
- Animates transitions

## State Management

### View States
```swift
enum MapViewState {
    case loading
    case tracking
    case stationary
    case error(Error)
}
```

### Location Authorization
```swift
func handleLocationAuthorizationChange(_ status: CLAuthorizationStatus) {
    switch status {
    case .authorizedWhenInUse:
        showBackgroundPermissionAlert()
    case .denied, .restricted:
        showPermissionDeniedAlert()
    default:
        break
    }
}
```

## Performance

### Map Optimization
```swift
func configureMapView() {
    mapView.pointOfInterestFilter = .excludingAll
    mapView.showsTraffic = false
    mapView.showsBuildings = false
}
```

### Location Updates
```swift
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    guard let location = locations.last else { return }
    
    // Update user location
    mapView.setCenter(location.coordinate, animated: true)
    
    // Update speed
    updateSpeed(location.speed * 3.6) // Convert m/s to km/h
}
```

## Testing

### UI Tests
```swift
func testMapInteractions() {
    let speedView = app.otherElements["SpeedView"]
    XCTAssertTrue(speedView.exists)
    
    let modeLabel = app.staticTexts["TransportationModeLabel"]
    XCTAssertTrue(modeLabel.exists)
    
    let trackingButton = app.buttons["UserTrackingButton"]
    XCTAssertTrue(trackingButton.exists)
}
```

### Screenshot Tests
```swift
func verifyMapLayout() {
    let mapView = app.otherElements["MapView"]
    let screenshot = mapView.screenshot()
    verifySnapshot(matching: screenshot, as: .image)
}
```
