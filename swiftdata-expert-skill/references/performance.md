# Performance

Optimizing SwiftData for speed, memory efficiency, and responsiveness.

## Core Concept

SwiftData performance depends on efficient querying, minimal memory footprint, proper indexing, and avoiding common pitfalls like N+1 queries and excessive object loading. Most performance issues stem from fetching too much data or triggering unnecessary UI updates.

## Indexing

Indexes speed up queries on specific properties at the cost of slightly slower writes and more storage.

### When to Index

- Properties used in `#Predicate` filters
- Properties used in `SortDescriptor`
- Properties used for lookup (e.g., searching by name or ID)

### How to Index

```swift
@Model
final class Item {
    var name: String
    var timestamp: Date
    var category: String
    var isCompleted: Bool

    init(name: String, timestamp: Date = .now, category: String, isCompleted: Bool = false) {
        self.name = name
        self.timestamp = timestamp
        self.category = category
        self.isCompleted = isCompleted
    }
}

extension Item {
    static let indexes: [[IndexColumn<Item>]] = [
        [.init(\.timestamp)],              // Sorted by date
        [.init(\.category), .init(\.timestamp)]  // Filtered by category, sorted by date
    ]
}
```

### Index Guidelines

| Do Index | Don't Index |
|----------|-------------|
| Frequently filtered properties | Properties rarely used in queries |
| Sort keys | Boolean flags (low cardinality) |
| Foreign key-like properties | Properties on small tables (<100 rows) |
| Search fields | Every property (over-indexing hurts writes) |

## Efficient Fetching

### Fetch Only What You Need

```swift
// ❌ Fetch all, then filter in Swift
let all = try modelContext.fetch(FetchDescriptor<Item>())
let recent = all.filter { $0.timestamp > cutoff }

// ✅ Filter in the predicate — database does the work
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.timestamp > cutoff }
)
let recent = try modelContext.fetch(descriptor)
```

### Limit Results

```swift
var descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)
descriptor.fetchLimit = 20  // Only load what's visible
```

### Use fetchCount for Counts

```swift
// ❌ Loading all objects to count them
let count = try modelContext.fetch(FetchDescriptor<Item>()).count

// ✅ Efficient count query
let count = try modelContext.fetchCount(FetchDescriptor<Item>())
```

### Property-Level Fetching

```swift
var descriptor = FetchDescriptor<Item>()
descriptor.propertiesToFetch = [\.name, \.timestamp]
// Only these properties are loaded from the store
```

## Relationship Performance

### N+1 Query Problem

When iterating over parent objects and accessing their relationships, each access can trigger a separate database query:

```swift
// ❌ N+1 problem — each category.items triggers a fetch
let categories = try modelContext.fetch(FetchDescriptor<Category>())
for category in categories {
    print(category.items.count)  // Lazy load triggers query per category
}

// ✅ Prefetch relationships
var descriptor = FetchDescriptor<Category>()
descriptor.relationshipKeyPathsForPrefetching = [\.items]
let categories = try modelContext.fetch(descriptor)
for category in categories {
    print(category.items.count)  // Already loaded
}
```

### Lazy Loading

SwiftData lazily loads relationships by default. This is efficient when you don't always need related objects, but can cause performance issues when you iterate:

```swift
// Lazy loading is fine for detail views (one object)
func showDetail(for item: Item) {
    print(item.category?.name ?? "None")  // Single lazy load is OK
}

// Prefetch for list views (many objects)
func showList() throws {
    var descriptor = FetchDescriptor<Item>()
    descriptor.relationshipKeyPathsForPrefetching = [\.category]
    let items = try modelContext.fetch(descriptor)
}
```

## Batch Operations

### Batch Delete

```swift
// ❌ Loading all objects then deleting one by one
let items = try modelContext.fetch(FetchDescriptor<Item>())
for item in items {
    modelContext.delete(item)
}

// ✅ Batch delete — efficient, minimal memory
try modelContext.delete(model: Item.self)

// ✅ Batch delete with predicate
try modelContext.delete(
    model: Item.self,
    where: #Predicate { $0.isCompleted }
)
```

### Enumerate for Large Datasets

```swift
// ❌ Loading all into memory
let all = try modelContext.fetch(FetchDescriptor<Item>())
for item in all { item.isProcessed = true }

// ✅ Process in batches with enumerate
try modelContext.enumerate(
    FetchDescriptor<Item>(),
    batchSize: 500
) { item in
    item.isProcessed = true
}
try modelContext.save()
```

## Background Processing

Use `@ModelActor` to offload heavy work from the main thread:

```swift
@ModelActor
actor DataImporter {
    func importItems(from data: [ImportData]) throws {
        for datum in data {
            let item = Item(name: datum.name, timestamp: datum.date)
            modelContext.insert(item)
        }
        try modelContext.save()
    }
}

// Usage
let importer = DataImporter(modelContainer: container)
await importer.importItems(from: importData)
```

### Batch Insert in Background

```swift
@ModelActor
actor BulkInserter {
    func insert(_ records: [Record]) throws {
        // Insert in batches to manage memory
        let batchSize = 1000
        for batch in stride(from: 0, to: records.count, by: batchSize) {
            let end = min(batch + batchSize, records.count)
            for record in records[batch..<end] {
                modelContext.insert(Item(name: record.name))
            }
            try modelContext.save()
        }
    }
}
```

## SwiftUI Performance

### Minimize @Query Overhead

```swift
// ❌ Fetching everything in one view
struct BadView: View {
    @Query var allItems: [Item]
    @Query var allCategories: [Category]
    @Query var allTags: [Tag]
    // Three queries, all data loaded
}

// ✅ Fetch only what the view needs
struct GoodView: View {
    @Query(
        filter: #Predicate<Item> { !$0.isCompleted },
        sort: \Item.timestamp,
        order: .reverse
    ) var pendingItems: [Item]
}
```

### Extract Subviews for Scoped Updates

```swift
// ✅ Each subview observes only what it needs
struct ItemRow: View {
    let item: Item  // Single item — fine-grained updates

    var body: some View {
        HStack {
            Text(item.name)
            Spacer()
            if item.isCompleted {
                Image(systemName: "checkmark")
            }
        }
    }
}
```

### Avoid Redundant State Updates

```swift
// ❌ Setting state on every query result change
.onChange(of: items) { _, newItems in
    count = newItems.count  // Triggers unnecessary view update
}

// ✅ Compute directly
var body: some View {
    Text("Items: \(items.count)")  // Derived, no extra state
}
```

## Memory Management

### Autoreleasepool for Batch Processing

```swift
@ModelActor
actor Processor {
    func process() throws {
        let descriptor = FetchDescriptor<Item>()
        try modelContext.enumerate(descriptor, batchSize: 100) { item in
            // enumerate already manages batching and memory
            item.isProcessed = true
        }
        try modelContext.save()
    }
}
```

### Avoid Retaining Large Result Sets

```swift
// ❌ Storing all fetched objects in a property
class ViewModel {
    var allItems: [Item] = []  // Retains everything

    func load() throws {
        allItems = try modelContext.fetch(FetchDescriptor<Item>())
    }
}

// ✅ Use @Query for reactive UI, or fetch on demand
struct ItemListView: View {
    @Query(sort: \Item.timestamp) var items: [Item]
}
```

## Performance Decision Tree

```
Performance issue?
├─ Slow queries?
│  ├─ Large dataset? → Add indexes on filtered/sorted properties
│  ├─ No predicate? → Add #Predicate to reduce result set
│  └─ Fetching too much? → Use fetchLimit + fetchOffset
├─ High memory usage?
│  ├─ Large result sets? → Use enumerate with batchSize
│  ├─ Retaining objects? → Use @Query or fetch on demand
│  └─ Large blobs? → Use @Attribute(.externalStorage)
├─ Slow UI?
│  ├─ Too many updates? → Extract subviews, reduce dependencies
│  ├─ Heavy body? → Move computation out of body
│  └─ Main thread blocked? → Use @ModelActor for background work
└─ Slow relationship access?
   └─ Use relationshipKeyPathsForPrefetching
```

## Best Practices

1. **Index properties used in filters and sorts** — The single biggest performance improvement
2. **Use predicates, not Swift-side filtering** — Let the database engine do the work
3. **Limit fetch results** — Only load what's visible or needed
4. **Prefetch relationships** — Avoid N+1 queries in list views
5. **Use `@ModelActor` for heavy work** — Keep the main thread responsive
6. **Use `enumerate` for batch processing** — Bounded memory usage
7. **Use `fetchCount` for counts** — Don't load objects just to count them
8. **Use `@Attribute(.externalStorage)` for large data** — Keeps the database compact

## Anti-Patterns

```swift
// ❌ Fetching all then filtering in Swift
let all = try modelContext.fetch(FetchDescriptor<Item>())
let filtered = all.filter { $0.name.contains("test") }

// ❌ Loading all objects to check if any exist
let items = try modelContext.fetch(FetchDescriptor<Item>())
if !items.isEmpty { ... }

// ❌ No indexes on frequently queried properties
// Sort by timestamp but no index → full table scan

// ❌ Blocking main thread with heavy fetches
// Use @ModelActor for batch operations

// ❌ Over-fetching relationships you don't need
descriptor.relationshipKeyPathsForPrefetching = [\.items, \.tags, \.comments, \.author]
// Only prefetch what you'll actually access
```
