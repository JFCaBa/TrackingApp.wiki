# Statistics Dashboard

## Overview
The Statistics dashboard provides comprehensive analytics of user's trips with detailed breakdowns and visualizations.

## Components

### Screen Layout
```
StatisticsViewController
├── Navigation Bar
│   ├── Title ("Statistics")
│   └── Settings Menu
├── ScrollView
└── Content Stack
    ├── Overview Section
    │   ├── Total Trips Card
    │   ├── Total Distance Card
    │   ├── Average Speed Card
    │   └── Total Duration Card
    ├── Records Section
    │   ├── Longest Trip Card
    │   └── Fastest Trip Card
    └── By Mode Section
        ├── Walking Stats Card
        ├── Cycling Stats Card
        └── Automotive Stats Card
```

### Card Design
```
StatCard
├── Icon Container
│   └── SF Symbol Icon
├── Title Label
└── Value Label

TripStatCard
├── Header
│   ├── Icon
│   └── Title
└── Details
    ├── Date
    ├── Distance
    ├── Speed
    └── Duration
```

## Features

### Statistics Cards
```swift
private func addStatCard(title: String, value: String, icon: String, color: UIColor) {
    let card = StatCardView()
    card.configure(
        title: title,
        value: value,
        iconName: icon,
        color: color
    )
    statsStackView.addArrangedSubview(card)
}
```

### Section Headers
```swift
private func addSectionHeader(_ title: String) {
    let headerView = createSectionHeaderView(title)
    statsStackView.addArrangedSubview(headerView)
}
```

### Transportation Mode Stats
```swift
private func addModeStatistics(_ modeStats: [ModeStatistics]) {
    let modeStackView = UIStackView()
    modeStackView.axis = .vertical
    modeStackView.spacing = 16
    
    modeStats.forEach { stat in
        let card = StatCardView()
        card.configure(
            title: "\(stat.mode.displayName) Trips",
            value: """
                \(stat.tripCount) trips
                \(String(format: "%.1f km", stat.totalDistance / 1000))
                \(String(format: "%.0f km/h avg", stat.averageSpeed))
                """,
            iconName: stat.mode.icon,
            color: stat.mode.color
        )
        modeStackView.addArrangedSubview(card)
    }
    
    statsStackView.addArrangedSubview(modeStackView)
}
```

## Layout

### Main Layout
```swift
NSLayoutConstraint.activate([
    scrollView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
    scrollView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
    scrollView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
    scrollView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
    
    containerView.topAnchor.constraint(equalTo: scrollView.topAnchor),
    containerView.leadingAnchor.constraint(equalTo: scrollView.leadingAnchor),
    containerView.trailingAnchor.constraint(equalTo: scrollView.trailingAnchor),
    containerView.bottomAnchor.constraint(equalTo: scrollView.bottomAnchor),
    containerView.widthAnchor.constraint(equalTo: scrollView.widthAnchor),
    
    statsStackView.topAnchor.constraint(equalTo: containerView.topAnchor),
    statsStackView.leadingAnchor.constraint(equalTo: containerView.leadingAnchor),
    statsStackView.trailingAnchor.constraint(equalTo: containerView.trailingAnchor),
    statsStackView.bottomAnchor.constraint(equalTo: containerView.bottomAnchor)
])
```

## Settings Menu

### Menu Configuration
```swift
private func setupNavigationMenu() {
    let menu = UIMenu(title: "", options: .displayInline, children: [
        UIAction(
            title: "Reset All Data",
            image: UIImage(systemName: "trash"),
            attributes: .destructive
        ) { [weak self] _ in
            self?.showResetConfirmation()
        }
    ])
    
    let menuButton = UIBarButtonItem(
        image: UIImage(systemName: "ellipsis.circle"),
        menu: menu
    )
    
    navigationItem.rightBarButtonItem = menuButton
}
```

## State Management

### Statistics State
```swift
struct Statistics: Equatable {
    let totalTrips: Int
    let totalDistance: Double
    let averageSpeed: Double
    let totalDuration: TimeInterval
    let longestTrip: Trip?
    let fastestTrip: Trip?
    let modeStats: [ModeStatistics]
}

enum LoadingState<T> {
    case loading
    case loaded(T)
    case empty
    case error(Error)
}
```

### State Handling
```swift
private func handleState(_ state: LoadingState<Statistics>) {
    switch state {
    case .loading:
        showLoadingView()
    case .loaded(let statistics):
        showStatistics(statistics)
    case .empty:
        showEmptyState()
    case .error(let error):
        showError(error)
    }
}
```

## Data Display

### Overview Section
```swift
private func showStatistics(_ statistics: Statistics) {
    addSectionHeader("Overview")
    
    // Total Trips
    addStatCard(
        title: "Total Trips",
        value: "\(statistics.totalTrips)",
        icon: "number.circle.fill",
        color: .systemBlue
    )
    
    // Total Distance
    addStatCard(
        title: "Total Distance",
        value: String(format: "%.1f km", statistics.totalDistance / 1000),
        icon: "ruler.fill",
        color: .systemGreen
    )
    
    // Average Speed
    addStatCard(
        title: "Average Speed",
        value: String(format: "%.0f km/h", statistics.averageSpeed),
        icon: "speedometer",
        color: .systemOrange
    )
}
```

## Testing

### UI Tests
```swift
final class StatisticsDashboardTests: XCTestCase {
    func testStatisticsDisplay() {
        let totalTripsCard = app.staticTexts["Total Trips"]
        XCTAssertTrue(totalTripsCard.exists)
        
        let distanceCard = app.staticTexts["Total Distance"]
        XCTAssertTrue(distanceCard.exists)
        
        let speedCard = app.staticTexts["Average Speed"]
        XCTAssertTrue(speedCard.exists)
    }
    
    func testSettingsMenu() {
        let menuButton = app.buttons["SettingsMenu"]
        XCTAssertTrue(menuButton.exists)
        
        menuButton.tap()
        
        let resetOption = app.buttons["Reset All Data"]
        XCTAssertTrue(resetOption.exists)
    }
}
```

### Unit Tests
```swift
final class StatisticsViewModelTests: XCTestCase {
    func testStatisticsCalculation() {
        let expectation = expectation(description: "Load Statistics")
        
        viewModel.$state
            .dropFirst()
            .sink { state in
                if case .loaded(let statistics) = state {
                    XCTAssertEqual(statistics.totalTrips, expectedTotalTrips)
                    XCTAssertEqual(statistics.totalDistance, expectedDistance, accuracy: 0.1)
                    expectation.fulfill()
                }
            }
            .store(in: &cancellables)
        
        viewModel.loadStatistics()
        wait(for: [expectation], timeout: 1.0)
    }
}
```