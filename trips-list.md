# Trips List Screen

## Overview
The Trips list screen displays all recorded trips in chronological order with detailed information for each trip.

## Components

### Screen Layout
```
TripsViewController
├── Navigation Bar
│   ├── Title ("Trips")
│   └── Sorting Button (optional)
├── TableView
│   └── TripCell
└── Empty State View
```

### Cell Design
```
TripCell
├── Container View (rounded corners)
├── Date Section
│   ├── Calendar Icon
│   ├── Date Label
│   └── Time Label
├── Mode Section
│   ├── Mode Icon
│   └── Mode Label
├── Stats Section
│   ├── Distance
│   │   ├── Icon
│   │   └── Value
│   └── Speed
│       ├── Icon
│       └── Value
└── Duration Label
```

## Features

### Trip List
```swift
private let tableView: UITableView = {
    let table = UITableView()
    table.register(TripCell.self, forCellReuseIdentifier: "TripCell")
    table.rowHeight = UITableView.automaticDimension
    table.estimatedRowHeight = 88
    table.separatorStyle = .none
    table.backgroundColor = .systemBackground
    return table
}()
```

### Empty State
```swift
private let emptyStateView: EmptyStateView = {
    let view = EmptyStateView()
    view.configure(
        image: UIImage(systemName: "car.fill"),
        title: "No Trips Yet",
        message: "Your recorded trips will appear here!"
    )
    return view
}()
```

### State Management
```swift
enum TripsState {
    case loading
    case loaded([Trip])
    case empty
    case error(Error)
}
```

## Layout

### Main Layout
```swift
NSLayoutConstraint.activate([
    tableView.topAnchor.constraint(equalTo: view.topAnchor),
    tableView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
    tableView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
    tableView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
    
    emptyStateView.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    emptyStateView.centerYAnchor.constraint(equalTo: view.centerYAnchor)
])
```

### Cell Layout
```swift
// TripCell constraints
NSLayoutConstraint.activate([
    containerView.topAnchor.constraint(equalTo: contentView.topAnchor, constant: 8),
    containerView.leadingAnchor.constraint(equalTo: contentView.leadingAnchor, constant: 16),
    containerView.trailingAnchor.constraint(equalTo: contentView.trailingAnchor, constant: -16),
    containerView.bottomAnchor.constraint(equalTo: contentView.bottomAnchor, constant: -8),
    
    dateStack.topAnchor.constraint(equalTo: containerView.topAnchor, constant: 12),
    dateStack.leadingAnchor.constraint(equalTo: containerView.leadingAnchor, constant: 12),
    
    modeStack.topAnchor.constraint(equalTo: dateStack.bottomAnchor, constant: 8),
    modeStack.leadingAnchor.constraint(equalTo: containerView.leadingAnchor, constant: 12),
    
    statsStack.topAnchor.constraint(equalTo: modeStack.bottomAnchor, constant: 12)
])
```

## Interactions

### Cell Selection
```swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    tableView.deselectRow(at: indexPath, animated: true)
    
    guard case .loaded(let trips) = viewModel.state else { return }
    let trip = trips[indexPath.row]
    coordinator?.showTripDetails(for: trip)
}
```

### Swipe Actions
```swift
func tableView(_ tableView: UITableView, trailingSwipeActionsConfigurationForRowAt indexPath: IndexPath) -> UISwipeActionsConfiguration? {
    let deleteAction = UIContextualAction(style: .destructive, title: "Delete") { [weak self] _, _, completion in
        guard case .loaded(let trips) = self?.viewModel.state else {
            completion(false)
            return
        }
        
        self?.viewModel.deleteTrip(trips[indexPath.row])
        completion(true)
    }
    
    deleteAction.image = UIImage(systemName: "trash")
    return UISwipeActionsConfiguration(actions: [deleteAction])
}
```

## Data Display

### Trip Cell Configuration
```swift
func configure(with trip: Trip) {
    // Date formatting
    dateLabel.text = dateFormatter.string(from: trip.startDate)
    timeLabel.text = timeFormatter.string(from: trip.startDate)
    
    // Distance
    let distance = trip.distance / 1000 // Convert to kilometers
    distanceLabel.text = String(format: "%.1f km", distance)
    
    // Speed
    speedLabel.text = String(format: "%.0f km/h avg", trip.averageSpeed)
    
    // Duration
    let duration = trip.endDate?.timeIntervalSince(trip.startDate) ?? 0
    durationLabel.text = formatDuration(duration)
    
    // Transportation mode
    modeImageView.image = UIImage(systemName: trip.transportationMode.icon)
    modeImageView.tintColor = trip.transportationMode.color
    modeLabel.text = trip.transportationMode.displayName
}
```

## State Handling

### Loading State
```swift
private func showLoadingView() {
    loadingView.startAnimating()
    loadingView.isHidden = false
    emptyStateView.isHidden = true
    tableView.isHidden = true
}
```

### Error Handling
```swift
private func showError(_ error: Error) {
    let alert = UIAlertController(
        title: "Error",
        message: error.localizedDescription,
        preferredStyle: .alert
    )
    
    alert.addAction(UIAlertAction(title: "Retry", style: .default) { [weak self] _ in
        self?.viewModel.loadTrips()
    })
    
    alert.addAction(UIAlertAction(title: "OK", style: .cancel))
    present(alert, animated: true)
}
```

## Testing

### UI Tests
```swift
final class TripListTests: XCTestCase {
    func testEmptyState() {
        let emptyMessage = app.staticTexts["No Trips Yet"]
        XCTAssertTrue(emptyMessage.exists)
    }
    
    func testTripCell() {
        let cell = app.cells["TripCell"].firstMatch
        XCTAssertTrue(cell.exists)
        
        let distance = cell.staticTexts["DistanceLabel"]
        XCTAssertTrue(distance.exists)
    }
}
```

### Unit Tests
```swift
final class TripsViewModelTests: XCTestCase {
    func testLoadTrips() {
        let expectation = expectation(description: "Load Trips")
        
        viewModel.$state
            .dropFirst()
            .sink { state in
                if case .loaded(let trips) = state {
                    XCTAssertFalse(trips.isEmpty)
                    expectation.fulfill()
                }
            }
            .store(in: &cancellables)
        
        viewModel.loadTrips()
        wait(for: [expectation], timeout: 1.0)
    }
}
```