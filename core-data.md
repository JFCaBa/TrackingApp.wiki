# CoreData Implementation

## Data Model

### Entities
```
Trip
├── id: UUID
├── startDate: Date
├── endDate: Date?
├── distance: Double
├── averageSpeed: Double
├── maxSpeed: Double
├── transportationMode: String
└── locations: Set<Location>

Location
├── latitude: Double
├── longitude: Double
├── timestamp: Date
├── speed: Double
└── trip: Trip
```

### Relationships
```swift
extension TripEntity {
    @NSManaged var locations: Set<LocationEntity>
}

extension LocationEntity {
    @NSManaged var trip: TripEntity
}
```

## Core Manager

### Singleton Access
```swift
final class CoreDataManager {
    static let shared = CoreDataManager()
    
    private let persistentContainer: NSPersistentContainer
}
```

### CRUD Operations
```swift
// Create
func startNewTrip() -> TripEntity

// Read
func fetchTrips() -> AnyPublisher<[Trip], Error>

// Update
func updateTrip(_ trip: TripEntity)

// Delete
func deleteTrip(_ trip: TripEntity)
func deleteAllTrips()
```

## Background Operations

### Context Management
```swift
private func performBackgroundTask(_ block: @escaping (NSManagedObjectContext) -> Void) {
    persistentContainer.performBackgroundTask { context in
        block(context)
        
        do {
            try context.save()
        } catch {
            print("Error saving context: \(error)")
        }
    }
}
```

### Batch Operations
```swift
func deleteAllTrips() {
    let fetchRequest: NSFetchRequest<NSFetchRequestResult> = TripEntity.fetchRequest()
    let batchDeleteRequest = NSBatchDeleteRequest(fetchRequest: fetchRequest)
    
    do {
        try persistentContainer.viewContext.execute(batchDeleteRequest)
    } catch {
        print("Error batch deleting: \(error)")
    }
}
```

## Migration Support

### Versioning
```xml
<elements>
    <element name="Trip" positionX="-63" positionY="-18" width="128" height="133">
        <attribute name="id" attributeType="UUID" usesScalarValueType="NO"/>
        <attribute name="startDate" attributeType="Date" usesScalarValueType="NO"/>
        <attribute name="endDate" optional="YES" attributeType="Date" usesScalarValueType="NO"/>
    </element>
</elements>
```

### Migration Manager
```swift
class CoreDataMigrationManager {
    func requiresMigration(at storeURL: URL) -> Bool
    func migrateStore(at storeURL: URL)
}
```

## Performance Optimization

### Fetching
```swift
let request: NSFetchRequest<TripEntity> = TripEntity.fetchRequest()
request.fetchBatchSize = 20
request.relationshipKeyPathsForPrefetching = ["locations"]
```

### Saving
```swift
// Batch saves
context.performAndWait {
    // Perform updates
    
    if context.hasChanges {
        do {
            try context.save()
        } catch {
            print("Error saving: \(error)")
        }
    }
}
```

## Testing

### In-Memory Store
```swift
class CoreDataTestStack {
    lazy var persistentContainer: NSPersistentContainer = {
        let container = NSPersistentContainer(name: "TrackingApp")
        let description = NSPersistentStoreDescription()
        description.type = NSInMemoryStoreType
        container.persistentStoreDescriptions = [description]
        return container
    }()
}
```

### Test Cases
```swift
class CoreDataTests: XCTestCase {
    var coreDataStack: CoreDataTestStack!
    
    override func setUp() {
        super.setUp()
        coreDataStack = CoreDataTestStack()
    }
    
    func testTripCreation() {
        let trip = TripEntity(context: context)
        XCTAssertNotNil(trip)
    }
}
```
