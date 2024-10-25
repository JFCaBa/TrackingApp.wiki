# Architecture Overview

## MVVM-C Architecture

### Core Components
```
MVVM-C
├── Model (Data & Business Logic)
├── View (UI Components)
├── ViewModel (State & UI Logic)
└── Coordinator (Navigation & Flow)
```

## App Structure

### Coordinators Layer
```
Coordinators
├── AppCoordinator (Root)
├── MapCoordinator
├── TripsCoordinator
└── StatisticsCoordinator
```

- Manages navigation flow
- Handles dependency injection
- Creates and configures ViewControllers
- Maintains navigation stack

### Features Layer
```
Features
├── Map
│   ├── MapViewController
│   ├── MapViewModel
│   ├── SpeedView
│   └── TransportationModeLabel
├── Trips
│   ├── TripsViewController
│   ├── TripsViewModel
│   ├── TripCell
│   └── TripMapViewController
└── Statistics
    ├── StatisticsViewController
    ├── StatisticsViewModel
    └── StatComponents
```

### Services Layer
```
Services
├── Location
│   ├── AppLocationManager
│   ├── LocationPermissionChecker
│   └── GeofencingService
├── Transportation
│   └── TransportationModeDetectionService
└── Data
    ├── CoreDataManager
    └── Entities
```

## Data Flow

### Unidirectional Data Flow
```
User Action → ViewController → ViewModel → Services → CoreData
     ↑                                                  |
     └──────────────── State Updates ─────────────────-┘
```

### Reactive Updates
- Using Combine for data binding
- @Published properties for state
- NotificationCenter for system events

## Key Design Patterns

### Singleton Services
- CoreDataManager
- AppLocationManager
- TransportationModeDetectionService

### Delegates & Protocols
- Coordinator protocol
- Location delegate patterns
- Table/Collection delegates

### Observer Pattern
- Combine publishers
- NotificationCenter observers
- State observations

## Thread Management
```
Main Thread
├── UI Updates
└── ViewController lifecycle

Background Threads
├── Location updates
├── CoreData operations
└── Transportation mode detection
```

## State Management

### LoadingState Enum
```swift
enum LoadingState<T> {
    case loading
    case loaded(T)
    case empty
    case error(Error)
}
```

### ViewModels
- Maintain UI state
- Handle business logic
- Manage data operations

## Error Handling
```
Error Management
├── User-facing errors
├── System logging
└── Debug information
```

## Dependencies

### System Frameworks
- CoreLocation
- CoreData
- CoreMotion
- MapKit
- Combine

## Testing Architecture
```
Tests
├── Unit Tests
│   ├── ViewModels
│   ├── Services
│   └── Coordinators
├── Integration Tests
│   └── CoreData
└── UI Tests
    └── User Flows
```
