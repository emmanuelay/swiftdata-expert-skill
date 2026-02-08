# @Query Macro

Declarative data fetching in SwiftUI views with automatic UI updates.

## Core Concept

`@Query` is a SwiftUI property wrapper that fetches SwiftData models and automatically updates the view when data changes. It replaces the need to manually observe `ModelContext` changes.

## Basic Usage

```swift
import SwiftData
import SwiftUI

struct ItemListView: View {
    @Query var items: [Item]

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}
```

This fetches all `Item` objects with no filtering or sorting.

## Sorting

### Single Sort

```swift
@Query(sort: \Item.timestamp) var items: [Item]
```

### Sort with Order

```swift
@Query(sort: \Item.timestamp, order: .reverse) var items: [Item]
```

### Multiple Sorts

```swift
@Query(sort: [
    SortDescriptor(\Item.isPinned, order: .reverse),  // Pinned first
    SortDescriptor(\Item.timestamp, order: .reverse)   // Then newest
]) var items: [Item]
```

## Filtering with #Predicate

### Simple Filter

```swift
@Query(filter: #Predicate<Item> { item in
    item.isCompleted == false
}) var pendingItems: [Item]
```

### Combined Filter and Sort

```swift
@Query(
    filter: #Predicate<Item> { $0.isCompleted == false },
    sort: \Item.timestamp,
    order: .reverse
) var pendingItems: [Item]
```

### String Matching

```swift
@Query(filter: #Predicate<Item> { item in
    item.name.localizedStandardContains("search")
}) var matchingItems: [Item]
```

### Multiple Conditions

```swift
@Query(filter: #Predicate<Item> { item in
    item.isCompleted == false && item.priority == "high"
}) var urgentItems: [Item]
```

See `predicates.md` for advanced predicate patterns.

## Limiting Results

```swift
@Query(sort: \Item.timestamp, order: .reverse)
var items: [Item]

// Note: @Query doesn't directly support fetchLimit.
// Use FetchDescriptor for pagination (see fetch-descriptors.md).
// For display limits, slice the array:
var recentItems: [Item] { Array(items.prefix(10)) }
```

## Animation

Animate changes when query results update:

```swift
@Query(sort: \Item.timestamp, animation: .default) var items: [Item]
```

```swift
@Query(
    filter: #Predicate<Item> { $0.isCompleted == false },
    sort: \Item.timestamp,
    animation: .spring
) var pendingItems: [Item]
```

This automatically wraps UI updates in an animation when items are added, removed, or reordered.

## Dynamic Queries

For queries that change based on user input (search, filters, sorting), use `init` to configure `@Query` dynamically.

### Dynamic Search

```swift
struct SearchableListView: View {
    @Query var items: [Item]

    init(searchText: String) {
        if searchText.isEmpty {
            _items = Query(sort: \Item.timestamp, order: .reverse)
        } else {
            _items = Query(
                filter: #Predicate<Item> { item in
                    item.name.localizedStandardContains(searchText)
                },
                sort: \Item.timestamp,
                order: .reverse
            )
        }
    }

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}

// Usage in parent view
struct ParentView: View {
    @State private var searchText = ""

    var body: some View {
        SearchableListView(searchText: searchText)
            .searchable(text: $searchText)
    }
}
```

### Dynamic Sort

```swift
struct SortableListView: View {
    @Query var items: [Item]

    init(sortOrder: SortOrder) {
        _items = Query(sort: \Item.timestamp, order: sortOrder)
    }

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}
```

### Dynamic Filter by Category

```swift
struct CategoryItemsView: View {
    @Query var items: [Item]

    init(category: String) {
        _items = Query(
            filter: #Predicate<Item> { item in
                item.category == category
            },
            sort: \Item.timestamp
        )
    }

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}
```

## @Query with Relationships

`@Query` works with model relationships:

```swift
@Model
final class Category {
    var name: String
    var items: [Item]

    init(name: String, items: [Item] = []) {
        self.name = name
        self.items = items
    }
}

struct CategoryListView: View {
    @Query(sort: \Category.name) var categories: [Category]

    var body: some View {
        List(categories) { category in
            Section(category.name) {
                ForEach(category.items) { item in
                    Text(item.name)
                }
            }
        }
    }
}
```

## Multiple @Query Properties

A single view can have multiple `@Query` properties:

```swift
struct DashboardView: View {
    @Query(filter: #Predicate<Item> { !$0.isCompleted },
           sort: \Item.timestamp, order: .reverse)
    var pendingItems: [Item]

    @Query(filter: #Predicate<Item> { $0.isCompleted },
           sort: \Item.timestamp, order: .reverse)
    var completedItems: [Item]

    var body: some View {
        List {
            Section("Pending (\(pendingItems.count))") {
                ForEach(pendingItems) { item in
                    Text(item.name)
                }
            }
            Section("Completed (\(completedItems.count))") {
                ForEach(completedItems) { item in
                    Text(item.name)
                }
            }
        }
    }
}
```

## Common Patterns

### Search + Filter + Sort

```swift
struct ItemBrowserView: View {
    @State private var searchText = ""
    @State private var showCompleted = false
    @State private var sortNewestFirst = true

    var body: some View {
        FilteredItemList(
            searchText: searchText,
            showCompleted: showCompleted,
            sortNewestFirst: sortNewestFirst
        )
        .searchable(text: $searchText)
        .toolbar {
            Toggle("Show Completed", isOn: $showCompleted)
            Toggle("Newest First", isOn: $sortNewestFirst)
        }
    }
}

struct FilteredItemList: View {
    @Query var items: [Item]

    init(searchText: String, showCompleted: Bool, sortNewestFirst: Bool) {
        let order: SortOrder = sortNewestFirst ? .reverse : .forward

        _items = Query(
            filter: #Predicate<Item> { item in
                (showCompleted || !item.isCompleted) &&
                (searchText.isEmpty || item.name.localizedStandardContains(searchText))
            },
            sort: \Item.timestamp,
            order: order
        )
    }

    var body: some View {
        List(items) { item in
            ItemRow(item: item)
        }
    }
}
```

### Empty State

```swift
struct ItemListView: View {
    @Query(sort: \Item.timestamp) var items: [Item]

    var body: some View {
        Group {
            if items.isEmpty {
                ContentUnavailableView(
                    "No Items",
                    systemImage: "tray",
                    description: Text("Add an item to get started.")
                )
            } else {
                List(items) { item in
                    Text(item.name)
                }
            }
        }
    }
}
```

## Best Practices

1. **Use `@Query` for SwiftUI views** — It's the simplest, most reactive option
2. **Use dynamic queries for search/filter** — Configure `_items = Query(...)` in `init`
3. **Add `.animation` for smooth transitions** — Animates insert/delete/reorder automatically
4. **Use `localizedStandardContains` for user search** — Case-insensitive, diacritic-insensitive
5. **Extract filtered views** — Put `@Query` in a child view that takes filter parameters in `init`
6. **Use `FetchDescriptor` for non-UI work** — `@Query` is SwiftUI-only

## Anti-Patterns

```swift
// ❌ Filtering results in body instead of in @Query
@Query var allItems: [Item]
var body: some View {
    let filtered = allItems.filter { !$0.isCompleted }  // Wasteful — fetch only what you need
    List(filtered) { ... }
}

// ❌ Using @Query in a non-View type
class MyViewModel {
    @Query var items: [Item]  // Won't work — @Query requires SwiftUI view context
}

// ❌ Trying to set fetchLimit directly on @Query
@Query(fetchLimit: 10) var items: [Item]  // fetchLimit is not a @Query parameter

// ❌ Mutating @Query results directly
@Query var items: [Item]
func delete() {
    items.removeAll()  // Can't mutate — use modelContext.delete() instead
}
```
