# Custom Views

## Speed View
```swift
final class SpeedView: UIView {
    // MARK: - Properties
    
    private let speedLabel: UILabel = {
        let label = UILabel()
        label.textAlignment = .center
        label.font = .systemFont(ofSize: 32, weight: .bold)
        label.textColor = .white
        return label
    }()
    
    private let unitLabel: UILabel = {
        let label = UILabel()
        label.textAlignment = .center
        label.font = .systemFont(ofSize: 12)
        label.text = "km/h"
        label.textColor = .white
        return label
    }()
    
    // MARK: - Setup
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    private func setupUI() {
        backgroundColor = .systemBlue
        layer.cornerRadius = 50
        clipsToBounds = true
        
        addSubview(speedLabel)
        addSubview(unitLabel)
        
        NSLayoutConstraint.activate([
            speedLabel.centerXAnchor.constraint(equalTo: centerXAnchor),
            speedLabel.centerYAnchor.constraint(equalTo: centerYAnchor, constant: -10),
            
            unitLabel.centerXAnchor.constraint(equalTo: centerXAnchor),
            unitLabel.topAnchor.constraint(equalTo: speedLabel.bottomAnchor, constant: 4)
        ])
    }
    
    // MARK: - Public Methods
    
    func updateSpeed(_ speed: Double) {
        speedLabel.text = String(format: "%.0f", speed)
    }
}
```

## Padded Label
```swift
final class PaddedLabel: UILabel {
    var contentEdgeInsets = UIEdgeInsets.zero
    
    override func drawText(in rect: CGRect) {
        super.drawText(in: rect.inset(by: contentEdgeInsets))
    }
    
    override var intrinsicContentSize: CGSize {
        var size = super.intrinsicContentSize
        size.width += contentEdgeInsets.left + contentEdgeInsets.right
        size.height += contentEdgeInsets.top + contentEdgeInsets.bottom
        return size
    }
}
```

## Stat Card View
```swift
final class StatCardView: UIView {
    // MARK: - UI Components
    
    private let stackView: UIStackView = {
        let stack = UIStackView()
        stack.axis = .horizontal
        stack.spacing = 16
        stack.alignment = .center
        return stack
    }()
    
    private let iconView: UIImageView = {
        let imageView = UIImageView()
        imageView.contentMode = .scaleAspectFit
        return imageView
    }()
    
    private let textStackView: UIStackView = {
        let stack = UIStackView()
        stack.axis = .vertical
        stack.spacing = 4
        return stack
    }()
    
    private let titleLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 14, weight: .medium)
        label.textColor = .secondaryLabel
        return label
    }()
    
    private let valueLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 24, weight: .bold)
        return label
    }()
    
    // MARK: - Setup
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    private func setupUI() {
        backgroundColor = .secondarySystemBackground
        layer.cornerRadius = 16
        
        addSubview(stackView)
        stackView.addArrangedSubview(iconView)
        stackView.addArrangedSubview(textStackView)
        
        textStackView.addArrangedSubview(titleLabel)
        textStackView.addArrangedSubview(valueLabel)
        
        setupConstraints()
    }
    
    // MARK: - Public Methods
    
    func configure(title: String, value: String, iconName: String, color: UIColor) {
        titleLabel.text = title
        valueLabel.text = value
        iconView.image = UIImage(systemName: iconName)?.withRenderingMode(.alwaysTemplate)
        iconView.tintColor = color
    }
}
```

## Empty State View
```swift
final class EmptyStateView: UIView {
    // MARK: - UI Components
    
    private let imageView: UIImageView = {
        let imageView = UIImageView()
        imageView.contentMode = .scaleAspectFit
        imageView.tintColor = .secondaryLabel
        return imageView
    }()
    
    private let titleLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 20, weight: .medium)
        label.textColor = .label
        label.textAlignment = .center
        label.numberOfLines = 0
        return label
    }()
    
    private let messageLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 16)
        label.textColor = .secondaryLabel
        label.textAlignment = .center
        label.numberOfLines = 0
        return label
    }()
    
    // MARK: - Setup
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    // MARK: - Public Methods
    
    func configure(image: UIImage?, title: String, message: String) {
        imageView.image = image
        titleLabel.text = title
        messageLabel.text = message
    }
}
```

## Loading View
```swift
final class LoadingView: UIView {
    private let activityIndicator: UIActivityIndicatorView = {
        let indicator = UIActivityIndicatorView(style: .large)
        indicator.hidesWhenStopped = true
        return indicator
    }()
    
    private let messageLabel: UILabel = {
        let label = UILabel()
        label.text = "Loading..."
        label.font = .systemFont(ofSize: 16)
        label.textColor = .secondaryLabel
        label.textAlignment = .center
        return label
    }()
    
    // MARK: - Public Methods
    
    func startAnimating() {
        activityIndicator.startAnimating()
    }
    
    func stopAnimating() {
        activityIndicator.stopAnimating()
    }
}
```

## Trip Stats View
```swift
final class TripStatsView: UIView {
    // MARK: - UI Components
    
    private let stackView = UIStackView()
    private let dateLabel = UILabel()
    private let distanceLabel = UILabel()
    private let durationLabel = UILabel()
    private let speedLabel = UILabel()
    private let transportModeLabel = UILabel()
    
    // MARK: - Public Methods
    
    func configure(with trip: Trip) {
        dateLabel.text = "📅 Date: " + formatDate(trip.startDate)
        distanceLabel.text = "📍 Distance: " + formatDistance(trip.distance)
        speedLabel.text = "⚡️ Average Speed: " + formatSpeed(trip.averageSpeed)
        durationLabel.text = "⏱ Duration: " + formatDuration(trip.duration)
        transportModeLabel.text = "🚗 Mode: " + trip.transportationMode.displayName
    }
}
```

## Testing

### Unit Tests
```swift
final class CustomViewsTests: XCTestCase {
    func testSpeedView() {
        let speedView = SpeedView()
        speedView.updateSpeed(50.0)
        
        let speedLabel = speedView.subviews.first { $0 is UILabel } as? UILabel
        XCTAssertEqual(speedLabel?.text, "50")
    }
    
    func testStatCard() {
        let card = StatCardView()
        card.configure(
            title: "Test",
            value: "100",
            iconName: "star.fill",
            color: .systemBlue
        )
        
        let valueLabel = card.viewWithTag(1) as? UILabel
        XCTAssertEqual(valueLabel?.text, "100")
    }
}
```

### Snapshot Tests
```swift
final class CustomViewsSnapshotTests: XCTestCase {
    func testEmptyStateView() {
        let view = EmptyStateView()
        view.configure(
            image: UIImage(systemName: "star.fill"),
            title: "No Data",
            message: "Test message"
        )
        
        assertSnapshot(matching: view, as: .image)
    }
}
```