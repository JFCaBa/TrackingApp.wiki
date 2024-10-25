# MVVM-C Architecture Documentation

## Overview
Our implementation of MVVM-C (Model-View-ViewModel + Coordinator) architecture provides a clean separation of concerns with coordinated navigation.

## Core Components

### Coordinator
```swift
protocol Coordinator: AnyObject {
    func start()
}

class AppCoordinator: Coordinator {
    private let window: UIWindow
    private var childCoordinators: [Coordinator]
    
    func start() {
        // Setup initial flow
    }
}
```

### ViewModel
```swift
class MapViewModel {
    // Published properties for state
    @Published private(set) var state: LoadingState<Data>
    
    // Services
    private let locationService: LocationService
    
    // User actions
    func handleUserAction() {
        // Process and update state
    }
}
```

### View Controllers
```swift
class MapViewController: UIViewController {
    private let viewModel: MapViewModel
    private var cancellables = Set<AnyCancellable>()
    
    // Bindings
    private func setupBindings() {
        viewModel.$state
            .receive(on: DispatchQueue.main)
            .sink { [weak self] state in
                self?.updateUI(with: state)
            }
            .store(in: &cancellables)
    }
}
```

## Navigation Flow

### Coordinator Hierarchy
```
AppCoordinator
├── MapCoordinator
├── TripsCoordinator
└── StatisticsCoordinator
```

### Navigation Methods
```swift
class TripsCoordinator {
    private let navigationController: UINavigationController
    
    func showTripDetails(_ trip: Trip) {
        let viewModel = TripDetailViewModel(trip: trip)
        let viewController = TripDetailViewController(viewModel: viewModel)
        navigationController.pushViewController(viewController, animated: true)
    }
}
```

## Data Flow

### Unidirectional Data Flow
```
User Action → View → ViewModel → Model → ViewModel → View
```

### State Management
```swift
enum LoadingState<T> {
    case loading
    case loaded(T)
    case empty
    case error(Error)
}
```

## Dependency Injection

### View Controller Creation
```swift
func createViewController() -> UIViewController {
    let service = LocationService()
    let viewModel = MapViewModel(service: service)
    return MapViewController(viewModel: viewModel)
}
```

## Testing

### ViewModel Tests
```swift
class MapViewModelTests: XCTestCase {
    var viewModel: MapViewModel!
    var mockService: MockLocationService!
    
    func testLocationUpdate() {
        // Given
        let location = CLLocation()
        
        // When
        viewModel.updateLocation(location)
        
        // Then
        XCTAssertEqual(viewModel.currentLocation, location)
    }
}
```

### Coordinator Tests
```swift
class AppCoordinatorTests: XCTestCase {
    var coordinator: AppCoordinator!
    var mockWindow: UIWindow!
    
    func testInitialFlow() {
        coordinator.start()
        XCTAssertNotNil(mockWindow.rootViewController)
    }
}
```
