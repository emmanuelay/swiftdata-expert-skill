# FetchDescriptor

Programmatic data fetching with pagination, sorting, limits, and prefetching.

## Core Concept

`FetchDescriptor` provides fine-grained control over how SwiftData fetches models from the persistent store. While `@Query` is the right choice for SwiftUI views, `FetchDescriptor` is used for programmatic fetching in view models, background actors, and non-UI code.

## Basic Usage

```swift
// Fetch all items
let descriptor = FetchDescriptor<Item>()
let items = try modelContext.fetch(descriptor)

// Fetch with sort
let descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)

// Fetch with predicate and sort
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false },
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)
```

## SortDescriptor

```swift
// Single sort
SortDescriptor(\Item.timestamp)                    // Ascending (default)
SortDescriptor(\Item.timestamp, order: .forward)   // Ascending (explicit)
SortDescriptor(\Item.timestamp, order: .reverse)    // Descending

// Multiple sorts (primary, secondary, etc.)
let sorts = [
    SortDescriptor(\Item.isPinned, order: .reverse),   // Pinned first
    SortDescriptor(\Item.timestamp, order: .reverse)   // Then by date
]
let descriptor = FetchDescriptor<Item>(sortBy: sorts)
```

### Optional Property Sorting

```swift
// Optional properties sort nil values last (ascending) or first (descending)
SortDescriptor(\Item.dueDate)  // nil dates go to end
```

## Fetch Limits & Offsets

### fetchLimit

Limit the number of results returned:

```swift
var descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)
descriptor.fetchLimit = 10  // Only fetch 10 most recent
let recentItems = try modelContext.fetch(descriptor)
```

### fetchOffset

Skip a number of results (for pagination):

```swift
var descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)
descriptor.fetchOffset = 20  // Skip first 20
descriptor.fetchLimit = 10   // Then take 10
let page3 = try modelContext.fetch(descriptor)
```

### Pagination Pattern

```swift
func fetchPage(page: Int, pageSize: Int) throws -> [Item] {
    var descriptor = FetchDescriptor<Item>(
        sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
    )
    descriptor.fetchOffset = page * pageSize
    descriptor.fetchLimit = pageSize
    return try modelContext.fetch(descriptor)
}

// Usage
let page0 = try fetchPage(page: 0, pageSize: 20)  // Items 0-19
let page1 = try fetchPage(page: 1, pageSize: 20)  // Items 20-39
```

## Prefetching (Relationship Loading)

Control when relationships are loaded to optimize performance:

```swift
var descriptor = FetchDescriptor<Category>()
descriptor.relationshipKeyPathsForPrefetching = [\.items]
let categories = try modelContext.fetch(descriptor)

// Now category.items is already loaded — no lazy-loading delay
for category in categories {
    print("\(category.name): \(category.items.count) items")
}
```

### Multiple Relationships

```swift
var descriptor = FetchDescriptor<Project>()
descriptor.relationshipKeyPathsForPrefetching = [\.tasks, \.members]
```

Use prefetching when you know you'll access the relationship data immediately. Skip it when you only need the parent objects.

## Counting Results

Use `fetchCount` instead of fetching all objects and counting:

```swift
// ✅ Efficient — only returns the count
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false }
)
let pendingCount = try modelContext.fetchCount(descriptor)

// ❌ Wasteful — loads all objects just to count them
let allPending = try modelContext.fetch(descriptor)
let count = allPending.count
```

## Property-Only Fetching

Fetch only specific properties to reduce memory usage:

```swift
var descriptor = FetchDescriptor<Item>()
descriptor.propertiesToFetch = [\.name, \.timestamp]
let items = try modelContext.fetch(descriptor)
// items have all properties, but only name and timestamp are loaded from store
```

## FetchDescriptor vs @Query

| Feature | `@Query` | `FetchDescriptor` |
|---------|----------|-------------------|
| Context | SwiftUI views only | Anywhere |
| Reactivity | Auto-updates UI | Manual re-fetch |
| `fetchLimit` | Not directly supported | ✅ |
| `fetchOffset` | Not supported | ✅ |
| Prefetching | Not supported | ✅ |
| `fetchCount` | Not supported | ✅ |
| Animation | ✅ Built-in | Manual |
| Best for | Displaying data | Processing, background work |

## Common Patterns

### Existence Check

```swift
func itemExists(named name: String) throws -> Bool {
    var descriptor = FetchDescriptor<Item>(
        predicate: #Predicate { $0.name == name }
    )
    descriptor.fetchLimit = 1
    return try modelContext.fetchCount(descriptor) > 0
}
```

### Fetch Single Object

```swift
func fetchLatestItem() throws -> Item? {
    var descriptor = FetchDescriptor<Item>(
        sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
    )
    descriptor.fetchLimit = 1
    return try modelContext.fetch(descriptor).first
}
```

### Fetch with Dynamic Sorting

```swift
enum SortOption {
    case byDate, byName, byPriority
}

func fetchItems(sortedBy option: SortOption) throws -> [Item] {
    let sort: SortDescriptor<Item> = switch option {
    case .byDate:     SortDescriptor(\.timestamp, order: .reverse)
    case .byName:     SortDescriptor(\.name)
    case .byPriority: SortDescriptor(\.priorityLevel, order: .reverse)
    }

    let descriptor = FetchDescriptor<Item>(sortBy: [sort])
    return try modelContext.fetch(descriptor)
}
```

### Background Fetch with @ModelActor

```swift
@ModelActor
actor DataProcessor {
    func fetchAndProcess() throws -> [String] {
        let descriptor = FetchDescriptor<Item>(
            predicate: #Predicate { $0.isCompleted == false },
            sortBy: [SortDescriptor(\.timestamp)]
        )
        let items = try modelContext.fetch(descriptor)
        return items.map { $0.name }
    }
}
```

### Enumerate Large Datasets

For processing large result sets without loading everything into memory:

```swift
let descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp)]
)

try modelContext.enumerate(descriptor, batchSize: 100) { item in
    item.isProcessed = true
}
try modelContext.save()
```

## Best Practices

1. **Use `fetchCount` for counts** — Don't fetch all objects just to count them
2. **Set `fetchLimit` when you only need a few results** — Reduces memory and query time
3. **Use prefetching for known relationship access** — Avoids N+1 query problems
4. **Use `enumerate` for batch processing** — Keeps memory bounded for large datasets
5. **Use `@Query` for SwiftUI** — It's reactive and simpler; save `FetchDescriptor` for programmatic use
6. **Build descriptors in functions** — Makes complex queries testable and reusable

## Anti-Patterns

```swift
// ❌ Fetching all to check existence
let all = try modelContext.fetch(FetchDescriptor<Item>())
let exists = all.contains { $0.name == "test" }

// ✅ Use predicate + fetchLimit
var desc = FetchDescriptor<Item>(
    predicate: #Predicate { $0.name == "test" }
)
desc.fetchLimit = 1
let exists = try modelContext.fetchCount(desc) > 0

// ❌ Fetching all to get count
let count = try modelContext.fetch(FetchDescriptor<Item>()).count

// ✅ Use fetchCount
let count = try modelContext.fetchCount(FetchDescriptor<Item>())

// ❌ Manual pagination by slicing full results
let all = try modelContext.fetch(FetchDescriptor<Item>())
let page = Array(all[20..<30])

// ✅ Use fetchOffset + fetchLimit
var desc = FetchDescriptor<Item>()
desc.fetchOffset = 20
desc.fetchLimit = 10
let page = try modelContext.fetch(desc)
```
