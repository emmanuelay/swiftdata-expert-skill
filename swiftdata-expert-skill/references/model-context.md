# ModelContext — CRUD & Persistence

Creating, reading, updating, and deleting SwiftData models, plus saving, undo/redo, and batch operations.

## Core Concept

`ModelContext` is the workspace for all SwiftData operations. It tracks changes to models, manages the object graph, and writes changes to the persistent store. Every SwiftUI view with a `.modelContainer()` ancestor has access to a `ModelContext` via the environment.

## Accessing ModelContext

### In SwiftUI Views

```swift
struct ItemListView: View {
    @Environment(\.modelContext) private var modelContext

    var body: some View {
        // Use modelContext for CRUD operations
    }
}
```

### In Background Actors

```swift
@ModelActor
actor BackgroundProcessor {
    // modelContext is auto-synthesized by @ModelActor

    func process() throws {
        let items = try modelContext.fetch(FetchDescriptor<Item>())
        // ...
    }
}
```

### Creating a New Context

```swift
let container = try ModelContainer(for: Item.self)
let context = ModelContext(container)
```

## Create (Insert)

```swift
// Create and insert a new model
let item = Item(name: "New Item", timestamp: .now)
modelContext.insert(item)
```

After insertion, the model is tracked by the context. Changes are auto-saved by default (see Autosave below).

### Bulk Insert

```swift
let items = (1...100).map { Item(name: "Item \($0)") }
for item in items {
    modelContext.insert(item)
}
// Save once after all inserts
try modelContext.save()
```

## Read (Fetch)

### Using @Query in SwiftUI

The simplest way to read data in SwiftUI views:

```swift
struct ItemListView: View {
    @Query var items: [Item]

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}
```

See `query-macro.md` for full `@Query` details.

### Using FetchDescriptor

For programmatic fetching outside SwiftUI or for complex queries:

```swift
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false },
    sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
)
let items = try modelContext.fetch(descriptor)
```

See `fetch-descriptors.md` for pagination, limits, and advanced fetching.

### Fetch Count

```swift
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false }
)
let count = try modelContext.fetchCount(descriptor)
```

### Fetch by Identifier

```swift
let id: PersistentIdentifier = item.persistentModelID
let fetchedItem = modelContext.model(for: id) as? Item
```

## Update

Simply modify properties on a tracked model. SwiftData automatically detects changes.

```swift
// ✅ Just modify the property — SwiftData tracks it
item.name = "Updated Name"
item.isCompleted = true
item.timestamp = .now
```

No explicit "update" call is needed. The context tracks all property changes on registered models.

### Conditional Updates

```swift
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted == false }
)
let pendingItems = try modelContext.fetch(descriptor)

for item in pendingItems {
    item.isCompleted = true
}
try modelContext.save()
```

## Delete

### Single Object

```swift
modelContext.delete(item)
```

### Multiple Objects

```swift
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.isCompleted }
)
let completedItems = try modelContext.fetch(descriptor)
for item in completedItems {
    modelContext.delete(item)
}
try modelContext.save()
```

### Delete All with Model Type

```swift
try modelContext.delete(model: Item.self)
```

### Delete with Predicate

```swift
try modelContext.delete(
    model: Item.self,
    where: #Predicate { $0.isCompleted }
)
```

## Saving

### Autosave (Default)

SwiftData's main context autosaves at system-determined intervals (e.g., when the app goes to the background, or on UI idle). This is the default behavior.

```swift
// Autosave is enabled by default on the main context
// Inserted/modified models will be saved automatically
modelContext.insert(item)
// No explicit save needed in most cases
```

### Explicit Save

```swift
try modelContext.save()
```

Use explicit saves when:
- Performing batch operations
- Need to guarantee persistence before continuing
- Working with a background context (autosave is off by default)

### Disabling Autosave

```swift
let context = ModelContext(container)
context.autosaveEnabled = false

// Now you must save manually
context.insert(item)
try context.save()
```

## Undo / Redo

SwiftData integrates with Foundation's `UndoManager`.

### Enabling Undo

```swift
let container = try ModelContainer(for: Item.self)
container.mainContext.undoManager = UndoManager()
```

Or in SwiftUI:

```swift
.modelContainer(for: Item.self) { result in
    if let container = try? result.get() {
        container.mainContext.undoManager = UndoManager()
    }
}
```

### Using Undo/Redo

```swift
struct ItemEditorView: View {
    @Environment(\.modelContext) private var modelContext
    @Environment(\.undoManager) private var undoManager

    var body: some View {
        VStack {
            // ... editing UI

            HStack {
                Button("Undo") {
                    modelContext.undoManager?.undo()
                }
                .disabled(!(modelContext.undoManager?.canUndo ?? false))

                Button("Redo") {
                    modelContext.undoManager?.redo()
                }
                .disabled(!(modelContext.undoManager?.canRedo ?? false))
            }
        }
    }
}
```

## Rollback

Discard all unsaved changes in the context:

```swift
modelContext.rollback()
```

This reverts all inserted, modified, and deleted objects to their last saved state.

## Tracking Changes

### hasChanges

```swift
if modelContext.hasChanges {
    try modelContext.save()
}
```

### Inspecting Pending Changes

```swift
let inserted = modelContext.insertedModelsArray
let changed = modelContext.changedModelsArray
let deleted = modelContext.deletedModelsArray
```

## Batch Operations

For large-scale data manipulation, use batch operations to avoid loading all objects into memory.

### Batch Delete

```swift
try modelContext.delete(
    model: Item.self,
    where: #Predicate { $0.isCompleted }
)
```

### Enumerate for Large Result Sets

```swift
let descriptor = FetchDescriptor<Item>(
    sortBy: [SortDescriptor(\.timestamp)]
)

try modelContext.enumerate(descriptor) { item in
    item.isCompleted = true
}
```

`enumerate` processes objects in batches, keeping memory usage low for large datasets.

### Enumerate with Batch Size

```swift
try modelContext.enumerate(
    descriptor,
    batchSize: 500
) { item in
    // Process each item
    item.isCompleted = true
}
```

## Transaction Pattern

Group related changes into a logical unit:

```swift
func moveItem(_ item: Item, to category: Category) throws {
    item.category = category
    item.timestamp = .now
    category.itemCount += 1
    try modelContext.save()
}
```

If any part fails, call `rollback()` to revert:

```swift
func safeUpdate() {
    do {
        item.name = "Updated"
        try modelContext.save()
    } catch {
        modelContext.rollback()
    }
}
```

## Common Patterns

### CRUD View Model

```swift
@Observable
@MainActor
final class ItemManager {
    private let modelContext: ModelContext

    init(modelContext: ModelContext) {
        self.modelContext = modelContext
    }

    func addItem(name: String) {
        let item = Item(name: name)
        modelContext.insert(item)
    }

    func deleteItems(_ items: [Item]) {
        for item in items {
            modelContext.delete(item)
        }
    }

    func save() throws {
        if modelContext.hasChanges {
            try modelContext.save()
        }
    }
}
```

### SwiftUI Delete from List

```swift
struct ItemListView: View {
    @Environment(\.modelContext) private var modelContext
    @Query(sort: \Item.timestamp, order: .reverse) var items: [Item]

    var body: some View {
        List {
            ForEach(items) { item in
                Text(item.name)
            }
            .onDelete(perform: deleteItems)
        }
    }

    private func deleteItems(at offsets: IndexSet) {
        for index in offsets {
            modelContext.delete(items[index])
        }
    }
}
```

## Best Practices

1. **Let autosave handle most saves** — Only call `save()` explicitly for batch operations or when you need guaranteed persistence
2. **Use `@Query` for SwiftUI reads** — It's reactive and automatically updates the UI
3. **Use `FetchDescriptor` for programmatic reads** — More control over predicates, sorting, and limits
4. **Use `enumerate` for large datasets** — Avoids loading everything into memory
5. **Use `@ModelActor` for background work** — Never share a `ModelContext` across actors
6. **Enable `UndoManager` for user-editable data** — Provides familiar undo/redo UX
7. **Check `hasChanges` before saving** — Avoids unnecessary I/O

## Anti-Patterns

```swift
// ❌ Sharing ModelContext across threads
Task.detached {
    modelContext.insert(item)  // Not safe — ModelContext is not Sendable
}

// ❌ Forgetting that delete is not immediate
modelContext.delete(item)
print(item.name)  // Still accessible until save — don't rely on deleted state

// ❌ Calling save() on every single change
item.name = "A"
try modelContext.save()  // Unnecessary — autosave handles this
item.count += 1
try modelContext.save()  // Unnecessary

// ✅ Let autosave handle it, or batch saves
item.name = "A"
item.count += 1
// Autosave will persist both changes
```
