# Development Setup

## System Requirements
- macOS 13.0 or later
- Xcode 14.0 or later
- iOS 15.0+ SDK
- Git

## Dependencies
No external dependencies are required as the app uses only native frameworks:
- CoreLocation
- CoreData
- CoreMotion
- MapKit
- Combine

## Getting Started

### 1. Repository Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/TrackingApp.git

# Navigate to project directory
cd TrackingApp

# Initialize Git LFS (if using)
git lfs install
```

### 2. Xcode Configuration
- Open `TrackingApp.xcodeproj`
- Select your team in Signing & Capabilities
- Enable required capabilities:
  - Background Modes
  - Location Updates
  - Background Processing

### 3. Required Entitlements
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>We need your location to track your trips</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Background location is used to automatically detect and record your trips</string>
```

### 4. Development Targets
- `TrackingApp` - Main application target
- `TrackingAppTests` - Unit tests
- `TrackingAppUITests` - UI tests

## Development Tips

### Location Testing
- Enable "Location Simulation" in Xcode
- Use GPX files in `TestData/Locations/`
- Available test routes:
  - `walking_route.gpx`
  - `cycling_route.gpx`
  - `driving_route.gpx`

### Debug Configuration
```swift
#if DEBUG
    // Debug logging enabled
    // Mock location services available
    // Test data generation enabled
#endif
```

### Test Data Generation
```swift
// Generate sample trips for testing
CoreDataManager.shared.generateTestData()
```

## Common Issues

### Location Permission Issues
1. Check Location Services in Settings
2. Verify background capability is enabled
3. Ensure proper usage descriptions in Info.plist

### CoreData Issues
1. Delete app and reinstall
2. Check CoreData model versions
3. Clear derived data:
```bash
rm -rf ~/Library/Developer/Xcode/DerivedData
```

## Git Workflow
1. Create feature branch from `develop`
2. Follow commit message convention:
```
feat: add trip detection
fix: resolve background tracking issue
docs: update readme
```
3. Submit PR to `develop`
4. Merge to `main` for releases

## Code Style
- Follow project style guide
- Run SwiftFormat before commits
- Use clear naming conventions
- Write unit tests for new features

## Testing
```bash
# Run unit tests
xcodebuild test -scheme TrackingApp -destination 'platform=iOS Simulator,name=iPhone 14'
```

## Tools
- Xcode debugger
- CoreData debug tools
- Location simulation
- Network Link Conditioner
- Instruments for profiling
