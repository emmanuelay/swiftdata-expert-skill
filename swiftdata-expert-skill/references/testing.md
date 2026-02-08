# Testing SwiftData

Unit testing, in-memory containers, @ModelActor testing, and SwiftUI preview strategies.

## Core Concept

SwiftData testing relies on in-memory `ModelContainer` instances for isolation and speed. Tests create throwaway containers, insert test data, and verify behavior without affecting persistent storage. Both Swift Testing and XCTest work with SwiftData.

## In-Memory Container Setup

The foundation of all SwiftData tests — an in-memory container:

```swift
import SwiftData
import Testing

@Test func createItem() throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Item.self, configurations: config)
    let context = container.mainContext

    let item = Item(name: "Test Item")
    context.insert(item)
    try context.save()

    let items = try context.fetch(FetchDescriptor<Item>())
    #expect(items.count == 1)
    #expect(items.first?.name == "Test Item")
}
```

### Reusable Test Container

```swift
enum TestContainer {
    static func create(for types: any PersistentModel.Type...) throws -> ModelContainer {
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        return try ModelContainer(for: types, configurations: config)
    }
}

// Usage
@Test func testItems() throws {
    let container = try TestContainer.create(for: Item.self, Category.self)
    let context = container.mainContext
    // ...
}
```

## Swift Testing (@Test)

### Basic CRUD Tests

```swift
import SwiftData
import Testing

struct ItemTests {
    let container: ModelContainer
    let context: ModelContext

    init() throws {
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        container = try ModelContainer(for: Item.self, configurations: config)
        context = container.mainContext
    }

    @Test func insertItem() throws {
        let item = Item(name: "Test")
        context.insert(item)
        try context.save()

        let fetched = try context.fetch(FetchDescriptor<Item>())
        #expect(fetched.count == 1)
    }

    @Test func deleteItem() throws {
        let item = Item(name: "Delete Me")
        context.insert(item)
        try context.save()

        context.delete(item)
        try context.save()

        let fetched = try context.fetch(FetchDescriptor<Item>())
        #expect(fetched.isEmpty)
    }

    @Test func updateItem() throws {
        let item = Item(name: "Original")
        context.insert(item)
        try context.save()

        item.name = "Updated"
        try context.save()

        let fetched = try context.fetch(FetchDescriptor<Item>())
        #expect(fetched.first?.name == "Updated")
    }
}
```

### Testing Predicates

```swift
@Test func filterCompletedItems() throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Item.self, configurations: config)
    let context = container.mainContext

    context.insert(Item(name: "Done", isCompleted: true))
    context.insert(Item(name: "Pending", isCompleted: false))
    context.insert(Item(name: "Also Done", isCompleted: true))
    try context.save()

    let descriptor = FetchDescriptor<Item>(
        predicate: #Predicate { $0.isCompleted }
    )
    let completed = try context.fetch(descriptor)

    #expect(completed.count == 2)
}
```

### Testing Relationships

```swift
@Test func categoryRelationship() throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Category.self, Item.self, configurations: config)
    let context = container.mainContext

    let category = Category(name: "Work")
    let item1 = Item(name: "Report", category: category)
    let item2 = Item(name: "Email", category: category)

    context.insert(category)
    context.insert(item1)
    context.insert(item2)
    try context.save()

    let fetched = try context.fetch(FetchDescriptor<Category>())
    #expect(fetched.first?.items.count == 2)
}
```

### Testing Sort Order

```swift
@Test func sortByTimestamp() throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Item.self, configurations: config)
    let context = container.mainContext

    let old = Item(name: "Old", timestamp: Date.now.addingTimeInterval(-3600))
    let new = Item(name: "New", timestamp: Date.now)

    context.insert(old)
    context.insert(new)
    try context.save()

    let descriptor = FetchDescriptor<Item>(
        sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
    )
    let items = try context.fetch(descriptor)

    #expect(items.first?.name == "New")
    #expect(items.last?.name == "Old")
}
```

## XCTest

### XCTestCase Setup

```swift
import XCTest
import SwiftData

final class ItemXCTests: XCTestCase {
    var container: ModelContainer!
    var context: ModelContext!

    override func setUpWithError() throws {
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        container = try ModelContainer(for: Item.self, configurations: config)
        context = container.mainContext
    }

    override func tearDown() {
        container = nil
        context = nil
    }

    func testInsertItem() throws {
        let item = Item(name: "Test")
        context.insert(item)
        try context.save()

        let items = try context.fetch(FetchDescriptor<Item>())
        XCTAssertEqual(items.count, 1)
        XCTAssertEqual(items.first?.name, "Test")
    }
}
```

## Testing @ModelActor

```swift
@ModelActor
actor TestableProcessor {
    func countItems() throws -> Int {
        try modelContext.fetchCount(FetchDescriptor<Item>())
    }

    func insertItem(name: String) throws {
        let item = Item(name: name)
        modelContext.insert(item)
        try modelContext.save()
    }
}

@Test func modelActorProcessing() async throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Item.self, configurations: config)

    let processor = TestableProcessor(modelContainer: container)

    try await processor.insertItem(name: "Background Item")
    let count = try await processor.countItems()

    #expect(count == 1)
}
```

## Testing Business Logic

Separate business logic from SwiftData for easier testing:

```swift
// Business logic that operates on model properties
struct ItemValidator {
    static func isValid(_ name: String) -> Bool {
        !name.trimmingCharacters(in: .whitespaces).isEmpty && name.count <= 200
    }

    static func prioritize(_ items: [Item]) -> [Item] {
        items.sorted { $0.priorityLevel > $1.priorityLevel }
    }
}

// Test without SwiftData
@Test func itemValidation() {
    #expect(ItemValidator.isValid("Valid Name"))
    #expect(!ItemValidator.isValid(""))
    #expect(!ItemValidator.isValid("   "))
}
```

## Testing Migration

```swift
@Test func migrationV1toV2() throws {
    // Create V1 container with test data
    let v1Config = ModelConfiguration(isStoredInMemoryOnly: true)
    let v1Container = try ModelContainer(
        for: SchemaV1.Item.self,
        configurations: v1Config
    )
    let v1Context = v1Container.mainContext

    let item = SchemaV1.Item(name: "Test")
    v1Context.insert(item)
    try v1Context.save()

    // Verify V1 data
    let v1Items = try v1Context.fetch(FetchDescriptor<SchemaV1.Item>())
    #expect(v1Items.count == 1)
}
```

**Note:** Full migration testing with actual schema changes typically requires on-disk storage. In-memory containers don't persist between container instances. For production migration testing, use temporary file URLs.

### Migration Testing with File-Based Store

```swift
@Test func migrationWithFileStore() throws {
    let tempURL = URL.temporaryDirectory.appending(path: UUID().uuidString + ".store")
    defer { try? FileManager.default.removeItem(at: tempURL) }

    // Create V1 store with data
    let v1Config = ModelConfiguration(url: tempURL)
    let v1Container = try ModelContainer(
        for: SchemaV1.Item.self,
        configurations: v1Config
    )
    let v1Context = v1Container.mainContext
    v1Context.insert(SchemaV1.Item(name: "Migrated"))
    try v1Context.save()

    // Reopen with V2 schema and migration plan
    let v2Container = try ModelContainer(
        for: SchemaV2.Item.self,
        migrationPlan: ItemMigrationPlan.self,
        configurations: ModelConfiguration(url: tempURL)
    )
    let v2Context = v2Container.mainContext

    let items = try v2Context.fetch(FetchDescriptor<SchemaV2.Item>())
    #expect(items.count == 1)
    #expect(items.first?.name == "Migrated")
}
```

## SwiftUI Preview Testing

### Preview with Sample Data

```swift
#Preview {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try! ModelContainer(for: Item.self, configurations: config)

    let context = container.mainContext
    context.insert(Item(name: "Preview Item 1"))
    context.insert(Item(name: "Preview Item 2"))

    return ContentView()
        .modelContainer(container)
}
```

### Reusable Preview Container

```swift
struct PreviewSampleData {
    static var container: ModelContainer {
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        let container = try! ModelContainer(for: Item.self, configurations: config)

        let context = container.mainContext
        for i in 1...10 {
            context.insert(Item(name: "Sample \(i)", isCompleted: i % 3 == 0))
        }

        return container
    }
}

#Preview {
    ItemListView()
        .modelContainer(PreviewSampleData.container)
}
```

## Common Patterns

### Test Helper: Seed Data

```swift
extension ModelContext {
    @discardableResult
    func seedItems(count: Int) -> [Item] {
        let items = (1...count).map { Item(name: "Item \($0)") }
        items.forEach { insert($0) }
        return items
    }
}

@Test func testWithSeededData() throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Item.self, configurations: config)
    let context = container.mainContext

    context.seedItems(count: 20)
    try context.save()

    let count = try context.fetchCount(FetchDescriptor<Item>())
    #expect(count == 20)
}
```

### Test Helper: Assert Fetch

```swift
func assertFetchCount<T: PersistentModel>(
    _ type: T.Type,
    in context: ModelContext,
    equals expected: Int,
    predicate: Predicate<T>? = nil,
    sourceLocation: SourceLocation = #_sourceLocation
) throws {
    var descriptor = FetchDescriptor<T>(predicate: predicate)
    let count = try context.fetchCount(descriptor)
    #expect(count == expected, sourceLocation: sourceLocation)
}

@Test func verifyItemCounts() throws {
    // ... setup
    try assertFetchCount(Item.self, in: context, equals: 5)
    try assertFetchCount(
        Item.self, in: context, equals: 2,
        predicate: #Predicate { $0.isCompleted }
    )
}
```

## Best Practices

1. **Always use in-memory containers** — Fast, isolated, no cleanup needed
2. **Create fresh containers per test** — Prevents test state leakage
3. **Use `try context.save()` after mutations** — Ensures data is committed before assertions
4. **Separate business logic from SwiftData** — Test pure logic without database overhead
5. **Test predicates and sort descriptors explicitly** — Verify query behavior
6. **Use `@ModelActor` tests for background logic** — Mirrors production usage
7. **Use Swift Testing (`@Test`) for new tests** — Modern, expressive, parameterized

## Anti-Patterns

```swift
// ❌ Using persistent storage in tests
let config = ModelConfiguration()  // On-disk — slow, leaks between tests
// ✅ Always use isStoredInMemoryOnly: true

// ❌ Sharing container across tests
static var sharedContainer = ...  // State leaks between tests
// ✅ Create a new container in each test

// ❌ Not saving before assertions
context.insert(item)
let items = try context.fetch(FetchDescriptor<Item>())
// May or may not include the item depending on timing
// ✅ Always try context.save() before fetch assertions

// ❌ Testing SwiftData internals instead of behavior
// Don't assert on PersistentIdentifier values or internal state
// ✅ Test observable behavior: fetch results, counts, property values
```
