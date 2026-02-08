# Predicates & Expressions

Type-safe filtering with `#Predicate` and `#Expression` macros.

## Core Concept

`#Predicate` is a Swift macro that creates type-safe, compile-time-checked filters for SwiftData queries. It replaces Core Data's `NSPredicate` with native Swift syntax. `#Expression` (iOS 17+) enables reusable sub-expressions within predicates.

## Basic #Predicate

```swift
import SwiftData

// Simple equality
let completed = #Predicate<Item> { $0.isCompleted == true }

// Comparison
let recent = #Predicate<Item> { $0.timestamp > Date.now.addingTimeInterval(-86400) }

// String matching
let matching = #Predicate<Item> { $0.name.localizedStandardContains("search") }
```

## Supported Operations

### Comparison Operators

```swift
#Predicate<Item> { $0.count > 5 }
#Predicate<Item> { $0.count >= 10 }
#Predicate<Item> { $0.count < 100 }
#Predicate<Item> { $0.count <= 50 }
#Predicate<Item> { $0.count == 42 }
#Predicate<Item> { $0.count != 0 }
```

### Logical Operators

```swift
// AND
#Predicate<Item> { $0.isCompleted && $0.priority == "high" }

// OR
#Predicate<Item> { $0.isCompleted || $0.isArchived }

// NOT
#Predicate<Item> { !$0.isCompleted }

// Combined
#Predicate<Item> {
    ($0.priority == "high" || $0.priority == "critical") && !$0.isCompleted
}
```

### String Operations

```swift
// Contains (case-sensitive)
#Predicate<Item> { $0.name.contains("test") }

// Localized case/diacritic-insensitive contains (preferred for user search)
#Predicate<Item> { $0.name.localizedStandardContains("café") }

// Starts with
#Predicate<Item> { $0.name.starts(with: "Project") }

// Local case-insensitive comparison
#Predicate<Item> { $0.name.localizedCaseInsensitiveContains("hello") }
```

### Optional Handling

```swift
// Check for nil
#Predicate<Item> { $0.dueDate == nil }

// Check for non-nil
#Predicate<Item> { $0.dueDate != nil }

// Safely compare optionals
#Predicate<Item> { item in
    if let dueDate = item.dueDate {
        return dueDate < Date.now
    }
    return false
}
```

### Collection Operations

```swift
// Check if array contains a value
#Predicate<Category> { $0.tags.contains("featured") }

// Check if array is empty
#Predicate<Category> { $0.items.isEmpty }

// Check count
#Predicate<Category> { $0.items.count > 5 }
```

### Enum Predicates

```swift
enum Priority: String, Codable {
    case low, medium, high
}

// Compare enum raw values
#Predicate<Task> { $0.priority == .high }
```

## Capturing External Values

Predicates can capture variables from the surrounding scope:

```swift
func itemsPredicate(searchText: String, showCompleted: Bool) -> Predicate<Item> {
    #Predicate<Item> { item in
        (searchText.isEmpty || item.name.localizedStandardContains(searchText)) &&
        (showCompleted || !item.isCompleted)
    }
}

// Usage
let predicate = itemsPredicate(searchText: "report", showCompleted: false)
let descriptor = FetchDescriptor(predicate: predicate)
```

**Important:** Captured values must be types that SwiftData can translate to the underlying store query (primitives, strings, dates, etc.).

## Compound Predicates

Build complex predicates from simpler ones:

```swift
let isActive = #Predicate<Item> { !$0.isArchived }
let isHighPriority = #Predicate<Item> { $0.priority == "high" }

// Combine with AND — construct a new predicate
let activeHighPriority = #Predicate<Item> { item in
    !item.isArchived && item.priority == "high"
}
```

### Dynamic Predicate Building

```swift
func buildPredicate(
    searchText: String,
    category: String?,
    showCompleted: Bool,
    minPriority: Int
) -> Predicate<Item> {
    #Predicate<Item> { item in
        // Search filter
        (searchText.isEmpty || item.name.localizedStandardContains(searchText))
        &&
        // Category filter (nil means "all")
        (category == nil || item.category == category)
        &&
        // Completion filter
        (showCompleted || !item.isCompleted)
        &&
        // Priority filter
        item.priorityLevel >= minPriority
    }
}
```

## #Expression

`#Expression` creates reusable, composable sub-expressions for predicates. Available in iOS 17+.

```swift
// Define reusable expression
let isOverdue = #Expression<Item, Bool> { item in
    item.dueDate != nil && item.dueDate! < Date.now
}

// Use in predicate
let overdueItems = #Predicate<Item> { item in
    isOverdue.evaluate(item) && !item.isCompleted
}
```

### Multiple Expressions

```swift
let isHighPriority = #Expression<Item, Bool> { item in
    item.priorityLevel >= 3
}

let isRecent = #Expression<Item, Bool> { item in
    item.timestamp > Date.now.addingTimeInterval(-604800)  // Last 7 days
}

// Combine expressions in a predicate
let urgentRecent = #Predicate<Item> { item in
    isHighPriority.evaluate(item) && isRecent.evaluate(item)
}
```

## Relationship Predicates

Filter based on related models:

```swift
@Model final class Category {
    var name: String
    var items: [Item]
    init(name: String, items: [Item] = []) {
        self.name = name
        self.items = items
    }
}

@Model final class Item {
    var name: String
    var category: Category?
    init(name: String, category: Category? = nil) {
        self.name = name
        self.category = category
    }
}

// Filter items by category name
let predicate = #Predicate<Item> { item in
    item.category?.name == "Work"
}

// Filter categories that have items
let hasItems = #Predicate<Category> { category in
    !category.items.isEmpty
}
```

## Date Predicates

```swift
let today = Calendar.current.startOfDay(for: .now)
let tomorrow = Calendar.current.date(byAdding: .day, value: 1, to: today)!

// Items due today
let dueToday = #Predicate<Item> { item in
    if let dueDate = item.dueDate {
        return dueDate >= today && dueDate < tomorrow
    }
    return false
}

// Items from the last 30 days
let thirtyDaysAgo = Date.now.addingTimeInterval(-30 * 86400)
let recent = #Predicate<Item> { $0.timestamp > thirtyDaysAgo }
```

## Using Predicates

### With @Query

```swift
@Query(filter: #Predicate<Item> { !$0.isCompleted })
var pendingItems: [Item]
```

### With FetchDescriptor

```swift
var descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false }
)
let items = try modelContext.fetch(descriptor)
```

### With Delete

```swift
try modelContext.delete(
    model: Item.self,
    where: #Predicate { $0.isCompleted }
)
```

## Best Practices

1. **Use `localizedStandardContains` for user-facing search** — Handles case, diacritics, and locale
2. **Capture variables for dynamic filters** — Pass search text, categories, etc. as captured values
3. **Use `#Expression` for reusable filter logic** — Compose complex predicates from simpler parts
4. **Keep predicates simple** — Complex predicates are harder to debug and may not translate efficiently
5. **Filter at the query level, not in Swift** — Let SwiftData handle filtering in the store for performance
6. **Use helper functions to build predicates** — Makes complex dynamic filtering testable and readable

## Anti-Patterns

```swift
// ❌ Using computed properties in predicates
#Predicate<Person> { $0.fullName.contains("John") }
// fullName is computed — predicates only work with stored properties

// ❌ Calling custom methods in predicates
#Predicate<Item> { $0.isOverdue() }
// Custom methods can't be translated to store queries

// ❌ Using unsupported operations
#Predicate<Item> { $0.name.uppercased() == "TEST" }
// Not all String methods are supported in predicates

// ❌ Complex arithmetic in predicates
#Predicate<Item> { sin($0.value) > 0.5 }
// Math functions aren't translatable to store queries

// ✅ Instead, use stored properties for filterable values
@Model final class Item {
    var name: String
    var nameUppercased: String  // Denormalized for querying
}
```

## Predicate Limitations

| Supported | Not Supported |
|-----------|---------------|
| Stored properties | Computed properties |
| Basic comparisons (`==`, `<`, `>`) | Custom methods |
| `contains`, `starts(with:)` | `uppercased()`, `lowercased()` |
| `&&`, `||`, `!` | Complex closures |
| Optional chaining | Arbitrary function calls |
| Enum raw value comparison | Math functions (`sin`, `cos`) |
| Collection `.isEmpty`, `.count` | Complex collection transforms |
